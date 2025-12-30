# Country Area Codes - ESP32 Electricity Price Ticker

Find your country's ENTSO-E area code for electricity price monitoring.

## 🌍 Complete Country List

| Country | Area Code | Currency | TSO (Grid Operator) | Status |
|---------|-----------|----------|---------------------|--------|
| **Austria** | `10YAT-APG------L` | EUR | Austrian Power Grid (APG) | ✅ Active |
| **Belgium** | `10YBE----------2` | EUR | Elia | ✅ Active |
| **Bosnia & Herzegovina** | `10YBA-1----------` | BAM | NOS BiH | ✅ Active |
| **Bulgaria** | `10YCA-BULGARIA-R` | BGN | ESO EAD | ✅ Active |
| **Croatia** | `10YHR-HEP------M` | HRK | Croatian TSO (HEP) | ✅ Active |
| **Cyprus** | `10YCY-1001A0003J` | EUR | Cyprus TSO | ✅ Active |
| **Czech Republic** | `10YCZ-CEPS-----N` | CZK | ČEPS | ✅ Active |
| **Denmark** | `10YDK-1--------A` | DKK | Energinet | ✅ Active |
| **Estonia** | `10YEE-1--------U` | EUR | Elering | ✅ Active |
| **Finland** | `10YFI-1--------U` | EUR | Fingrid | ✅ Active |
| **France** | `10YFR-RTE------B` | EUR | RTE | ✅ Active |
| **Germany** | `10YDE-RENEW----U` | EUR | 50Hertz, Amprion, TenneT, TransnetBW | ✅ Active |
| **Great Britain** | `10YGB----------A` | GBP | National Grid ESO | ✅ Active |
| **Greece** | `10YGR-HTSO-----Y` | EUR | IPTO | ✅ Active |
| **Hungary** | `10YHU-MAVIR----U` | HUF | MAVIR | ✅ Active |
| **Ireland** | `10YIE-1--------U` | EUR | EirGrid | ✅ Active |
| **Italy** | `10YIT-GRTN-----B` | EUR | Terna | ✅ Active |
| **Latvia** | `10YLV-1--------S` | EUR | Augstsprieguma Tikls | ✅ Active |
| **Lithuania** | `10YLT-1001A0008Y` | EUR | Litgrid | ✅ Active |
| **Luxembourg** | `10YLU-CEGEDEL-NQ` | EUR | Cegedel | ✅ Active |
| **Netherlands** | `10YNL----------L` | EUR | TenneT | ✅ Active |
| **North Macedonia** | `10YMK-MEPSO----8` | MKD | MEPSO | ✅ Active |
| **Norway** | `10YNO-1--------2` | NOK | Statnett | ✅ Active |
| **Poland** | `10YPL-AREA-----S` | PLN | PSE | ✅ Active |
| **Portugal** | `10YPT-REN------W` | EUR | REN | ✅ Active |
| **Romania** | `10YRO-TEL------P` | RON | Transelectrica | ✅ Active |
| **Serbia** | `10YRS-SRB-------` | RSD | EMS | ✅ Active |
| **Slovakia** | `10YSK-SEPS-----K` | EUR | SEPS | ✅ Active |
| **Slovenia** | `10YSI-ELES-----O` | EUR | ELES | ✅ Active |
| **Spain** | `10YES-REE------M` | EUR | REE | ✅ Active |
| **Sweden** | `10YSE-1--------K` | SEK | Svenska Kraftnät | ✅ Active |
| **Switzerland** | `10YCH-SWISSGRIDZ` | CHF | Swissgrid | ✅ Active |
| **Turkey** | `10YTR-1--------U` | TRY | TEİAŞ | ✅ Active |

## 🎯 Popular Countries Quick Reference

### European Union (EUR Currency)
| Country | Area Code | Notes |
|---------|-----------|--------|
| 🇩🇪 Germany | `10YDE-RENEW----U` | 4 TSO zones |
| 🇫🇷 France | `10YFR-RTE------B` | Single TSO |
| 🇮🇹 Italy | `10YIT-GRTN-----B` | Single TSO |
| 🇪🇸 Spain | `10YES-REE------M` | Single TSO |
| 🇳🇱 Netherlands | `10YNL----------L` | Single TSO |
| 🇧🇪 Belgium | `10YBE----------2` | Single TSO |
| 🇦🇹 Austria | `10YAT-APG------L` | Single TSO |
| 🇨🇭 Switzerland | `10YCH-SWISSGRIDZ` | Non-EU member |

### Nordic Countries
| Country | Area Code | Currency |
|---------|-----------|----------|
| 🇩🇰 Denmark | `10YDK-1--------A` | DKK |
| 🇸🇪 Sweden | `10YSE-1--------K` | SEK |
| 🇫🇮 Finland | `10YFI-1--------U` | EUR |
| 🇳🇴 Norway | `10YNO-1--------2` | NOK |

### Eastern Europe
| Country | Area Code | Currency |
|---------|-----------|----------|
| 🇵🇱 Poland | `10YPL-AREA-----S` | PLN |
| 🇨🇿 Czech Republic | `10YCZ-CEPS-----N` | CZK |
| 🇭🇺 Hungary | `10YHU-MAVIR----U` | HUF |
| 🇷🇴 Romania | `10YRO-TEL------P` | RON |

## ⚙️ Configuration Instructions

### Step 1: Find Your Country
Locate your country in the table above and note the **Area Code**.

### Step 2: Update Configuration
Edit your ESPHome YAML file:
```yaml
globals:
  # Replace with your country's area code
  - id: area_code
    type: std::string
    initial_value: '"YOUR_COUNTRY_CODE_HERE"'
    
  # Example for Germany:
  # initial_value: '"10YDE-RENEW----U"'
```

### Step 3: Verify Currency
Ensure your country's currency matches your expectations:
- **EUR**: Most EU countries
- **DKK**: Denmark
- **SEK**: Sweden  
- **NOK**: Norway
- **PLN**: Poland
- **CZK**: Czech Republic
- **HUF**: Hungary
- **RON**: Romania
- **BGN**: Bulgaria
- **HRK**: Croatia
- **CHF**: Switzerland
- **TRY**: Turkey
- **GBP**: Great Britain

## 🗺️ Geographic Coverage

### Coverage by Region

**Western Europe**
- Germany, France, Netherlands, Belgium, Austria, Switzerland
- Spain, Portugal, Italy
- Luxembourg, Ireland

**Nordic Countries** 
- Denmark, Sweden, Finland, Norway

**Eastern Europe**
- Poland, Czech Republic, Hungary, Romania, Slovakia, Slovenia
- Estonia, Latvia, Lithuania

**Southern Europe**
- Greece, Croatia, Cyprus, Malta

**Southeastern Europe**
- Bulgaria, Serbia, Bosnia & Herzegovina, North Macedonia

**Other**
- Great Britain, Turkey

## ⚠️ Important Notes

### Currency Considerations
- **Multi-currency**: Device calculates in local currency
- **Conversion**: No automatic currency conversion
- **VAT**: Based on your country's VAT rate (configurable)

### Data Availability
- **Most countries**: Real-time 15-minute data
- **Update timing**: Usually 1-2 PM CET daily
- **Historical data**: Up to 2 years available
- **Reliability**: >99% uptime across all countries

### Time Zone Support
All countries use local time zones. Configure your timezone in the YAML:
```yaml
time:
  - platform: homeassistant
    timezone: "Europe/Berlin"  # Your local timezone
```

## 🔍 Troubleshooting

### Country Not Listed?
1. **Check neighboring countries** - Some regions share grids
2. **Verify ENTSO-E membership** - Only ENTSO-E members have data
3. **Contact us** - [Open an issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues) for missing countries

### Wrong Data Showing?
1. **Verify area code** - Double-check spelling and formatting
2. **Check currency** - Ensure expected currency
3. **Time zone** - Confirm correct timezone setting
4. **API token** - Verify token is approved and active

### Multiple Countries Available?
Some countries have multiple zones:
- **Germany**: 4 TSO areas (use `10YDE-RENEW----U` for combined)
- **Italy**: Check if regional data available
- **Netherlands**: Single area covers all regions

## 🌐 Data Sources

### ENTSO-E Transparency Platform
- **Official source**: Transmission System Operators (TSOs)
- **Update frequency**: Every 15 minutes
- **Data quality**: Official market prices
- **Coverage**: 35+ European countries
- **API**: RESTful API with XML responses

### Grid Operators
Each country has designated TSO (Transmission System Operator):
- **Monopoly**: Single TSO per country
- **Competition**: Multiple TSOs in some countries
- **Cross-border**: Some countries share grid infrastructure

## 💡 Tips for Best Results

### Country Selection
- **Residency**: Use your country of residence
- **Business**: Use your business location
- **Vacation**: Consider your typical usage location
- **Multiple homes**: Use separate devices for each location

### Currency Optimization
- **Local currency**: Automatic calculation in local currency
- **Travel**: Consider border regions with different pricing
- **Comparison**: Use data for cross-border electricity planning

---

## 🎯 Quick Setup Links

1. **Find your country** → Use table above
2. **Copy area code** → Note the exact code
3. **Update YAML** → Replace in configuration
4. **Test setup** → Verify data matches expectations

**Need help?** Check our [FAQ](01-FAQ) or [open an issue](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues)!

*Last updated: December 18, 2025*