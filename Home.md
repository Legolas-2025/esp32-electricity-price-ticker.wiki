# ESP32 Electricity Price Ticker – Wiki Home Page

Welcome to the Wiki for the **ESP32 Electricity Price Ticker** project.  
This documentation complements the main [README](../blob/main/v4.2.0/README.md) and [CHANGELOG](../blob/main/v4.2.0/CHANGELOG.md) files in the v4.2.0 release.

> **Current Stable Version: v4.2.0**  
> v4.2.0 is a **major framework migration release** that definitively resolves the random reboots that v3.5.0 attempted to fix. Key changes include:
> - **ESP-IDF Framework** (migration from Arduino) for improved stability
> - **NVS Persistent Storage** for data survival across power cycles
> - **Two Required Helper Files**: `entsoe_storage_v2.h` and `entsoe_http_idf.h`
> - **Updated Secrets Structure** with `entsoe_` prefix convention
> - **Two REQUIRED external HA Automations**: available in folder v4.2.0/crucial_ha_automations/
>
> **Important**: Although v3.5.0 was released with the claim of fixing spontaneous reboots, the underlying issue required a framework migration to fully resolve. v4.2.0 with ESP-IDF definitively eliminates these reboots.

---

## 1. Quick Links

### v4.2.0 Release Files (Current Stable)
- [Repository Home](../)
- [v4.2.0 README](../blob/main/v4.2.0/README.md) - Complete documentation
- [v4.2.0 CHANGELOG](../blob/main/v4.2.0/CHANGELOG.md) - Version history
- [v4.2.0 entso-e-prices.yaml](../blob/main/v4.2.0/entso-e-prices.yaml) - Main configuration (ESP-IDF)
- [v4.2.0 secrets_template.yaml](../blob/main/v4.2.0/secrets_template.yaml) - Secrets template
- [v4.2.0 QUICKSTART](../blob/main/v4.2.0/QUICKSTART.md) - Quick setup guide
- [v4.2.0 Release Info](../blob/main/v4.2.0/Release%20info%20v4.2.0.md) - Detailed release notes
- [v4.2.0 entsoe_storage_v2.h](../blob/main/v4.2.0/entsoe_storage_v2.h) - NVS storage helper
- [v4.2.0 entsoe_http_idf.h](../blob/main/v4.2.0/entsoe_http_idf.h) - HTTP client helper
- [v4.2.0 Required HA Automation for Next-Day HTTP Update 13:50–20:50](../blob/main/v4.2.0/crucial_ha_automations/ENTSO-E%20v420%20HA%20Automation%20-%20ENTSO-E%20v420%20Robust%20Next-Day%20HTTP%20Update%2013_50%E2%80%9320_50.yaml)
- [v4.2.0 Required HA Automation for Midnight Promote, NVS Load & HTTP Fallback](../blob/main/v4.2.0/crucial_ha_automations/ENTSO-E%20v420%20HA%20Automation%20-%20Midnight%20Promote%20-%20NVS%20Load%20-%20HTTP%20Fallback.yaml)
- [Releases](../releases)
- [Issues](../issues)
- [Discussions](../discussions)

### v3.5.0 Legacy Files (Previous Stable)
- [v3.5.0 README](../blob/main/v3.5.0/README.md) - Previous version documentation
- [v3.5.0 entsoe-hass-compatible.yaml](../blob/main/v3.5.0/entsoe-hass-compatible.yaml) - Legacy configuration (Arduino)

---

## 2. What This Project Does

This project turns an **ESP32** board into a dedicated Home Assistant sensor device that:

- Fetches **day-ahead electricity prices** from the **ENTSO-E Transparency Platform**
- Provides rich **today's** and **tomorrow's** price sensors for Home Assistant
- Calculates:
  - 15-minute prices (real-time "slot" price)
  - Hourly averages
  - Daily min / max / average prices
  - Times of minimum and maximum prices
  - Relative price levels (percentage of daily maximum)
- Supports **35+ European countries** and their bidding zones
- Persists price data across power cycles via NVS storage (v4.2.0+)

You can use these sensors to:

- Schedule EV charging, laundry, dishwashers, and heaters in the **cheapest hours**
- Make **today vs. tomorrow** comparisons to move heavy loads to the cheaper day
- Monitor your electricity market costs in real time
- Benefit from instant sensor availability after power cycles (v4.2.0+)

---

## 3. Version Overview

### v4.2.0 – Framework Migration & Definitive Stability (Current)

**Focus:**

- **ESP-IDF Framework Migration**: Moved from Arduino to ESP-IDF for definitive reboot resolution
- **NVS Persistent Storage**: Price data survives power cycles and provides instant availability on boot
- **Two Required Helper Files**:
  - `entsoe_storage_v2.h` - NVS storage implementation
  - `entsoe_http_idf.h` - Optimized HTTP client for ESP-IDF
- **Updated Secrets Structure**: Consistent `entsoe_` prefix for all configuration values
- **Fallback AP**: Emergency access point for troubleshooting connectivity issues

**Key Properties:**

- All sensors and entity IDs from v3.5.0 are **unchanged**
- Completely **backwards compatible** with existing Home Assistant automations
- Requires **ESP-IDF framework** (not Arduino) when compiling
- Clean build required (delete old `.esphome` directory)
- Helper files must be placed in the same folder as the YAML file

**Reboot Issue Resolution:**

- v3.5.0 introduced worker-based scheduling to reduce reboot risk
- Some users still experienced random reboots with v3.5.0
- v4.2.0 with ESP-IDF **definitively resolves** the underlying stability issues
- **Strongly recommended** if you experienced reboots with v3.5.0

See [v4.2.0 CHANGELOG – 4.2.0](../blob/main/v4.2.0/CHANGELOG.md#420---2026-02-01) for full technical details.

### v3.5.0 – Reboot-Free Stability (Legacy)

**Focus:**

- **No more random reboots** during:
  - Midnight update for today's prices
  - 14:00 next-day update
- **Safe scheduling & worker model**:
  - `on_time` triggers only schedule updates
  - Worker ticks run every 10 seconds and start updates safely
  - Guards (`is_updating_today`, `is_updating_tomorrow`) prevent overlapping updates
- **Manual, scheduled, and boot-recovery** all share the same safe path
- HTTP timeouts consistently applied to both today and tomorrow API calls

**Status:** Replaced by v4.2.0. v3.5.0 users experiencing reboots should upgrade to v4.2.0.

### v3.1.1 – Next-Day Forecasting & Isolation

**Focus:**

- Added full **next-day price forecasting**
- Complete **isolation of today vs. tomorrow pipelines**:
  - Separate globals, scripts, and schedules
  - Today's data remains stable while tomorrow's data is fetched and cleared
- Watchdog protection via HTTP timeouts
- Boot recovery for next-day prices

**Best for:** Users who want **today vs. tomorrow** price comparison and robust next-day behavior.

---

## 4. Architecture & Design

### 4.1 High-Level Architecture

The system is built around:

- **ENTSOE API**:
  - Day-ahead price data (`documentType=A44`)
  - XML responses with `<Point>` elements that contain `position` and `price.amount`
- **ESPHome with ESP-IDF Framework** (v4.2.0):
  - Handles WiFi, OTA updates, Home Assistant API, and scheduling
  - Uses ESP-IDF native networking and NVS storage
  - C++ helper files provide specialized functionality
- **NVS Storage** (v4.2.0+):
  - Persistent storage for price data in flash memory
  - Automatic save after API fetch
  - Automatic restore on boot
- **Home Assistant**:
  - Receives all sensors from ESPHome
  - Drives automations and dashboards

### 4.2 Today vs Tomorrow Pipelines

Two strictly separated pipelines:

- **Today's pipeline**:
  - Fetch window: starts at **00:00:30**
  - Retry every 5 minutes until successful
  - Data used by "today" sensors
- **Tomorrow's pipeline**:
  - Fetch window: **14:00–23:00**
  - Primary fetch at **14:00:30**
  - Retry every 5 minutes until success
  - Data used by "next-day" sensors
  - Data cleared at **23:59:55**

All cross-pipeline interference is prevented by:

- Separate globals
- Separate scripts
- Distinct sensor refresh timings (:02 for today, :03 for tomorrow)

### 4.3 Safe Scheduling & Workers (v3.5.0/v4.2.0)

In v3.5.0 and v4.2.0:

- Time-based triggers (`on_time`) only:
  - Set `need_today_update` / `need_tomorrow_update`
  - Reset result flags (e.g. `last_update_success`)
  - Log scheduling messages
- Worker ticks:
  - Run every 10 seconds
  - Start `smart_price_update` / `smart_next_day_price_update` **only when safe**
- Guards:
  - `is_updating_today` / `is_updating_tomorrow` prevent second update while one is in progress
  - Manual button presses also use these flags

This design keeps heavy operations out of time callbacks, preventing watchdog-triggered reboots and ensuring clean, non-overlapping updates.

### 4.4 NVS Persistent Storage (v4.2.0)

New in v4.2.0:

- **Purpose**: Store price data in flash memory for persistence across power cycles
- **Implementation**: `entsoe_storage_v2.h` helper file
- **Benefits**:
  - Price data survives power outages
  - Instant sensor availability after boot
  - Reduced API load during startup
  - Faster recovery from forced reboots

**How it works:**

1. After successful ENTSO-E API fetch, `save_prices_to_nvs()` is called
2. On device boot, `load_prices_from_nvs()` retrieves cached data
3. If valid cached data exists, sensors populate immediately
4. Full API fetch still occurs at scheduled times for freshness
5. Validation ensures only integrity-checked data is used

---

## 5. Setup & Configuration

For complete step-by-step setup, see the main [v4.2.0 README](../blob/main/v4.2.0/README.md).  
Below is a shortened checklist for v4.2.0.

### 5.1 Before You Start

You will need:

- An ESP32 development board
- A stable 2.4 GHz WiFi network
- A running Home Assistant instance with ESPHome integration
- An ENTSO-E Transparency Platform account and API token
- Files from the `v4.2.0/` folder in the repository

### 5.2 v4.2.0 Configuration Steps (Summary)

> **⚠️ IMPORTANT: v4.2.0 is Different from v3.5.0**
>
> Unlike v3.5.0 where some values were hardcoded in the YAML file and required manual editing, **v4.2.0 puts ALL credentials in secrets.yaml**. The main YAML file (`entso-e-prices.yaml`) uses `!secret` directives for all configurable values.
>
> **No editing of entso-e-prices.yaml is required** - just download it, create secrets.yaml with your values, and compile!

1. **Get ENTSO-E API Token**
   - Register at https://transparency.entsoe.eu/
   - Generate and copy your token

2. **Find Your Bidding Zone Code**
   - Use the area code table in the README (Germany example: `10YDE-RENEW----U`)

3. **Determine Your Timezone**
   - Use an IANA timezone string, e.g. `"Europe/Berlin"`

4. **Download v4.2.0 Files**
   - Download `entso-e-prices.yaml` from `v4.2.0/`
   - Download `secrets_template.yaml` from `v4.2.0/`
   - Download `entsoe_storage_v2.h` from `v4.2.0/`
   - Download `entsoe_http_idf.h` from `v4.2.0/`

5. **Create `secrets.yaml`**
   - Copy `secrets_template.yaml` to `secrets.yaml`
   - Fill in all credentials with `entsoe_` prefix

6. **Organize Your Project**
   **Important:** Place helper files **directly alongside** the YAML file, NOT in a `src/` subfolder:
   ```
   your-esphome-project/
   ├── entso-e-prices.yaml          # From v4.2.0/
   ├── entsoe_storage_v2.h          # From v4.2.0/
   ├── entsoe_http_idf.h            # From v4.2.0/
   └── secrets.yaml                 # Your credentials
   ```

7. **Compile & Flash via ESPHome**
   - Use ESPHome dashboard or CLI
   - **IMPORTANT**: Select **ESP-IDF framework** when prompted (NOT Arduino)
   - Delete old `.esphome` build directory for clean build

8. **Add to Home Assistant**
   - Accept the new ESPHome device in HA
   - Verify sensors appear and begin updating
   - Test NVS persistence by power cycling the device

9. **⚠️ IMPORTANT: Add the two REQUIRED external Automations to Home Assistant**
   - available in **v4.2.0/crucial_ha_automations** folder:
     - [v4.2.0 Required HA Automation for Next-Day HTTP Update 13:50–20:50](../blob/main/v4.2.0/crucial_ha_automations/ENTSO-E%20v420%20HA%20Automation%20-%20ENTSO-E%20v420%20Robust%20Next-Day%20HTTP%20Update%2013_50%E2%80%9320_50.yaml)
     - [v4.2.0 Required HA Automation for Midnight Promote, NVS Load & HTTP Fallback](../blob/main/v4.2.0/crucial_ha_automations/ENTSO-E%20v420%20HA%20Automation%20-%20Midnight%20Promote%20-%20NVS%20Load%20-%20HTTP%20Fallback.yaml)

---

## 6. Sensors & Entities

For a full list of sensors with detailed explanations, see:

- [v4.2.0 README – List of Available Sensors](../blob/main/v4.2.0/README.md#7-list-of-available-sensors)

**All sensors from v3.5.0 are preserved in v4.2.0 with no changes to IDs or names.**

Highlights:

- **Today's Sensors**:
  - `sensor.current_electricity_price`
  - `sensor.next_electricity_price`
  - `sensor.daily_avg_price_kwh`
  - `sensor.daily_min_price_kwh`
  - `sensor.daily_max_price_kwh`
  - `sensor.min_hourly_price_kwh`
  - `sensor.max_hourly_price_kwh`
  - `sensor.current_max_hourly_price_percentage`
  - `sensor.daily_price_update_attempts`
  - `sensor.current_price_status`
  - Time sensors for min/max price and hourly min/max

- **Next-Day Sensors (v3.1.1+)**:
  - `sensor.json_next_day_hourly_prices_kwh`
  - `sensor.next_day_hourly_avg_price_kwh`
  - `sensor.next_day_min_price_kwh`
  - `sensor.next_day_max_price_kwh`
  - `sensor.next_day_min_hourly_price_kwh`
  - `sensor.next_day_max_hourly_price_kwh`
  - `sensor.next_day_price_update_status`
  - `sensor.next_day_price_update_attempts`
  - `sensor.next_day_price_update_status_message`
  - `sensor.next_day_current_price_status`

- **Control Entities**:
  - `button.entso_e_force_update` – Force today's update
  - `button.entso_e_force_next_day_update` – Force next-day update (14:00–23:00 window)

---

## 7. Common Automations

See the Wiki subpages (you can create/extend them as needed):

- **[Automation Examples – Today vs. Tomorrow](./Automation-Examples-Today-vs-Tomorrow)**  
  § Example automations:
  - Run dishwasher at **cheapest hour today** or **cheapest hour tomorrow**
  - Charge EV when price is below a threshold or below tomorrow's average

- **[Automation Examples – Status Monitoring](./Automation-Examples-Status-Monitoring)**  
  § Example automations:
  - Notify when:
    - Price update failed
    - Next-day data is still missing after 15:00
    - Daily update attempts exceed a threshold

If these pages don't exist yet, you can use this home page as the entry point and add them over time.

---

## 8. Troubleshooting Guide

For a more detailed troubleshooting section, see [v4.2.0 README – Troubleshooting](../blob/main/v4.2.0/README.md#10-troubleshooting).

### 8.1 Compilation Errors

**Missing helper files:**
- Ensure `entsoe_storage_v2.h` and `entsoe_http_idf.h` are in the same folder as the YAML file
- Check file names match exactly (case-sensitive)
- Verify the helper files are at the same level as your ESPHome configuration

**ESP-IDF not selected:**
- When compiling v4.2.0, ESPHome will prompt for framework selection
- **Select ESP-IDF**, not Arduino
- Delete `.esphome` directory and retry if needed

### 8.2 No Price Data

- Check:
  - ENTSO-E API token correctness in `secrets.yaml`
  - Timezone and area code in `secrets.yaml`
  - Logs for HTTP errors or "No data points parsed"
  - NVS loading status in boot logs

### 8.3 Reboots Around Midnight or 14:00

**If you experienced this with v3.5.0:**
- **Upgrade to v4.2.0** and select ESP-IDF framework
- This definitively resolves reboot issues
- v3.5.0 only partially addressed the problem

**If you see this with v4.2.0:**
- Capture serial logs around the reboot
- Open a GitHub issue with logs attached
- This is unexpected behavior that should be investigated

### 8.4 NVS Storage Not Working

- Check boot logs for NVS messages:
  - "Loading prices from NVS" indicates successful load
  - "No valid NVS data found" is normal on first boot
- Verify `entsoe_storage_v2.h` is properly included
- Ensure ESP-IDF framework is selected
- Test by power cycling the device

### 8.5 Next-Day Data Missing After 14:00

- Confirm:
  - Device time is correct
  - ENTSO-E has published data for the next day (sometimes delayed)
  - Logs show a successful HTTP 200 and "Tomorrow's Prices Updated Successfully: 96 points"

### 8.6 Enable Debug Logging

To temporarily enable deeper debug:

```yaml
logger:
  level: DEBUG
  logs:
    esphttpclient: DEBUG
    http_request: DEBUG
    entsoe: DEBUG
```

Disable or revert to `INFO` once issues are resolved to reduce log noise.

---

## 9. FAQ (Quick Version)

- **Q: Which version should I use now?**  
  **A:** Use **v4.2.0**. It includes all v3.5.0 features plus ESP-IDF framework for definitive stability, NVS persistent storage, and improved HTTP client.

- **Q: Will my automations break if I upgrade from v3.5.0 to v4.2.0?**  
  **A:** No. v4.2.0 preserves all sensor and entity names. Changes are internal (framework migration and storage).

- **Q: Do I need new secrets for v4.2.0?**  
  **A:** Yes. v4.2.0 uses a new secrets structure with `entsoe_` prefixes. Copy values to the new format.

- **Q: What are the helper files for?**  
  **A:** `entsoe_storage_v2.h` handles NVS persistent storage, and `entsoe_http_idf.h` provides optimized HTTP communication for ESP-IDF.

- **Q: Why ESP-IDF instead of Arduino?**  
  **A:** ESP-IDF provides better stability and definitively resolves the random reboot issues that v3.5.0 couldn't fully fix.

- **Q: Does this support multiple area codes?**  
  **A:** Each ESP32 monitors one area code. Use multiple devices for multiple zones.

For more detailed Q&A, see [v4.2.0 README – FAQ](../blob/main/v4.2.0/README.md#11-faq).

---

## 10. Migration Guide: v3.5.0 to v4.2.0

If you are currently using v3.5.0 and want to upgrade to v4.2.0:

### Step 1: Download v4.2.0 Files
- Download `entso-e-prices.yaml` from `v4.2.0/`
- Download `secrets_template.yaml` from `v4.2.0/`
- Download `entsoe_storage_v2.h` and `entsoe_http_idf.h` from `v4.2.0/` (not from `v4.2.0/src/`)

### Step 2: Update Secrets
Create a new `secrets.yaml` with the updated structure:
```yaml
wifi_ssid: "YourWiFiNetworkName"
wifi_password: "YourWiFiPassword"
entsoe_api_encryption_key: "YOUR_API_KEY"
entsoe_entsoe_api_token: "YOUR_ENTSOE_TOKEN"
entsoe_country_area_code: "YOUR_AREA_CODE"
entsoe_timezone: "Your/Timezone"
entsoe_fallback_ap_ssid: "ENTSOE-Fallback"
entsoe_fallback_ap_password: "fallbackpassword"
```

### Step 3: Prepare Project Structure
```
your-esphome-project/
├── entso-e-prices.yaml          # New from v4.2.0/
├── secrets.yaml                 # Updated format
├── entsoe_storage_v2.h          # New from v4.2.0/
└── entsoe_http_idf.h            # New from v4.2.0/
```

### Step 4: Clean Build
**Important:** Delete your old `.esphome` build directory before compiling v4.2.0.

### Step 5: Compile and Select ESP-IDF
- Open ESPHome dashboard
- Compile the new configuration
- **When prompted, select ESP-IDF framework**
- Upload to your ESP32

### Step 6: Verify Operation
- Monitor logs for NVS operations
- Confirm no reboots around midnight or 14:00
- Test power cycle recovery
- Verify all sensors populate correctly

---

## 11. Contributing & Support

- **Bug Reports & Feature Requests:**  
  Use [GitHub Issues](../issues)

- **Discussions & Ideas:**  
  Use [GitHub Discussions](../discussions)

- **Pull Requests:**  
  Contributions are welcome, especially around:
  - ESP-IDF framework optimizations
  - NVS storage improvements
  - Stability and parsing enhancements
  - New automation examples and documentation
  - Support for additional ENTSO-E data patterns

If you improve automations, add examples to this Wiki so others can benefit.

---

## 12. File Locations Summary

| File | Location | Version |
|------|----------|---------|
| Main YAML | `v4.2.0/entso-e-prices.yaml` | v4.2.0 |
| Secrets Template | `v4.2.0/secrets_template.yaml` | v4.2.0 |
| NVS Helper | `v4.2.0/entsoe_storage_v2.h` | v4.2.0 |
| HTTP Helper | `v4.2.0/entsoe_http_idf.h` | v4.2.0 |
| Next-day HTTP Update HA Automation | `v4.2.0/crucial_ha_automations/ENTSO-E v420 HA Automation - ENTSO-E v420 Robust Next-Day HTTP Update 13_50–20_50.yaml` | v4.2.0 |
| Midnight promote, NVS, HTTP Fallback HA Automation | `v4.2.0/crucial_ha_automations/ENTSO-E v420 HA Automation - Midnight Promote - NVS Load - HTTP Fallback.yaml` | v4.2.0 |
| README | `README.md` | v4.2.0 |
| QUICKSTART | `QUICKSTART.md` | v4.2.0 |
| CHANGELOG | `CHANGELOG.md` | v4.2.0 |
| Legacy YAML - with rebooting flaw | `entsoe-hass-compatible.yaml` | v3.5.0 |

---

Thank you for using the **ESP32 Electricity Price Ticker**!  
For the latest updates and releases, visit our [GitHub Repository](https://github.com/Legolas-2025/esp32-electricity-price-ticker).
