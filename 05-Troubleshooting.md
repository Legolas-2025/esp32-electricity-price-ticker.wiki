# Troubleshooting Guide - ESP32 Electricity Price Ticker

This comprehensive troubleshooting guide helps you diagnose and solve common issues with your ESP32 Electricity Price Ticker setup.

## 🚨 Quick Problem Detection

### ✅ System Health Check

Run this checklist to quickly identify issues:

| Symptom | Likely Cause | Quick Fix |
|---------|-------------|-----------|
| Sensors show 0.0000 | API token or area code issue | Check ENTSO-E token and country code |
| Device not connecting | WiFi or power issue | Verify WiFi credentials and power supply |
| Home Assistant can't find device | Network or API key issue | Check device IP and encryption key |
| No data after hours | API approval delay | Wait for token approval (24h max) |
| Frequent disconnects | WiFi signal or power issue | Check signal strength and power supply |

### 🔍 ESPHome Log Analysis

**Where to find logs:**
1. ESPHome Dashboard → Your device → "Logs"
2. Look for these key messages:

**✅ Success Indicators:**
```
[INFO][entsoe]: Successfully updated all prices and found 96 prices.
[INFO][entsoe]: Price update SUCCESS after 0 attempts
[INFO][entsoe]: Publishing Hourly JSON (24 points)
```

**⚠️ Warning Indicators:**
```
[WARN][entsoe]: Failed to parse prices. Found only 45 points.
[WARN][entsoe]: Price update FAILED, attempt 1/3
[WARN][entsoe]: HTTP Request failed. Code: 401
```

**❌ Error Indicators:**
```
[ERROR][entsoe]: ALL UPDATE ATTEMPTS FAILED - ALERT REQUIRED
[ERROR][entsoe]: Could not connect to WiFi
[ERROR][entsoe]: MQTT connection failed
```

## 🔧 Common Issues and Solutions

### Issue 1: No Electricity Price Data (0.0000 or "unknown")

#### Symptoms:
- All price sensors show 0.0000
- Sensors show "unknown" 
- No price updates in logs

#### Diagnosis Steps:
1. **Check ENTSO-E API Token**
```bash
# In ESPHome logs, look for:
HTTP Request failed. Code: 401
# This means authentication failed
```

2. **Verify Country Area Code**
```bash
# Look for API request in logs:
Fetching URL: https://web-api.tp.entsoe.eu/api?securityToken=...
# Check if area code matches your country
```

3. **Check API Approval Status**
- Log into https://transparency.entsoe.eu/
- Verify your token is approved
- Tokens can take up to 24 hours for approval

#### Solutions:

**🔑 Fix API Token Issues:**
1. **Regenerate Token:**
   - Go to ENTSO-E transparency platform
   - Log into your account
   - Generate new security token
   - Update in ESPHome configuration

2. **Check Token Format:**
```yaml
# ✅ Correct format
initial_value: '"abc123-def456-ghi789"'

# ❌ Wrong format (missing quotes)
initial_value: abc123-def456-ghi789
```

**🌍 Fix Country Area Code:**
1. **Verify Country Code:**
   - Check [Country Area Codes](04-Country-Area-Codes) wiki
   - Copy exact code (including dashes)
   - Ensure no extra spaces

```yaml
# ✅ Correct
initial_value: '"10YDE-RENEW----U"'  # Germany

# ❌ Common mistakes
initial_value: '"10YDE-RENEW----U "'  # Extra space
initial_value: '"10YDE-RENEW----u"'  # Wrong case
initial_value: '"10YDE-RENEW---U"'   # Missing dash
```

**⏰ Check API Approval:**
1. **Wait Period:** ENTSO-E tokens need approval (usually within 24 hours)
2. **Test Manually:** Use token to manually access API
3. **Check Status:** Log into ENTSO-E portal to verify token status

### Issue 2: ESP32 Won't Connect to WiFi

#### Symptoms:
- Device shows "offline" in ESPHome
- No IP address assigned
- Access point not created

#### Diagnosis Steps:
1. **Check WiFi Credentials**
2. **Verify Signal Strength**
3. **Test Different Network**

#### Solutions:

**📶 Fix WiFi Connection:**
```yaml
# Verify correct WiFi configuration
wifi:
  ssid: "YourNetworkName"      # Exact network name (case sensitive)
  password: "YourPassword"     # Exact password
  fast_connect: true           # Enable fast connection
  
  # Test with simple network first
  # 2.4GHz only - ESP32 doesn't support 5GHz
```

**🔧 Advanced WiFi Settings:**
```yaml
wifi:
  ssid: "YourNetwork"
  password: "YourPassword"
  
  # If connection issues persist:
  networks:                    # Multiple network support
    - ssid: "PrimaryNetwork"
      password: "PrimaryPassword"
    - ssid: "BackupNetwork" 
      password: "BackupPassword"
      
  # Manual IP (if DHCP issues)
  manual_ip:
    static_ip: 192.168.1.100
    gateway: 192.168.1.1
    subnet: 255.255.255.0
    dns1: 8.8.8.8
```

**⚡ Power Supply Issues:**
- Use quality USB cable (data + power)
- Ensure sufficient power supply (ESP32 needs ~500mA)
- Try different USB port or power adapter

### Issue 3: Home Assistant Integration Fails

#### Symptoms:
- "Failed to connect" error
- Can't add integration
- Device appears offline in HA

#### Diagnosis Steps:
1. **Check Network Connectivity**
2. **Verify API Encryption Key**
3. **Test Direct Connection**

#### Solutions:

**🔑 Fix API Encryption Key:**
1. **Get Correct Key:**
   - ESPHome Dashboard → Your device → "Security"
   - Copy the API encryption key exactly
   - Include all characters (including + and =)

2. **Update Home Assistant:**
```yaml
# In Home Assistant integration setup:
Host: 192.168.1.100        # ESP32 IP address
API Key: abc123def456...   # Exact encryption key
```

**🔗 Network Issues:**
```yaml
# Ensure devices are on same network
# Check firewall settings
# Test ping: ping 192.168.1.100
```

**⚙️ ESPHome Version Check:**
```yaml
# v2.0.0 requires ESPHome 2025.12.0+
# Check ESPHome version:
# ESPHome Dashboard → Menu → Version
```

### Issue 4: Smart Retry Not Working

#### Symptoms:
- Only one attempt to update prices
- No automatic retries
- Status shows "FAILED" permanently

#### Diagnosis Steps:
1. **Check ESPHome Version**
2. **Verify Home Assistant API Actions**
3. **Check Logs for Retry Messages**

#### Solutions:

**🔧 Enable API Actions:**
1. **Home Assistant Integration:**
   - Go to Configuration → Integrations
   - Find ESPHome integration
   - Click "Configure"
   - Check "Allow the device to perform Home Assistant actions"
   - Click "Submit"

**📊 Verify Retry Configuration:**
```yaml
# Check retry settings in globals:
globals:
  - id: max_retries
    type: int
    initial_value: '3'  # Should be > 0
    
  - id: last_update_success
    type: bool
    initial_value: 'false'
```

**🔍 Check Logs:**
```bash
# Look for retry messages in ESPHome logs:
[INFO][entsoe]: Price update FAILED, attempt 1/3
[INFO][entsoe]: Price update FAILED, attempt 2/3  
[INFO][entsoe]: Price update SUCCESS after 2 attempts
```

### Issue 5: Inaccurate Price Calculations

#### Symptoms:
- Prices don't match official rates
- Calculation seems wrong
- VAT/fees incorrect

#### Diagnosis Steps:
1. **Check Provider Fee Settings**
2. **Verify VAT Rate Configuration**
3. **Compare with Official Rates**

#### Solutions:

**💰 Fix Provider Fee Calculation:**
```yaml
# Find this section in script:
const float PROVIDER_FEE = 0.12;  // 12% provider fee
const float VAT_RATE = 0.22;      // 22% VAT

# Adjust based on your provider:
# Germany: PROVIDER_FEE = 0.08-0.15
# France: PROVIDER_FEE = 0.10-0.18
# Netherlands: PROVIDER_FEE = 0.08-0.12
```

**📊 Calculate Correct Fees:**
```yaml
# Example calculation:
# Raw ENTSO-E price: 0.10 €/kWh
# Provider fee (12%): 0.01 €/kWh
# VAT (22%): 0.024 €/kWh
# Final price: 0.10 * 1.12 * 1.22 = 0.1368 €/kWh
```

**🌍 Country-Specific Settings:**
```yaml
# Germany
const float PROVIDER_FEE = 0.12;
const float VAT_RATE = 0.19;

# France  
const float PROVIDER_FEE = 0.15;
const float VAT_RATE = 0.20;

# Netherlands
const float PROVIDER_FEE = 0.10;
const float VAT_RATE = 0.21;
```

### Issue 6: Device Crashes or Reboots

#### Symptoms:
- Frequent disconnects
- Random reboots
- Memory errors in logs

#### Diagnosis Steps:
1. **Check Power Supply**
2. **Monitor Memory Usage**
3. **Check WiFi Stability**

#### Solutions:

**⚡ Power Supply:**
```yaml
# Use quality power supply
# Minimum 1A capacity recommended
# Avoid cheap USB cables
```

**💾 Memory Optimization:**
```yaml
# Reduce logging level
logger:
  level: WARN  # Reduce from INFO
  
# Disable unused components
# web_server:  # Disable if not needed
# ota:         # Disable if not needed
```

**📶 WiFi Optimization:**
```yaml
wifi:
  # Enable power saving
  power_save_mode: LIGHT
  
  # Improve connection stability
  fast_connect: true
```

### Issue 7: Boot Recovery Not Triggering

#### Symptoms:
- Device restarts but no automatic price fetch
- Sensors show old data after restart
- Boot recovery messages missing

#### Diagnosis Steps:
1. **Check Boot Recovery Configuration**
2. **Verify Boolean Flag Logic**
3. **Check Time Component**

#### Solutions:

**🔧 Fix Boot Recovery:**
```yaml
# Ensure boot recovery is enabled in time section:
time:
  - platform: homeassistant
    on_time:
      # Boot recovery trigger
      - seconds: 35  # 35 seconds after boot
        then:
          - if:
              condition:
                lambda: 'return id(boot_recovery_executed) == false;'
              then:
                - script.execute: smart_price_update
                - lambda: 'id(boot_recovery_executed) = true;'
```

**✅ Verify Configuration:**
```yaml
# Check boot recovery flag exists:
globals:
  - id: boot_recovery_executed
    type: bool
    initial_value: 'false'
```

**⏰ Timing Issues:**
```yaml
# If 35 seconds is too short, increase:
- seconds: 60  # Wait 60 seconds after boot
```

## 🔍 Advanced Diagnostics

### Log Analysis Tools

**Enable Debug Logging:**
```yaml
logger:
  level: DEBUG  # Enable detailed logging
  logs:
    esphttpclient: DEBUG
    http_request: DEBUG
    wifi: DEBUG
```

**Monitor Specific Components:**
```yaml
# Custom debug sensor
sensor:
  - platform: template
    name: "Debug WiFi RSSI"
    lambda: return id(wifi_info).get_rssi();
```

### Network Diagnostics

**Test Connectivity:**
```bash
# Ping ESP32 from computer
ping 192.168.1.100

# Test API access manually
curl -H "Authorization: Bearer YOUR_TOKEN" \
     "https://web-api.tp.entsoe.eu/api?securityToken=YOUR_TOKEN&..."

# Check ESPHome web interface
# http://192.168.1.100
```

**WiFi Signal Analysis:**
```yaml
# Add WiFi monitoring sensor
sensor:
  - platform: template
    name: "WiFi Signal Strength"
    lambda: return id(wifi_info).get_rssi();
```

### Performance Monitoring

**Memory Usage:**
```yaml
# Monitor heap memory
sensor:
  - platform: template
    name: "Free Heap Memory"
    lambda: return ESP.getFreeHeap();
```

**Update Frequency:**
```yaml
# Track update timing
globals:
  - id: last_update_duration
    type: float
    initial_value: '0.0'
```

## 🛠️ Recovery Procedures

### Factory Reset

**Complete Reset:**
1. **Erase ESP32:**
   - ESPHome Dashboard → Your device → "Erase"
   - Wait for completion
   - Reflash configuration

2. **Clear Home Assistant:**
   - Remove ESPHome integration
   - Delete old entities
   - Re-add integration

### Configuration Recovery

**Backup Configuration:**
```bash
# Before making changes:
cp entsoe-hass-compatible.yaml entsoe-hass-compatible-backup.yaml

# Save logs:
# ESPHome Dashboard → Logs → Save to file
```

**Restore from Backup:**
```bash
# Restore configuration:
cp entsoe-hass-compatible-backup.yaml entsoe-hass-compatible.yaml

# Reinstall:
# ESPHome Dashboard → Install → Upload
```

### API Token Recovery

**Regenerate ENTSO-E Token:**
1. Log into https://transparency.entsoe.eu/
2. Go to API documentation
3. Generate new security token
4. Update in ESPHome configuration
5. Reinstall firmware

## 🚨 Emergency Procedures

### System Failure Response

**When All Else Fails:**

1. **Document Current State:**
   ```bash
   # Save current configuration
   # Export Home Assistant entities
   # Save ESPHome logs
   ```

2. **Basic Functionality Test:**
   ```yaml
   # Test with minimal configuration:
   # Only WiFi and basic sensors
   # Remove complex features temporarily
   ```

3. **Progressive Re-enable:**
   - Start with basic price display
   - Add Home Assistant integration
   - Enable smart retry logic
   - Add advanced features one by one

### Community Support

**Getting Help:**

1. **Check Resources:**
   - [FAQ](01-FAQ) - Common questions answered
   - [Country Area Codes](04-Country-Area-Codes) - Country-specific help
   - [Configuration Guide](03-Configuration-Guide) - Customization help

2. **GitHub Issues:**
   - Search existing issues
   - Use bug report template
   - Include logs and configuration

3. **GitHub Discussions:**
   - General questions
   - Community support
   - Feature discussions

## 📋 Diagnostic Checklist

Use this checklist when troubleshooting:

### Initial Assessment
- [ ] Device powers on (LED or activity)
- [ ] WiFi connection established
- [ ] ESPHome shows device online
- [ ] Basic sensors appear in ESPHome

### Configuration Check
- [ ] WiFi credentials correct
- [ ] ENTSO-E API token valid and approved
- [ ] Country area code correct
- [ ] Timezone setting correct
- [ ] Home Assistant API key matches

### Network Verification
- [ ] ESP32 reachable via ping
- [ ] ESPHome web interface accessible
- [ ] Home Assistant on same network
- [ ] Firewall allows ESPHome traffic

### Data Flow Check
- [ ] API request succeeds in logs
- [ ] Price data parsing works
- [ ] Sensors update with new values
- [ ] Status sensors show SUCCESS

### Integration Check
- [ ] Home Assistant integration added
- [ ] All entities discovered
- [ ] API actions enabled (v2.0.0)
- [ ] Automations functional

## 📞 Getting Additional Help

### When to Open an Issue

**Open GitHub Issue If:**
- Issue persists after following this guide
- You found a bug in the code
- Feature not working as documented
- Need help with specific configuration

**Include in Issue Report:**
- ESPHome version and logs
- ESP32 model and hardware
- Country/region and area code
- Home Assistant version
- Detailed description of problem
- Steps to reproduce

### Before Asking for Help

**Try These Steps:**
1. ✅ Read this troubleshooting guide completely
2. ✅ Check [FAQ](01-FAQ) for common questions
3. ✅ Search existing GitHub issues
4. ✅ Test with default configuration
5. ✅ Enable debug logging for clues

**Information to Gather:**
- ESPHome logs (remove sensitive data)
- Configuration file (anonymized)
- Hardware details
- Network setup information
- Steps to reproduce problem

---

## 🎯 Success Indicators

Your ESP32 Electricity Price Ticker is working correctly when:

- ✅ **Sensors show current prices** (not 0.0000 or unknown)
- ✅ **Price update status shows SUCCESS**
- ✅ **Data updates every 15 minutes**
- ✅ **Home Assistant integration works**
- ✅ **Smart retry logic functions** (v2.0.0)
- ✅ **Boot recovery triggers** after restart

**💡 Pro Tip:** Bookmark this troubleshooting guide! Most issues can be solved by following the diagnostic steps above.

*Still having issues? [Open a detailed issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues) with your logs and configuration!*