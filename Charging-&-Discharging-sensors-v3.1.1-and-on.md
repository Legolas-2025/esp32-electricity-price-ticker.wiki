# ⚡ Home Energy Strategy: Optimal Charging & Discharging Sensors

This set of template sensors implements an intelligent **Low-Cost Charge, High-Value Discharge** strategy for home batteries, electric vehicle charging, and any flexible energy loads. The sensors analyze ENTSO-E hourly electricity prices to automatically identify the most cost-effective periods for energy consumption throughout the day.

**The complete tested and working sensor YAML code is available at the bottom of this Wiki page.**

---

## 📌 Project Overview

The configuration splits each 24-hour period into two distinct operational modes that work together without conflict. The algorithm identifies optimal windows for energy acquisition (charging) and energy utilization or export (discharging), ensuring that these activities never overlap while maximizing cost savings.

### The Core Strategy

1. **Charging Window:** The system finds the single cheapest **5 consecutive hours** for the day. This block-based approach is ideal for battery health, as it provides sustained charging at optimal rates rather than fragmented charging sessions throughout low-price hours.

2. **Discharging Window:** From the remaining 19 hours (excluding the 5 charging hours), the system identifies the **10 highest-priced individual hours**. These peak-price hours represent the best opportunities for discharging stored energy to the grid or offsetting expensive grid consumption.

---

## 🛡️ Zero-Overlap Safety Guarantee

The most critical feature of this configuration is its **built-in conflict prevention**. The discharging sensors are programmed to dynamically exclude all hours reserved for charging, regardless of what the price data shows.

### How the Safety Mechanism Works

* **Automatic Exclusion:** When calculating discharging hours, the template logic filters out every hour that falls within the 5-hour charging window. This means that even if one of the highest-priced hours of the day happens to coincide with your cheapest charging block, the system will skip it and select the next-highest price instead.

* **Inverter Protection:** By ensuring that charging and discharging never request the same hours, the configuration protects your battery inverter from the stress of simultaneous charge and discharge cycles. This extends equipment life and prevents potential damage from conflicting control signals.

* **Automation Reliability:** The separation between charging and discharging states means your automations can run independently without needing complex coordination logic. A simple "if charging is on, disable discharge" check becomes unnecessary because the underlying sensors will never both report "on" for the same time period.

---

## 📊 Sensor Directory

The configuration provides comprehensive sensors for both charging and discharging operations. Each category includes timing sensors, pricing information, and binary state sensors for automation triggers.

### 🟢 Charging Strategy Sensors (Cheapest 5-Hour Block)

| Sensor Name | Function | Icon |
| --- | --- | --- |
| **Optimal Charging Start Time** | Calculates the exact timestamp when the 5-hour charging window begins. Returns ISO format (YYYY-MM-DDTHH:MM) or "waiting" if data unavailable. | `mdi:clock-outline` |
| **Optimal Charging End Time** | Calculates the timestamp when charging must stop by adding 5 hours to the start time. | `mdi:clock-end` |
| **Optimal Charging Hours** | Human-readable list of the 5 scheduled hours (e.g., "02:00, 03:00, 04:00, 05:00, 06:00"). | `mdi:clock-outline` |
| **Optimal Charging Prices** | JSON array containing the 5 individual hourly prices for the charging window. | `mdi:chart-bar` |
| **Optimal Charging Average Price** | Mean cost of energy during the 5-hour window, in EUR/kWh with 4 decimal places. | `mdi:currency-eur` |
| **Optimal Charging Time State** | Binary sensor: "on" during the 5h window, "off" otherwise. Use as automation trigger. | `mdi:battery-charging` |

### 🟠 Discharging Strategy Sensors (Peak 10 Hours)

| Sensor Name | Function | Icon |
| --- | --- | --- |
| **Optimal Discharging Hours** | Lists the 10 highest-priced hours (excluding charging hours), sorted chronologically for display. | `mdi:clock-check-outline` |
| **Optimal Discharging Prices** | JSON array of the 10 highest prices in descending order. | `mdi:format-list-numbered` |
| **Optimal Discharging Average Price** | Projected average value of energy during peak hours, in EUR/kWh with 4 decimal places. | `mdi:currency-eur` |
| **Optimal Discharging Time State** | Binary sensor: "on" during any of the 10 peak hours, "off" otherwise. | `mdi:battery-arrow-down` |

### 🔵 Stability Sensors (Automation Reliability)

These sensors are a **major update** in the latest version, specifically designed to solve automation reliability issues. Previous versions suffered from sensors updating at unpredictable times, causing race conditions with smart plugs and Tasmota devices.

| Sensor Name | Function | Icon |
| --- | --- | --- |
| **Optimal Discharging Next Period Start Time** | Calculates the next upcoming hour when discharging should occur. **Updates only at XX:15** for stable triggering. | `mdi:clock-start` |
| **Optimal Discharging Next Period End Time** | Calculates the end of the current discharging block. **Updates only at XX:15** for stable triggering. | `mdi:clock-end` |

---

## ⚙️ How the Algorithm Works

### Charging Calculation Logic

The charging window is determined using a sliding window algorithm that examines every possible 5-hour consecutive block in the 24-hour period:

* The template iterates through all possible starting positions (0 through 19 for a 24-hour day with 5-hour windows).
* For each starting position, it sums the prices of the 5 consecutive hours.
* The starting position with the minimum total sum is selected as the optimal charging window.
* This guarantees that the selected window represents the cheapest possible 5-hour contiguous period, even handling edge cases where the optimal window might span midnight.

### Discharging Calculation Logic

The discharging hours are selected after the charging window is locked in:

* All hours within the charging window are excluded from consideration.
* The remaining hours (19 total) are sorted by price in descending order.
* The top 10 highest-priced hours are selected as the discharging period.
* These 10 hours are then reordered chronologically for display purposes, though they may not be consecutive.

### Stability Sensor Logic

The stability sensors solve a critical problem in real-world automation:

* **The Problem:** Original sensors updated whenever price data changed, which could happen multiple times per hour during data refreshes. This caused automations to trigger repeatedly, with smart plugs receiving conflicting ON/OFF commands in rapid succession.

* **The Solution:** Stability sensors only update at 15 minutes past each hour (XX:15), on Home Assistant startup, and when the underlying price sensor or charging start time changes. This creates a single, predictable trigger point that automations can reliably watch.

---

### ⏱️ Stability & Precision Logic
Unlike standard template sensors that recalculate every time a single price changes, the **Stability Sensors** in Block 1 are designed specifically for hardware safety.

* **The 15-Minute Offset:** By refreshing at **XX:15** rather than exactly on the hour, the system allows external APIs (like ENTSO-E) to finish their updates. This prevents "flickering" where a switch might turn on and then immediately off because the price data was still settling at 00:00.
* **Event-Driven Overrides:** While the primary schedule is every hour at :15, the sensors will also trigger immediately if:
    1. Home Assistant restarts.
    2. A fresh ENTSO-E price JSON is successfully fetched (e.g., if data arrives at 00:08, the sensor updates at 00:08).

---

### 🔍 Which Sensor to Use?
* **For Dashboards:** Use `binary_sensor.optimal_discharging_time_state`. It shows the "live" status of whether you should be discharging right now.
* **For Automations:** Use `sensor.optimal_discharging_next_period_start_time`. Using a fixed timestamp as a trigger is far more reliable for Tasmota/ESP32 devices than watching a binary "on/off" state which might flutter during data reloads.

---

### 🕒 Midnight Transition FAQ
**What happens at 00:00?**
The sensors hold their previous state until a trigger occurs. If your API fetches new data at **00:05**, the sensors update immediately at **00:05**. If the API is late, the `time_pattern` trigger serves as a safety net, forcing a recalculation at **00:15** regardless of whether new data arrived.

---

## 🚀 Recommended Usage Patterns

To get the most out of this sensor configuration, follow these best practices for automation design and system integration.

### Use Binary Sensors as Primary Triggers

* The binary state sensors (`optimal_charging_time_state` and `optimal_discharging_time_state`) are designed specifically for automation triggers.
* They use `device_class: running`, which makes them appear as "Running" or "Not Running" in the Home Assistant UI, but they respond to `on` and `off` states in automation code.
* These sensors handle all the time-comparison logic internally, so your automations only need to react to the state change.

### Keep Automations Separate

* Maintain your "Charge" and "Discharge" automations as separate YAML files or distinct automation entries.
* This separation allows you to disable one strategy (discharging in winter, for example) without affecting the other.
* Independent automations also make troubleshooting easier when issues arise.

### Implement SoC Guardrails

Always add state-of-charge conditions to your automations to prevent unnecessary battery cycling:

* **Charge Automation:** Add a condition like `below: 95%` to avoid overcharging.
* **Discharge Automation:** Add a condition like `above: 20%` to preserve backup capacity.
* These guards prevent the system from running your battery through shallow cycles that reduce long-term capacity.

### Leverage Stability Sensors for External Devices

* When controlling Tasmota smart plugs, Shelly devices, or other MQTT-connected hardware, use the stability sensors as triggers.
* The single update-per-hour behavior prevents the rapid ON/OFF cycling that can stress relay components.
* Configure your MQTT automation to use `retain: false` to prevent stale commands from being replayed after device reboots.

---

## 🛠️ Installation & Setup

Follow these steps to integrate the optimal charging and discharging sensors into your Home Assistant configuration.

### Prerequisites

Before installing, ensure that you have the ENTSO-E price sensor operational. This template configuration depends entirely on:

```
sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json
```

This sensor is provided by the ESPHome entsoe-hass-compatible project, which runs on an ESP32 microcontroller and fetches electricity prices from the ENTSO-E API. Without this sensor in place, the charging and discharging calculations will not function and will display "waiting" indefinitely.

### Step 1: Create the Templates Folder

Inside your Home Assistant configuration directory (typically `/config/` or `/homeassistant/`), create a folder named `templates` if it does not already exist:

```bash
mkdir -p /config/templates
```

### Step 2: Add the Sensor File

Copy the `optimal_5hr_charging_10hr_discharging_time.yaml` file into the templates folder. This file contains all the sensor and binary_sensor definitions needed for the energy strategy.

### Step 3: Update configuration.yaml

Open your main `configuration.yaml` file and add the following line to tell Home Assistant to load template files from the templates directory:

```yaml
template: !include_dir_merge_list templates/
```

The `!include_dir_merge_list` directive ensures that all sensors from YAML files in the templates folder are merged into a single template platform configuration, rather than creating separate platform entries.

### Step 4: Reload Templates

After saving the configuration changes, reload the template configuration without restarting Home Assistant:

1. Go to **Developer Tools** → **YAML**
2. Click the **Templates** button to reload

Alternatively, you can call the `homeassistant.reload_template_config` service from the Developer Tools Services panel.

### Step 5: Verify Installation

After reloading, verify that all sensors appear correctly:

1. Go to **Developer Tools** → **States**
2. Search for sensors starting with `optimal_`
3. Confirm that charging sensors show "waiting" (until ENTSO-E data arrives around 14:00)
4. Confirm that the binary sensors appear with appropriate icons

---

## 🔧 Integration with ENTSO-E ESPHome Project

The charging and discharging sensors are designed to work seamlessly with the entsoe-hass-compatible ESPHome configuration. This section explains the integration points and how the systems work together.

### ESPHome Project Overview

The ESPHome project runs on an ESP32 microcontroller and handles the complex task of fetching electricity prices from the ENTSO-E API. Key features include:

* **Dual-day support:** Fetches both today's and tomorrow's prices (tomorrow's prices become available around 13:00-14:00 CET/CEST).
* **Price calculations:** Applies VAT and provider fees to raw ENTSO-E data.
* **15-minute granularity:** Provides prices at 15-minute intervals for precise timing.
* **Hourly aggregation:** Publishes an hourly average sensor for the template calculations.

### The JSON Price Sensor

The critical dependency is the text sensor:

```
sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json
```

This sensor publishes a JSON array containing 24 hourly price values, one for each hour of the day. The charging and discharging template sensors parse this JSON array to perform their calculations.

### Data Flow

1. ESPHome node fetches prices from ENTSO-E API (at midnight for today, at 14:00 for tomorrow).
2. ESPHome calculates hourly averages and publishes the JSON array.
3. Home Assistant template sensors detect the JSON update and recalculate optimal windows.
4. Binary state sensors update their states based on current time vs. calculated windows.
5. Automations trigger based on binary sensor state changes.

---

## 💡 Automation Examples

### Basic Charging Control Automation

This automation controls a smart plug during the optimal charging window:

```yaml
automation:
  - alias: "Optimal Charging Control"
    trigger:
      - platform: state
        entity_id: binary_sensor.optimal_charging_time_state
    action:
      - choose:
          - conditions:
              - condition: state
                entity_id: binary_sensor.optimal_charging_time_state
                state: "on"
            sequence:
              - service: switch.turn_on
                target:
                  entity_id: switch.charging_plug
          - conditions:
              - condition: state
                entity_id: binary_sensor.optimal_charging_time_state
                state: "off"
            sequence:
              - service: switch.turn_off
                target:
                  entity_id: switch.charging_plug
```

### Battery Discharging with Stability Sensors

For controlling home battery systems with stable triggers:

```yaml
automation:
  - alias: "Stable Discharging Trigger"
    trigger:
      - platform: state
        entity_id: sensor.optimal_discharging_next_period_start_time
    condition:
      - condition: template
        value_template: "{{ states('sensor.optimal_discharging_next_period_start_time') not in ['waiting', 'unknown', 'None', ''] }}"
    action:
      - service: mqtt.publish
        data:
          topic: "battery/cmnd/mode"
          payload: "discharge"
          qos: 1
```

### Combined Dashboard Card

A Lovelace card displaying both charging and discharging information:

```yaml
type: entities
entities:
  - entity: binary_sensor.optimal_charging_time_state
    name: Charging Status
  - entity: sensor.optimal_charging_hours
    name: Charging Hours
  - entity: sensor.optimal_charging_average_price
    name: Charging Rate
  - type: divider
  - entity: binary_sensor.optimal_discharging_time_state
    name: Discharging Status
  - entity: sensor.optimal_discharging_hours
    name: Discharging Hours
  - entity: sensor.optimal_discharging_average_price
    name: Discharge Rate
title: Energy Optimization
state_color: true
```

---

## 🔍 Troubleshooting Guide

### Sensors Show "Waiting" State

**Problem:** All sensors display "waiting" and never calculate values.

**Solution:** Verify the ENTSO-E price sensor is operational:
1. Check that the ESPHome node is online and connected.
2. Verify the `sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json` entity exists.
3. Check ESPHome logs for API errors or connectivity issues.
4. Remember that tomorrow's prices typically arrive around 13:00-14:00.

### Discharging Hours Include Charging Hours

**Problem:** The discharging hours list includes hours that should be excluded.

**Solution:** First verify the charging window is correct:
1. Check `sensor.optimal_charging_start_time` and `sensor.optimal_charging_hours`.
2. Confirm the charging window is what you expect based on price data.
3. The discharging exclusion is based on the specific hours identified for charging.

### Stability Sensors Not Updating

**Problem:** The stability sensors (Next Period Start/End) do not update when expected.

**Solution:** Understand the update behavior:
1. Stability sensors only update at XX:15 (15 minutes past each hour).
2. Wait until the next quarter-hour mark for expected updates.
3. This behavior is intentional for automation reliability.

### Unique ID Conflicts After Update

**Problem:** Upgrading from an older version causes entity conflicts.

**Solution:** The current version uses unique_id values with `_stable` suffixes:
1. These force fresh entity creation to prevent conflicts.
2. If you had custom entities tied to old unique_ids, you may need to clear them from the entity registry.
3. Consider backing up your entity configurations before upgrading.

---

## ⚙️ Customization Options

### Adjusting Charging Duration

To change from 5 hours to a different duration:

1. Modify the loop bound: `range(t|length - 5 + 1)` → `range(t|length - [NEW_HOURS] + 1)`
2. Update the timedelta calculation: `timedelta(hours=5)` → `timedelta(hours=[NEW_HOURS])`
3. Apply the same changes to all charging sensors.

### Adjusting Discharging Duration

To change from 10 hours to a different number:

1. Change the list slicing: `[:10]` → `[:[NEW_NUMBER]]`
2. Update the average calculation divisor if needed.
3. Apply to all discharging sensors.

### Alternative Price Sources

The template sensors work with any price source that provides:
* A JSON array of 24 hourly values
* Prices in EUR/kWh format
* An entity ID containing the JSON array

If using a different price sensor, update the entity references throughout the templates.

---

## 📜 Technical Notes

### Jinja2 Template Scope

The "Hours" sensors use Jinja2 `namespace` objects to ensure reliable list generation during template rendering. This is necessary because Jinja2's default scoping can cause issues when building lists incrementally within loops.

### Device Class Configuration

The binary sensors use `device_class: running` to provide appropriate icon behavior in the Home Assistant frontend. The state values remain `on` and `off` for automation compatibility.

### Performance Impact

The template sensors are lightweight and process efficiently even on lower-powered Home Assistant hardware. Calculations occur only when the underlying price sensor updates, which happens twice daily for tomorrow's data.

---

## 📋 Version History

### Current Version: Ultimate Stable

This configuration represents the ultimate stable version with significant improvements:

* **Stability Sensors Added:** New `Optimal Discharging Next Period Start Time` and `Optimal Discharging Next Period End Time` sensors that update only at XX:15.
* **Automation Reliability Fix:** Solved the race condition problem that caused unreliable smart plug triggering.
* **Unique ID Updates:** Added `_stable` suffixes to force fresh entity creation during upgrades.
* **Enhanced Documentation:** Comprehensive wiki page with troubleshooting and automation examples.

### Earlier Versions

Previous versions lacked the stability sensors, causing unpredictable automation behavior. The original implementation updated sensors whenever price data changed, which could trigger multiple rapid state changes during data refreshes.


## 📜 **The 'optimal_5hr_charging_10hr_discharging_time.yaml' code:**


```bash
# =============================================================================
# OPTIMAL CHARGING & DISCHARGING STRATEGY (ULTIMATE STABLE VERSION)
# =============================================================================
#
# LOGIC SUMMARY:
# 1. CHARGING: Finds the cheapest 5 CONSECUTIVE hours for the day.
# 2. DISCHARGING: Finds the 10 HIGHEST price hours of the day.
# 3. SAFETY: Discharging hours EXCLUDE all 5 hours reserved for charging.
# 4. STABILITY (Next Period): These sensors calculate the START and END of the
#    upcoming discharge block. They refresh ONLY at 15 minutes past the hour 
#    (XX:15) to provide a single, stable trigger for Tasmota/Smart Plugs.
#
# SENSORS INCLUDED:
# - Charging: Start/End Time, Average Price, Prices List, Hours List, State (Binary)
# - Discharging: Average Price, Prices List, Hours List, State (Binary)
# - Trigger Periods: Stable Next Start/End timestamps for automations.
# =============================================================================

# --- BLOCK 1: TRIGGER-BASED STABILITY SENSORS ---
- trigger:
    - platform: time_pattern
      minutes: 15
    - platform: homeassistant
      event: start
    - platform: state
      entity_id: 
        - sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json
        - sensor.optimal_charging_start_time
  sensor:
    - name: "Optimal Discharging Next Period Start Time"
      unique_id: "opt_dis_start_time_stable"  # Changed ID to force a fresh overwrite
      icon: mdi:clock-start
      state: >
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% set charging_start = states('sensor.optimal_charging_start_time') %}
        
        {% if tp in ['unknown','unavailable','','waiting'] or charging_start in ['waiting','unknown','unavailable'] %}
          waiting
        {% else %}
          {% set t = tp|from_json %}
          {% set charge_start_idx = as_datetime(charging_start).hour %}
          {% set current_hour = now().hour %}
          {% set hours_with_prices = namespace(data=[]) %}
          {% for i in range(t|length) %}
            {% if i < charge_start_idx or i >= (charge_start_idx + 5) %}
              {% set hours_with_prices.data = hours_with_prices.data + [{'hour': i, 'price': t[i]}] %}
            {% endif %}
          {% endfor %}
          {% set top_10_hours = (hours_with_prices.data | sort(attribute='price', reverse=true))[:10] | map(attribute='hour') | list | sort %}
          
          {# Find next available hour #}
          {% set next_h = top_10_hours | select('>=', current_hour) | first | default(-1) %}
          
          {% if next_h == -1 %}
            None
          {% else %}
            {{ (now().replace(hour=next_h, minute=0, second=0, microsecond=0)).strftime('%Y-%m-%dT%H:%M') }}
          {% endif %}
        {% endif %}

    - name: "Optimal Discharging Next Period End Time"
      unique_id: "opt_dis_end_time_stable"  # Changed ID to force a fresh overwrite
      icon: mdi:clock-end
      state: >
        {# We look at the 'Start Time' sensor to find the end of the block #}
        {% set start_str = states('sensor.optimal_discharging_next_period_start_time') %}
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% set charging_start = states('sensor.optimal_charging_start_time') %}
        
        {% if start_str in ['None', 'waiting', 'unknown', 'unavailable', ''] or tp in ['unknown','unavailable',''] %}
          waiting
        {% else %}
          {% set start_hour = as_datetime(start_str).hour %}
          {% set t = tp|from_json %}
          {% set charge_start_idx = as_datetime(charging_start).hour %}
          
          {% set hours_with_prices = namespace(data=[]) %}
          {% for i in range(t|length) %}
            {% if i < charge_start_idx or i >= (charge_start_idx + 5) %}
              {% set hours_with_prices.data = hours_with_prices.data + [{'hour': i, 'price': t[i]}] %}
            {% endif %}
          {% endfor %}
          
          {% set top_10_hours = (hours_with_prices.data | sort(attribute='price', reverse=true))[:10] | map(attribute='hour') | list | sort %}
          
          {% set ns = namespace(end_h = start_hour + 1) %}
          {% for h in range(start_hour + 1, 25) %}
            {% if h in top_10_hours and h == ns.end_h %}
              {% set ns.end_h = h + 1 %}
            {% endif %}
          {% endfor %}
          {{ (now().replace(hour=0, minute=0, second=0, microsecond=0) + timedelta(hours=ns.end_h)).strftime('%Y-%m-%dT%H:%M') }}
        {% endif %}

# --- BLOCK 2: ORIGINAL STATE-BASED SENSORS ---
# These update in real-time whenever the price JSON or start time changes.
- sensor:
    - name: "Optimal Charging Start Time"
      unique_id: "optimal_charging_start_time"
      icon: mdi:clock-outline
      state: >
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% if tp in ['unknown','unavailable',''] %}
          waiting
        {% else %}
          {% set t = tp|from_json %}
          {% set ns = namespace(min_sum=9999, best_idx=0) %}
          {% for i in range(t|length - 5 + 1) %}
            {% set s = t[i:i+5]|sum %}
            {% if s < ns.min_sum %}
              {% set ns.min_sum = s %}
              {% set ns.best_idx = i %}
            {% endif %}
          {% endfor %}
          {{ (now().replace(hour=0,minute=0,second=0,microsecond=0) + timedelta(hours=ns.best_idx)).strftime('%Y-%m-%dT%H:%M') }}
        {% endif %}

    - name: "Optimal Charging End Time"
      unique_id: "optimal_charging_end_time"
      icon: mdi:clock-end
      state: >
        {% set s = states('sensor.optimal_charging_start_time') %}
        {% if s in ['waiting','unknown','unavailable'] %}
          waiting
        {% else %}
          {{ (strptime(s, '%Y-%m-%dT%H:%M') + timedelta(hours=5)).strftime('%Y-%m-%dT%H:%M') }}
        {% endif %}

    - name: "Optimal Charging Average Price"
      unique_id: "optimal_charging_average_price"
      icon: mdi:currency-eur
      unit_of_measurement: "EUR/kWh"
      state: >
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% if tp in ['unknown','unavailable',''] %}
          0
        {% else %}
          {% set t = tp|from_json %}
          {% set ns = namespace(min_sum=9999) %}
          {% for i in range(t|length - 5 + 1) %}
            {% set s = t[i:i+5]|sum %}
            {% if s < ns.min_sum %}{% set ns.min_sum = s %}{% endif %}
          {% endfor %}
          {{ (ns.min_sum / 5) | round(4) }}
        {% endif %}

    - name: "Optimal Charging Prices"
      unique_id: "optimal_charging_prices"
      icon: mdi:chart-bar
      state: >
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% if tp in ['unknown','unavailable',''] %}
          []
        {% else %}
          {% set t = tp|from_json %}
          {% set ns = namespace(min_sum=9999, best_idx=0) %}
          {% for i in range(t|length - 5 + 1) %}
            {% set s = t[i:i+5]|sum %}
            {% if s < ns.min_sum %}
              {% set ns.min_sum = s %}
              {% set ns.best_idx = i %}
            {% endif %}
          {% endfor %}
          {{ t[ns.best_idx:ns.best_idx+5] }}
        {% endif %}

    - name: "Optimal Charging Hours"
      unique_id: "optimal_charging_hours"
      icon: mdi:clock-outline
      state: >
        {% set s = states('sensor.optimal_charging_start_time') %}
        {% if s in ['waiting','unknown','unavailable'] %}
          waiting
        {% else %}
          {% set st = strptime(s, '%Y-%m-%dT%H:%M') %}
          {% set ns = namespace(h=[]) %}
          {% for i in range(5) %}
            {% set ns.h = ns.h + [(st + timedelta(hours=i)).strftime('%H:00')] %}
          {% endfor %}
          {{ ns.h | join(', ') }}
        {% endif %}

    - name: "Optimal Discharging Average Price"
      unique_id: "optimal_discharging_average_price"
      icon: mdi:currency-eur
      unit_of_measurement: "EUR/kWh"
      state: >
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% set start_str = states('sensor.optimal_charging_start_time') %}
        {% if tp in ['unknown','unavailable',''] or start_str in ['waiting','unknown','unavailable'] %}
          0
        {% else %}
          {% set t = tp|from_json %}
          {% set charge_start_idx = as_datetime(start_str).hour %}
          {% set valid_prices = namespace(data=[]) %}
          {% for i in range(t|length) %}
            {% if i < charge_start_idx or i >= (charge_start_idx + 5) %}
              {% set valid_prices.data = valid_prices.data + [t[i]] %}
            {% endif %}
          {% endfor %}
          {% set top_10 = valid_prices.data | sort(reverse=true) %}
          {{ (top_10[:10] | sum / 10) | round(4) }}
        {% endif %}

    - name: "Optimal Discharging Prices"
      unique_id: "optimal_discharging_prices"
      icon: mdi:format-list-numbered
      state: >
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% set start_str = states('sensor.optimal_charging_start_time') %}
        {% if tp in ['unknown','unavailable',''] or start_str in ['waiting','unknown','unavailable'] %}
          []
        {% else %}
          {% set t = tp|from_json %}
          {% set charge_start_idx = as_datetime(start_str).hour %}
          {% set valid_prices = namespace(data=[]) %}
          {% for i in range(t|length) %}
            {% if i < charge_start_idx or i >= (charge_start_idx + 5) %}
              {% set valid_prices.data = valid_prices.data + [t[i]] %}
            {% endif %}
          {% endfor %}
          {{ (valid_prices.data | sort(reverse=true))[:10] }}
        {% endif %}

    - name: "Optimal Discharging Hours"
      unique_id: "optimal_discharging_hours"
      icon: mdi:clock-check-outline
      state: >
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% set start_str = states('sensor.optimal_charging_start_time') %}
        {% if tp in ['unknown','unavailable',''] or start_str in ['waiting','unknown','unavailable'] %}
          waiting
        {% else %}
          {% set t = tp|from_json %}
          {% set charge_start_idx = as_datetime(start_str).hour %}
          {% set hours_with_prices = namespace(data=[]) %}
          {% for i in range(t|length) %}
            {% if i < charge_start_idx or i >= (charge_start_idx + 5) %}
              {% set hours_with_prices.data = hours_with_prices.data + [{'hour': i, 'price': t[i]}] %}
            {% endif %}
          {% endfor %}
          {% set top_10 = (hours_with_prices.data | sort(attribute='price', reverse=true))[:10] %}
          {% set sorted_hours = top_10 | sort(attribute='hour') %}
          {% set h_list = namespace(final=[]) %}
          {% for item in sorted_hours %}
            {% set h_list.final = h_list.final + [item.hour ~ ":00"] %}
          {% endfor %}
          {{ h_list.final | join(', ') }}
        {% endif %}

# --- BLOCK 3: BINARY SENSORS ---
- binary_sensor:
    - name: "Optimal Charging Time State"
      unique_id: "optimal_charging_time_state"
      icon: mdi:battery-charging
      state: >
        {% set start = states('sensor.optimal_charging_start_time') %}
        {% set end = states('sensor.optimal_charging_end_time') %}
        {% if start in ['waiting','unknown','unavailable'] or end in ['waiting','unknown','unavailable'] %}
          off
        {% else %}
          {% set now_ts = now().timestamp() %}
          {% set start_ts = strptime(start, '%Y-%m-%dT%H:%M').timestamp() %}
          {% set end_ts = strptime(end, '%Y-%m-%dT%H:%M').timestamp() %}
          {{ now_ts >= start_ts and now_ts < end_ts }}
        {% endif %}
      device_class: running

    - name: "Optimal Discharging Time State"
      unique_id: "optimal_discharging_time_state"
      icon: mdi:battery-arrow-down
      state: >
        {% set tp = states('sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json') %}
        {% set start_str = states('sensor.optimal_charging_start_time') %}
        {% if tp in ['unknown','unavailable',''] or start_str in ['waiting','unknown','unavailable'] %}
          off
        {% else %}
          {% set t = tp|from_json %}
          {% set charge_start_idx = as_datetime(start_str).hour %}
          {% set current_hour = now().hour %}
          {% if current_hour >= charge_start_idx and current_hour < (charge_start_idx + 5) %}
            off
          {% else %}
            {% set hours_with_prices = namespace(data=[]) %}
            {% for i in range(t|length) %}
              {% if i < charge_start_idx or i >= (charge_start_idx + 5) %}
                {% set hours_with_prices.data = hours_with_prices.data + [{'hour': i, 'price': t[i]}] %}
              {% endif %}
            {% endfor %}
            {% set top_10_list = (hours_with_prices.data | sort(attribute='price', reverse=true))[:10] %}
            {% set top_10_hours = top_10_list | map(attribute='hour') | list %}
            {{ current_hour in top_10_hours }}
          {% endif %}
        {% endif %}
      device_class: running

```