# ESP32 Electricity Price Ticker – Wiki Home Page

Welcome to the Wiki for the **ESP32 Electricity Price Ticker** project.  
This documentation complements the main [README](../blob/main/README.md) and [CHANGELOG](../blob/main/CHANGELOG.md) files.

> **Current Stable Version: v3.5.0**  
> v3.5.0 is a **major stability release** on top of v3.1.1.  
> It keeps all features and sensors (including next-day forecasting), but **eliminates spontaneous ESP32 reboots** during scheduled ENTSO-E API calls at midnight and 14:00 by introducing safe scheduling, worker ticks, and guarded update scripts.

---

## 1. Quick Links

- [Repository Home](../)
- [Main README](../blob/main/README.md)
- [Changelog](../blob/main/CHANGELOG.md)
- [Latest YAML (entsoe-hass-compatible.yaml)](../blob/main/entsoe-hass-compatible.yaml)
- [Releases](../releases)
- [Issues](../issues)
- [Discussions](../discussions)

---

## 2. What This Project Does

This project turns an **ESP32** board into a dedicated Home Assistant sensor device that:

- Fetches **day-ahead electricity prices** from the **ENTSO-E Transparency Platform**.
- Provides rich **today’s** and **tomorrow’s** price sensors for Home Assistant.
- Calculates:
  - 15-minute prices (real-time “slot” price).
  - Hourly averages.
  - Daily min / max / average prices.
  - Times of minimum and maximum prices.
  - Relative price levels (percentage of daily maximum).
- Supports **35+ European countries** and their bidding zones.

You can use these sensors to:

- Schedule EV charging, laundry, dishwashers, and heaters in the **cheapest hours**.
- Make **today vs. tomorrow** comparisons to move heavy loads to the cheaper day.
- Monitor your electricity market costs in real time.

---

## 3. Version Overview

### v3.5.0 – Reboot-Free Stability (Current)

Focus:

- **No more random reboots** during:
  - Midnight update for today’s prices.
  - 14:00 next-day update.
- **Safe scheduling & worker model**:
  - `on_time` triggers only schedule updates.
  - Worker ticks run every 10 seconds and start updates safely.
  - Guards (`is_updating_today`, `is_updating_tomorrow`) prevent overlapping updates.
- **Manual, scheduled, and boot-recovery** all share the same safe path.
- HTTP timeouts consistently applied to both today and tomorrow API calls.

Key properties:

- All sensors and entity IDs from v3.1.1 are **unchanged**.
- Completely **backwards compatible** with your existing Home Assistant automations.
- Strongly recommended if you ever saw:
  - ESP32 reboot around midnight or 14:00.
  - Temporary “all sensors unavailable” states during scheduled updates.

See [CHANGELOG – 3.5.0](../blob/main/CHANGELOG.md#350---2026-01-15) for full technical details.

### v3.1.1 – Next-Day Forecasting & Isolation

Focus:

- Added full **next-day price forecasting**.
- Complete **isolation of today vs. tomorrow pipelines**:
  - Separate globals, scripts, and schedules.
  - Today’s data remains stable while tomorrow’s data is fetched and cleared.
- Watchdog protection via HTTP timeouts.
- Boot recovery for next-day prices.

Best for:

- Users who want **today vs. tomorrow** price comparison and robust next-day behavior.

### v2.3.5 – Forward-Fill & Precision

Focus:

- **Forward-Fill XML parsing**:
  - Handles ENTSO-E’s compressed responses by filling missing positions with last known prices.
  - Ensures a full 96-point daily dataset.
- Double-precision math for averages.
- Diagnostic sensors:
  - `Daily Price Update Attempts`
  - `Current Price Status`

Earlier releases v2.2.1, v2.1.0, v2.0.0, and v1.0.0 added smart retries, better midnight handling, and the original feature set.

---

## 4. Architecture & Design

### 4.1 High-Level Architecture

The system is built around:

- **ENTSO-E API**:  
  - Day-ahead price data (`documentType=A44`).
  - XML responses with `<Point>` elements that contain `position` and `price.amount`.
- **ESPHome** (Arduino framework on ESP32):
  - Handles WiFi, OTA updates, Home Assistant API, and scheduling.
  - Uses C++ `std::vector` and `std::string` for price storage and parsing.
- **Home Assistant**:
  - Receives all sensors from ESPHome.
  - Drives automations and dashboards.

### 4.2 Today vs Tomorrow Pipelines

Two strictly separated pipelines:

- **Today’s pipeline**:
  - Fetch window: starts at **00:00:30**.
  - Retry every 5 minutes until successful.
  - Data used by “today” sensors.
- **Tomorrow’s pipeline**:
  - Fetch window: **14:00–23:00**.
  - Primary fetch at **14:00:30**.
  - Retry every 5 minutes until success.
  - Data used by “next-day” sensors.
  - Data cleared at **23:59:55**.

All cross-pipeline interference is prevented by:

- Separate globals.
- Separate scripts.
- Distinct sensor refresh timings (:02 for today, :03 for tomorrow).

### 4.3 Safe Scheduling & Workers (v3.5.0)

In v3.5.0:

- Time-based triggers (`on_time`) only:
  - Set `need_today_update` / `need_tomorrow_update`.
  - Reset result flags (e.g. `last_update_success`).
  - Log scheduling messages.
- Worker ticks:
  - Run every 10 seconds.
  - Start `smart_price_update` / `smart_next_day_price_update` **only when safe**.
- Guards:
  - `is_updating_today` / `is_updating_tomorrow` prevent second update while one is in progress.
  - Manual button presses also use these flags.

This design keeps heavy operations out of time callbacks, preventing watchdog-triggered reboots and ensuring clean, non-overlapping updates.

---

## 5. Setup & Configuration

For complete step-by-step setup, see the main [README](../blob/main/README.md).  
Below is a shortened checklist.

### 5.1 Before You Start

You will need:

- An ESP32 development board.
- A stable 2.4 GHz WiFi network.
- A running Home Assistant instance with ESPHome integration.
- An ENTSO-E Transparency Platform account and API token.

### 5.2 Configuration Steps (Summary)

1. **Get ENTSO-E API Token**  
   - Register at https://transparency.entsoe.eu/.
   - Generate and copy your token.

2. **Find Your Bidding Zone Code**  
   - Use the area code table in the README (Germany example: `10YDE-RENEW----U`).

3. **Determine Your Timezone**  
   - Use an IANA timezone string, e.g. `"Europe/Berlin"`.

4. **Download Latest YAML**  
   - Use `entsoe-hass-compatible.yaml` from the repository (v3.5.0).

5. **Edit Placeholders**  
   - In the YAML:
     - Replace `YOUR_API_ENCRYPTION_KEY_HERE`.
     - Replace `YOUR_ENTSOE_API_TOKEN_HERE`.
     - Replace `YOUR_COUNTRY_AREA_CODE_HERE`.
     - Replace `YOUR_TIMEZONE_HERE`.

6. **Create `secrets.yaml`**  
   - Add your `wifi_ssid` and `wifi_password`.

7. **Compile & Flash via ESPHome**  
   - Use ESPHome dashboard or CLI (`esphome run entsoe-hass-compatible.yaml`).

8. **Add to Home Assistant**  
   - Accept the new ESPHome device in HA.
   - Verify sensors appear and begin updating.

---

## 6. Sensors & Entities

For a full list of sensors with detailed explanations, see:

- [README – List of Available Sensors](../blob/main/README.md#6-list-of-available-sensors)

Highlights:

- **Today’s Sensors**:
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
  - Time sensors for min/max price and hourly min/max.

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
  - `button.entso_e_force_update` – Force today’s update.
  - `button.entso_e_force_next_day_update` – Force next-day update (14:00–23:00 window).

---

## 7. Common Automations

See the Wiki subpages (you can create/extend them as needed):

- **[Automation Examples – Today vs. Tomorrow](./Automation-Examples-Today-vs-Tomorrow)**  
  § Example automations:
  - Run dishwasher at **cheapest hour today** or **cheapest hour tomorrow**.
  - Charge EV when price is below a threshold or below tomorrow’s average.

- **[Automation Examples – Status Monitoring](./Automation-Examples-Status-Monitoring)**  
  § Example automations:
  - Notify when:
    - Price update failed.
    - Next-day data is still missing after 15:00.
    - Daily update attempts exceed a threshold.

If these pages don’t exist yet, you can use this home page as the entry point and add them over time.

---

## 8. Troubleshooting Guide

For a more detailed troubleshooting section, see [README – Troubleshooting](../blob/main/README.md#9-troubleshooting).

### 8.1 No Price Data

- Check:
  - ENTSO-E API token correctness.
  - Timezone and area code.
  - Logs for HTTP errors or “No data points parsed”.

### 8.2 Reboots Around Midnight or 14:00

- If you still see this, make sure:
  - You are running **v3.5.0** YAML (not an older version).
  - `logger` is at least `INFO` and you can see:
    - Scheduling logs (`"Scheduling Today's Prices"`, `"Scheduling Tomorrow's Prices"`).
    - Worker logs (`"Worker starting Today's Price Update"`).
- If reboots persist:
  - Capture serial logs (if possible).
  - Open a GitHub issue with logs attached.

### 8.3 Next-Day Data Missing After 14:00

- Confirm:
  - Device time is correct.
  - ENTSO-E has published data for the next day (sometimes delayed).
  - Logs show a successful HTTP 200 and “Tomorrow’s Prices Updated Successfully: 96 points”.

### 8.4 Enable Debug Logging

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
  **A:** Use **v3.5.0**. It includes all v3.1.1 features plus stability improvements.

- **Q: Will my automations break if I upgrade from v3.1.1 to v3.5.0?**  
  **A:** No. v3.5.0 preserves all sensor and entity names. Changes are internal only.

- **Q: Do I need to change secrets.yaml for v3.5.0?**  
  **A:** No. Your WiFi credentials remain the same.

- **Q: Does this support multiple area codes?**  
  **A:** Each ESP32 monitors one area code. Use multiple devices for multiple zones.

For more detailed Q&A, see [README – FAQ](../blob/main/README.md#10-faq).

---

## 10. Contributing & Support

- **Bug Reports & Feature Requests:**  
  Use [GitHub Issues](../issues).

- **Discussions & Ideas:**  
  Use [GitHub Discussions](../discussions).

- **Pull Requests:**  
  Contributions are welcome, especially around:
  - Stability, parsing, forward-fill improvements.
  - New automation examples and documentation.
  - Support for additional ENTSO-E data patterns.

If you improve automations, add examples to this Wiki so others can benefit.

---

Thank you for using the **ESP32 Electricity Price Ticker**!  
If this project helps you, consider starring the repository and sharing your automations so others can learn from them.