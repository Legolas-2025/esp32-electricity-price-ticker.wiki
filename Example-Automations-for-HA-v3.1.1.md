# Example Automations for Home Assistant

**Project:** ESP32 Electricity Price Ticker v3.1.1

This page provides comprehensive examples of Home Assistant automations using the price sensors from the ESP32 Electricity Price Ticker. All examples are compatible with v3.1.1 and include both today's price and next-day forecasting examples.

## Configuration Examples

### secrets.yaml (WiFi credentials only)

```yaml
# secrets.yaml - WiFi credentials only
wifi_ssid: "YourWiFiNetworkName"
wifi_password: "YourWiFiPassword"
```

### Main YAML Configuration Overview

This snippet shows the general structure and where key parameters are configured. Placeholder values need to be replaced.

```yaml
esphome:
  name: entsoe-hass-compatible
  friendly_name: Entso-E Prices

esp32:
  board: esp32dev
  framework:
    type: arduino

# WiFi - credentials stored in secrets.yaml
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# API - encryption key edited directly in YAML
api:
  encryption:
    key: "YOUR_API_ENCRYPTION_KEY_HERE"

# Time - timezone edited directly in YAML
time:
  - platform: homeassistant
    id: ha_time
    timezone: "YOUR_TIMEZONE_HERE"

# Globals - credentials edited directly in YAML
globals:
  - id: api_token
    type: std::string
    initial_value: '"YOUR_ENTSOE_API_TOKEN_HERE"'
  - id: area_code
    type: std::string
    initial_value: '"YOUR_COUNTRY_AREA_CODE_HERE"'
```

### Adjusting Taxes and Fees (in `script` section of YAML)

Modify these constants in the `script` section to match your electricity plan:

```yaml
script:
  - id: full_update_logic_script
    then:
      - lambda: |-
          const double PROV_FEE = 0.12; // 12% provider fee
          const double VAT_R = 0.22; // 22% VAT
          const double MULT = (1.0 + PROV_FEE) * (1.0 + VAT_R); // ... rest of calculation
```

## Automation Schedule (within ESP32 device)

*   **Every 15 minutes**: Sensor value updates (:02 seconds past)
*   **00:00:30 AM**: Primary price update with retry logic
*   **Every 5 minutes**: Retry if previous update failed
*   **On boot**: Recovery update after 50 seconds
*   **14:00:30**: Next-day price update (v3.1.1)
*   **23:59:55**: Next-day data clearing (v3.1.1)

## Price-Based Automations

### Turn On Devices During Cheap Hours (Today's Prices)

This automation turns on a specified device when the current electricity price falls below a certain threshold and within a defined timeframe. The example uses a threshold of 0.12 EUR/kWh and restricts operation to nighttime hours when electricity is typically cheaper.

```yaml
automation:
  - alias: "Cheap electricity automation"
    trigger:
      - platform: time_pattern
        minutes: "/15"
    condition:
      - condition: template
        value_template: >
          {% set price = states('sensor.current_electricity_price') | float %}
          {% set avg = states('sensor.daily_avg_price_kwh') | float %}
          {{ price < avg * 0.8 }}
    action:
      - service: switch.turn_on
        target:
          entity_id: switch.washer
```

### Run Washer During Minimum Price Hour

This automation runs the washing machine during the hour with the lowest price for the day. It checks at the start of each hour whether the current hour is the cheapest and runs the washer accordingly.

```yaml
automation:
  - alias: "Washer during cheapest hour"
    trigger:
      - platform: time
        at: "00:00:00"
    condition:
      - condition: template
        value_template: >
          {% set min_time = states('sensor.time_of_min_hourly_price') %}
          {% set current_hour = now().strftime('%H:%M') %}
          {{ min_time == current_hour }}
    action:
      - service: switch.turn_on
        target:
          entity_id: switch.washer
      - delay:
          minutes: 90
      - service: switch.turn_off
        target:
          entity_id: switch.washer
```

### Avoid Running Devices During Peak Hours

This automation prevents devices from running during the most expensive hours of the day, helping to avoid high-priced periods and reduce electricity costs.

```yaml
automation:
  - alias: "Avoid peak price hours"
    trigger:
      - platform: time_pattern
        minutes: "/15"
    condition:
      - condition: template
        value_template: >
          {% set current_hour = now().hour %}
          {% set max_hour_str = states('sensor.time_of_max_hourly_price') %}
          {% set max_hour = max_hour_str.split(':')[0] | int %}
          {% set current_price = states('sensor.current_electricity_price') | float %}
          {% set max_price = states('sensor.daily_max_price_kwh') | float %}
          {{ current_hour == max_hour and current_price > max_price * 0.9 }}
    action:
      - service: switch.turn_off
        target:
          entity_id: switch.dishwasher
```

### Dynamic Threshold Based on Daily Average

This automation uses a dynamic threshold that adjusts based on the daily average price, making it more adaptive to daily price variations rather than using a fixed value.

```yaml
automation:
  - alias: "Dynamic price threshold"
    trigger:
      - platform: time_pattern
        minutes: "/15"
    condition:
      - condition: template
        value_template: >
          {% set prices = states('sensor.json_hourly_prices_kwh') | from_json %}
          {% set current_hour = now().hour %}
          {% set current_price = prices[current_hour].price %}
          {% set avg = states('sensor.daily_avg_price_kwh') | float %}
          {% set threshold = avg * 0.7 %}
          {{ current_price < threshold }}
    action:
      - service: climate.set_temperature
        target:
          entity_id: climate.ev_charger
        data:
          temperature: 22
```

## Status Alert Automations

### Today's Price Update Failure Alert

This automation triggers a persistent notification in Home Assistant if the electricity price data becomes unavailable. It monitors the price update status sensor and alerts when updates fail.

```yaml
automation:
  - alias: "Price data missing alert"
    trigger:
      - platform: state
        entity_id: sensor.price_update_status
        to: "off"
    action:
      - service: notify.persistent_notification
        data:
          title: "Price Data Missing"
          message: "Today's electricity price data is unavailable. Check ESPHome logs for details."
```

### Next Day Price Update Failure Alert (v3.1.1)

This automation triggers a notification if the next-day price update fails, ensuring you know when tomorrow's price data is not available.

```yaml
automation:
  - alias: "Next day price update failed"
    trigger:
      - platform: state
        entity_id: sensor.next_day_price_update_status
        to: "off"
        for:
          minutes: 30
    action:
      - service: notify.mobile_app
        data:
          title: "Tomorrow's Prices Unavailable"
          message: "Next-day electricity price update failed after 30 minutes. ENTSO-E API may be delayed."
```

### High Retry Alert

This automation logs a message in Home Assistant's logbook if the number of daily price update attempts exceeds a set threshold, indicating potential issues.

```yaml
automation:
  - alias: "High retry alert"
    trigger:
      - platform: state
        entity_id: sensor.daily_price_update_attempts
        above: 5
    action:
      - service: logbook.log
        data:
          message: "Price update attempted {{ states('sensor.daily_price_update_attempts') }} times today"
```

## Next Day Forecasting Automations (v3.1.1)

### Compare Today and Tomorrow

This template sensor calculates whether tomorrow is cheaper than today, providing a simple comparison for dashboard display.

```yaml
template:
  - sensor:
      - name: "Tomorrow vs Today Price"
        state: >
          {% set today_avg = states('sensor.daily_avg_price_kwh') | float %}
          {% set tomorrow_avg = states('sensor.next_day_hourly_avg_price_kwh') | float %}
          {% if tomorrow_avg < today_avg %}
            Tomorrow is {{ ((1 - tomorrow_avg / today_avg) * 100) | round(1) }}% cheaper
          {% elif tomorrow_avg > today_avg %}
            Today is {{ ((1 - today_avg / tomorrow_avg) * 100) | round(1) }}% cheaper
          {% else %}
            Same price both days
          {% endif %}
```

### Decision: Run Washer Today or Tomorrow

This automation helps decide whether to run energy-intensive appliances today or tomorrow based on price comparison.

```yaml
automation:
  - alias: "Washer today or tomorrow"
    trigger:
      - platform: time
        at: "15:00:00"
    condition:
      - condition: template
        value_template: >
          {% set today_min = states('sensor.daily_min_price_kwh') | float %}
          {% set tomorrow_min = states('sensor.next_day_min_price_kwh') | float %}
          {% set today_avg = states('sensor.daily_avg_price_kwh') | float %}
          {% set tomorrow_avg = states('sensor.next_day_hourly_avg_price_kwh') | float %}
          {{ today_avg < tomorrow_avg }}
    action:
      - service: notify.mobile_app
        data:
          title: "Washer Decision"
          message: >
            Run the washer TODAY. Today's average is {{ today_avg }} EUR/kWh
            vs tomorrow's {{ tomorrow_avg }} EUR/kWh.
            Best hour today: {{ states('sensor.time_of_min_hourly_price') }}
```

### Schedule EV Charging for Cheapest Day

This automation determines whether to charge an EV today or tomorrow based on which day offers better prices, and schedules charging during the cheapest hours.

```yaml
automation:
  - alias: "Smart EV charging decision"
    trigger:
      - platform: time
        at: "14:30:00"
    action:
      - choose:
          - conditions:
              - condition: template
                value_template: >
                  {% set today_avg = states('sensor.daily_avg_price_kwh') | float %}
                  {% set tomorrow_avg = states('sensor.next_day_hourly_avg_price_kwh') | float %}
                  {{ today_avg <= tomorrow_avg }}
            sequence:
              - service: input_datetime.set_datetime
                target:
                  entity_id: input_datetime.ev_charge_start
                data:
                  time: "{{ states('sensor.time_of_min_hourly_price') }}"
                default: "{{ states('sensor.time_of_min_hourly_price') }}"
              - service: notify.mobile_app
                data:
                  title: "EV Charging"
                  message: "Charge TODAY during {{ states('sensor.time_of_min_hourly_price') }} (cheapest hour). Average: {{ today_avg }}"
          - conditions:
              - condition: template
                value_template: >
                  {% set today_avg = states('sensor.daily_avg_price_kwh') | float %}
                  {% set tomorrow_avg = states('sensor.next_day_hourly_avg_price_kwh') | float %}
                  {{ tomorrow_avg < today_avg }}
            sequence:
              - service: input_datetime.set_datetime
                target:
                  entity_id: input_datetime.ev_charge_start
                data:
                  time: "02:00:00"
                default: "02:00:00"
              - service: notify.mobile_app
                data:
                  title: "EV Charging"
                  message: "Wait until TOMORROW to charge. Tomorrow's average: {{ tomorrow_avg }} is cheaper than today's {{ today_avg }}"
```

### Pool Pump During Minimum Price Tomorrow

This automation schedules the pool pump to run during the cheapest hour tomorrow, optimizing energy costs for this high-consumption device.

```yaml
automation:
  - alias: "Pool pump tomorrow cheapest hour"
    trigger:
      - platform: time
        at: "18:00:00"
    action:
      - service: input_datetime.set_datetime
        target:
          entity_id: input_datetime.pool_pump_start
        data:
          time: "{{ states('sensor.time_of_min_hourly_price') }}"
        default: "{{ states('sensor.time_of_min_hourly_price') }}"
      - service: notify.mobile_app
        data:
          title: "Pool Pump Schedule"
          message: "Scheduled for {{ states('sensor.time_of_min_hourly_price') }} tomorrow. Min price: {{ states('sensor.next_day_min_price_kwh') }}"
```

### Notify If Tomorrow Has Exceptional Prices

This automation sends a notification if tomorrow's prices are significantly different from today's, alerting to unusual pricing patterns.

```yaml
automation:
  - alias: "Exceptional tomorrow prices"
    trigger:
      - platform: state
        entity_id: sensor.next_day_hourly_avg_price_kwh
    condition:
      - condition: template
        value_template: >
          {% set today_avg = states('sensor.daily_avg_price_kwh') | float %}
          {% set tomorrow_avg = states('sensor.next_day_hourly_avg_price_kwh') | float %}
          {% set difference = ((tomorrow_avg - today_avg) / today_avg * 100) | abs %}
          {{ difference > 30 }}
    action:
      - service: notify.mobile_app
        data:
          title: "Price Alert"
          message: >
            Tomorrow's prices are {{ difference | round(0) }}%
            {{ 'higher' if tomorrow_avg > today_avg else 'lower' }} than today.
            Today avg: {{ today_avg }}, Tomorrow avg: {{ tomorrow_avg }}
```

## Dashboard Card Examples

### Price Comparison Card

This Markdown card provides a quick comparison of today's and tomorrow's prices for dashboard display.

```markdown
## Electricity Prices

**Today:**
- Average: {{ states('sensor.daily_avg_price_kwh') }} EUR/kWh
- Cheapest: {{ states('sensor.daily_min_price_kwh') }} EUR/kWh at {{ states('sensor.time_of_min_hourly_price') }}
- Most expensive: {{ states('sensor.daily_max_price_kwh') }} EUR/kWh

**Tomorrow:**
- Average: {{ states('sensor.next_day_hourly_avg_price_kwh') }} EUR/kWh
- Cheapest: {{ states('sensor.next_day_min_price_kwh') }} EUR/kWh
- Most expensive: {{ states('sensor.next_day_max_price_kwh') }} EUR/kWh

**Recommendation:**
{% set today_avg = states('sensor.daily_avg_price_kwh') | float %}
{% set tomorrow_avg = states('sensor.next_day_hourly_avg_price_kwh') | float %}
{% if tomorrow_avg < today_avg %}
  Tomorrow is {{ ((1 - tomorrow_avg / today_avg) * 100) | round(1) }}% cheaper - postpone heavy loads
{% elif today_avg < tomorrow_avg %}
  Today is {{ ((1 - today_avg / tomorrow_avg) * 100) | round(1) }}% cheaper - run heavy loads today
{% else %}
  Same price both days
{% endif %}
```

### Current Price Display Card

This custom card shows the current price along with a percentage indicator showing where it falls in the daily range.

```yaml
type: custom:mod-card
card:
  type: entities
  entities:
    - entity: sensor.current_electricity_price
      name: Current Price
      unit: EUR/kWh
    - entity: sensor.current_hourly_price_kwh
      name: Current Hour Avg
      unit: EUR/kWh
    - entity: sensor.current_max_hourly_price_percentage
      name: Price Position
      unit: '% of max'
```

## External Data Integration

### InfluxDB Historical Storage

Store historical price data in InfluxDB for long-term analysis and visualization in Grafana.

```yaml
influxdb:
  host: 192.168.1.xx
  port: 8086
  database: home_assistant
  username: hass
  password: !secret influxdb_password
  max_retries: 3
  tags:
    source: ESPHome-ENTSOE
  include:
    entities:
      - sensor.daily_avg_price_kwh
      - sensor.daily_min_price_kwh
      - sensor.daily_max_price_kwh
```

### Grafana Dashboard

Create a Grafana dashboard to visualize price trends over time, comparing daily patterns and identifying seasonal variations.

## Advanced Usage

### JSON Parsing Helper Script

Create a Home Assistant Python script for complex JSON parsing operations on the hourly prices array.

```python
# Python script for Home Assistant
# Save as /config/python_scripts/price_analysis.py

def get_hourly_price(entity_id, hour):
    state = hass.states.get(entity_id)
    if state:
        import json
        prices = json.loads(state.state)
        if hour < len(prices):
            return prices[hour]['price']
    return None

def is_cheap_hour(entity_id, hour, threshold_percent=70):
    price = get_hourly_price(entity_id, hour)
    if price:
        avg_state = hass.states.get('sensor.daily_avg_price_kwh')
        if avg_state:
            avg = float(avg_state.state)
            return price < (avg * threshold_percent / 100)
    return False
```

## Best Practices

1. **Use 15-minute triggers**: Price sensors update every 15 minutes, so automation triggers should match this frequency for accurate responses.

2. **Check entity availability**: Always include conditions that check if sensors are available before using their values.

3. **Use template conditions**: Template conditions allow for complex logic based on multiple sensor values.

4. **Add delays**: Consider adding delays between turning devices on and off to prevent rapid cycling.

5. **Test during cheap hours**: Test your automations during cheap price periods first to verify logic without risking high costs.

6. **Monitor update status**: Use the status sensors to alert when price data is unavailable, preventing automations from making decisions based on stale data.

---

*Last updated: December 30, 2025*
*Project: ESP32 Electricity Price Ticker v3.1.1*
