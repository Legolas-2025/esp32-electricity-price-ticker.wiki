# ESP32 Electricity Price Ticker – Wiki Home Page

Welcome to the Wiki for the **ESP32 Electricity Price Ticker** project.  
This documentation complements the main [README](../blob/main/README.md) and [CHANGELOG](../blob/main/CHANGELOG.md) files.

> **Current Stable Version: v4.3.0**  
> v4.3.0 is a **compatibility + data-export release** on top of v4.2.0. It keeps the v4.2.0 architecture (**ESP-IDF + external HA automations + NVS persistence**), but adds:
> - **Build compatibility fixes** for newer ESPHome/ESP-IDF toolchains (some v4.2.0 setups no longer compile)
> - **Updated helper file** `entsoe_http_idf.h` (ESP-IDF component include paths)
> - **Main YAML change** to explicitly include required built-in ESP-IDF components
> - **New 15-minute JSON sensors** (96 points/day) for both Today and Tomorrow, published as **P1/P2/P3 chunks** so Home Assistant doesn’t show `unknown` due to state-length limits
>
> **Critical (unchanged from v4.2.0):** The internal scheduling engine is removed. You MUST configure the two automations from `v4.3.0/crucial_ha_automations/` in Home Assistant, or your device will never update prices.

---

## 1. Quick Links

### v4.3.0 Release Files (Current Stable)
- [Repository Home](../)
- [README](../blob/main/README.md) - Complete documentation
- [CHANGELOG](../blob/main/CHANGELOG.md) - Version history
- [QUICKSTART](../blob/main/QUICKSTART.md) - Quick setup guide
- [v4.3.0 main YAML](../blob/main/v4.3.0/entso-e-prices_v4.3.0.yaml) - Main configuration (ESP-IDF)
- [v4.3.0 secrets template](../blob/main/v4.3.0/entsoe_secrets_template.yaml) - Secrets template
- [v4.3.0 entsoe_storage_v2.h](../blob/main/v4.3.0/entsoe_storage_v2.h) - NVS storage helper
- [v4.3.0 entsoe_http_idf.h](../blob/main/v4.3.0/entsoe_http_idf.h) - HTTP client helper (**updated**)
- **v4.3.0 crucial_ha_automations/** - **REQUIRED Home Assistant automations**
- [Releases](../releases)
- [Issues](../issues)
- [Discussions](../discussions)

### v4.2.0 Release Files (Previous Stable)
- [v4.2.0 main YAML](../blob/main/v4.2.0/entso-e-prices.yaml) - Main configuration (ESP-IDF)
- [v4.2.0 secrets template](../blob/main/v4.2.0/entsoe_secrets_template.yaml) - Secrets template
- [v4.2.0 entsoe_storage_v2.h](../blob/main/v4.2.0/entsoe_storage_v2.h) - NVS storage helper
- [v4.2.0 entsoe_http_idf.h](../blob/main/v4.2.0/entsoe_http_idf.h) - HTTP helper (older includes)
- **v4.2.0 crucial_ha_automations/** - Required HA automations for v4.2.0

### v3.5.0 Legacy Files (Legacy With Remaining Reboots)
- [v3.5.0 entsoe-hass-compatible.yaml](../blob/main/v3.5.0/entsoe-hass-compatible.yaml) - Legacy configuration (Arduino)

---

## 2. What This Project Does

This project turns an **ESP32** board into a dedicated Home Assistant sensor device that:

- Fetches **day-ahead electricity prices** from the **ENTSO-E Transparency Platform**
- Provides rich **today's** and **tomorrow's** price sensors for Home Assistant
- Calculates:
  - 15-minute prices (real-time slot price)
  - Hourly averages
  - Daily min / max / average prices
  - Times of minimum and maximum prices
  - Relative price levels (percentage of daily maximum)
- Supports **35+ European countries** and their bidding zones
- Persists price data across power cycles via **NVS storage** (v4.2.0+)

You can use these sensors to:
- Schedule EV charging, laundry, dishwashers, and heaters in the **cheapest hours**
- Compare **today vs. tomorrow** to shift heavy loads to the cheaper day
- Monitor your electricity market costs in real time
- Recover instantly after power cycles (NVS restore)

---

## 3. Version Overview

### v4.3.0 – Build Compatibility + 15-minute JSON Export (Current)

**Focus:**
- **ESP-IDF Framework** (same as v4.2.0) for stability
- **NVS Persistent Storage** (same as v4.2.0) for data survival across reboots
- **External HA Automations required** (same paradigm as v4.2.0)
- **Build compatibility fixes** for newer ESPHome/ESP-IDF toolchains
- **New 15-minute JSON sensors** (96 points/day) split into chunk sensors to avoid HA `unknown`

### 3.1 Why v4.2.0 may not compile anymore (and how v4.3.0 fixes it)

Some newer ESPHome + ESP-IDF toolchains (notably when ESPHome uses a pioarduino ESP-IDF-based platform) can fail with:

- fatal error: esp_http_client/esp_http_client.h: No such file or directory

**Practical root cause:**  
ESP-IDF “built-in components” (like `esp_http_client`, `esp-tls`, `mbedtls`, `esp_crt_bundle`) are not always exposed to your build unless explicitly enabled. v4.2.0 could compile on many setups, but became brittle across platform changes.

**v4.3.0 introduces two complementary fixes:**

1) **Main YAML change (ESP-IDF advanced setting)**  
v4.3.0 adds:

```yaml
esp32:
  board: esp32dev
  framework:
    type: esp-idf
    advanced:
      include_builtin_idf_components:
        - esp_http_client
        - esp-tls
        - mbedtls
        - esp_crt_bundle
```

This forces PlatformIO/ESPHome to include these built-in components and expose their headers/libraries consistently.

2) **Helper header include fix (`entsoe_http_idf.h`)**  
In ESP-IDF component-based builds, headers are often available under component paths, so v4.3.0 uses:

```pp
#include "esp_http_client/esp_http_client.h"
#include "esp_crt_bundle.h"
#include "esp_log.h"
```

Instead of relying on:

```cpp
#include "esp_http_client.h"
```

Together these changes make the build robust again.

---

## 3.2 New 15-minute JSON sensors (and why they are split)

**Problem:** Home Assistant often enforces a max state length (commonly ~255 chars).  
A full 96-point 15-minute JSON string is typically **~650–750 chars**, so HA may keep the entity state as **unknown**, even though ESPHome logs show it was published.

**Solution in v4.3.0:** publish in 3 chunks (P1/P2/P3) for both today and tomorrow.

**TODAY (15-min JSON chunks):**
- `text_sensor.entso_e_prices_json_15min_prices_kwh_p1` (points 0–31)
- `text_sensor.entso_e_prices_json_15min_prices_kwh_p2` (points 32–63)
- `text_sensor.entso_e_prices_json_15min_prices_kwh_p3` (points 64–95)

**TOMORROW / NEXT DAY (15-min JSON chunks):**
- `text_sensor.entso_e_prices_json_next_day_15min_prices_kwh_p1` (points 0–31)
- `text_sensor.entso_e_prices_json_next_day_15min_prices_kwh_p2` (points 32–63)
- `text_sensor.entso_e_prices_json_next_day_15min_prices_kwh_p3` (points 64–95)

> Note: v4.2.0 already provided hourly JSON (24 values) which is short enough for HA.  
> v4.3.0 adds 15-minute JSON (96 values) and splits it to avoid HA limits.

---

## 3.3 Home Assistant: combine P1 + P2 + P3 into one sensor (optional)

If you still want a single combined JSON sensor in HA:

**Today combined:**
```yaml
template:
  - sensor:
      - name: "ENTSO-E 15-min Prices JSON (Today, combined)"
        unique_id: entsoe_15min_prices_json_today_combined
        icon: mdi:code-json
        state: >-
          {% set p1 = states('text_sensor.entso_e_prices_json_15min_prices_kwh_p1') %}
          {% set p2 = states('text_sensor.entso_e_prices_json_15min_prices_kwh_p2') %}
          {% set p3 = states('text_sensor.entso_e_prices_json_15min_prices_kwh_p3') %}
          {% if p1 in ['unknown','unavailable',''] or p2 in ['unknown','unavailable',''] or p3 in ['unknown','unavailable',''] %}
            unknown
          {% else %}
            {{ p1 ~ p2 ~ p3 }}
          {% endif %}
```

**Tomorrow combined:**
```yaml
template:
  - sensor:
      - name: "ENTSO-E 15-min Prices JSON (Tomorrow, combined)"
        unique_id: entsoe_15min_prices_json_tomorrow_combined
        icon: mdi:code-json
        state: >-
          {% set p1 = states('text_sensor.entso_e_prices_json_next_day_15min_prices_kwh_p1') %}
          {% set p2 = states('text_sensor.entso_e_prices_json_next_day_15min_prices_kwh_p2') %}
          {% set p3 = states('text_sensor.entso_e_prices_json_next_day_15min_prices_kwh_p3') %}
          {% if p1 in ['unknown','unavailable',''] or p2 in ['unknown','unavailable',''] or p3 in ['unknown','unavailable',''] %}
            unknown
          {% else %}
            {{ p1 ~ p2 ~ p3 }}
          {% endif %}
```

**Important note:** even the combined sensor may still be too long for HA depending on limits. Using P1/P2/P3 directly is the most reliable approach.

---

### v4.2.0 – Framework Migration & External Automation Control (Previous Stable)

**Focus:**
- **ESP-IDF Framework Migration**: Moved from Arduino to ESP-IDF for definitive reboot resolution
- **NVS Persistent Storage**: Price data survives power cycles and provides instant availability on boot
- **Two Required Helper Files**:
  - `entsoe_storage_v2.h` - NVS storage implementation
  - `entsoe_http_idf.h` - Optimized HTTP client for ESP-IDF
- **Two Required Home Assistant Automations** (CRITICAL):
  - Located in `v4.2.0/crucial_ha_automations/`
  - Control all price update timing
  - Without them, the device never fetches new prices
- **Updated Secrets Structure**: Consistent `entsoe_` prefix for all configuration values
- **Fallback AP**: Emergency access point for troubleshooting connectivity issues

v4.3.0 keeps all of the above, and adds compile compatibility + 15-min JSON chunk sensors.

---

## 4. Architecture & Design

### 4.1 High-Level Architecture
The system is built around:
- **ENTSO-E API** day-ahead price data (`documentType=A44`)
- **ESPHome + ESP-IDF** runtime on ESP32
- **NVS storage** (today96/tomorrow96)
- **Home Assistant**:
  - Receives sensors from ESPHome
  - **Provides the two essential automations** that trigger updates

### 4.2 Today vs Tomorrow Pipelines (conceptual)
Two separated pipelines:
- **Today pipeline**: HA triggers update + the device updates today sensors
- **Tomorrow pipeline**: HA triggers next-day update window + retries until success

Isolation is achieved with separate storage slots (today96 vs tomorrow96) and separate logic paths.

### 4.3 External Automation Control (v4.2.0+)
The ESP32 device has **NO internal scheduling**:
- It is passive
- HA automations control update timing by pressing ESPHome buttons / calling ESPHome actions

**Benefits:**
- Full transparency: scheduling logic lives in HA automations
- Easy to customize timing and notifications without reflashing firmware
- No surprise background behavior

---

## 5. Setup & Configuration

For complete step-by-step setup, see:
- [README](../blob/main/README.md)
- [QUICKSTART](../blob/main/QUICKSTART.md)

### 5.1 v4.3.0 configuration steps (summary)

> **⚠️ CRITICAL: External Home Assistant Automations Required**
>
> You MUST import and enable the two automations from `v4.3.0/crucial_ha_automations/` in Home Assistant, or the device will never fetch new prices.

1. **Get ENTSO-E API Token**
   - Register at https://transparency.entsoe.eu/
   - Generate and copy your token

2. **Download v4.3.0 Files**
   - Main YAML: `v4.3.0/entso-e-prices_v4.3.0.yaml`
   - Helper headers: `v4.3.0/entsoe_storage_v2.h`, `v4.3.0/entsoe_http_idf.h`
   - Secrets template: `v4.3.0/entsoe_secrets_template.yaml` → copy to `secrets.yaml`
   - **Both automations** from `v4.3.0/crucial_ha_automations/`

3. **Organize Your ESPHome Project**
   Place helper files **directly alongside** the YAML file (NOT in a `src/` subfolder):

```text
your-esphome-project/
├── entso-e-prices.yaml              # Your main YAML (v4.3.0 content)
├── entsoe_storage_v2.h              # v4.3.0 helper
├── entsoe_http_idf.h                # v4.3.0 helper (updated includes)
└── secrets.yaml                     # Your credentials
```

4. **Import Home Assistant Automations (MANDATORY)**
   - Import both YAML files from `v4.3.0/crucial_ha_automations/`
   - Ensure they target the correct ESPHome device
   - Enable both automations

5. **Compile & Flash via ESPHome**
   - Use ESPHome dashboard or CLI
   - Select **ESP-IDF framework** when prompted (NOT Arduino)
   - Clean build recommended (delete old `.esphome` build directory if migrating)

---

## 6. Sensors & Entities (high-level)

All core sensors remain available (current/next price, daily stats, hourly stats, next-day equivalents).  
New in v4.3.0: chunked 15-minute JSON sensors (P1/P2/P3) for today and tomorrow.

---

## 7. Common Automations

### 7.1 Required v4.3.0 update automations
v4.3.0 requires two **mandatory** automations from `v4.3.0/crucial_ha_automations/`:

1) **Next-Day Update Automation**
- Triggers during a defined afternoon window
- Presses / triggers next-day update on the device
- Retries until success or end of window

2) **Midnight Promote + Fallback Automation**
- Promotes tomorrow96 -> today96 at midnight
- Falls back to NVS load and/or HTTP if needed
- Optionally clears tomorrow RAM data after promote

Without these, the device will not refresh prices on its own.

---

## 8. Troubleshooting Guide

### 8.1 Compilation errors
**Missing helper files:**
- Ensure `entsoe_storage_v2.h` and `entsoe_http_idf.h` are in the same folder as the YAML file
- Check file names (case-sensitive)
- Do not place them in `src/`

**ESP-IDF not selected:**
- Select **ESP-IDF** (not Arduino)
- If migrating from older versions, delete `.esphome` and rebuild

**v4.2.0 missing esp_http_client headers:**
- Use v4.3.0 YAML with `include_builtin_idf_components`
- Use v4.3.0 `entsoe_http_idf.h` with `esp_http_client/esp_http_client.h`

### 8.2 Prices never update
Most common cause: the two required HA automations were not imported/enabled or target the wrong device.

Checklist:
1. Both automations exist in HA
2. Both are enabled
3. Both target your ESPHome device
4. Automation traces show they run
5. ESPHome logs show button/action triggers

### 8.3 15-minute JSON sensors show unknown
If you try to publish the full JSON in a single sensor, HA may reject it due to length. Use P1/P2/P3 sensors.

If you created a combined template sensor, HA might still reject the combined state (too long). Use chunks directly in automations/scripts.

---

## 9. FAQ (Quick Version)

- **Q: Which version should I use?**  
  **A:** Use **v4.3.0**.

- **Q: Do I still need external HA automations?**  
  **A:** Yes. v4.3.0 keeps the v4.2.0 passive-device design.

- **Q: Will my existing v4.2.0 automations break?**  
  **A:** Usually no. v4.3.0 is intended to be backward compatible; it mainly adds sensors and fixes compilation on newer toolchains.

- **Q: Why are the 15-minute JSON sensors split into P1/P2/P3?**  
  **A:** To avoid Home Assistant state-length limits that cause long text states to remain unknown.

- **Q: Arduino framework supported?**  
  **A:** No. ESP-IDF only.

---

## 10. Contributing & Support

- **Bug Reports & Feature Requests:** [GitHub Issues](../issues)  
- **Discussions & Ideas:** [GitHub Discussions](../discussions)

---

## 11. File Locations Summary

| File | Location | Version |
|------|----------|---------|
| Main YAML | `v4.3.0/entso-e-prices_v4.3.0.yaml` | v4.3.0 |
| Secrets Template | `v4.3.0/entsoe_secrets_template.yaml` | v4.3.0 |
| NVS Helper | `v4.3.0/entsoe_storage_v2.h` | v4.3.0 |
| HTTP Helper | `v4.3.0/entsoe_http_idf.h` | v4.3.0 |
| **Required HA Automations** | `v4.3.0/crucial_ha_automations/` | **v4.3.0** |
| README | `README.md` | project-wide |
| QUICKSTART | `QUICKSTART.md` | project-wide |
| CHANGELOG | `CHANGELOG.md` | project-wide |

---

Thank you for using the **ESP32 Electricity Price Ticker**!  
For the latest updates and releases, visit the [GitHub Repository](https://github.com/Legolas-2025/esp32-electricity-price-ticker).

**Remember:** configure the two required automations from `v4.3.0/crucial_ha_automations/` in Home Assistant, or your device will never update prices.