# List of Sensors - ESP32 Electricity Price Ticker

Complete documentation of all sensors produced by the ESP32 Electricity Price Ticker project, including how they appear in Home Assistant and bonus hourly price parsing functionality.

## 🎯 Sensor Overview

The ESP32 Electricity Price Ticker produces **17 core sensors** that provide comprehensive electricity price monitoring and system health information. Home Assistant automatically adds the project prefix `entso_e_prices_` to all sensor names.

## 📊 Core ESP32 Sensors

### 💰 Real-Time Price Sensors

| Original Sensor Name | Home Assistant Entity ID | Description |
|---------------------|-------------------------|-------------|
| `Current Electricity Price` | `sensor.entso_e_prices_current_electricity_price` | Real-time 15-minute electricity price |
| `Next Electricity Price` | `sensor.entso_e_prices_next_electricity_price` | Next 15-minute period price |
| `Average Electricity Price Today` | `sensor.entso_e_prices_average_electricity_price_today` | Daily average price |
| `Highest Electricity Price Today` | `sensor.entso_e_prices_highest_electricity_price_today` | Peak 15-minute price today |
| `Lowest Electricity Price Today` | `sensor.entso_e_prices_lowest_electricity_price_today` | Lowest 15-minute price today |

### ⏰ Hourly Price Sensors

| Original Sensor Name | Home Assistant Entity ID | Description |
|---------------------|-------------------------|-------------|
| `Current Hourly Electricity Price` | `sensor.entso_e_prices_current_hourly_electricity_price` | Current hour's average price |
| `Next Hourly Electricity Price` | `sensor.entso_e_prices_next_hourly_electricity_price` | Next hour's average price |
| `Highest Hourly Electricity Price Today` | `sensor.entso_e_prices_highest_hourly_electricity_price_today` | Peak hourly price today |
| `Lowest Hourly Electricity Price Today` | `sensor.entso_e_prices_lowest_hourly_electricity_price_today` | Lowest hourly price today |

### 📈 Percentage & Analysis Sensors

| Original Sensor Name | Home Assistant Entity ID | Description |
|---------------------|-------------------------|-------------|
| `Current Max Hourly Price Percentage` | `sensor.entso_e_prices_current_max_hourly_price_percentage` | Current price as % of today's max |
| `Price Update Retry Count` | `sensor.entso_e_prices_price_update_retry_count` | Number of retry attempts needed |

### ⏱️ Time Information Sensors

| Original Sensor Name | Home Assistant Entity ID | Description |
|---------------------|-------------------------|-------------|
| `Time Of Highest Energy Price Today` | `sensor.entso_e_prices_time_of_highest_energy_price_today` | Time of peak 15-min price |
| `Time Of Lowest Energy Price Today` | `sensor.entso_e_prices_time_of_lowest_energy_price_today` | Time of lowest 15-min price |
| `Time Of Highest Hourly Energy Price Today` | `sensor.entso_e_prices_time_of_highest_hourly_energy_price_today` | Time of peak hourly price |
| `Time Of Lowest Hourly Energy Price Today` | `sensor.entso_e_prices_time_of_lowest_hourly_energy_price_today` | Time of lowest hourly price |

### 🔧 System Status Sensors (v2.0.0)

| Original Sensor Name | Home Assistant Entity ID | Description |
|---------------------|-------------------------|-------------|
| `Price Update Status` | `sensor.entso_e_prices_price_update_status` | SUCCESS/FAILED status |
| `Last Price Update Time` | `sensor.entso_e_prices_last_price_update_time` | Timestamp of last update |
| `Price Update Status Message` | `sensor.entso_e_prices_price_update_status_message` | Detailed status information |

### 📋 JSON Data Sensor

| Original Sensor Name | Home Assistant Entity ID | Description |
|---------------------|-------------------------|-------------|
| `ENTSO-E Hourly Prices EUR/kWh JSON` | `sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json` | 24-hour price array in JSON format |

## 🎁 Bonus Feature: Individual Hourly Price Sensors

### What It Does
The `hourly_prices.yaml` file creates **24 individual hourly price sensors** by parsing the JSON data from the main ESP32 sensor. This gives you granular control over each hour's price.

### Setup Instructions

1. **Copy the file**:
   ```bash
   # Copy hourly_prices.yaml to your Home Assistant config
   cp hourly_prices.yaml /config/templates/hourly_prices.yaml
   ```

2. **Add to configuration.yaml**:
   ```yaml
   # Add this line to your configuration.yaml
   template: !include templates/hourly_prices.yaml
   ```

3. **Restart Home Assistant** to load the new sensors

### Individual Hourly Sensors Created

| Home Assistant Entity ID | Display Name | Description |
|-------------------------|-------------|-------------|
| `sensor.entso_e_price_h00` | `Electricity Price Hour 00:00` | Price at midnight (00:00) |
| `sensor.entso_e_price_h01` | `Electricity Price Hour 01:00` | Price at 1 AM |
| `sensor.entso_e_price_h02` | `Electricity Price Hour 02:00` | Price at 2 AM |
| `sensor.entso_e_price_h03` | `Electricity Price Hour 03:00` | Price at 3 AM |
| `sensor.entso_e_price_h04` | `Electricity Price Hour 04:00` | Price at 4 AM |
| `sensor.entso_e_price_h05` | `Electricity Price Hour 05:00` | Price at 5 AM |
| `sensor.entso_e_price_h06` | `Electricity Price Hour 06:00` | Price at 6 AM |
| `sensor.entso_e_price_h07` | `Electricity Price Hour 07:00` | Price at 7 AM |
| `sensor.entso_e_price_h08` | `Electricity Price Hour 08:00` | Price at 8 AM |
| `sensor.entso_e_price_h09` | `Electricity Price Hour 09:00` | Price at 9 AM |
| `sensor.entso_e_price_h10` | `Electricity Price Hour 10:00` | Price at 10 AM |
| `sensor.entso_e_price_h11` | `Electricity Price Hour 11:00` | Price at 11 AM |
| `sensor.entso_e_price_h12` | `Electricity Price Hour 12:00` | Price at noon (12:00) |
| `sensor.entso_e_price_h13` | `Electricity Price Hour 13:00` | Price at 1 PM |
| `sensor.entso_e_price_h14` | `Electricity Price Hour 14:00` | Price at 2 PM |
| `sensor.entso_e_price_h15` | `Electricity Price Hour 15:00` | Price at 3 PM |
| `sensor.entso_e_price_h16` | `Electricity Price Hour 16:00` | Price at 4 PM |
| `sensor.entso_e_price_h17` | `Electricity Price Hour 17:00` | Price at 5 PM |
| `sensor.entso_e_price_h18` | `Electricity Price Hour 18:00` | Price at 6 PM |
| `sensor.entso_e_price_h19` | `Electricity Price Hour 19:00` | Price at 7 PM |
| `sensor.entso_e_price_h20` | `Electricity Price Hour 20:00` | Price at 8 PM |
| `sensor.entso_e_price_h21` | `Electricity Price Hour 21:00` | Price at 9 PM |
| `sensor.entso_e_price_h22` | `Electricity Price Hour 22:00` | Price at 10 PM |
| `sensor.entso_e_price_h23` | `Electricity Price Hour 23:00` | Price at 11 PM |

## 💡 Practical Usage Examples

### 1. Find Cheapest Hour for EV Charging
```yaml
automation:
  - alias: "Charge EV during cheapest hour"
    trigger:
      - platform: time
        at: "20:00:00"  # Check at 8 PM
    action:
      - service: script.turn_on
        target:
          entity_id: script.charge_ev_cheapest_hour
```

### 2. Alert When Prices Exceed Threshold
```yaml
automation:
  - alias: "High electricity price alert"
    trigger:
      - platform: numeric_state
        entity_id: sensor.entso_e_prices_current_electricity_price
        above: 0.20  # Alert if price exceeds €0.20/kWh
    action:
      - service: notify.mobile_app_iphone
        data:
          title: "High Electricity Price Alert"
          message: "Current price: {{ states('sensor.entso_e_prices_current_electricity_price') }} €/kWh"
```

### 3. Smart Home Appliance Control
```yaml
automation:
  - alias: "Start dishwasher during cheap hours"
    trigger:
      - platform: time
        at: "22:00:00"  # Start at 10 PM
    condition:
      - condition: numeric_state
        entity_id: sensor.entso_e_price_h22
        below: 0.15  # Only if price is below €0.15/kWh
    action:
      - service: switch.turn_on
        target:
          entity_id: switch.dishwasher
```

### 4. Track Peak Pricing Hours
```yaml
template:
  - sensor:
      - name: "Peak Price Hours Count"
        state: >
          {% set prices = [
            states('sensor.entso_e_price_h17'),
            states('sensor.entso_e_price_h18'),
            states('sensor.entso_e_price_h19'),
            states('sensor.entso_e_price_h20')
          ] %}
          {{ (prices | select('gt', 0.25) | list | length) if prices else 0 }}
```

### 5. Dynamic Energy Cost Calculation
```yaml
template:
  - sensor:
      - name: "Daily Energy Cost Projection"
        unit_of_measurement: "€"
        state: >
          {% set hourly_prices = [
            states('sensor.entso_e_price_h00'),
            states('sensor.entso_e_price_h01'),
            # ... all 24 hours
          ] %}
          {% set consumption = [1.2, 0.8, 0.5, 0.3, 0.2, 0.2, 0.3, 0.5, 0.8, 1.2, 1.5, 1.8, 2.0, 1.8, 1.5, 1.2, 1.0, 1.2, 1.5, 1.8, 1.5, 1.2, 0.8, 0.5] %}
          {% set total_cost = hourly_prices | map('float') | map('multiply', consumption) | sum %}
          {{ "%.2f" % total_cost }}
```

## 🔍 Finding Sensors in Home Assistant

### Quick Access Methods:
1. **Developer Tools** → States → Search for `entso_e_prices_`
2. **Settings** → Devices & Services → Entities → Filter by `entso_e_prices`
3. **Lovelace Dashboard** → Add Card → Sensor → Browse available sensors

### Entity Categories:
- **Sensor**: Price values, percentages, retry counts
- **Text Sensor**: JSON data, time stamps, status messages
- **Diagnostic**: Time information, status monitoring

## 🎯 Sensor Selection Guide

### For Real-Time Automation:
- `sensor.entso_e_prices_current_electricity_price`
- `sensor.entso_e_prices_price_update_status`

### For Daily Planning:
- `sensor.entso_e_prices_average_electricity_price_today`
- `sensor.entso_e_prices_highest_electricity_price_today`

### For Hourly Optimization:
- Use individual hourly sensors (`sensor.entso_e_price_h00` through `sensor.entso_e_price_h23`)

### For System Monitoring:
- `sensor.entso_e_prices_price_update_retry_count`
- `sensor.entso_e_prices_last_price_update_time`

### For Analytics:
- `sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json` (raw data)
- `sensor.entso_e_prices_current_max_hourly_price_percentage`

## 📊 Total Sensor Count

**Core ESP32 Sensors**: 17 sensors
**Bonus Hourly Sensors**: 24 sensors (via hourly_prices.yaml)
**Total Available**: **41 sensors** for comprehensive electricity price monitoring!

## 🎉 Next Steps

Now that you know all available sensors:
1. **[Home Assistant Automations](07-Home-Assistant-Automations)** - See automation examples using these sensors
2. **[Configuration Guide](03-Configuration-Guide)** - Learn to customize sensor behavior
3. **[Troubleshooting](05-Troubleshooting)** - Fix sensor-related issues

---

**💡 Pro Tip**: Bookmark this page! With 41 sensors available, refer back to this guide when setting up automations or analyzing your electricity usage patterns.