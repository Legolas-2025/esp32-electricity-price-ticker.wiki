# Contributing Guidelines - ESP32 Electricity Price Ticker

Thank you for your interest in contributing to the ESP32 Electricity Price Ticker project! This guide will help you get started with contributing to our community-driven project.

## 🎯 Ways to Contribute

### **Code Contributions**
- 🐛 **Bug fixes** - Fix issues in the main YAML configuration
- ✨ **New features** - Add new functionality or sensors
- 🔧 **Improvements** - Enhance existing features
- 📝 **Documentation** - Improve guides and examples
- 🌍 **Translations** - Help with multi-language support

### **Non-Code Contributions**
- 🐛 **Bug reports** - Report issues you discover
- 💡 **Feature requests** - Suggest new ideas
- 🖼️ **Showcase** - Share your projects and setups
- 📚 **Testing** - Test new features and report feedback
- 🗣️ **Community support** - Help other users in discussions

## 🚀 Getting Started

### 1. Fork the Repository
1. Visit: https://github.com/Legolas-2025/esp32-electricity-price-ticker
2. Click **"Fork"** button (top right)
3. Clone your fork locally:
```bash
git clone https://github.com/YOUR_USERNAME/esp32-electricity-price-ticker.git
cd esp32-electricity-price-ticker
```

### 2. Set Up Development Environment
```bash
# Add upstream remote
git remote add upstream https://github.com/Legolas-2025/esp32-electricity-price-ticker.git

# Create feature branch
git checkout -b feature/your-feature-name
```

### 3. Make Your Changes
- Follow our coding standards (see below)
- Test your changes thoroughly
- Add documentation if needed
- Update relevant Wiki pages

## 📋 Coding Standards

### YAML Configuration Standards

**File Structure:**
```yaml
esphome:
  name: entsoe-hass-compatible
  friendly_name: Entso-E Prices
  
  # Version comment
  # Version X.X.X - Description of changes
  # Requires ESPHome Y.Y.Y+ for feature
```

**Indentation:** Use 2 spaces (no tabs)

**Comments:**
- Use descriptive comments for complex logic
- Add version comments for major changes
- Document configuration parameters

**Global Variables:**
```yaml
# GOOD: Descriptive global variable
- id: max_retries
  type: int
  initial_value: '3'
  description: "Maximum retry attempts for price updates"

# AVOID: Unclear naming
- id: retries
  type: int  
  initial_value: '3'
```

**Sensor Naming:**
- Use descriptive names: `Current Electricity Price` not `Price1`
- Include units: `Price (€/kWh)` 
- Follow Home Assistant naming conventions
- Use consistent naming patterns

### Documentation Standards

**README Updates:**
- Keep features section current
- Update installation requirements
- Add new sensor documentation
- Include breaking changes

**Wiki Updates:**
- Add new guides for new features
- Update troubleshooting for new issues
- Maintain FAQ accuracy
- Keep country codes current

**Code Comments:**
```yaml
# GOOD: Clear, helpful comment
// Calculate daily average price from 15-minute intervals
float daily_avg = total_sum / valid_price_count;

# AVOID: Redundant comment  
// Calculate average
float avg = sum / count;
```

## 🐛 Reporting Issues

### Before Reporting
1. **Check existing issues** - Someone may have reported it already
2. **Search the Wiki** - Solution might be documented
3. **Test latest version** - Issue might be already fixed

### Issue Templates

**Bug Report Template:**
```markdown
## Bug Description
Clear description of the issue.

## Steps to Reproduce
1. First step
2. Second step
3. See error

## Expected Behavior
What should happen.

## Actual Behavior  
What actually happens.

## Environment
- ESP32 Model: [e.g., ESP32-WROOM-32]
- ESPHome Version: [e.g., 2025.12.0]
- Home Assistant Version: [e.g., 2024.12]
- Country/Region: [e.g., Germany]
- ENTSO-E API Token: [confirmed working/not applicable]

## Logs
```
Paste relevant ESPHome logs here (remove sensitive data)
```

## Additional Context
Any other relevant information.
```

**Feature Request Template:**
```markdown
## Feature Description
Clear description of the proposed feature.

## Use Case
Why is this feature needed? What problem does it solve?

## Proposed Solution
How should this feature work?

## Alternative Solutions
Any alternative approaches considered?

## Additional Context
Screenshots, mockups, or other helpful information.
```

## 💡 Feature Requests

### What Makes a Good Feature Request?
- **Clear problem statement** - What issue does it solve?
- **Specific use case** - How would you use it?
- **Alternative consideration** - Have you thought of other approaches?
- **Community benefit** - Would others find this useful?

### Feature Request Process
1. **Search existing requests** - See if your idea is already requested
2. **Check documentation** - Feature might already exist
3. **Open detailed request** - Use the feature request template
4. **Engage with community** - Discuss implementation approaches
5. **Wait for maintainer feedback** - We'll review and prioritize

## 🔧 Pull Request Process

### Before Submitting
1. **Test thoroughly** - Ensure your changes work correctly
2. **Update documentation** - README, Wiki, comments
3. **Run lint checks** - Verify YAML syntax
4. **Check compatibility** - Test with ESPHome 2025.12.0+

### Pull Request Template
```markdown
## Description
Brief description of changes.

## Type of Change
- [ ] Bug fix (non-breaking change)
- [ ] New feature (non-breaking change)
- [ ] Breaking change (fix/feature that causes existing functionality to not work)
- [ ] Documentation update

## Testing
- [ ] I have tested this change on my ESP32 device
- [ ] I have verified the changes work correctly
- [ ] I have tested backward compatibility

## Checklist
- [ ] My code follows the project's coding standards
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in complex areas
- [ ] I have made corresponding changes to documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix works or my feature works
- [ ] New and existing unit tests pass locally with my changes

## Additional Notes
Any additional information for reviewers.
```

### Review Process
1. **Automated checks** - YAML syntax, basic validation
2. **Maintainer review** - Code quality, feature appropriateness
3. **Community testing** - Beta testing period
4. **Documentation update** - Wiki and README updates
5. **Release planning** - Schedule for next release

## 🌍 Localization & Internationalization

### Supported Languages
Currently English only, but we welcome translations!

### Translation Process
1. **Choose a language** - Check if translation already started
2. **Create translation branch** - `feature/translation-LANGUAGE`
3. **Translate documentation** - README, Wiki pages
4. **Test accuracy** - Native speaker review
5. **Submit PR** - Include translation files

### Areas Needing Translation
- README.md
- Wiki pages (all)
- Error messages in code
- Documentation comments
- Example configurations

## 📊 Community Guidelines

### Code of Conduct
- **Be respectful** - Treat all community members with respect
- **Be constructive** - Provide helpful feedback and suggestions
- **Be patient** - Help new contributors learn
- **Be inclusive** - Welcome people of all backgrounds
- **Be professional** - Keep discussions technical and productive

### Communication Channels
- **GitHub Issues** - Bug reports and feature requests
- **GitHub Discussions** - General questions and community chat
- **Pull Request Reviews** - Code discussions and feedback
- **Wiki Contributions** - Documentation improvements

### Best Practices
- **Search first** - Check existing issues before creating new ones
- **Be specific** - Provide detailed information in reports
- **Stay on topic** - Keep discussions focused on the project
- **Help others** - Assist new users and contributors
- **Give credit** - Acknowledge others' contributions

## 🏷️ Release Process

### Version Numbering
We follow [Semantic Versioning](https://semver.org/):
- **MAJOR.MINOR.PATCH** (e.g., 2.1.3)
- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

### Release Checklist
- [ ] All tests passing
- [ ] Documentation updated
- [ ] Wiki pages updated
- [ ] Version numbers updated
- [ ] CHANGELOG.md updated
- [ ] Release notes prepared
- [ ] Community notified

## 🎯 Areas Needing Help

### High Priority
- **Testing** - Test new features and report issues
- **Documentation** - Improve guides and examples
- **Bug fixes** - Fix reported issues
- **User support** - Help in GitHub Discussions

### Medium Priority
- **New features** - Implement requested functionality
- **Performance** - Optimize code and memory usage
- **Compatibility** - Ensure works with latest ESPHome
- **Translations** - Add support for other languages

### Long-term Goals
- **Multi-zone support** - Monitor multiple countries
- **Weather integration** - Correlate with weather data
- **Machine learning** - Price prediction algorithms
- **Mobile app** - Native mobile interface

## 📝 Contribution Recognition

### How We Acknowledge Contributors
- **GitHub contributors** - Listed in repository contributors
- **Release notes** - Major contributions mentioned
- **Wiki credits** - Documentation contributors recognized
- **Community highlights** - Showcase outstanding contributions

### Ways to Get Recognition
- **Significant code contributions** - Listed in releases
- **Documentation improvements** - Wiki credits
- **Community support** - Mentioned in discussions
- **Bug reports** - Issue attribution
- **Feature testing** - Beta tester credits

## 🆘 Getting Help

### For Contributors
- **Technical questions** - Open issue with "question" label
- **Development help** - Use GitHub Discussions
- **Code review** - Tag maintainers in PRs
- **Documentation** - Ask in discussions or issues

### For New Contributors
- **Good first issues** - Labeled with "good first issue"
- **Documentation tasks** - Easier starting points
- **Translation projects** - Multi-language support
- **Testing assistance** - Help test new features

## 🎉 Thank You!

Every contribution, no matter how small, helps make this project better for the entire community. Whether you're fixing a typo, reporting a bug, or implementing a major feature, your effort is valued and appreciated.

### Contributors Hall of Fame
Contributors who have made significant impact:
- **Feature developers** - New functionality creators
- **Documentation writers** - Guide and tutorial creators
- **Bug reporters** - Issue discoverers and reporters
- **Community helpers** - User support providers
- **Tester** - Quality assurance contributors

---

## 📚 Resources

### Development Tools
- **ESPHome Documentation**: https://esphome.io/
- **YAML Linter**: https://www.yamllint.com/
- **GitHub Desktop**: https://desktop.github.com/
- **VS Code ESPHome Extension**: Available in VS Code marketplace

### Community Resources
- **ESPHome Discord**: https://discord.gg/esphome
- **Home Assistant Community**: https://community.home-assistant.io/
- **ENTSO-E API Docs**: https://transparency.entsoe.eu/documents/rest-documents/

---

**Ready to contribute?** Start with our [good first issues](https://github.com/Legolas-2025/esp32-electricity-price-ticker/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or check our [discussions](https://github.com/Legolas-2025/esp32-electricity-price-ticker/discussions) for current community needs!

*Questions about contributing? Open a discussion or issue - we're here to help!*