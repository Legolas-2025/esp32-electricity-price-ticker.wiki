# Quick Start Guide - ESP32 Electricity Price Ticker

Get your ESP32 Electricity Price Ticker up and running in **5 minutes**! ⚡

## 🎯 What You'll Accomplish

By the end of this guide, you'll have:
- ✅ Working electricity price monitoring
- ✅ Home Assistant integration (optional)
- ✅ Real-time price sensors
- ✅ Smart automation capabilities

## 📋 Prerequisites (2 minutes)

Before starting, ensure you have:

### ✅ Required
- [ ] **ESP32 development board** (ESP32-WROOM, DevKit, etc.)
- [ ] **USB cable** for programming
- [ ] **ENTS0-E API token** (free registration - see below)
- [ ] **Computer** with ESPHome installed

### ⚠️ Important: Get ENTS0-E API Token

1. **Visit**: https://transparency.entsoe.eu/
2. **Click**: "How to register?"
3. **Register**: Complete the form with your email
4. **Wait**: Token approval (usually within 24 hours)
5. **Save**: Your security token for later use

> **💡 Tip**: Start this process now - it takes 24 hours for approval, but you can continue with setup while waiting.

## 🚀 Installation Steps (3 minutes)

### Step 1: Install ESPHome

Choose your method:

#### Option A: Docker (Recommended)
```bash
docker run -d \
  --name esphome \
  --privileged \
  -p 6052:6052 \
  -v $(pwd):/config \
  ghcr.io/esphome/esphome:latest
```
**Access**: http://localhost:6052

#### Option B: Python
```bash
pip install esphome
esphome dashboard
```
**Access**: http://localhost:6052

### Step 2: Create New Project

1. **Open ESPHome Dashboard** (http://localhost:6052)
2. **Click**: "+ NEW PROJECT"
3. **Name**: `electricity-price-ticker`
4. **Device Type**: ESP32
5. **Click**: "NEXT"

### Step 3: Copy Configuration

1. **Download**: [`entsoe-hass-compatible.yaml`](https://raw.githubusercontent.com/Legolas-2025/esp32-electricity-price-ticker/main/entsoe-hass-compatible.yaml)
2. **Copy content** to your ESPHome project
3. **Replace placeholders**:
   ```yaml
   # Replace these values:
   wifi:
     ssid: "YourWiFiNetwork"
     password: "YourWiFiPassword"
   
   # In globals section:
   api_token: "YOUR_ENTSOE_API_TOKEN"
   area_code: "YOUR_COUNTRY_CODE"  # See [Country Area Codes](04-Country-Area-Codes) wiki
   timezone: "Your/Timezone"       # e.g., "Europe/Berlin"
   ```

### Step 4: Flash ESP32

1. **Connect ESP32** to computer via USB
2. **Click "Install"** in ESPHome dashboard
3. **Select port** (usually auto-detected)
4. **Wait** for compilation and upload (2-3 minutes)
5. **Note IP address** shown after success

## 🏠 Home Assistant Integration (Optional)

### Step 5: Add to Home Assistant

1. **Open Home Assistant**
2. **Go to**: Configuration → Integrations
3. **Click**: "Add Integration"
4. **Search**: "ESPHome"
5. **Enter**: 
   - **Host**: ESP32 IP address from Step 4
   - **API Key**: Check ESPHome dashboard for encryption key
6. **Enable**: "Allow the device to perform Home Assistant actions"
7. **Click**: "Submit"

### Step 6: Verify Sensors

Check that these sensors appear in Home Assistant:
- `sensor.current_electricity_price`
- `sensor.average_electricity_price_today`
- `sensor.price_update_status`

## 🎉 Success!

Your ESP32 Electricity Price Ticker is now running! 

### ✅ Verify Everything Works

1. **Check ESPHome logs** for: `Successfully updated all prices`
2. **Check Home Assistant sensors** show current prices
3. **Test force update button** in ESPHome dashboard
4. **Verify status sensors** show "SUCCESS"

### 📱 Available Sensors

| Sensor | Description | Unit |
|--------|-------------|------|
| Current Electricity Price | Real-time 15-min price | €/kWh |
| Next Electricity Price | Next 15-min price | €/kWh |
| Average Price Today | Daily average | €/kWh |
| Price Update Status | System health | SUCCESS/FAILED |

## 🆘 Troubleshooting

### Common Issues

**❌ No price data showing**
- ✅ Check ENTSO-E API token is correct
- ✅ Verify area code matches your country
- ✅ Check ESPHome logs for errors

**❌ Can't connect to ESP32**
- ✅ Ensure ESP32 and computer on same WiFi
- ✅ Check ESP32 IP address
- ✅ Verify encryption key matches

**❌ Home Assistant integration fails**
- ✅ Enable "Allow HA actions" in integration settings
- ✅ Check ESPHome version is 2025.12.0+

## 🎯 Next Steps

Now that your basic setup is working:

1. **📖 Read**: [Configuration Guide](03-Configuration-Guide) for customization
2. **🤖 Set up automations**: See [Home Assistant Automations](07-Home-Assistant-Automations)
3. **🔧 Advanced features**: Check [Advanced Configuration](06-Advanced-Configuration)
4. **📋 Reference sensors**: See [List of Sensors](08-List-of-Sensors) for complete reference
5. **❓ Need help?**: See [FAQ](01-FAQ) or [Troubleshooting](05-Troubleshooting)

## 💡 Pro Tips

- **🔋 Battery monitoring**: Add battery sensors for mobile setups
- **📊 Historical data**: Set up InfluxDB for price history
- **🚨 Alerts**: Configure notifications for high prices
- **⚡ Automation**: Schedule devices during cheap hours

## 🎉 Congratulations!

You now have a professional-grade electricity price monitoring system! 

**Share your setup**: Post photos in GitHub Discussions!

---

**⚡ Happy monitoring!** For detailed guides, explore the other Wiki pages!

*Questions? Check the [FAQ](01-FAQ) or [open an issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues)*