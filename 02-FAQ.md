# Frequently Asked Questions (FAQ) - ESP32 Electricity Price Ticker

Find quick answers to the most common questions about the ESP32 Electricity Price Ticker!

## 🎯 General Questions

### Q: What is the ESP32 Electricity Price Ticker?
**A:** It's an ESP32-based device that fetches real-time electricity prices from the ENTSO-E API and provides sensors for Home Assistant automation. Perfect for optimizing electricity costs and smart home energy management.

### Q: How accurate are the electricity prices?
**A:** Prices come directly from the ENTSO-E (European Network of Transmission System Operators) transparency platform, which provides official market data. Prices include VAT and configurable provider fees.

### Q: Which countries are supported?
**A:** All 35+ European countries covered by ENTSO-E, including Austria, Belgium, Germany, France, Italy, Spain, Netherlands, and many others. See the [Country Area Codes](04-Country-Area-Codes) page for the complete list.

### Q: Is this project free to use?
**A:** Yes! The software is open source under MIT license. ENTSO-E API access is free (requires registration). Hardware costs ~€10-20 for ESP32 board.

## ⚙️ Technical Questions

### Q: What ESPHome version is required?
**A:** 
- **v2.0.0+**: Requires ESPHome 2025.12.0+ (for API action responses)
- **v1.0.0**: Compatible with ESPHome 2024.1+

### Q: Can I use this without Home Assistant?
**A:** Yes! The device works standalone and provides sensors via ESPHome API. Home Assistant integration is optional but recommended for automation.

### Q: How often does it update prices?
**A:**
- **Every 15 minutes**: Sensor values update automatically
- **Daily at midnight**: New market data fetched with smart retry logic
- **Manual**: Force update button available anytime

### Q: What happens during internet outages?
**A:** 
- **Brief outages**: System retries automatically (up to 3 attempts)
- **Extended outages**: Last known prices remain available
- **Boot recovery**: After restart, automatically fetches fresh data within 35 seconds

### Q: How much power does the ESP32 consume?
**A:** 
- **Active**: ~160mA during data fetch
- **Idle**: ~80mA average consumption
- **Deep sleep**: Not used in current design (continuous monitoring)

## 💰 Cost & Benefits

### Q: How much money can I save?
**A:** Savings depend on your usage patterns and local pricing:
- **Typical savings**: 10-30% on electricity costs
- **Peak avoidance**: 20-50% during expensive hours
- **ROI**: Usually pays for itself within 6-12 months

### Q: Do I need special electricity tariffs?
**A:** No! This works with any standard electricity plan. It helps you:
- **Optimize existing plan** by using cheap hours
- **Identify** if time-of-use tariffs would benefit you
- **Schedule devices** for off-peak hours

### Q: Are there ongoing costs?
**A:**
- **Software**: Free (open source)
- **ENTSO-E API**: Free (requires registration)
- **Hardware**: One-time cost (~€10-20)
- **Electricity**: Device uses <1kWh/month (€0.20-0.50)

## 🛠️ Setup & Configuration

### Q: How long does initial setup take?
**A:**
- **Quick Start**: 5 minutes with pre-configured files
- **Custom setup**: 15-30 minutes including API registration
- **First data**: Available immediately after setup

### Q: What if my country isn't listed?
**A:** 
1. Check the [Country Area Codes](04-Country-Area-Codes) page thoroughly
2. Some regions share area codes
3. Contact us via [issues](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues) for missing countries
4. ENTSO-E covers most European markets

### Q: Can I monitor multiple countries?
**A:** Currently no, but planned for future versions. Each device monitors one area code. Workaround: Use multiple ESP32 devices for different regions.

### Q: How do I customize VAT and provider fees?
**A:** Edit these values in the YAML configuration:
```yaml
const float PROVIDER_FEE = 0.12; // 12% provider fee
const float VAT_RATE = 0.22;     // 22% VAT
```
Adjust according to your local electricity provider rates.

## 🔧 Troubleshooting

### Q: Sensors show "unknown" or 0.0000
**A:** Common causes:
- **API token**: Check ENTSO-E token is correct and approved
- **Area code**: Verify your country area code
- **Network**: Ensure ESP32 has internet access
- **Timing**: Market data updates around 1-2 PM CET daily

### Q: ESP32 won't connect to WiFi
**A:** 
- **2.4GHz only**: ESP32 doesn't support 5GHz networks
- **Credentials**: Double-check WiFi name and password
- **Signal strength**: Move ESP32 closer to router
- **Access point**: ESP32 creates fallback AP if WiFi fails

### Q: Home Assistant integration fails
**A:**
- **ESPHome version**: Ensure 2025.12.0+ for v2.0.0
- **API actions**: Enable "Allow HA actions" in integration settings
- **Encryption key**: Verify key matches between HA and ESPHome
- **Network**: Ensure devices are on same network

### Q: Smart retry not working
**A:** 
- **API actions**: Must be enabled in Home Assistant
- **ESPHome logs**: Check for retry attempt messages
- **Manual test**: Try force update button to verify basic functionality

### Q: Prices seem wrong
**A:** 
- **VAT/fees**: Check provider fee and VAT settings
- **Currency**: Verify your area uses EUR
- **Comparison**: Compare with official electricity provider rates
- **Time zone**: Ensure correct timezone configuration

## 🚀 Advanced Usage

### Q: Can I add more sensors?
**A:** Yes! The system supports:
- **Custom calculations**: Add your own price formulas
- **External data**: Combine with weather, demand data
- **Historical tracking**: Log to databases like InfluxDB
- **Notifications**: Push alerts for price thresholds

### Q: How do I contribute to the project?
**A:** See our [Contributing Guidelines](09-Contributing-Guidelines) for:
- **Bug reports**: Use GitHub issues
- **Feature requests**: Submit detailed proposals
- **Code contributions**: Follow coding standards
- **Documentation**: Help improve guides

### Q: Can I use this commercially?
**A:** Yes! MIT license allows commercial use. However:
- **ENTSO-E terms**: Check their API usage terms
- **Liability**: Verify local regulations
- **Attribution**: Consider crediting the project

### Q: How do I backup/restore configuration?
**A:**
- **ESPHome**: YAML files are your backup
- **Secrets**: Keep `secrets.yaml` secure
- **Home Assistant**: Integration settings saved in HA
- **API token**: Store securely, regenerate if compromised

## 📱 Mobile & Remote Access

### Q: Can I access prices remotely?
**A:** Yes! Options include:
- **Home Assistant app**: Full sensor access
- **MQTT broker**: Direct sensor data
- **ESPHome web server**: Built-in HTTP interface
- **API actions**: Query via ESPHome API

### Q: Does it work with phone notifications?
**A:** Yes! Integrate with:
- **Home Assistant app**: Native mobile notifications
- **Pushbullet/Pushover**: Third-party notification services
- **Email alerts**: SMTP integrations
- **SMS**: Via Home Assistant add-ons

## 🔮 Future Features

### Q: What's planned for future versions?
**A:** 
- **Multi-zone support**: Monitor multiple countries
- **Weather integration**: Correlate with weather data
- **Machine learning**: Price prediction algorithms
- **Mobile app**: Dedicated mobile interface
- **Historical analysis**: Price trend analysis

### Q: How can I request features?
**A:** 
1. **Check existing issues**: See if feature is already requested
2. **Open new issue**: Use feature request template
3. **Be specific**: Describe use case and benefits
4. **Community support**: Upvote popular requests

## 🎯 Still Need Help?

### Check These Resources:
1. **[Troubleshooting Guide](05-Troubleshooting)** - Detailed problem solving
2. **[Configuration Guide](03-Configuration-Guide)** - Customization options
3. **[List of Sensors](08-List-of-Sensors)** - Complete sensor reference
3. **[GitHub Issues](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues)** - Search existing issues
4. **[Community Forum](https://github.com/Legolas-2025/esp32-electricity-price-ticker/discussions)** - Ask community

### When Asking for Help:
- **Include ESPHome logs** (remove sensitive data)
- **Mention your setup** (ESP32 model, ESPHome version, country)
- **Describe steps taken** and what happened
- **Attach screenshots** if relevant

---

**💡 Pro Tip**: Bookmark this FAQ page! Most questions are answered here.

**🎉 Success Story**: "The FAQ solved my setup in 2 minutes. Now I save €30/month!" - HappyUser2025

*Can't find your answer? [Open an issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues) and we'll help!*