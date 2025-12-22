# ESP32 Electricity Price Ticker - Wiki Home

Welcome to the ESP32 Electricity Price Ticker project! This wiki provides comprehensive documentation for setting up, configuring, and troubleshooting your electricity price monitoring system.

## 📖 Table of Contents

1. [Quick Start Guide](#1-quick-start-guide)
2. [Configuration](#2-configuration)
3. [Features](#3-features)
4. [Troubleshooting](#4-troubleshooting)
5. [Advanced Usage](#5-advanced-usage)
6. [FAQ](#6-faq)

---

## 1. Quick Start Guide

### What This Project Does

The ESP32 Electricity Price Ticker fetches real-time electricity prices from the ENTSO-E API and provides comprehensive sensors for Home Assistant. It covers **35+ European countries** and offers:

- Real-time 15-minute price intervals
- Hourly average prices
- Daily statistics (min/max/average)
- Automatic VAT and fee calculations
- Smart retry logic for reliability
- New in v2.3.5: Forward-Fill parsing and double precision math

### Hardware Requirements

- ESP32 development board (any model)
- USB cable for programming
- Stable 2.4GHz WiFi connection

### Software Requirements

- ESP Home dashboard (installed via Docker, Python, or Home Assistant add-on)
- Home Assistant instance
- ENTSO-E API account (free registration)

### 5-Minute Setup

1. **Get your ENTSO-E API token** from https://transparency.entsoe.eu/
2. **Find your country area code** from the table below
3. **Determine your timezone string** (e.g., "Europe/Berlin")
4. **Generate an API encryption key** for Home Assistant integration
5. **Download the v2.3.5 YAML configuration** from GitHub releases
6. **Edit the YAML file** and replace all placeholder values
7. **Create secrets.yaml** with only WiFi credentials
8. **Flash the ESP32** using ESPHome dashboard
9. **Add to Home Assistant** using the device IP address

---

## 2. Configuration

### Understanding Credential Storage

The v2.3.5 configuration uses a specific approach for credentials:

**Stored in secrets.yaml (WiFi only):**
```yaml
# secrets.yaml
wifi_ssid: "YourWiFiNetworkName"
wifi_password: "YourWiFiPassword"
```

**Hardcoded in main YAML (must edit directly):**
The following placeholders must be replaced directly in the main YAML file:

| Placeholder | Location in YAML | Example Value |
|-------------|------------------|---------------|
| `YOUR_API_ENCRYPTION_KEY_HERE` | Line 29 (api.encryption.key) | ESP Home Generated 32-character key |
| `YOUR_ENTSOE_API_TOKEN_HERE` | Line 343 (globals.api_token) | Your ENTSO-E API token |
| `YOUR_COUNTRY_AREA_CODE_HERE` | Line 346 (globals.area_code) | `10YDE-RENEW----U` (Germany) |
| `YOUR_TIMEZONE_HERE` | Line 247 (time.timezone) | `Europe/Berlin` |

### Essential Configuration Steps

#### Step 1: Get Your ENTSO-E API Token

1. Visit https://transparency.entsoe.eu/
2. Click "How to register?" link
3. Complete the registration form
4. Verify your email address
5. Log in and generate a security token
6. **Copy this token** - you'll need to paste it into the YAML

#### Step 2: Find Your Country Area Code

Select your country's area code from this list:

| Country | Area Code |
|---------|-----------|
| Austria | `10YAT-APG------L` |
| Belgium | `10YBE----------2` |
| Bulgaria | `10YCA-BULGARIA-R` |
| Croatia | `10YHR-HEP------M` |
| Czech Republic | `10YCZ-CEPS-----N` |
| Denmark | `10YDK-1--------A` |
| Estonia | `10YEE-1--------U` |
| Finland | `10YFI-1--------U` |
| France | `10YFR-RTE------B` |
| Germany | `10YDE-RENEW----U` |
| Great Britain | `10YGB----------A` |
| Greece | `10YGR-HTSO-----Y` |
| Hungary | `10YHU-MAVIR----U` |
| Ireland | `10YIE-1--------U` |
| Italy | `10YIT-GRTN-----B` |
| Latvia | `10YLV-1--------S` |
| Lithuania | `10YLT-1001A0008Y` |
| Luxembourg | `10YLU-CEGEDEL-NQ` |
| Netherlands | `10YNL----------L` |
| Norway | `10YNO-1--------2` |
| Poland | `10YPL-AREA-----S` |
| Portugal | `10YPT-REN------W` |
| Romania | `10YRO-TEL------P` |
| Serbia | `10YRS-SRB-------` |
| Slovakia | `10YSK-SEPS-----K` |
| Slovenia | `10YSI-ELES-----O` |
| Spain | `10YES-REE------M` |
| Sweden | `10YSE-1--------K` |
| Switzerland | `10YCH-SWISSGRIDZ` |

#### Step 3: Determine Your Timezone

Use a standard timezone string for your location:

| Region | Example Timezone |
|--------|------------------|
| Central Europe | `Europe/Berlin` |
| Western Europe | `Europe/Paris` |
| Eastern Europe | `Europe/Warsaw` |
| Nordic | `Europe/Stockholm` |
| UK | `Europe/London` |

#### Step 4: Generate API Encryption Key

The Home Assistant API requires an encryption key. Generate one using:

**Option A: ESPHome Dashboard**
1. When creating the project, ESPHome will prompt you to generate a key
2. Copy the generated key

**Option B: Command Line**
```bash
python3 -c "import os; print(os.urandom(24).hex())"
```

**Option C: Online Generator**
Use any 32-character hex string generator

#### Step 5: Edit the YAML File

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
    timezone: "Europe/Berlin"  # Your timezone here

# Lines 341-346: API Token and Area Code (EDIT THESE)
globals:
  - id: api_token
    type: std::string
    initial_value: '"YOUR_ENTSOE_API_TOKEN_HERE"'  # Paste your token
  - id: area_code
    type: std::string
    initial_value: '"YOUR_COUNTRY_AREA_CODE_HERE"'  # Your country code
```

#### Step 6: Create secrets.yaml

Create a `secrets.yaml` file in the same directory as your YAML configuration:

```yaml
# secrets.yaml - WiFi credentials only
wifi_ssid: "YourWiFiNetworkName"
wifi_password: "YourWiFiPassword"
```

### Main Configuration Overview

The YAML file contains all device configuration sections:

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

### Adjusting Taxes and Fees

Modify the constants in the script section to match your electricity plan:

```yaml
script:
  - id: full_update_logic_script
    then:
      - lambda: |-
          const double PROV_FEE = 0.12;  // 12% provider fee
          const double VAT_R = 0.22;          // 22% VAT
          const double MULT = (1.0 + PROV_FEE) * (1.0 + VAT_R);
          // ... rest of calculation
```

---

## 3. Features

### Price Sensors

The following sensors are automatically created:

| Sensor | Description | Update Frequency |
|--------|-------------|------------------|
| Current Electricity Price | Real-time price for current 15-min slot | Every 15 minutes |
| Next Electricity Price | Price for next 15-min slot | Every 15 minutes |
| Current Hourly Electricity Price | Average price for current hour | Every 15 minutes |
| Next Hourly Electricity Price | Average price for next hour | Every 15 minutes |
| Average Electricity Price Today | Daily average price | Daily at midnight |
| Highest Electricity Price Today | Maximum price today | Daily at midnight |
| Lowest Electricity Price Today | Minimum price today | Daily at midnight |
| Highest Hourly Price Today | Maximum hourly price | Daily at midnight |
| Lowest Hourly Price Today | Minimum hourly price | Daily at midnight |
| Current Max Hourly Price Percentage | Current price as % of max | Every 15 minutes |

### Text Sensors

| Sensor | Description | Example |
|--------|-------------|---------|
| ENTSO-E Hourly Prices JSON | All 24 hourly prices | `[0.1234,0.1156,...]` |
| Time Of Highest Price | When peak occurs | `15:30` |
| Time Of Lowest Price | When minimum occurs | `02:15` |
| Time Of Highest Hourly Price | When hourly peak occurs | `16:00` |
| Time Of Lowest Hourly Price | When hourly minimum occurs | `03:00` |

### Status Sensors (v2.2.1+)

| Sensor | Description |
|--------|-------------|
| Price Update Status | SUCCESS/FAILED/WAITING |
| Last Price Update Time | Timestamp of last update |
| Price Update Status Message | Detailed status |

### 🆕 New Diagnostic Sensors (v2.3.5)

| Sensor | Description |
|--------|-------------|
| Daily Price Update Attempts | Number of attempts today (midnight reset) |
| Current Price Status | Valid/Missing indicator |

### Automation Schedule

- **Every 15 minutes**: Sensor value updates
- **00:00:30 AM**: Primary price update with retry logic
- **Every 5 minutes**: Retry if previous update failed
- **On boot**: Recovery update after 45 seconds

---

## 4. Troubleshooting

### Common Issues

#### No Price Data

**Symptoms**: Sensors show 0.0000 or "unknown"

**Solutions**:
1. Verify ENTSO-E API token is correct in YAML (line 343)
2. Check country area code matches your location (line 346)
3. Ensure internet connectivity
4. Check ESPHome logs for API errors
5. **v2.3.5**: Check `Current Price Status` sensor

#### Midnight Update Failed

**Symptoms**: No new prices after midnight

**Solutions**:
1. **v2.3.5**: Midnight automation is reliable
2. Check `Daily Price Update Attempts` sensor
3. Review ESPHome logs for error messages
4. Verify Home Assistant time synchronization

#### Inaccurate Average Price

**Symptoms**: Daily average seems wrong

**Solutions**:
1. **v2.3.5 Fix**: Double precision math now used
2. Verify provider fee and VAT settings in script section
3. Check for API data completeness
4. Review logs for calculation details

#### Time Sensors Show "00:00"

**Symptoms**: Time-of-highest/lowest-price show wrong times

**Solutions**:
1. **v2.3.5 Fix**: Race condition completely resolved
2. Force update time sensors using button
3. Check ESPHome logs for update sequence

#### Home Assistant Can't Connect

**Symptoms**: ESPHome integration fails to connect

**Solutions**:
1. Verify API encryption key matches (line 29)
2. Ensure ESP32 and Home Assistant are on same network
3. Check firewall settings
4. Try using IP address instead of hostname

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
| `[INFO] Forward-fill applied` | v2.3.5: Gap filling occurred |
| `[WARN] Failed (Attempt X)` | Retry in progress |
| `[ERROR] HTTP 401` | API authentication failed - check token |
| `[ERROR] HTTP 429` | Rate limit exceeded |

---

## 5. Advanced Usage

### Home Assistant Automations

#### Turn On Devices During Cheap Hours

```yaml
automation:
  - alias: "Cheap electricity automation"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      below: 0.12
    condition:
      - condition: time
        after: "20:00:00"
        before: "06:00:00"
    action:
      service: switch.turn_on
      entity_id: switch.your_device
```

#### v2.3.5 Price Status Alert

```yaml
automation:
  - alias: "Price data missing alert"
    trigger:
      platform: state
      entity_id: sensor.current_price_status
      to: "Missing"
    action:
      service: notify.persistent_notification
        data:
          title: "Price Data Missing"
          message: "Current electricity price data is unavailable"
```

#### Daily Update Attempts Monitor

```yaml
automation:
  - alias: "High retry alert"
    trigger:
      platform: state
      entity_id: sensor.daily_price_update_attempts
      above: 5
    action:
      service: logbook.log
        data:
          message: "Price update attempted {{ states('sensor.daily_price_update_attempts') }} times today"
```

### Custom Price Calculations

Modify the constants in the script section to match your electricity plan:

```yaml
const double PROV_FEE = 0.12;  // Your provider's markup
const double VAT_R = 0.22;          // Your country's VAT rate
```

### External Data Integration

The JSON hourly prices sensor can be used with:

- **InfluxDB**: Historical data storage
- **Grafana**: Visualization dashboards
- **Node-RED**: Complex automation flows
- **Python scripts**: Custom calculations

Example JSON output:
```json
[0.1234, 0.1156, 0.1098, 0.1123, ...]
```

---

## 6. FAQ

### General Questions

**Q: Is this project free?**
A: Yes, the software is MIT licensed. ENTSO-E API is free with registration.

**Q: Which countries are supported?**
A: All 35+ European countries covered by ENTSO-E.

**Q: How often are prices updated?**
A: Every 15 minutes during normal operation, with daily refresh at midnight.

**Q: Do I need a separate ESP32 for each country?**
A: Yes, each device monitors one area code.

**Q: Where do I edit the credentials?**
A: Only WiFi credentials go in secrets.yaml. All other credentials (API key, API token, area code, timezone) must be edited directly in the main YAML file by replacing the placeholder strings.

### Configuration Questions

**Q: What's the difference between secrets.yaml and the main YAML?**
A: secrets.yaml stores WiFi credentials only. The main YAML file contains all other configuration, including API encryption key, ENTSO-E token, country code, and timezone.

**Q: Why aren't all credentials in secrets.yaml?**
A: This is a design choice. The YAML file uses inline placeholders for API credentials to make it easier to copy/paste your complete configuration without managing multiple files.

**Q: How do I find my country area code?**
A: Check the table in Section 2 of this wiki or visit ENTSO-E transparency platform documentation.

**Q: What timezone format should I use?**
A: Use standard IANA timezone format like "Europe/Berlin", "Europe/Paris", "Europe/London".

**Q: How do I generate an API encryption key?**
A: Use ESPHome dashboard when creating the project, or run: `python3 -c "import os; print(os.urandom(24).hex())"`

### Technical Questions

**Q: Why does average price sometimes show "unavailable"?**
A: **v2.3.5**: This indicates missing data from ENTSO-E. Check `Current Price Status` sensor.

**Q: What is Forward-Fill parsing?**
A: **v2.3.5**: An algorithm that fills gaps in ENTSO-E compressed data, ensuring complete 96-point daily dataset.

**Q: Why double precision math?**
A: **v2.3.5**: Eliminates rounding errors in daily average calculations by using 64-bit floating point instead of 32-bit.

**Q: How do I check if data is missing?**
A: **v2.3.5**: Use the new `Current Price Status` sensor (Valid/Missing).

**Q: What do I edit if I move to a different country?**
A: Edit the `area_code` value on line 346 of the YAML file.

### Migration Questions

**Q: Can I upgrade from v2.2.1 directly?**
A: Yes, v2.3.5 is a drop-in replacement.

**Q: Will my automations break?**
A: No, all existing sensors and automations continue to work.

**Q: Do I need new secrets?**
A: Only if you want to change WiFi credentials. The existing secrets.yaml works without changes.

**Q: Do I need to update my secrets.yaml?**
A: No, secrets.yaml only contains WiFi credentials which haven't changed.

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| v2.3.5 | 2025-12-23 | Forward-Fill parsing, double precision, new diagnostic sensors |
| v2.2.1 | 2025-12-21 | Midnight automation fix, retry deadlock fix |
| v2.1.0 | 2025-12-20 | Enhanced retry timing |
| v2.0.0 | 2025-12-18 | Smart retry logic, status monitoring |
| v1.0.0 | 2025-12-15 | Initial release |

---

## Support

- **GitHub Issues**: Report bugs and request features
- **Wiki**: Check troubleshooting section
- **ESPHome Discord**: Community support

---

*Last updated: December 23, 2025*  
*Project: ESP32 Electricity Price Ticker v2.3.5*
