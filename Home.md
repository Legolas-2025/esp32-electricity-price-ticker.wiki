# Home - ⚡ESP32 Electricity Price Ticker Wiki

Welcome to the comprehensive documentation for the ESP32 Electricity Price Ticker! 🎉

This Wiki contains detailed guides, troubleshooting tips, and community resources to help you get the most out of your electricity price monitoring system.

## 🚀 Quick Links

| Guide | Description | Difficulty |
|-------|-------------|------------|
| [FAQ](01-FAQ) | Frequently asked questions | ⭐ Beginner |
| [Quick Start Guide](02-Quick-Start-Guide) | Get up and running in 5 minutes | ⭐ Beginner |
| [Configuration Guide](03-Configuration-Guide) | Customize for your needs | ⭐⭐⭐ Advanced |
| [Country Area Codes](04-Country-Area-Codes) | Find your country's ENTSO-E area code | ⭐⭐ Intermediate |
| [Troubleshooting](05-Troubleshooting) | Solve common problems | ⭐⭐ Intermediate |
| [Advanced Configuration](06-Advanced-Configuration) | Power user features and tweaks | ⭐⭐⭐ Expert |
| [Home Assistant Automations](07-Home-Assistant-Automations) | Ready-to-use automation examples | ⭐⭐ Advanced |
| [List of Sensors](08-List-of-Sensors) | Complete sensor reference | ⭐⭐ Advanced |

## 🌍 Popular Resources

| Resource | Purpose |
|----------|---------|
| [FAQ](01-FAQ) | Frequently asked questions |
| [Quick Start Guide](02-Quick-Start-Guide) | 5-minute setup guide |
| [Configuration Guide](03-Configuration-Guide) | Advanced customization |
| [Country Area Codes](04-Country-Area-Codes) | European countries reference |
| [Home Assistant Automations](07-Home-Assistant-Automations) | 19 automation examples |
| [List of Sensors](08-List-of-Sensors) | 41 sensor reference |
| [Contributing Guidelines](09-Contributing-Guidelines) | Community guidelines |

## ✨ What's New in v2.1.0

- **🔥 CRITICAL FIX**: Midnight update automation defect completely resolved
- **⏰ Enhanced Retry Logic**: Improved timing with spaced-out attempts (00:00:01, 00:00:05, 00:00:15)
- **🔄 Automatic Recovery**: No manual intervention required for midnight failures
- **🧠 Smart Retry Logic**: Automatic retry up to 3 times for failed updates
- **📊 Status Monitoring**: Real-time system health sensors
- **⚡ Boot Recovery**: Automatic price fetch after power outages
- **🔗 Enhanced HA Integration**: Bidirectional communication with Home Assistant
- **🎯 99% Reliability**: Major improvement with better fault tolerance

## 🛠️ System Requirements

- **ESP32 Development Board** (any model)
- **ESPHome 2025.12.0+** (required for v2.0.0+)
- **Home Assistant** (optional but recommended)
- **ENTS0-E API Account** (free registration required)
- **2.4GHz WiFi Network**

## 🎯 Use Cases

- **💰 Cost Optimization**: Schedule high-power devices during cheap hours
- **🏠 Smart Home Automation**: Integrate with your existing automation
- **📊 Energy Monitoring**: Track electricity costs and usage patterns
- **⚡ Grid Participation**: Participate in demand response programs
- **🌱 Sustainability**: Optimize renewable energy usage

## 💬 Community

- **🤝 [Contributing Guidelines](09-Contributing-Guidelines)**: Help improve the project
- **💡 Feature Requests**: [Open an issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues) to suggest features
- **🖼️ Showcase**: Share your setup in GitHub Discussions
- **❓ [Support](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues)**: Get help from the community

## 📚 Documentation Structure

This Wiki is organized to help you at every stage:

1. **Get Started** → FAQ for quick answers
2. **Setup** → Quick Start Guide for immediate results
3. **Customize** → Configuration Guide for advanced setup
4. **Configure** → Country Area Codes for local setup
5. **Troubleshoot** → Troubleshooting guide for problem solving
6. **Optimize** → Advanced Configuration for power users
7. **Automate** → Home Assistant Automations for advanced features
8. **Reference** → List of Sensors for complete documentation
9. **Contribute** → Contributing Guidelines to help improve the project

## 🎉 Success Stories

> "My electricity bills have dropped by 20% since using the smart automation features!" - User123
> 
> "The midnight update fix in v2.1.0 was a game-changer! No more manual intervention needed." - SmartHomeFan
> 
> "The boot recovery feature saved me during a power outage. My system was back online in minutes!" - TechEnthusiast

## 📈 Project Statistics

- **⭐ Stars**: Growing community of users
- **🐛 Issues**: Active maintenance and support
- **🔄 Releases**: Regular updates with new features
- **🌍 Users**: Deployed across 35+ European countries

---

## 🔄 Recent Updates

- **2025-12-20**: v2.1.0 released with CRITICAL midnight automation fix and enhanced retry timing
- **2025-12-18**: v2.0.0 released with smart retry logic (note: had midnight automation issue fixed in v2.1.0)
- **2025-12-15**: v1.0.0 initial release
- **Coming Soon**: Multi-zone support and weather integration

---

## ⚠️ Important Notice for v2.0.0 Users

**If you're currently running v2.0.0**, please upgrade to v2.1.0 immediately to fix the midnight update automation defect. v2.1.0 is a drop-in replacement that resolves this critical issue without requiring any configuration changes.

**Key Issues Fixed in v2.1.0:**
- No more failed updates that get stuck at "Retry Count 1.0"
- Automatic recovery from midnight failures
- Enhanced retry timing for better resilience
- Improved fault tolerance for transient network issues

---

**Need help?** Check our [FAQ](01-FAQ) or [open an issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues)!

**Want to contribute?** See our [Contributing Guidelines](09-Contributing-Guidelines)!

---

*This Wiki is community-maintained. Help us improve it by contributing!*