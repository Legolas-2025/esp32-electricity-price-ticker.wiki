# Configuration Guide - ESP32 Electricity Price Ticker

This comprehensive guide will help you customize your ESP32 Electricity Price Ticker for your specific needs, location, and preferences.

## 🎯 Configuration Overview

The ESP32 Electricity Price Ticker is highly configurable to work with different countries, electricity providers, and automation needs. This guide covers all customization options available.

## 📋 Quick Configuration Checklist

### ✅ Essential Settings
- [ ] **WiFi Credentials** - Network name and password
- [ ] **ENTSO-E API Token** - Your security token
- [ ] **Country Area Code** - Your country's ENTSO-E code
- [ ] **Timezone** - Your local timezone
- [ ] **ESPHome API Key** - For Home Assistant integration

### ✅ Optional Settings
- [ ] **Provider Fees** - Your electricity provider markup
- [ ] **VAT Rate** - Your country's VAT percentage
- [ ] **Update Schedule** - When to fetch new data
- [ ] **Custom Sensors** - Additional monitoring features
- [ ] **Alert Thresholds** - Price limits for notifications

## 🔧 Basic Configuration

### Step 1: WiFi Setup

Edit the WiFi section in your YAML:

```yaml
wifi:
  ssid: "YourWiFiNetworkName"        # Replace with your network
  password: "YourWiFiPassword"        # Replace with your password
  
  # Optional: Fallback access point
  ap:
    ssid: "ESP32-Price-Ticker"
    password: "fallback123"
```

### Step 2: API Configuration

```yaml
globals:
  # ENTSO-E API Token (get from transparency.entsoe.eu)
  - id: api_token
    type: std::string
    initial_value: '"YOUR_API_TOKEN_HERE"'
  
  # Country Area Code (see Country Area Codes wiki)
  - id: area_code
    type: std::string
    initial_value: '"10YDE-RENEW----U"'  # Example: Germany
  
  # Your timezone
  time:
    - platform: homeassistant
      timezone: "Europe/Berlin"  # Replace with your timezone
```

### Step 3: Home Assistant Integration

```yaml
api:
  encryption:
    key: "YOUR_API_ENCRYPTION_KEY"  # Get from ESPHome dashboard
  actions:
    - action: verify_price_update
      supports_response: only
      # Add your custom actions here
```

## 🌍 Country-Specific Configuration

### European Union Countries (EUR)

```yaml
# Austria
initial_value: '"10YAT-APG------L"'

# Belgium  
initial_value: '"10YBE----------2"'

# France
initial_value: '"10YFR-RTE------B"'

# Germany
initial_value: '"10YDE-RENEW----U"'

# Italy
initial_value: '"10YIT-GRTN-----B"'

# Spain
initial_value: '"10YES-REE------M"'

# Netherlands
initial_value: '"10YNL----------L"'

# See full list in Country Area Codes wiki
```

### Non-EUR Countries

```yaml
# Denmark (DKK)
initial_value: '"10YDK-1--------A"'

# Sweden (SEK)
initial_value: '"10YSE-1--------K"'

# Norway (NOK)
initial_value: '"10YNO-1--------2"'

# Poland (PLN)
initial_value: '"10YPL-AREA-----S"'

# Czech Republic (CZK)
initial_value: '"10YCZ-CEPS-----N"'

# Hungary (HUF)
initial_value: '"10YHU-MAVIR----U"'
```

## 💰 Price Calculation Configuration

### Provider Fee Settings

```yaml
# In the script section, find this configuration:
const float PROVIDER_FEE = 0.12;  // 12% provider fee
const float VAT_RATE = 0.22;      // 22% VAT
```

**Common Provider Fees by Country:**
- **Germany**: 0.08-0.15 (8-15%)
- **France**: 0.10-0.18 (10-18%)  
- **Netherlands**: 0.08-0.12 (8-12%)
- **Belgium**: 0.10-0.16 (10-16%)
- **Austria**: 0.08-0.14 (8-14%)

**Common VAT Rates:**
- **Germany**: 19% (0.19)
- **France**: 20% (0.20)
- **Netherlands**: 21% (0.21)
- **Belgium**: 21% (0.21)
- **Austria**: 20% (0.20)

### Custom Price Formula

You can customize the price calculation:

```yaml
// Standard calculation:
// Final_Price = Raw_Price * (1 + Provider_Fee) * (1 + VAT_Rate)

// Custom formula example:
const float PROVIDER_FEE = 0.10;     // 10% provider fee
const float VAT_RATE = 0.21;         // 21% VAT
const float GRID_FEE = 0.02;         // 2% grid fee
const float RENEWABLE_FEE = 0.015;   // 1.5% renewable fee

const float TOTAL_PRICE_MULTIPLIER = (1.0 + PROVIDER_FEE) * (1.0 + VAT_RATE) * (1.0 + GRID_FEE) * (1.0 + RENEWABLE_FEE);
```

## ⏰ Update Schedule Configuration

### Default Schedule

```yaml
time:
  - platform: homeassistant
    id: ha_time
    timezone: "Your/Timezone"
    on_time:
      # Update sensors every 15 minutes
      - minutes: /15
        seconds: 1
        then:
          # Sensor updates
        
      # Smart price update at midnight
      - if:
          condition:
            lambda: 'return (id(ha_time).now().hour == 0 && id(ha_time).now().minute == 0);'
          then:
            - script.execute: smart_price_update
            
      # Boot recovery (35 seconds after startup)
      - seconds: 35
        then:
          - if:
              condition:
                lambda: 'return id(boot_recovery_executed) == false;'
              then:
                - script.execute: smart_price_update
                - lambda: 'id(boot_recovery_executed) = true;'
```

### Custom Update Frequency

**Update every 30 minutes instead of 15:**
```yaml
- minutes: /30  # Change from /15 to /30
  seconds: 1
```

**Update every hour:**
```yaml
- minutes: 0    # Every hour
  seconds: 1
```

**Custom midnight time:**
```yaml
# Update at 1 AM instead of midnight
- if:
    condition:
      lambda: 'return (id(ha_time).now().hour == 1 && id(ha_time).now().minute == 0);'
```

### Disable Boot Recovery

If you don't want automatic boot recovery:

```yaml
# Comment out or remove this section:
# - seconds: 35
#   then:
#     - if:
#         condition:
#           lambda: 'return id(boot_recovery_executed) == false;'
#         then:
#           - script.execute: smart_price_update
#           - lambda: 'id(boot_recovery_executed) = true;'
```

## 📊 Smart Retry Configuration

### Retry Settings

```yaml
globals:
  # Maximum retry attempts (default: 3)
  - id: max_retries
    type: int
    initial_value: '3'
    
  # Data freshness threshold in seconds (default: 3600 = 1 hour)
  - id: last_successful_update
    type: time_t
    initial_value: '0'
```

**Custom Retry Configuration:**
```yaml
# More aggressive retry
- id: max_retries
  type: int
  initial_value: '5'  # 5 attempts instead of 3

# Less aggressive retry  
- id: max_retries
  type: int
  initial_value: '2'  # Only 2 attempts

# Shorter freshness check (30 minutes)
# Modify in script section:
if (now - id(last_successful_update) < 1800) { // 30 minutes instead of 1 hour
```

### Retry Timing

```yaml
# In smart_price_update script, modify delay:
- script.execute: full_update_logic_script
- delay: 30s  # 30 seconds instead of 60s for faster retries
```

## 📡 Advanced Network Configuration

### Static IP Address

```yaml
wifi:
  ssid: "YourWiFiNetwork"
  password: "YourPassword"
  
  # Static IP configuration
  manual_ip:
    static_ip: 192.168.1.100  # Your desired IP
    gateway: 192.168.1.1      # Your router IP
    subnet: 255.255.255.0
    dns1: 8.8.8.8            # Google DNS
    dns2: 8.8.4.4            # Google DNS secondary
```

### Multiple WiFi Networks

```yaml
wifi:
  # Primary network
  ssid: "PrimaryNetwork"
  password: "PrimaryPassword"
  
  # Backup networks
  networks:
    - ssid: "BackupNetwork1"
      password: "BackupPassword1"
    - ssid: "BackupNetwork2"  
      password: "BackupPassword2"
  
  # Fallback access point
  ap:
    ssid: "ESP32-Price-Ticker"
    password: "fallback123"
```

## 🏠 Home Assistant Integration

### Custom API Actions

```yaml
api:
  encryption:
    key: "YOUR_API_KEY"
  actions:
    - action: verify_price_update
      supports_response: only
      then:
        - api.respond:
            data: !lambda |-
              root["price_updated"] = (id(avg_price).state > 0.0);
              root["current_price"] = id(current_price).state;
              root["avg_price"] = id(avg_price).state;
              root["update_status"] = id(last_update_success);
              root["retry_count"] = id(retry_count);
              
    # Custom action for getting hourly prices
    - action: get_hourly_prices
      supports_response: only
      then:
        - api.respond:
            data: !lambda |-
              root["hourly_prices"] = id(hourly_avg_prices_kwh);
              root["min_price"] = id(min_hourly_price).state;
              root["max_price"] = id(max_hourly_price).state;
```

### MQTT Integration (Optional)

```yaml
mqtt:
  broker: 192.168.1.50        # Your MQTT broker IP
  port: 1883
  username: mqtt_user         # Optional
  password: mqtt_password     # Optional
  topic_prefix: esp32_price   # Topic prefix

# Add MQTT sensors:
sensor:
  - platform: mqtt
    name: "MQTT Current Price"
    state_topic: "esp32_price/current_price"
    unit_of_measurement: "€/kWh"
```

## 🔔 Custom Sensor Configuration

### Add Custom Price Threshold Sensors

```yaml
# Cheap price indicator (below 12 cents)
- platform: template
  name: "Is Electricity Cheap"
  lambda: |-
    return (id(current_price).state < 0.12) ? "Yes" : "No";
    
# Expensive price indicator (above 20 cents)  
- platform: template
  name: "Is Electricity Expensive"
  lambda: |-
    return (id(current_price).state > 0.20) ? "Yes" : "No";
    
# Price trend sensor
- platform: template
  name: "Price Trend"
  lambda: |-
    float current = id(current_price).state;
    float next = id(next_price).state;
    if (next > current + 0.01) return "Rising";
    if (next < current - 0.01) return "Falling"; 
    return "Stable";
```

### Energy Cost Calculator

```yaml
# Daily cost estimation (example: 10 kWh consumption)
- platform: template
  name: "Estimated Daily Cost (10 kWh)"
  lambda: |-
    return id(avg_price).state * 10.0;  // 10 kWh daily consumption
  unit_of_measurement: "€"
```

## 🚨 Alert Configuration

### Price Alert Thresholds

```yaml
# Configure in Home Assistant automations or add sensors:
automation:
  - alias: "High price alert"
    trigger:
      platform: numeric_state
      entity_id: sensor.current_electricity_price
      above: 0.25  # Alert when price > 25 cents
    action:
      - service: notify.mobile_app_your_phone
        data:
          message: "Electricity price is high: {{ states('sensor.current_electricity_price') }} €/kWh"
```

### System Health Alerts

```yaml
automation:
  - alias: "System offline alert"
    trigger:
      platform: state
      entity_id: sensor.price_update_status
      to: "FAILED"
      for:
        minutes: 30  # Alert after 30 minutes of failure
    action:
      - service: notify.persistent_notification
        data:
          message: "ESP32 Price Ticker has been offline for 30 minutes"
```

## 🔧 Performance Optimization

### Memory Optimization

```yaml
# Reduce logging for better performance
logger:
  level: WARN  # Reduce from INFO to WARN
  
# Disable unnecessary components
web_server:
  port: 80  # Disable web server if not needed
  
# Optimize global variables
globals:
  # Use smaller data types where possible
  - id: retry_count
    type: uint8_t  # 8-bit instead of int
    initial_value: '0'
```

### Network Optimization

```yaml
# HTTP request optimization
http_request:
  verify_ssl: false  # Faster requests (disable SSL verification)
  timeout: 10s       # Reduce timeout
  
# WiFi optimization
wifi:
  # Faster reconnection
  fast_connect: true
  # Power saving
  power_save_mode: LIGHT
```

## 🔒 Security Configuration

### API Security

```yaml
# Store sensitive data in secrets.yaml
secrets.yaml:
  wifi_ssid: "YourNetwork"
  wifi_password: "YourPassword"
  entsoe_api_token: "YourToken"
  api_encryption_key: "YourKey"

# Reference in main config:
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

globals:
  - id: api_token
    type: std::string
    initial_value: !secret entsoe_api_token
```

### Network Security

```yaml
# Enable WiFi encryption
wifi:
  ssid: "YourNetwork"
  password: "YourPassword"
  
# Disable fallback AP if not needed
# wifi:
#   ap:  # Comment out if you don't want fallback AP
#     ssid: "ESP32-Price-Ticker"
#     password: "fallback123"
```

## 📱 Mobile Configuration

### OTA Updates

```yaml
ota:
  - platform: esphome
    password: "your_ota_password"  # Secure OTA access
```

### Status LED

```yaml
# Add status LED
status_led:
  pin: 
    number: 2  # GPIO2 (usually built-in LED)
    inverted: true

# Custom LED behavior (add to script):
# - lambda: |
#     // Flash LED during updates
#     if (id(last_update_success)) {
#       // Success - solid LED
#     } else {
#       // Error - blinking LED
#     }
```

## 🎯 Troubleshooting Configuration

### Debug Configuration

```yaml
logger:
  level: DEBUG  # Enable debug logging
  logs:
    esphttpclient: DEBUG
    http_request: DEBUG
    
# Add debug sensors
sensor:
  - platform: template
    name: "WiFi Signal Strength"
    lambda: |-
      return id(wifi_info).get_rssi();  // Requires wifi_info component
```

### Error Handling

```yaml
# Add error recovery
globals:
  - id: last_error_message
    type: std::string
    initial_value: '"No errors"'
    
# Update error tracking in script:
- lambda: |-
    if (httpCode < 0) {
      id(last_error_message) = "Network connection failed";
    } else if (httpCode == 401) {
      id(last_error_message) = "API authentication failed";
    } else {
      id(last_error_message) = "Unknown error";
    }
```

## 🔄 Backup Configuration

### Configuration Backup

```bash
# Backup your configuration
cp entsoe-hass-compatible.yaml entsoe-hass-compatible-backup.yaml

# Backup secrets
cp secrets.yaml secrets-backup.yaml
```

### Version Control

```bash
# Initialize git repository
git init
git add .
git commit -m "Initial configuration"

# Tag versions
git tag -a v2.0.0 -m "Version 2.0.0 configuration"
```

## 📚 Configuration Examples

### Complete Configuration Examples

**Basic European Setup:**
```yaml
# Germany, standard fees
globals:
  - id: area_code
    type: std::string
    initial_value: '"10YDE-RENEW----U"'
  - id: api_token
    type: std::string
    initial_value: '"YOUR_TOKEN"'
time:
  timezone: "Europe/Berlin"
```

**Advanced Nordic Setup:**
```yaml
# Sweden, custom fees, frequent updates
globals:
  - id: area_code
    type: std::string
    initial_value: '"10YSE-1--------K"'
  - id: max_retries
    type: int
    initial_value: '5'  # More retries
time:
  timezone: "Europe/Stockholm"
  on_time:
    - minutes: /10  # Update every 10 minutes
```

---

## 🎯 Next Steps

After configuring your ESP32 Electricity Price Ticker:

1. **[Test Configuration](05-Troubleshooting)** - Verify everything works
2. **[Set Up Automations](07-Home-Assistant-Automations)** - Create automation rules
3. **[Monitor System](05-Troubleshooting)** - Check system health
4. **[Optimize Performance](06-Advanced-Configuration)** - Fine-tune for your setup
5. **[Reference Sensors](08-List-of-Sensors)** - Complete sensor documentation

**Need help?** Check our [FAQ](01-FAQ) or [Troubleshooting Guide](05-Troubleshooting)!

*Configuration not covered here? [Open an issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues) and we'll help!*