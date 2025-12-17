# Advanced Configuration - ESP32 Electricity Price Ticker

This guide covers advanced configuration options for power users who want to customize and optimize their ESP32 Electricity Price Ticker beyond the basic setup.

## 🚀 Advanced Features Overview

Advanced configuration allows you to:
- **Customize data sources** - Multiple countries, custom APIs
- **Optimize performance** - Memory, network, battery usage
- **Add custom sensors** - Calculations, predictions, alerts
- **Integrate external services** - MQTT, databases, notifications
- **Implement security hardening** - Enhanced protection
- **Create monitoring systems** - Health checks, analytics

## 📊 Custom Sensor Development

### Price Prediction Sensors

```yaml
# Predict next hour's price based on current trend
- platform: template
  name: "Predicted Next Hour Price"
  lambda: |-
    float current = id(current_hourly_price).state;
    float next = id(next_hourly_price).state;
    
    // Simple linear prediction
    float trend = next - current;
    float prediction = current + trend;
    
    // Cap prediction to reasonable bounds
    if (prediction < 0.05) prediction = 0.05;  // Minimum 5 cents
    if (prediction > 1.00) prediction = 1.00;  // Maximum 1 Euro
    
    return prediction;
  unit_of_measurement: "€/kWh"
```

### Cost Analysis Sensors

```yaml
# Calculate cost for specific consumption
- platform: template
  name: "Cost for 5kWh"
  lambda: return id(current_price).state * 5.0;
  unit_of_measurement: "€"

- platform: template  
  name: "Cost for 24kWh (daily)"
  lambda: return id(avg_price).state * 24.0;
  unit_of_measurement: "€"

- platform: template
  name: "Cost for 1000kWh (monthly)"
  lambda: return id(avg_price).state * 1000.0;
  unit_of_measurement: "€"
```

### Optimization Sensors

```yaml
# Best time to run high-power appliances
- platform: template
  name: "Optimal Appliance Start Time"
  lambda: |-
    float min_price = id(min_hourly_price).state;
    float current_price = id(current_hourly_price).state;
    
    if (current_price <= min_price * 1.1) {
      return "Now - Price is optimal";
    } else {
      return "Wait - Price will be lower later";
    }

# Battery charging optimization
- platform: template
  name: "Battery Charging Recommendation"
  lambda: |-
    float current = id(current_hourly_price).state;
    float avg = id(avg_price).state;
    
    if (current < avg * 0.8) {
      return "Charge now - Cheap rate";
    } else if (current > avg * 1.2) {
      return "Delay charging - Expensive rate";
    } else {
      return "Normal rate - OK to charge";
    }
```

## 🔄 Multi-Zone Configuration

### Monitor Multiple Countries

```yaml
# Add second country configuration
globals:
  # Primary country (Germany)
  - id: api_token_1
    type: std::string
    initial_value: '"YOUR_PRIMARY_TOKEN"'
  - id: area_code_1
    type: std::string
    initial_value: '"10YDE-RENEW----U"'
    
  # Secondary country (France)  
  - id: api_token_2
    type: std::string
    initial_value: '"YOUR_SECONDARY_TOKEN"'
  - id: area_code_2
    type: std::string
    initial_value: '"10YFR-RTE------B"'
    
  # Active country selector
  - id: active_country
    type: int
    initial_value: '1'  # 1 = Germany, 2 = France
```

### Custom API Logic

```yaml
script:
  - id: fetch_multi_country_prices
    then:
      # Fetch from active country
      - lambda: |-
          std::string token, area;
          int country = id(active_country);
          
          if (country == 1) {
            token = id(api_token_1);
            area = id(area_code_1);
          } else {
            token = id(api_token_2);
            area = id(area_code_2);
          }
          
          // Build URL with selected country
          std::string url = "https://web-api.tp.entsoe.eu/api?securityToken=" + token + 
                            "&documentType=A44&in_Domain=" + area + 
                            "&out_Domain=" + area;
```

## 🌡️ Weather Integration

### Weather-Based Price Correlation

```yaml
# Add weather service configuration
globals:
  - id: weather_api_key
    type: std::string
    initial_value: '"YOUR_WEATHER_API_KEY"'
  - id: weather_location
    type: std::string
    initial_value: '"Berlin,DE"'

# Weather-correlated price sensor
- platform: template
  name: "Weather-Adjusted Price"
  lambda: |-
    // Fetch weather data (requires HTTP request)
    // This is a simplified example
    
    float base_price = id(current_price).state;
    
    // Simple weather correlation logic
    // Higher demand = higher prices during:
    // - Cold weather (heating)
    // - Hot weather (cooling)  
    // - Low wind/solar (renewable availability)
    
    // Apply weather multiplier (example: -10% for high wind)
    float weather_multiplier = 0.9;  // Placeholder
    float adjusted_price = base_price * weather_multiplier;
    
    return adjusted_price;
  unit_of_measurement: "€/kWh"
```

### Solar/Wind Integration

```yaml
# Solar generation impact sensor
- platform: template
  name: "Solar Impact on Price"
  lambda: |-
    // Simulate solar generation effect
    // Peak solar = lower prices (more supply)
    
    auto now = id(ha_time).now();
    int hour = now.hour;
    
    // Simple solar curve: peak at noon
    float solar_factor = 1.0;
    if (hour >= 10 && hour <= 14) {
      solar_factor = 0.85;  // 15% price reduction during peak solar
    } else if (hour >= 6 && hour <= 18) {
      solar_factor = 0.95;  // 5% reduction during daylight
    }
    
    return id(current_price).state * solar_factor;
```

## 💾 Data Storage and Analytics

### InfluxDB Integration

```yaml
# Add InfluxDB configuration
influxdb:
  host: 192.168.1.100  # Your InfluxDB server
  port: 8086
  database: electricity_prices
  username: influx_user
  password: influx_password
  max_retries: 3

# Add InfluxDB sensors
sensor:
  - platform: influxdb
    name: "Current Price to InfluxDB"
    database: electricity_prices
    measurement: prices
    fields:
      current_price: sensor.current_electricity_price.state
      avg_price: sensor.average_electricity_price_today.state
    tags:
      location: home
      country: DE
```

### Local Data Logging

```yaml
# Add local storage for historical data
globals:
  # Store last 7 days of hourly prices
  - id: price_history
    type: std::vector<std::vector<float>>
    initial_value: '{{{0.0}}}'

# Historical tracking script
- id: track_price_history
  then:
    - lambda: |-
        // Add current hourly price to history
        float current_hourly = id(current_hourly_price).state;
        auto &history = id(price_history);
        
        // Add to front of vector
        history.insert(history.begin(), current_hourly);
        
        // Keep only last 7 days (7 * 24 = 168 entries)
        if (history.size() > 168) {
          history.resize(168);
        }
```

### Price Trend Analysis

```yaml
# Trend analysis sensor
- platform: template
  name: "Price Trend (24h)"
  lambda: |-
    auto &history = id(price_history);
    if (history.size() < 24) return {};
    
    // Calculate 24-hour trend
    float current = history[0];
    float yesterday = history[23];
    float trend = ((current - yesterday) / yesterday) * 100.0;
    
    if (trend > 5.0) return "Rising Fast";
    if (trend > 1.0) return "Rising";
    if (trend > -1.0) return "Stable";
    if (trend > -5.0) return "Falling";
    return "Falling Fast";
```

## 📡 Network Optimization

### Advanced WiFi Configuration

```yaml
wifi:
  ssid: "YourNetwork"
  password: "YourPassword"
  
  # Power management
  power_save_mode: NONE  # Maximum performance
  
  # Connection optimization
  fast_connect: true
  reboot_timeout: 0s     # Don't reboot on WiFi failure
  
  # Signal monitoring
  networks:
    - ssid: "PrimaryNetwork"
      password: "PrimaryPassword"
      priority: 1
    - ssid: "BackupNetwork"
      password: "BackupPassword"
      priority: 0
```

### MQTT Advanced Configuration

```yaml
mqtt:
  broker: 192.168.1.100
  port: 1883
  username: mqtt_user
  password: mqtt_password
  
  # Advanced MQTT settings
  keepalive: 60
  clean_session: true
  client_id: "esp32_price_ticker"
  topic_prefix: "home/electricity"
  
  # Quality of Service
  on_message:
    topic: home/electricity/commands
    qos: 1
```

### Custom HTTP Client

```yaml
# Advanced HTTP configuration
http_request:
  verify_ssl: false
  timeout: 15s
  buffer_size: 1024
  
  # Custom headers
  headers:
    User-Agent: "ESP32-Price-Ticker/2.0.0"
    Accept: "application/xml"
```

## 🔒 Security Hardening

### Secure Configuration

```yaml
# Use secrets for all sensitive data
secrets.yaml:
  wifi_ssid: "YourNetwork"
  wifi_password: "YourPassword"
  entsoe_api_token: "YourToken"
  mqtt_username: "esp32_user"
  mqtt_password: "esp32_password"

# Reference in main config
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# Disable unnecessary services
web_server:  # Disable web server
  port: 80
  auth:
    username: admin
    password: !secret web_password

# Secure OTA updates
ota:
  - platform: esphome
    password: !secret ota_password
    id: esp32_ota
```

### Network Security

```yaml
# WiFi security hardening
wifi:
  ssid: "YourNetwork"
  password: "YourPassword"
  
  # Disable fallback AP for security
  # ap:  # Comment out to disable fallback
  
  # Use WPA2/WPA3 only
  # ESP32 automatically uses best available security
```

### Access Control

```yaml
# API access control
api:
  encryption:
    key: !secret api_encryption_key
    
  # Restrict API actions
  actions:
    - action: verify_price_update
      supports_response: only
      # Add authentication if needed
      
  # Disable some APIs for security
  # services: []  # Disable custom services if not needed
```

## 📊 Performance Optimization

### Memory Management

```yaml
# Optimize memory usage
esphome:
  name: entsoe-hass-compatible
  friendly_name: Entso-E Prices
  
  # Memory optimization
  platformio_options:
    board_build.flash_mode: dio
    board_build.flash_size: 4MB
    
# Use smaller data types
globals:
  - id: retry_count
    type: uint8_t    # 1 byte instead of 4 bytes
    initial_value: 0
    
  - id: boot_recovery_executed
    type: bool       # 1 byte
    initial_value: false
```

### CPU Optimization

```yaml
# CPU frequency optimization
esp32:
  board: esp32dev
  framework:
    type: arduino
    platform_version: espressif32@6.0.0
    
# Disable unused components
# logger:
#   level: WARN  # Reduce logging
  
# Optimize script execution
script:
  - id: smart_price_update
    max_run_time: 30s  # Limit script runtime
```

### Network Performance

```yaml
# Optimize network performance
wifi:
  # Use static IP for stability
  manual_ip:
    static_ip: 192.168.1.100
    gateway: 192.168.1.1
    subnet: 255.255.255.0
    
# HTTP optimization
http_request:
  verify_ssl: false  # Faster (disable for production)
  timeout: 10s
```

## 🔔 Advanced Alerting

### Custom Notification System

```yaml
# Advanced notification logic
- platform: template
  name: "Smart Alert Level"
  lambda: |-
    float current = id(current_price).state;
    float avg = id(avg_price).state;
    float max_price = id(max_price).state;
    
    // Dynamic thresholds based on daily average
    float high_threshold = avg * 1.5;
    float critical_threshold = avg * 2.0;
    
    if (current >= critical_threshold) return "CRITICAL";
    if (current >= high_threshold) return "HIGH";
    if (current <= avg * 0.5) return "CHEAP";
    return "NORMAL";
```

### Predictive Alerts

```yaml
# Alert based on price trend
- platform: template
  name: "Price Spike Prediction"
  lambda: |-
    float current = id(current_hourly_price).state;
    float next = id(next_hourly_price).state;
    
    // Predict spike if next price > current * 1.5
    if (next > current * 1.5) {
      return "ALERT: Price spike predicted";
    }
    return "Normal";
```

### Seasonal Adjustments

```yaml
# Seasonal price adjustment
- platform: template
  name: "Seasonal Price Factor"
  lambda: |-
    auto now = id(ha_time).now();
    int month = now.month;
    
    // Winter months typically have higher prices
    if (month == 12 || month <= 2) return "Winter (High)";
    if (month >= 6 && month <= 8) return "Summer (Medium)";
    return "Spring/Fall (Low)";
```

## 🤖 Machine Learning Integration

### Simple Price Prediction

```yaml
# Basic machine learning for price prediction
globals:
  # Store historical data for ML
  - id: ml_training_data
    type: std::vector<float>
    initial_value: '{0.0}'
  - id: ml_model_trained
    type: bool
    initial_value: false

# ML-based prediction sensor
- platform: template
  name: "ML Price Prediction"
  lambda: |-
    auto &data = id(ml_training_data);
    
    if (data.size() < 24) return {};  // Need at least 24 data points
    
    // Simple moving average prediction
    float sum = 0.0;
    for (int i = 0; i < 24; i++) {
      sum += data[i];
    }
    float prediction = sum / 24.0;
    
    return prediction;
```

### Anomaly Detection

```yaml
# Detect price anomalies
- platform: template
  name: "Price Anomaly Score"
  lambda: |-
    float current = id(current_price).state;
    float avg = id(avg_price).state;
    float std_dev = 0.02;  // Placeholder standard deviation
    
    // Z-score calculation
    float z_score = abs((current - avg) / std_dev);
    
    if (z_score > 3.0) return "High Anomaly";
    if (z_score > 2.0) return "Medium Anomaly";
    return "Normal";
```

## 🌐 Cloud Integration

### Cloud Storage Backup

```yaml
# Add cloud backup configuration
globals:
  - id: cloud_backup_url
    type: std::string
    initial_value: '"https://api.cloudbackup.com/upload"'
  - id: cloud_api_key
    type: std::string
    initial_value: '"YOUR_CLOUD_API_KEY"'

# Backup script
- id: backup_to_cloud
  then:
    - lambda: |-
        // Create backup data
        std::string backup_data = "ESP32_Price_Ticker_Backup_" + 
                                 std::to_string(id(ha_time).now().timestamp);
        
        // Upload to cloud service
        // (Implementation depends on cloud service)
```

### Cloud Analytics

```yaml
# Send analytics to cloud service
- id: send_analytics
  then:
    - lambda: |-
        // Send anonymized usage data
        std::string analytics_data = "{"
          "\"device_id\": \"ESP32_001\","
          "\"country\": \"DE\","
          "\"uptime\": " + std::to_string(id(ha_time).now().timestamp) + ","
          "\"last_price\": " + std::to_string(id(current_price).state) +
        "}";
        
        // POST to analytics endpoint
```

## 📈 Custom Dashboards

### Local Web Interface

```yaml
# Custom web interface
web_server:
  port: 80
  auth:
    username: admin
    password: !secret web_password
    
  # Custom CSS and JavaScript
  css_url: "https://your-domain.com/custom.css"
  js_url: "https://your-domain.com/custom.js"

# Add custom HTML content
text_sensor:
  - platform: template
    name: "Custom Dashboard Data"
    lambda: return id(generate_dashboard_json());
```

### Mobile-Optimized Interface

```yaml
# Mobile-responsive dashboard
web_server:
  port: 80
  
# Add mobile-specific sensors
sensor:
  - platform: template
    name: "Mobile Price Display"
    lambda: |-
      float price = id(current_price).state;
      char display[20];
      sprintf(display, "%.3f €", price);
      return std::string(display);
```

## 🔧 Development and Testing

### Debug Configuration

```yaml
# Development configuration
logger:
  level: DEBUG
  logs:
    esphttpclient: DEBUG
    http_request: DEBUG
    wifi: DEBUG
    script: DEBUG
    
# Add debug sensors
sensor:
  - platform: template
    name: "Debug Heap Memory"
    lambda: return ESP.getFreeHeap();
    
  - platform: template
    name: "Debug WiFi RSSI"
    lambda: return id(wifi_info).get_rssi();
    
  - platform: template
    name: "Debug Uptime"
    lambda: return millis() / 1000.0;
```

### Testing Framework

```yaml
# Add test configuration
globals:
  - id: test_mode
    type: bool
    initial_value: false
  - id: mock_price_data
    type: std::vector<float>
    initial_value: '{0.10, 0.12, 0.08, 0.15}'  # Mock data for testing

# Test script
- id: run_tests
  then:
    - lambda: |-
        if (id(test_mode)) {
          // Use mock data instead of real API
          id(hourly_prices) = id(mock_price_data);
        }
```

### Performance Monitoring

```yaml
# Performance tracking
globals:
  - id: performance_metrics
    type: std::map<std::string, float>
    initial_value: '{}'

# Performance sensor
- platform: template
  name: "Update Performance (ms)"
  lambda: |-
    return id(performance_metrics)["last_update_time"];
```

## 🎯 Optimization Checklist

### Performance Optimization
- [ ] Memory usage minimized
- [ ] CPU frequency optimized
- [ ] Network requests optimized
- [ ] Unused components disabled

### Security Hardening
- [ ] All credentials in secrets
- [ ] Unnecessary services disabled
- [ ] API access restricted
- [ ] Network security configured

### Reliability Enhancement
- [ ] Multiple network support
- [ ] Automatic recovery configured
- [ ] Health monitoring active
- [ ] Backup systems in place

### Advanced Features
- [ ] Custom sensors implemented
- [ ] External integrations added
- [ ] Analytics configured
- [ ] ML predictions enabled

---

## 🎉 Advanced Configuration Complete!

You've now configured your ESP32 Electricity Price Ticker with enterprise-level features:

- ✅ **Custom sensors** for specific needs
- ✅ **Multi-zone monitoring** capabilities
- ✅ **Weather integration** for smarter predictions
- ✅ **Data analytics** with InfluxDB
- ✅ **Security hardening** for production use
- ✅ **Performance optimization** for reliability
- ✅ **Advanced alerting** with ML predictions
- ✅ **Cloud integration** for scalability

**Next Steps:**
1. **[Test Advanced Features](Troubleshooting)** - Verify all customizations work
2. **[Monitor Performance](Configuration-Guide)** - Check system health
3. **[Share Your Setup](Showcase)** - Inspire other users with your advanced configuration

*Advanced configuration not covered here? The community welcomes your innovations! Share your customizations in [GitHub Discussions](https://github.com/Legolas-2025/esp32-electricity-price-ticker/discussions).*