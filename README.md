# Grey-box Automation System Documentation

> Comprehensive documentation for Grey-box's automation systems connecting Google Sheets, Notion, and Slack.

[![Documentation](https://img.shields.io/badge/docs-complete-brightgreen.svg)](https://github.com/daxit99/grey-box-documentation)
[![Status](https://img.shields.io/badge/status-active-success.svg)](https://github.com/daxit99/grey-box-documentation)

---

## 📚 **What's Inside**

This repository contains complete documentation for four interconnected automation systems that eliminate manual work and keep your organization's data synchronized across platforms.

### **Automation Systems Documented**

1. **Onboarding Automation** - Google Form → Notion → Slack welcome messages
2. **Slack User Groups Sync** ⭐ - Mandate Sheet → Slack groups (auto-create & sync)
3. **Scrum Master Notifications** - Notion Team Directory → Slack DMs for completed teams
4. **Logging & Monitoring Utilities** - Shared infrastructure for all systems

---

## 🗂️ **Repository Structure**

```
grey-box-documentation/
│
├── Professional Documentation/          # Complete system documentation
│   ├── 00 - README.md                  # Navigation guide
│   ├── 01 - System Overview.md         # High-level architecture
│   ├── 02 - Onboarding Automation.md   # Form → Notion → Slack
│   ├── 03 - Slack User Groups Sync.md  # Team sync automation
│   ├── 04 - Scrum Master Notifications.md
│   └── 05 - Setup and Troubleshooting Guide.md
│
├── Notion Content/                      # Ready for Notion import
│   ├── README - Setup Instructions.md
│   ├── Teamspace Home - Technical Operations.md
│   ├── Slack Groups Sync - Troubleshooting Guide.md
│   └── Slack Groups Sync - Diagnostic Checklist.md
│
├── Code Backups/                        # Apps Script code versions
│   ├── Code Backup 2025-04-04.md
│   └── Code Backup 2025-03-12.md
│
└── Original Documentation/              # Historical reference
    ├── Adding users to groups in slack Documentation.md
    ├── Adding groups to slack from mandate sheet.md
    ├── Notify Scrum - Documentation.md
    └── (other legacy docs)
```

---

## 🚀 **Quick Start**

### **For New Team Members**

1. Start with [`Professional Documentation/00 - README.md`](Professional%20Documentation/00%20-%20README.md)
2. Read [`01 - System Overview.md`](Professional%20Documentation/01%20-%20System%20Overview.md) (15 minutes)
3. Dive into specific system documentation as needed

### **For Administrators**

1. Review system-specific documentation (02-04)
2. Follow [`05 - Setup and Troubleshooting Guide.md`](Professional%20Documentation/05%20-%20Setup%20and%20Troubleshooting%20Guide.md)
3. Use troubleshooting guides in `Notion Content/` when issues arise

### **For Developers**

1. Check `Code Backups/` for Apps Script implementations
2. Review `Original Documentation/` for technical specs
3. See `Professional Documentation/` for operational context

---

## 🎯 **Key Features**

✅ **Complete Coverage** - Every automation system fully documented  
✅ **Non-Technical Language** - Written for all skill levels  
✅ **Visual Flowcharts** - Clear process diagrams  
✅ **Step-by-Step Guides** - Setup, testing, and troubleshooting  
✅ **Real-World Scenarios** - Practical use cases  
✅ **Maintenance Schedules** - Keep systems running smoothly  
✅ **Emergency Procedures** - Quick fixes when things go wrong  

---

## 📖 **Documentation Highlights**

### **System Overview** ([View](Professional%20Documentation/01%20-%20System%20Overview.md))
High-level explanation of how all four systems work together, their benefits, and data flow diagrams.

### **Slack User Groups Sync** ([View](Professional%20Documentation/03%20-%20Slack%20User%20Groups%20Sync.md))
Our most active automation - reads team assignments from Google Sheets and automatically creates and maintains Slack user groups.

**Features:**
- Auto-creates groups for new teams
- Syncs members based on comma-separated team assignments
- Handles multiple team memberships per person
- Filters inactive users automatically
- Respects rate limits with retry logic

### **Troubleshooting Guides** ([View](Notion%20Content/))
Comprehensive problem-solving documentation:
- Common issues and solutions
- Diagnostic checklists (10-15 minutes to complete)
- Error message dictionary
- Emergency procedures

---

## 🛠️ **Technologies Used**

- **Google Apps Script** - Automation engine
- **Google Sheets** - Data source
- **Google Forms** - Data entry
- **Notion API** - Database management
- **Slack API** - Communication and group management

---

## 🔧 **Setup & Deployment**

### Prerequisites

- Google Workspace account with Apps Script access
- Notion workspace with admin permissions
- Slack workspace with admin permissions

### Quick Setup

See [`Professional Documentation/05 - Setup and Troubleshooting Guide.md`](Professional%20Documentation/05%20-%20Setup%20and%20Troubleshooting%20Guide.md) for complete setup instructions.

**TL;DR:**
1. Create Slack app with required scopes
2. Create Notion integration
3. Deploy Apps Script code
4. Configure Script Properties
5. Set up triggers
6. Test with dummy data

---

## 📋 **Common Issues**

| Issue | Solution | Documentation |
|-------|----------|---------------|
| Script not running | Check triggers | [Troubleshooting Guide](Notion%20Content/Slack%20Groups%20Sync%20-%20Troubleshooting%20Guide.md#section-1-script-not-running) |
| Groups not created | Verify Script Properties | [Diagnostic Checklist](Notion%20Content/Slack%20Groups%20Sync%20-%20Diagnostic%20Checklist.md#phase-1-basic-configuration) |
| Wrong members in groups | Check email matching | [Troubleshooting Guide](Notion%20Content/Slack%20Groups%20Sync%20-%20Troubleshooting%20Guide.md#section-4-groups-created-but-wrong-members-added) |
| Authentication errors | Rotate tokens | [Setup Guide](Professional%20Documentation/05%20-%20Setup%20and%20Troubleshooting%20Guide.md#authentication-and-permission-issues) |

---

## 👥 **Team & Contributions**

### Maintainers
- **Primary Admin:** IT Administration Team
- **Contributors:** Jean Carlos, Leon, and the WiL IT team

### Contributing
This documentation is actively maintained. To contribute:
1. Fork the repository
2. Make your changes
3. Submit a pull request with clear descriptions
4. Updates will be reviewed and merged by maintainers

---

## 📅 **Maintenance Schedule**

- **Weekly:** Review execution logs, spot-check group memberships
- **Monthly:** Test systems end-to-end, verify token validity
- **Quarterly:** Comprehensive audit, documentation updates
- **Annually:** Rotate security tokens, major system review

See [`Professional Documentation/05 - Setup and Troubleshooting Guide.md`](Professional%20Documentation/05%20-%20Setup%20and%20Troubleshooting%20Guide.md#maintenance-schedule) for detailed schedule.

---

## 🔐 **Security**

- All API tokens stored in Script Properties (never in code)
- Tokens rotated annually
- Access reviewed quarterly
- No sensitive data committed to repository

---

## 📞 **Support**

### Internal Support
- **Technical Issues:** Contact IT Administration Team
- **Process Questions:** Post in #tech-ops Slack channel
- **Urgent Issues:** See [Emergency Procedures](Notion%20Content/Slack%20Groups%20Sync%20-%20Troubleshooting%20Guide.md#emergency-procedures)

### External Resources
- [Google Apps Script Documentation](https://developers.google.com/apps-script)
- [Slack API Documentation](https://api.slack.com/docs)
- [Notion API Documentation](https://developers.notion.com/reference)

---

## 📊 **Success Metrics**

| Metric | Goal | Current Status |
|--------|------|----------------|
| Script Success Rate | >95% | ✅ Monitored |
| Time Saved Per Week | >10 hours | ✅ Achieved |
| Documentation Completeness | 100% | ✅ Complete |
| Issue Resolution Time | <24 hours | ✅ Target met |

---

## 🗺️ **Roadmap**

### Completed ✅
- ✅ Complete documentation for all 4 automation systems
- ✅ Troubleshooting guides and diagnostic checklists
- ✅ Setup and maintenance procedures
- ✅ Code backups and version history

### Planned 🚧
- 🚧 Video tutorials for common tasks
- 🚧 Automated offboarding workflow
- 🚧 Admin dashboard for monitoring
- 🚧 Advanced analytics and reporting

---

## 📝 **License**

This documentation is maintained by Grey-box for internal use. All rights reserved.

---

## 🎉 **Acknowledgments**

Special thanks to:
- **Jean Carlos** - Slack group sync implementation
- **Leon** - User management and retry logic
- **WiL IT Team** - Testing and feedback
- **Grey-box Community** - Ongoing support and improvements

---

## 📚 **Additional Resources**

- [Notion Teamspace Setup](Notion%20Content/README%20-%20Setup%20Instructions.md)
- [Original Project Documentation](Original%20Documentation/)
- [Code Implementation Details](Code%20Backups/)

---

**Last Updated:** October 2025  
**Version:** 1.0.0  
**Maintained By:** Grey-box IT Administration Team

---

## ⭐ **Star this repository** if you find it helpful!

**Questions or suggestions?** Open an issue or contact the IT team.

---

*This documentation represents months of development and refinement. It's designed to empower everyone at Grey-box to understand, maintain, and improve our automation systems.*

