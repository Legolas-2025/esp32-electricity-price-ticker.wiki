# ESP32 Electricity Price Ticker – Wiki Home Page

Welcome to the Wiki for the **ESP32 Electricity Price Ticker** project.  
This documentation complements the main [README](../blob/main/README.md) and [CHANGELOG](../blob/main/CHANGELOG.md) files in the v4.2.0 release.

> **Current Stable Version: v4.2.0**  
> v4.2.0 is a **major framework migration release** that definitively resolves the random reboots that v3.5.0 attempted to fix. Key changes include:
> - **ESP-IDF Framework** (migration from Arduino) for improved stability
> - **NVS Persistent Storage** for data survival across power cycles
> - **Two Required Helper Files**: `entsoe_storage_v2.h` and `entsoe_http_idf.h`
> - **Two Required HA Automations** from `v4.2.0/crucial_ha_automations/`
> - **Updated Secrets Structure** with `entsoe_` prefix convention
>
> **Critical Change:** In v4.2.0, the internal scheduling engine has been removed. You MUST configure the two automations from `v4.2.0/crucial_ha_automations/` in Home Assistant, or your device will never update prices.
>
> **Important**: Although v3.5.0 was released with the claim of fixing spontaneous reboots, the underlying issue required a framework migration to fully resolve. v4.2.0 with ESP-IDF definitively eliminates these reboots.

---

## 1. Quick Links

### v4.2.0 Release Files (Current Stable)
- [Repository Home](../)
- [v4.2.0 README](../blob/main/README.md) - Complete documentation
- [v4.2.0 CHANGELOG](../blob/main/CHANGELOG.md) - Version history
- [v4.2.0 entso-e-prices.yaml](../blob/main/v4.2.0/entso-e-prices.yaml) - Main configuration (ESP-IDF)
- [v4.2.0 secrets_template.yaml](../blob/main/v4.2.0/secrets_template.yaml) - Secrets template
- [v4.2.0 QUICKSTART](../blob/main/QUICKSTART.md) - Quick setup guide
- [v4.2.0 entsoe_storage_v2.h](../blob/main/v4.2.0/entsoe_storage_v2.h) - NVS storage helper
- [v4.2.0 entsoe_http_idf.h](../blob/main/v4.2.0/entsoe_http_idf.h) - HTTP client helper
- **v4.2.0 crucial_ha_automations/** - **REQUIRED Home Assistant automations**
- [Releases](../releases)
- [Issues](../issues)
- [Discussions](../discussions)

### v3.5.0 Legacy Files (Previous Stable With Remaining Reboots)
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

### v4.2.0 – Framework Migration & External Automation Control (Current)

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

**Key Properties:**

- All sensors and entity IDs from v3.5.0 are **unchanged**
- Completely **backwards compatible** with existing Home Assistant automations (for using price data)
- Requires **ESP-IDF framework** (not Arduino) when compiling
- Clean build required (delete old `.esphome` directory)
- Helper files must be placed in the same folder as the YAML file
- **NO internal scheduling** - device is passive and controlled by external HA automations

**The Two Essential Automations:**

v4.2.0 requires two Home Assistant automations from `v4.2.0/crucial_ha_automations/`:

1. **"ENTSO-E v420: Robust Next-Day HTTP Update (13:50–20:50)"**
   - Handles fetching tomorrow's price data
   - Triggers every 15 minutes between 13:50 and 20:50
   - Calls `entso_e_force_next_day_update` button
   - Includes retry logic and failure notifications

2. **"ENTSO-E v420: Midnight Promote + NVS Load + HTTP Fallback"**
   - Manages today's price data
   - Runs at midnight to promote cached data
   - Performs HTTP fallback updates every 4 hours
   - Calls `entso_e_force_update` button

**These automations are MANDATORY.** Without them, your ESP32 device will never update prices.

**Reboot Issue Resolution:**

- v3.5.0 introduced worker-based scheduling to reduce reboot risk
- Some users still experienced random reboots with v3.5.0
- v4.2.0 with ESP-IDF **definitively resolves** the underlying stability issues
- **Strongly recommended** if you experienced reboots with v3.5.0

See [v4.2.0 CHANGELOG – 4.2.0](../blob/main/CHANGELOG.md#420---2026-02-01) for full technical details.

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
  - **Provides the two essential automations that trigger all price updates**

### 4.2 Today vs Tomorrow Pipelines

Two strictly separated pipelines:

- **Today's pipeline**:
  - Triggered by HA automation at midnight and every 4 hours
  - Retry logic included in automation (60-second delays)
  - Data used by "today" sensors
- **Tomorrow's pipeline**:
  - Triggered by HA automation every 15 minutes between 13:50 and 20:50
  - Primary fetch window at 14:00–21:00
  - Retry every 15 minutes until success
  - Data used by "next-day" sensors
  - Data cleared at 23:59:55

All cross-pipeline interference is prevented by:

- Separate globals
- Separate scripts
- Distinct sensor refresh timings (:02 for today, :03 for tomorrow)

### 4.3 External Automation Control (v4.2.0)

In v4.2.0, the ESP32 device has **NO internal scheduling**. This is a fundamental architectural change:

- The device is completely passive and only responds to triggers from Home Assistant
- Two HA automations from `v4.2.0/crucial_ha_automations/` control all update timing
- The `on_time` triggers in the YAML are removed
- Manual buttons (`entso_e_force_update`, `entso_e_force_next_day_update`) still work for testing

**Benefits of External Control:**

- **Full transparency**: All scheduling logic is visible in your HA automations
- **Easy customization**: Adjust timing to match your exact needs
- **No hidden behavior**: You control exactly when updates occur
- **Better integration**: Automation logic can include conditions, notifications, and error handling

**How It Works:**

1. HA automation triggers at scheduled time
2. Automation calls the appropriate button on the ESPHome device
3. ESPHome device fetches prices from ENTSO-E
4. Sensors update with new data
5. Status sensor reports success or failure

### 4.4 Safe Scheduling & Workers (v3.5.0/v4.2.0)

In v4.2.0, the internal worker model still processes updates safely:

- Button presses (triggered by HA automations) start updates
- Worker ticks run every 10 seconds and execute `smart_price_update` or `smart_next_day_price_update`
- Guards (`is_updating_today`, `is_updating_tomorrow`) prevent overlapping updates
- HTTP timeouts and retry logic handle transient failures

This design keeps heavy operations out of the trigger callback, ensuring clean, non-overlapping updates regardless of what HA automation triggers them.

### 4.5 NVS Persistent Storage (v4.2.0)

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

For complete step-by-step setup, see the main [v4.2.0 README](../blob/main/README.md).  
Below is a shortened checklist for v4.2.0.

### 5.1 Before You Start

You will need:

- An ESP32 development board
- A stable 2.4 GHz WiFi network
- A running Home Assistant instance with ESPHome integration
- An ENTSO-E Transparency Platform account and API token
- Files from the `v4.2.0/` folder in the repository

### 5.2 v4.2.0 Configuration Steps (Summary)

> **⚠️ CRITICAL: v4.2.0 Requires External Home Assistant Automations**
>
> Unlike v3.5.0 which had internal scheduling, v4.2.0 is completely passive. You MUST configure the two automations from `v4.2.0/crucial_ha_automations/` in Home Assistant, or your device will never fetch new prices.
>
> **This is NOT optional.** The automations provide:
> - Next-day price fetching (13:50–20:50, every 15 minutes)
> - Today's price management (midnight promote + HTTP fallback every 4 hours)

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
   - **Download BOTH automation files from `v4.2.0/crucial_ha_automations/`**

5. **Create `secrets.yaml`**
   - Copy `secrets_template.yaml` to `secrets.yaml`
   - Fill in all credentials with `entsoe_` prefix

6. **Organize Your Project**
   **Important:** Place helper files **directly alongside** the YAML file, NOT in a `src/` subfolder:
   ```
   your-esphome-project/
   ├── entso-e-prices.yaml              # From v4.2.0/
   ├── entsoe_storage_v2.h              # From v4.2.0/
   ├── entsoe_http_idf.h                # From v4.2.0/
   └── secrets.yaml                     # Your credentials
   ```

7. **Configure Home Assistant Automations (CRITICAL!)**
   - Navigate to `v4.2.0/crucial_ha_automations/`
   - Copy both YAML files into your Home Assistant automations
   - Edit each automation to select your ENTSoE ESPHome device as the target
   - Enable both automations
   - Without this step, NO price updates will occur

8. **Compile & Flash via ESPHome**
   - Use ESPHome dashboard or CLI
   - **IMPORTANT**: Select **ESP-IDF framework** when prompted (NOT Arduino)
   - Delete old `.esphome` build directory for clean build

9. **Add to Home Assistant**
   - Accept the new ESPHome device in HA
   - Verify sensors appear and begin updating (after first automation trigger)
   - Test NVS persistence by power cycling the device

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
  - `button.entso_e_force_update` – Force today's update (used by HA automation)
  - `button.entso_e_force_next_day_update` – Force next-day update (used by HA automation)

---

## 7. Common Automations

### 7.1 The Required v4.2.0 Update Automations

v4.2.0 requires two **mandatory** automations from `v4.2.0/crucial_ha_automations/`:

#### Next-Day Update Automation

**File:** `entso-e_next_day_update.yaml` (from `v4.2.0/crucial_ha_automations/`)

This automation fetches tomorrow's prices:

- Triggers every 15 minutes from 13:50 to 20:50 (covering 14:00–21:00 window)
- Calls the `entso_e_force_next_day_update` button on your ESPHome device
- Waits 60 seconds between retries
- Sends notification if update fails after 5 attempts
- Provides status updates via the `next_day_price_update_status` sensor

#### Midnight Promote + HTTP Fallback Automation

**File:** `entso-e_midnight_promote.yaml` (from `v4.2.0/crucial_ha_automations/`)

This automation manages today's prices:

- At 00:00:00: Promotes yesterday's cached data to "today"
- At 00:05:00: Clears any remaining next-day data
- Every 4 hours starting at 02:00: Triggers HTTP fallback update
- Calls the `entso_e_force_update` button
- Includes 90-second delay before HTTP call for stability

**These two automations are ESSENTIAL.** Without them, your device will never update prices.

### 7.2 Example User Automations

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

**Check:**
- ENTSO-E API token correctness in `secrets.yaml`
- Timezone and area code in `secrets.yaml`
- Logs for HTTP errors or "No data points parsed"
- NVS loading status in boot logs
- **Have you configured the two required HA automations?**
- **Are the automations enabled in Home Assistant?**
- **Do the automations target the correct ESPHome device?**

### 8.3 Prices Never Update

This is the most common v4.2.0 issue:

1. **Verify automations exist**: Check Settings → Automations in Home Assistant
2. **Verify automations are enabled**: Toggle must be ON for both
3. **Verify device target**: Each automation must target your ENTSoE ESPHome device
4. **Check automation traces**: Look for errors in the automation execution history
5. **Check ESPHome logs**: Verify button presses are being received
6. **Check status sensors**: `current_price_status` and `next_day_price_update_status` show update results

### 8.4 Reboots Around Midnight or 14:00

**If you experienced this with v3.5.0:**
- **Upgrade to v4.2.0** and select ESP-IDF framework
- This definitively resolves reboot issues
- v3.5.0 only partially addressed the problem

**If you see this with v4.2.0:**
- Capture serial logs around the reboot
- Open a GitHub issue with logs attached
- This is unexpected behavior that should be investigated

### 8.5 NVS Storage Not Working

- Check boot logs for NVS messages:
  - "Loading prices from NVS" indicates successful load
  - "No valid NVS data found" is normal on first boot
- Verify `entsoe_storage_v2.h` is properly included
- Ensure ESP-IDF framework is selected
- Test by power cycling the device

### 8.6 Next-Day Data Missing After 14:00

- Confirm:
  - Device time is correct
  - ENTSO-E has published data for the next day (sometimes delayed)
  - Logs show a successful HTTP 200 and "Tomorrow's Prices Updated Successfully: 96 points"
  - The next-day update automation is enabled and targeting your device
  - The automation has triggered (check automation history/traces)

### 8.7 Enable Debug Logging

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
  **A:** Use **v4.2.0**. It includes all v3.5.0 features plus ESP-IDF framework for definitive stability, NVS persistent storage, improved HTTP client, and full automation control.

- **Q: Will my automations break if I upgrade from v3.5.0 to v4.2.0?**  
  **A:** No. v4.2.0 preserves all sensor and entity names. Changes are internal (framework migration and storage). However, you MUST add the two new required automations from `v4.2.0/crucial_ha_automations/`.

- **Q: Do I need new secrets for v4.2.0?**  
  **A:** Yes. v4.2.0 uses a new secrets structure with `entsoe_` prefixes. Copy values to the new format.

- **Q: What are the helper files for?**  
  **A:** `entsoe_storage_v2.h` handles NVS persistent storage, and `entsoe_http_idf.h` provides optimized HTTP communication for ESP-IDF.

- **Q: Why ESP-IDF instead of Arduino?**  
  **A:** ESP-IDF provides better stability and definitively resolves the random reboot issues that v3.5.0 couldn't fully fix.

- **Q: What are the two required HA automations for v4.2.0?**  
  **A:** v4.2.0 requires two automations from `v4.2.0/crucial_ha_automations/`. The first handles next-day price fetching (13:50–20:50, every 15 minutes), and the second handles today's price management (midnight promote + HTTP fallback every 4 hours). Without these, your device never updates prices.

- **Q: Does this support multiple area codes?**  
  **A:** Each ESP32 monitors one area code. Use multiple devices for multiple zones.

- **Q: How do I customize the update timing?**  
  **A:** Edit the two required automations in Home Assistant. You can change trigger times, add conditions, or modify retry logic to match your exact needs.

For more detailed Q&A, see [v4.2.0 README – FAQ](../blob/main/v4.2.0/README.md#11-faq).

---

## 10. Migration Guide: v3.5.0 to v4.2.0

If you are currently using v3.5.0 and want to upgrade to v4.2.0:

### Step 1: Download v4.2.0 Files
- Download `entso-e-prices.yaml` from `v4.2.0/`
- Download `secrets_template.yaml` from `v4.2.0/`
- Download `entsoe_storage_v2.h` and `entsoe_http_idf.h` from `v4.2.0/` (not from `v4.2.0/src/`)
- **Download both automation files from `v4.2.0/crucial_ha_automations/`**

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

### Step 3: Configure Required Home Assistant Automations (CRITICAL!)
1. Copy both YAML files from `v4.2.0/crucial_ha_automations/` into Home Assistant
2. Edit each automation to select your ENTSoE ESPHome device as the target
3. Enable both automations
4. **Without this step, your device will never update prices**

### Step 4: Prepare Project Structure
```
your-esphome-project/
├── entso-e-prices.yaml              # New from v4.2.0/
├── secrets.yaml                     # Updated format
├── entsoe_storage_v2.h              # New from v4.2.0/
└── entsoe_http_idf.h                # New from v4.2.0/
```

### Step 5: Clean Build
**Important:** Delete your old `.esphome` build directory before compiling v4.2.0.

### Step 6: Compile and Select ESP-IDF
- Open ESPHome dashboard
- Compile the new configuration
- **When prompted, select ESP-IDF framework**
- Upload to your ESP32

### Step 7: Verify Operation
- Monitor logs for NVS operations
- Confirm automations trigger updates (check HA automation history)
- Verify no reboots occur around midnight or 14:00
- Test power cycle recovery
- Verify all sensors populate correctly (after first automation trigger)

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
| **Next-Day Update Automation** | `v4.2.0/crucial_ha_automations/entso-e_next_day_update.yaml` | **v4.2.0 (REQUIRED)** |
| **Midnight Promote Automation** | `v4.2.0/crucial_ha_automations/entso-e_midnight_promote.yaml` | **v4.2.0 (REQUIRED)** |
| README | `README.md` | v4.2.0 |
| QUICKSTART | `QUICKSTART.md` | v4.2.0 |
| CHANGELOG | `CHANGELOG.md` | v4.2.0 |
| Legacy YAML | `entsoe-hass-compatible.yaml` | v3.5.0 |

---

Thank you for using the **ESP32 Electricity Price Ticker**!  
For the latest updates and releases, visit our [GitHub Repository](https://github.com/Legolas-2025/esp32-electricity-price-ticker).

**Remember:** Configure the two required automations from `v4.2.0/crucial_ha_automations/` in Home Assistant, or your device will never update prices.
