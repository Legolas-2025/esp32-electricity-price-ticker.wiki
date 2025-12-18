# Home Assistant Automations - ESP32 Electricity Price Ticker

Ready-to-use Home Assistant automations for your ESP32 Electricity Price Ticker! Copy, paste, and customize these examples.

## 🎯 Available Automation Categories

| Category | Purpose | Difficulty |
|----------|---------|------------|
| [💰 Cost Optimization](#cost-optimization) | Save money on electricity | ⭐⭐ Intermediate |
| [🚨 Alerts & Notifications](#alerts--notifications) | Stay informed about prices | ⭐ Beginner |
| [⚡ Device Control](#device-control) | Automate appliances | ⭐⭐⭐ Advanced |
| [📊 Monitoring & Analytics](#monitoring--analytics) | Track system health | ⭐⭐ Intermediate |
| [🌡️ Climate & Heating](#climate--heating) | Optimize heating costs | ⭐⭐ Intermediate |
| [🔋 EV Charging](#ev-charging) | Smart vehicle charging | ⭐⭐⭐ Advanced |

---

## 💰 Cost Optimization

### 1. Run Dishwasher During Cheap Hours

```yaml
automation:
  - alias: "Run dishwasher during cheap electricity"
    trigger:
      - platform: numeric_state
        entity_id: sensor.current_electricity_price
        below: 0.12  # 12 cents per kWh threshold
    condition:
      - condition: time
        after: "20:00:00"
        before: "06:00:00"  # Night hours only
      - condition: state
        entity_id: person.you
        state: "home"  # Only when you're home
    action:
      - service: switch.turn_on
        entity_id: switch.dishwasher
      - service: notify.mobile_app_your_phone
        data:
          title: "💧 Dishwasher Started"
          message: "Started during cheap electricity (0.12€/kWh)"
```

### 2. Heat Water During Low Price Periods

```yaml
automation:
  - alias: "Heat water during low price hours"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      below: 0.11  # 11 cents threshold
    condition:
      condition: time
      after: "22:00:00"
      before: "06:00:00"
    action:
      service: switch.turn_on
      entity_id: switch.water_heater
```

### 3. Pool Pump Optimization

```yaml
automation:
  - alias: "Pool pump during cheapest hours"
    trigger:
      platform: time
      at: "03:00:00"  # Run at 3 AM
    condition:
      - condition: numeric_state
        entity_id: sensor.current_electricity_price
        below: 0.10  # Only if price is very low
      - condition: state
        entity_id: binary_sensor.pool_timer  # Optional: pool timer sensor
        state: "on"
    action:
      service: switch.turn_on
      entity_id: switch.pool_pump
      duration: 3600  # Run for 1 hour
```

### 4. Laundry Automation

```yaml
automation:
  - alias: "Start laundry during off-peak"
    trigger:
      platform: state
      entity_id: input_boolean.start_laundry
      to: "on"
    condition:
      - condition: numeric_state
        entity_id: sensor.current_electricity_price
        below: 0.13
    action:
      - service: switch.turn_on
        entity_id: switch.washing_machine
      - service: input_boolean.turn_off
        entity_id: input_boolean.start_laundry
      - service: notify.mobile_app_your_phone
        data:
          message: "Laundry started at cheap rate"
```

---

## 🚨 Alerts & Notifications

### 5. High Price Alert

```yaml
automation:
  - alias: "High electricity price notification"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      above: 0.25  # 25 cents per kWh
    action:
      service: notify.mobile_app_your_phone
      data:
        title: "⚡ High Electricity Price Alert"
        message: >
          Current price: {{ states('sensor.current_electricity_price') }} €/kWh
          Consider reducing power consumption
        priority: high
```

### 6. Critical System Failure Alert

```yaml
automation:
  - alias: "Electricity Price Update Critical Failure"
    trigger:
      - platform: state
        entity_id: sensor.price_update_status
        to: "FAILED"
    condition:
      - condition: template
        value_template: "{{ states('sensor.price_update_retry_count') | int >= 3 }}"
    action:
      - service: notify.persistent_notification
        data:
          title: "⚠️ Electricity Price Update Failed"
          message: |
            Critical: Electricity price updates have failed after 3 attempts.
            Last successful update: {{ states('sensor.last_price_update_time') }}
            Status: {{ states('sensor.price_status_message') }}
```

### 7. Daily Price Summary

```yaml
automation:
  - alias: "Daily electricity price summary"
    trigger:
      platform: time
      at: "18:00:00"  # 6 PM daily
    action:
      service: notify.mobile_app_your_phone
      data:
        title: "📊 Daily Electricity Summary"
        message: |
          Today's Prices:
          • Current: {{ states('sensor.current_electricity_price') }} €/kWh
          • Average: {{ states('sensor.average_electricity_price_today') }} €/kWh
          • Peak: {{ states('sensor.highest_electricity_price_today') }} €/kWh
          • Low: {{ states('sensor.lowest_electricity_price_today') }} €/kWh
```

### 8. Price Drop Opportunity

```yaml
automation:
  - alias: "Notify when prices drop significantly"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      below: 0.09  # Price drops below 9 cents
    action:
      service: notify.mobile_app_your_phone
      data:
        title: "💰 Cheap Electricity Alert!"
        message: >
          Prices dropped to {{ states('sensor.current_electricity_price') }} €/kWh
          Great time for energy-intensive tasks!
```

---

## ⚡ Device Control

### 9. Smart Thermostat Control

```yaml
automation:
  - alias: "Adjust thermostat based on electricity price"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
    action:
      service: climate.set_temperature
      target:
        entity_id: climate.living_room_thermostat
      data:
        temperature: >
          {% set price = states('sensor.current_electricity_price') | float %}
          {% if price < 0.10 %} 18.0  # Very cheap
          {% elif price < 0.15 %} 20.0  # Moderate
          {% elif price < 0.20 %} 21.5  # Normal
          {% else %} 19.0  # Expensive
          {% endif %}
```

### 10. EV Charging Optimization

```yaml
automation:
  - alias: "Optimize EV charging based on price"
    trigger:
      - platform: state
        entity_id: binary_sensor.ev_plugged_in
        to: "on"
    condition:
      - condition: numeric_state
        entity_id: sensor.current_electricity_price
        below: 0.12
    action:
      service: switch.turn_on
      entity_id: switch.ev_charger
      data:
        confirm: "Start charging during cheap hours?"
```

### 11. Battery Storage Optimization

```yaml
automation:
  - alias: "Battery charge during cheap electricity"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      below: 0.10  # Charge when cheap
    condition:
      - condition: state
        entity_id: binary_sensor.battery_low
        state: "on"
    action:
      service: switch.turn_on
      entity_id: switch.battery_charger
      data:
        confirm: "Charge battery during low price?"
```

### 12. Irrigation System

```yaml
automation:
  - alias: "Irrigation during off-peak hours"
    trigger:
      platform: time
      at: "04:00:00"  # 4 AM
    condition:
      - condition: numeric_state
        entity_id: sensor.current_electricity_price
        below: 0.11
      - condition: state
        entity_id: input_boolean.irrigation_enabled
        state: "on"
    action:
      service: switch.turn_on
      entity_id: switch.irrigation_valve
      duration: 1800  # 30 minutes
```

---

## 📊 Monitoring & Analytics

### 13. System Health Check

```yaml
automation:
  - alias: "Electricity price system health check"
    trigger:
      platform: time
      every: "01:00:00"  # Every hour
    condition:
      - condition: template
        value_template: "{{ states('sensor.last_price_update_time') | as_datetime < now() - timedelta(hours=2) }}"
    action:
      - service: notify.persistent_notification
        data:
          title: "⚠️ Price Update System Alert"
          message: "Price data is more than 2 hours old. Check system status."
```

### 14. Weekly Cost Analysis

```yaml
automation:
  - alias: "Weekly electricity cost analysis"
    trigger:
      platform: time
      at: "09:00:00"
    condition:
      condition: time
      weekday:
        - mon  # Every Monday
    action:
      service: notify.mobile_app_your_phone
      data:
        title: "📈 Weekly Energy Analysis"
        message: >
          Weekly Summary:
          • Average price: {{ states('sensor.average_electricity_price_today') }} €/kWh
          • System uptime: {{ states('sensor.price_update_status') }}
          • Last update: {{ states('sensor.last_price_update_time') }}
```

### 15. Price Anomaly Detection

```yaml
automation:
  - alias: "Detect unusual price spikes"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      above: "{{ states('sensor.average_electricity_price_today') | float * 2 }}"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "📊 Price Anomaly Detected"
          message: >
            Current price {{ states('sensor.current_electricity_price') }} €/kWh
            is more than 2x the daily average ({{ states('sensor.average_electricity_price_today') }} €/kWh)
```

---

## 🌡️ Climate & Heating

### 16. Smart Heating Schedule

```yaml
automation:
  - alias: "Smart heating based on electricity prices"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
    condition:
      condition: time
      after: "17:00:00"
      before: "08:00:00"
    action:
      service: climate.set_temperature
      target:
        entity_id: climate.heat_pump
      data:
        temperature: >
          {% set price = states('sensor.current_electricity_price') | float %}
          {% if price < 0.10 %} 22.0  # Heat aggressively when cheap
          {% elif price < 0.15 %} 20.5
          {% elif price < 0.20 %} 19.0  # Moderate heating
          {% else %} 18.0  # Reduce heating when expensive
          {% endif %}
```

### 17. Pre-heat During Low Price

```yaml
automation:
  - alias: "Pre-heat home during cheap electricity"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      below: 0.10
    condition:
      condition: time
      after: "03:00:00"
      before: "07:00:00"  # Pre-heat before morning
    action:
      service: climate.set_temperature
      target:
        entity_id: climate.central_heating
      data:
        temperature: "{{ state_attr('climate.central_heating', 'temperature') | float + 1 }}"
```

---

## 🔋 EV Charging

### 18. Smart EV Charging Schedule

```yaml
automation:
  - alias: "Smart EV charging optimization"
    trigger:
      platform: state
      entity_id: binary_sensor.ev_connected
      to: "on"
    condition:
      - condition: numeric_state
        entity_id: sensor.current_electricity_price
        below: 0.12
    action:
      service: script.ev_charge_cheap
      data:
        max_price: 0.12
        max_charge_time: 28800  # 8 hours in seconds
```

### 19. Emergency EV Charging

```yaml
automation:
  - alias: "Emergency EV charging when needed"
    trigger:
      platform: numeric_state
      entity_id: sensor.ev_battery_level
      below: 20  # Below 20% battery
    action:
      - service: switch.turn_on
        entity_id: switch.ev_charger
        confirm: "Emergency charging - battery low!"
      - service: notify.mobile_app_your_phone
        data:
          message: "Emergency EV charging started due to low battery"
```

---

## 🔧 Customization Guide

### Understanding the Automations

1. **Price Thresholds**: Adjust `below:` and `above:` values based on your local pricing
2. **Time Windows**: Modify `after:` and `before:` times for your schedule
3. **Entity IDs**: Replace `switch.dishwasher`, `climate.living_room_thermostat`, etc. with your actual entities
4. **Notifications**: Update `mobile_app_your_phone` with your notification service

### Common Customizations

**Adjust Price Sensitivity:**
```yaml
# Conservative (only very cheap)
below: 0.08  # 8 cents

# Moderate
below: 0.12  # 12 cents

# Aggressive (includes normal prices)
below: 0.15  # 15 cents
```

**Time Scheduling:**
```yaml
# Night hours (10 PM - 6 AM)
after: "22:00:00"
before: "06:00:00"

# Working hours (avoid peak prices)
after: "09:00:00"
before: "17:00:00"

# Weekend schedule
condition:
  condition: time
  weekday:
    - sat
    - sun
```

### Advanced Features

**Template Calculations:**
```yaml
# Dynamic threshold based on daily average
below: "{{ states('sensor.average_electricity_price_today') | float * 0.8 }}"

# Percentage-based trigger
above: "{{ states('sensor.highest_electricity_price_today') | float * 0.9 }}"
```

**Multiple Conditions:**
```yaml
condition:
  - condition: numeric_state
    entity_id: sensor.current_electricity_price
    below: 0.12
  - condition: state
    entity_id: person.you
    state: "home"
  - condition: time
    after: "20:00:00"
  - condition: state
    entity_id: input_boolean.smart_automation
    state: "on"
```

## 📱 Mobile Integration

### iOS/Android Notifications

Ensure your mobile app is configured for notifications:
```yaml
# Service names vary by device
service: notify.mobile_app_iphone
service: notify.mobile_app_android
service: notify.mobile_app_your_device
```

### Actionable Notifications

```yaml
automation:
  - alias: "Actionable cheap electricity notification"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      below: 0.09
    action:
      service: notify.mobile_app_your_phone
      data:
        title: "💰 Cheap Electricity!"
        message: "Start laundry now?"
        data:
          actions:
            - action: "START_LAUNDRY"
              title: "Start Laundry"
            - action: "IGNORE"
              title: "Ignore"
```

## 🎯 Pro Tips

1. **Start Simple**: Begin with basic automations and add complexity
2. **Test First**: Use automation conditions to test without full activation
3. **Monitor Logs**: Check Home Assistant logs for automation debugging
4. **Backup Configurations**: Save your automation YAML files
5. **Gradual Rollout**: Implement automations one at a time to avoid conflicts

---

## 🚀 Getting Started

1. **Choose automations** from categories above
2. **Copy YAML code** to your Home Assistant configuration
3. **Modify entity IDs** to match your devices
4. **Adjust thresholds** for your local pricing
5. **Test automations** before enabling permanently
6. **Monitor performance** and refine as needed

**Need help?** Check the [Troubleshooting Guide](05-Troubleshooting) or [open an issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues)!

*Happy automating! ⚡🤖*