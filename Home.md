# ESP32 Electricity Price Ticker v3.1.1 - Wiki Home

**Project:** ESP32 Electricity Price Ticker v3.1.1

Welcome to the ESP32 Electricity Price Ticker project wiki! This wiki provides comprehensive documentation for setting up, configuring, and troubleshooting your electricity price monitoring system using the ENTSO-E API.

## Table of Contents

1. [Quick Start Guide](#1-quick-start-guide)
2. [Configuration](#2-configuration)
3. [Features](#3-features)
4. [List of Available Sensors](#4-list-of-available-sensors)
5. [Troubleshooting](#5-troubleshooting)
6. [FAQ](#6-faq)
7. [Advanced Configuration](#7-advanced-configuration)
8. [Home Assistant Automations](#8-home-assistant-automations)

## 1. Quick Start Guide

### What This Project Does

The ESP32 Electricity Price Ticker fetches real-time electricity prices from the ENTSO-E API and provides comprehensive sensors for Home Assistant. It covers **35+ European countries** and offers:

- Real-time 15-minute price intervals
- Hourly average prices
- Daily statistics (min/max/average)
- Automatic VAT and fee calculations
- Smart retry logic for reliability
- **NEW in v3.1.1**: Next-day price forecasting
- **NEW in v3.1.1**: Data pipeline isolation for stability
- **NEW in v3.1.1**: Watchdog protection and boot recovery

### Hardware Requirements

- ESP32 development board (any model with 4MB flash minimum)
- USB cable for programming
- Stable 2.4GHz WiFi connection
- Home Assistant instance on the same network

### Software Requirements

- ESPHome 2025.12.0 or newer (REQUIRED for v3.1.1)
- Home Assistant with ESPHome integration
- ENTSO-E API account (free registration)

### 10-Minute Setup

1. **Get your ENTSO-E API token** from https://transparency.entsoe.eu/
2. **Find your country area code** from the table in Section 2
3. **Determine your timezone string** (e.g., "Europe/Berlin")
4. **Generate an API encryption key** for Home Assistant integration
5. **Download the v3.1.1 YAML configuration** from GitHub releases
6. **Edit the YAML file** and replace all placeholder values
7. **Create secrets.yaml** with only WiFi credentials
8. **Flash the ESP32** using ESPHome dashboard
9. **Add to Home Assistant** using the device IP address
10. **Configure automations** (see Section 8)

## 2. Configuration

### Understanding Credential Storage

The v3.1.1 configuration uses a specific approach for credentials:

**Stored in secrets.yaml (WiFi only):**

```yaml
wifi_ssid: "YourWiFiNetworkName"
wifi_password: "YourWiFiPassword"
```

**Hardcoded in main YAML (must edit directly):**

| Placeholder | Location in YAML | Example Value |
|-------------|------------------|---------------|
| `YOUR_API_ENCRYPTION_KEY_HERE` | Line 29 (api.encryption.key) | ESPHome Generated 32-character key |
| `YOUR_ENTSOE_API_TOKEN_HERE` | Line 343 (globals.api_token) | Your ENTSO-E API token |
| `YOUR_COUNTRY_AREA_CODE_HERE` | Line 346 (globals.area_code) | `10YDE-RENEW----U` (Germany) |
| `YOUR_TIMEZONE_HERE` | Line 247 (time.timezone) | `Europe/Berlin` |

### Step 1: Get Your ENTSO-E API Token

1. Visit https://transparency.entsoe.eu/
2. Click "How to register?" link
3. Complete the registration form
4. Verify your email address
5. Log in and generate a security token
6. **Copy this token** - you'll need to paste it into the YAML

### Step 2: Find Your Country Area Code

Select your country's area code from this list:

| Country | Area Code |
|---------|-----------|
| Austria | 10YAT-APG------L |
| Belgium | 10YBE----------2 |
| Bulgaria | 10YCA-BULGARIA-R |
| Croatia | 10YHR-HEP------M |
| Czech Republic | 10YCZ-CEPS-----N |
| Denmark | 10YDK-1--------A |
| Estonia | 10YEE-1--------U |
| Finland | 10YFI-1--------U |
| France | 10YFR-RTE------B |
| Germany | 10YDE-RENEW----U |
| Great Britain | 10YGB----------A |
| Greece | 10YGR-HTSO-----Y |
| Hungary | 10YHU-MAVIR----U |
| Ireland | 10YIE-1--------U |
| Italy | 10YIT-GRTN-----B |
| Latvia | 10YLV-1--------S |
| Lithuania | 10YLT-1001A0008Y |
| Luxembourg | 10YLU-CEGEDEL-NQ |
| Netherlands | 10YNL----------L |
| Norway | 10YNO-1--------2 |
| Poland | 10YPL-AREA-----S |
| Portugal | 10YPT-REN------W |
| Romania | 10YRO-TEL------P |
| Serbia | 10YRS-SRB------- |
| Slovakia | 10YSK-SEPS-----K |
| Slovenia | 10YSI-ELES-----O |
| Spain | 10YES-REE------M |
| Sweden | 10YSE-1--------K |
| Switzerland | 10YCH-SWISSGRIDZ |

### Step 3: Determine Your Timezone

Use a standard timezone string for your location:

| Region | Example Timezone |
|--------|------------------|
| Central Europe | Europe/Berlin |
| Western Europe | Europe/Paris |
| Eastern Europe | Europe/Warsaw |
| Nordic | Europe/Stockholm |
| UK | Europe/London |

### Step 4: Generate API Encryption Key

The Home Assistant API requires an encryption key. Generate one using:

**Option A: ESPHome Dashboard**
When creating the project, ESPHome will prompt you to generate a key. Copy the generated key.

**Option B: Command Line**
```bash
python3 -c "import os; print(os.urandom(24).hex())"
```

**Option C: Online Generator**
Use any 32-character hex string generator

### Step 5: Edit the YAML File

Download `entsoe-hass-compatible.yaml` and edit these lines:

```yaml
# Line 21-22: WiFi (stored in secrets.yaml)
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# Line 29: API Encryption Key (EDIT THIS LINE)
api:
  encryption:
    key: "YOUR_GENERATED_32_CHARACTER_KEY_HERE"

# Line 247: Timezone (EDIT THIS LINE)
time:
  - platform: homeassistant
    id: ha_time
    timezone: "Europe/Berlin" # Your timezone here

# Lines 341-346: API Token and Area Code (EDIT THESE)
globals:
  - id: api_token
    type: std::string
    initial_value: '"YOUR_ENTSOE_API_TOKEN_HERE"' # Paste your token
  - id: area_code
    type: std::string
    initial_value: '"YOUR_COUNTRY_AREA_CODE_HERE"' # Your country code
```

### Step 6: Create secrets.yaml

Create a `secrets.yaml` file in the same directory as your YAML configuration:

```yaml
# secrets.yaml - WiFi credentials only
wifi_ssid: "YourWiFiNetworkName"
wifi_password: "YourWiFiPassword"
```

### Adjusting Taxes and Fees

Modify the constants in the script section to match your electricity plan:

```yaml
script:
  - id: full_update_logic_script
    then:
      - lambda: |-
          const double PROV_FEE = 0.12; // 12% provider fee
          const double VAT_R = 0.22; // 22% VAT
          const double MULT = (1.0 + PROV_FEE) * (1.0 + VAT_R); // ... rest of calculation
```

## 3. Features

### Today's Price Monitoring

- The system fetches electricity prices for the current day immediately after midnight. Today's price data remains stable throughout the entire day and is only refreshed at the next midnight.

### Next Day Forecasting (v3.1.1 NEW)

- The v3.1.1 release introduces complete next-day price forecasting. The device automatically fetches next-day prices at 14:00 daily, once the ENTSO-E platform has published the day-ahead market results. This enables users to compare today's and tomorrow's prices in real-time.

### Data Pipeline Isolation (v3.1.1 NEW)

- Today's and next-day data pipelines are completely isolated. This prevents the common issue where all sensors become unavailable during API fetch operations. Today's data remains stable even during next-day updates.

### Watchdog Protection (v3.1.1 NEW)

- A 20-second HTTP timeout prevents the ESP32 watchdog timer from rebooting the device during slow API responses. This significantly improves stability.

### Boot Recovery (v3.1.1 NEW)

- The system handles device restarts gracefully. If the device reboots within the valid next-day data window (14:00-23:00), it automatically attempts to fetch next-day prices.

### Automatic Retry Logic

- The system implements intelligent retry logic that automatically retries failed API fetches every 5 minutes until successful.

### VAT and Fee Calculations

- The configuration includes provider fee and VAT calculations applied to the base ENTSO-E price. Adjust these constants in the script section to match your actual electricity plan.

## 4. List of Available Sensors

### Today's Price Sensors

| Sensor | Description | Update Frequency |
|--------|-------------|------------------|
| json_hourly_prices_kwh | All 24 hourly prices (JSON) | Every 15 minutes |
| hourly_avg_price_kwh | Average price for current hour | Every 15 minutes |
| current_hourly_price_kwh | Current hour average price | Every 15 minutes |
| next_hourly_price_kwh | Next hour average price | Every 15 minutes |
| daily_avg_price_kwh | Daily average price | Daily at midnight |
| daily_min_price_kwh | Lowest hourly price today | Daily at midnight |
| daily_max_price_kwh | Highest hourly price today | Daily at midnight |
| min_hourly_price_kwh | Min hourly average | Daily at midnight |
| max_hourly_price_kwh | Max hourly average | Daily at midnight |
| current_max_hourly_price_percentage | Current price as % of max | Every 15 minutes |
| current_electricity_price | Real-time 15-min price | Every 15 minutes |
| next_electricity_price | Next 15-min price | Every 15 minutes |

### Today's Time Sensors

| Sensor | Description |
|--------|-------------|
| time_of_max_price | Time of daily max price |
| time_of_min_price | Time of daily min price |
| time_of_max_hourly_price | Time of hourly max |
| time_of_min_hourly_price | Time of hourly min |

### Today's Status Sensors

| Sensor | Description |
|--------|-------------|
| price_update_status | SUCCESS/FAILED indicator |
| price_update_attempts | Attempts since midnight |
| price_update_status_message | Detailed status message |

### Next Day Price Sensors (v3.1.1)

| Sensor | Description | Update Frequency |
|--------|-------------|------------------|
| json_next_day_hourly_prices_kwh | Next day 24 hourly prices (JSON) | At 14:00, then every 15 min |
| next_day_hourly_avg_price_kwh | Next day average price | At 14:00, then every 15 min |
| next_day_min_price_kwh | Next day min hourly price | At 14:00 |
| next_day_max_price_kwh | Next day max hourly price | At 14:00 |

### Next Day Status Sensors (v3.1.1)

| Sensor | Description |
|--------|-------------|
| next_day_price_update_status | SUCCESS/FAILED indicator |
| next_day_price_update_attempts | Attempts since midnight |
| next_day_price_update_status_message | Detailed status message |

### Control Entities

| Entity | Description |
|--------|-------------|
| Force Today's Price Update | Button for manual today's update |
| Entso-E Force Next Day Update | Button for manual next-day update (14:00-23:50 only) |

## 5. Troubleshooting

### Common Issues

#### No Price Data
**Symptoms**: Sensors show 0.0000 or "unknown"

**Solutions**:
1. Verify ENTSO-E API token is correct in YAML (line 343)
2. Check country area code matches your location (line 346)
3. Ensure internet connectivity
4. Check ESPHome logs for API errors
5. Check `Current Price Status` sensor

#### Midnight Update Failed
**Symptoms**: No new prices after midnight

**Solutions**:
1. Check `Daily Price Update Attempts` sensor
2. Review ESPHome logs for error messages
3. Verify Home Assistant time synchronization
4. Ensure ENTSO-E API token has full permissions

#### Inaccurate Average Price
**Symptoms**: Daily average seems wrong

**Solutions**:
1. Verify provider fee and VAT settings in script section
2. Check for API data completeness
3. Review logs for calculation details

#### Home Assistant Can't Connect
**Symptoms**: ESPHome integration fails to connect

**Solutions**:
1. Verify API encryption key matches (line 29)
2. Ensure ESP32 and Home Assistant are on same network
3. Check firewall settings
4. Try using IP address instead of hostname

#### Next Day Data Not Available After 14:00 (v3.1.1)
**Symptoms**: Sensors show "Waiting for 14:00..."

**Solutions**:
1. Check ESP32 system time accuracy
2. Verify ENTSO-E API token access
3. Check ESPHome logs for API errors

### Enable Debug Logging

```yaml
logger:
  level: DEBUG
  logs:
    esphttpclient: DEBUG
    http_request: DEBUG
```

### Log Messages

| Message | Meaning |
|---------|---------|
| `[INFO] Successfully updated all prices` | Data fetched successfully |
| `[INFO] Forward-fill applied` | Gap filling occurred |
| `[WARN] Failed (Attempt X)` | Retry in progress |
| `[ERROR] HTTP 401` | API authentication failed |
| `[ERROR] HTTP 429` | Rate limit exceeded |

## 6. FAQ

### General Questions

- [ ] **Q: Is this project free?**
<br>A: Yes, the software is MIT licensed. ENTSO-E API is free with registration.

- [ ] **Q: Which countries are supported?**
<br>A: All 35+ European countries covered by ENTSO-E.

- [ ] **Q: How often are prices updated?**
<br>A: Every 15 minutes during normal operation, with daily refresh at midnight. Next-day data fetched at 14:00.

- [ ] **Q: Do I need a separate ESP32 for each country?**
<br>A: Yes, each device monitors one area code.

- [ ] **Q: What ESPHome version is required?**
<br>A: ESPHome 2025.12.0 or newer is REQUIRED for v3.1.1.

- [ ] **Q: Where do I edit the credentials?**
<br>A: Only WiFi credentials go in secrets.yaml. All other credentials must be edited directly in the main YAML file.

### Configuration Questions

- [ ] **Q: What's the difference between secrets.yaml and the main YAML?**
<br>A: secrets.yaml stores WiFi credentials only. The main YAML contains all other configuration.

- [ ] **Q: How do I find my country area code?**
<br>A: See the table in Section 2 of this wiki.

- [ ] **Q: What timezone format should I use?**
<br>A: Use standard IANA format like "Europe/Berlin".

- [ ] **Q: How do I generate an API encryption key?**
<br>A: Use ESPHome dashboard or run: `python3 -c "import os; print(os.urandom(24).hex())"`

### v3.1.1 Specific Questions

- [ ] **Q: What is new in v3.1.1?**
<br>A: Next-day price forecasting, data pipeline isolation, watchdog protection, boot recovery, and new next-day sensors.

- [ ] **Q: How does next-day forecasting work?**
<br>A: The device fetches next-day prices at 14:00 when ENTSO-E publishes day-ahead data. Next-day data is cleared at 23:59:55.

- [ ] **Q: What is data pipeline isolation?**
<br>A: Today's and next-day data are completely separate. Today's data remains stable even during next-day updates.

- [ ] **Q: What is boot recovery?**
<br>A: If the device reboots between 14:00-23:00, it automatically attempts to fetch next-day prices.

### Migration Questions

- [ ] **Q: Can I upgrade from v2.3.5 directly?**
<br>A: Yes, v3.1.1 is a direct replacement.

- [ ] **Q: Will my automations break?**
<br>A: No, all existing sensors continue to work unchanged.

- [ ] **Q: Do I need new secrets?**
<br>A: No, secrets.yaml only contains WiFi credentials.

## 7. Advanced Configuration

### Custom Price Calculations

Modify the constants in the script section:

```yaml
const double PROV_FEE = 0.12; // Your provider's markup
const double VAT_R = 0.22; // Your country's VAT rate
```

### External Data Integration

The JSON hourly prices sensor can be used with:
- **InfluxDB**: Historical data storage
- **Grafana**: Visualization dashboards
- **Node-RED**: Complex automation flows
- **Python scripts**: Custom calculations

## 8. Home Assistant Automations

For comprehensive Home Assistant automation examples, including:

- Turn on devices during cheap hours
- Price status alerts
- Daily update attempts monitoring
- Today vs tomorrow comparisons
- Next day price planning

Please visit the dedicated [Home Assistant Automations Wiki Page](https://github.com/Legolas-2025/esp32-electricity-price-ticker/wiki/Example-Automations-for-Home-Assistant).

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| v3.1.1 | 2025-12-30 | Next-day forecasting, data isolation, watchdog protection, boot recovery |
| v2.3.5 | 2025-12-23 | Forward-Fill parsing, double precision, new diagnostic sensors |
| v2.2.1 | 2025-12-21 | Midnight automation fix, retry deadlock fix |
| v2.1.0 | 2025-12-20 | Enhanced retry timing |
| v2.0.0 | 2025-12-18 | Smart retry logic, status monitoring |

## Support

- **GitHub Issues**: Report bugs and request features
- **Wiki**: Check troubleshooting section
- **ESPHome Discord**: Community support

---

*Last updated: December 30, 2025*
*Project: ESP32 Electricity Price Ticker v3.1.1*
