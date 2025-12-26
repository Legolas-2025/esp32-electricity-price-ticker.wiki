# ⚡ Home Energy Strategy: Charging & Discharging

This set of sensors implements a **Low-Cost Charge, High-Value Discharge** strategy for home batteries. It is designed to work with the ENTSO-E hourly price data to minimize energy costs and maximize battery utility.

## 📌 Project Overview

The logic splits the day into two distinct operational modes:

1.  **Charging:** Finds the single cheapest **5-hour consecutive block** (ideal for battery health and high-load charging).
    
2.  **Discharging:** Finds the **10 highest-priced individual hours** (maximizing savings or grid export value).
    

* * *

## 🛡️ Safety & Conflict Prevention

The core strength of this YAML configuration is the **Zero-Overlap Guarantee**.

*   **The Logic:** The discharging sensors are programmed to dynamically _exclude_ the 5 hours selected for charging.
    
*   **The Result:** Even if the highest-priced hours of the day happen to fall during your cheapest charging block, the system will ignore them for discharging. This prevents the battery from trying to charge and discharge simultaneously, protecting your inverter and battery life.
    

* * *

## 📊 Sensor Directory

### 🟢 Charging Strategy (Cheapest Block)

| Sensor Name | Function |
| --- | --- |
| Optimal Charging Start Time | Calculates the exact timestamp for the start of the 5-hour valley. |
| Optimal Charging End Time | Calculates the timestamp when charging must stop (Start + 5h). |
| Optimal Charging Hours | A human-readable list of the 5 scheduled hours (e.g., 02:00, 03:00...). |
| Optimal Charging Average Price | The mean cost of energy during this 5-hour window. |
| Optimal Charging Time State | Binary Sensor: on during the 5h window; off otherwise. |

### 🟠 Discharging Strategy (Peak Hours)

| Sensor Name | Function |
| --- | --- |
| Optimal Discharging Hours | Lists the 10 highest-priced hours, sorted chronologically. |
| Optimal Discharging Average Price | The projected average value of energy saved/exported during these peaks. |
| Optimal Discharging Time State | Binary Sensor: on during any of the 10 peak hours; off otherwise. |

* * *

## ⚙️ Operational Info

*   **Data Refresh:** The sensors rely on `sensor.entso_e_prices_entso_e_hourly_prices_eur_kwh_json`. When new prices are pulled from ENTSO-E API (right after midnight), these sensors automatically recalculate the schedule for the following period.
    
*   **Automation Triggers:** \* Use the **Binary Sensors** as your primary triggers.
    
    *   Since they use `device_class: running`, they will appear as "Running" or "Not Running" in your UI, but respond to `on` and `off` in your code.
        
*   **Jinja2 Scoping:** The "Hours" sensors use `namespace` objects to ensure reliable list generation during template rendering.
    

* * *

## 🚀 Recommended Usage

To get the most out of this setup, it is recommended to:

1.  **Enable Separately:** Keep your "Charge" and "Discharge" automations as separate YAML files so you can toggle them based on season or battery SoC.
    
2.  **SoC Guardrails:** Always add a condition to your **Discharge Automation** (e.g., `above: 20%`) and your **Charge Automation** (e.g., `below: 95%`) to prevent unnecessary cycling.

## 🛠️ Installation & Setup
To properly integrate these sensors into your Home Assistant environment, follow these steps to keep your configuration clean and modular:

*Create the Folder: Inside your Home Assistant configuration directory (/config/ or /homeassistant/), create a folder named templates if it doesn't already exist.

*Add the Sensor Code: Create a new file inside that folder (e.g., energy_strategy.yaml) and paste the provided sensor YAML code into it.

*Link to Configuration: Open your main configuration.yaml file and add the following line to tell Home Assistant to look for template files in that directory:

```bash
template: !include_dir_merge_list templates/
```

Restart/Reload: Go to Developer Tools > YAML and click Templates to reload the configuration without a full restart.

## 📜 The energy_strategy.yaml code:


```bash
# =============================================================================
# OPTIMAL CHARGING & DISCHARGING STRATEGY (REVISED)
# =============================================================================
#
# LOGIC SUMMARY:
# 1. CHARGING: Finds the cheapest 5 CONSECUTIVE hours for the day.
# 2. DISCHARGING: Finds the 10 HIGHEST price hours of the day.
# 3. SAFETY: Discharging hours EXCLUDE all 5 hours reserved for charging.
#
# SENSORS INCLUDED:
# - Charging: Start/End Time, Average Price, Prices List, Hours List, State (Binary)
# - Discharging: Average Price, Prices List, Hours List, State (Binary)
# =============================================================================

- sensor:
    # --- CHARGING SENSORS ---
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

    # --- DISCHARGING SENSORS ---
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

- binary_sensor:
    - name: "Optimal Charging Time State"
      unique_id: "optimal_charging_time_state"
      icon: mdi:timer-electric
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
      icon: mdi:battery-arrow-up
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