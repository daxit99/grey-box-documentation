# Grey-box Automation System Documentation

Welcome to the complete documentation for Grey-box's automation systems. These documents explain how our Google Sheets, Notion, and Slack automation infrastructure works, written in clear language that non-technical team members can understand.

## What's Included

This documentation suite covers all four major automation systems that keep our organization running smoothly:

### 📄 Document Overview

**01 - System Overview**
Start here for a high-level understanding of the entire automation ecosystem. This document explains what problems we're solving, how the systems work together, and the benefits to the organization. Perfect for executives, new administrators, or anyone who wants the big picture.

**02 - Onboarding Automation**
Complete guide to the system that moves new team members from Google Forms into Notion databases and triggers Slack welcome messages. Includes detailed explanations of each component, setup instructions, common use cases, and troubleshooting.

**03 - Slack User Groups Sync**
Comprehensive documentation for the automation that creates and maintains Slack user groups based on team assignments in Google Sheets. Covers group creation, membership management, rate limiting, and group deactivation.

**04 - Scrum Master Notifications**
Full documentation for the system that monitors Notion for completed teams and automatically notifies Scrum Masters via Slack direct messages. Explains the notification workflow, persistence mechanisms, and closure processes.

**05 - Setup and Troubleshooting Guide**
Your go-to resource for configuring any automation system and resolving issues. Includes step-by-step setup instructions, common problems and solutions, testing best practices, and maintenance schedules.

## How to Use This Documentation

### If You're New to the System

1. **Start with "01 - System Overview"** to understand how everything fits together
2. **Read "05 - Setup and Troubleshooting Guide"** to learn common configuration steps
3. **Pick one automation** that interests you and read its dedicated document
4. **Try setting up a test environment** following the instructions

### If You're Setting Up an Automation

1. **Read the specific system's documentation** (02, 03, or 04)
2. **Review "05 - Setup and Troubleshooting Guide"** for detailed configuration steps
3. **Create a test environment** with dummy data
4. **Follow the setup checklist** step by step
5. **Test thoroughly** before connecting real organizational data

### If You're Troubleshooting an Issue

1. **Check the logs** (Apps Script Execution log and Slack logging channel)
2. **Search all documents** for keywords related to your issue
3. **Review the Troubleshooting Guide** for common problems
4. **Follow the systematic troubleshooting approach**
5. **Contact technical staff** if needed, with complete information

### If You're Maintaining the Systems

1. **Follow the maintenance schedule** in "05 - Setup and Troubleshooting Guide"
2. **Review system-specific maintenance sections** in documents 02, 03, and 04
3. **Keep documentation updated** as you make changes
4. **Document solutions** to new problems you encounter

## Key Concepts to Understand

### The Three Systems We Connect

**Google Sheets / Google Forms**
Where data enters and is processed. Forms collect information, sheets organize it, and Apps Script automates actions.

**Notion**
Our organizational knowledge base with structured databases. Stores people information, team structures, and project statuses.

**Slack**
Our communication platform. Used for welcome messages, notifications, team groups, and operational logging.

### The Automation Flow

```
Data Entry (Forms/Sheets)
         ↓
Google Apps Script (automation logic)
         ↓
    ┌────┴────┐
    ↓         ↓
  Notion    Slack
(storage) (communication)
```

### Important Principles

**Single Source of Truth**
Each piece of information has one authoritative source. The automation keeps everything synchronized.

**Automatic Error Recovery**
If external services are temporarily unavailable, the automations retry automatically with intelligent backoff.

**Complete Audit Trail**
Every action is logged both in Google's system logs and in Slack channels for transparency.

**Security First**
All authentication tokens are stored securely in Script Properties, never in the code itself.

**No Data Loss**
If an automation fails, it logs the error but doesn't delete or corrupt existing data.

## Quick Start Guide

### For Administrators

**First Time Setup:**
1. Ensure you have admin access to Google Workspace, Notion, and Slack
2. Read "01 - System Overview" to understand the ecosystem
3. Read "05 - Setup and Troubleshooting Guide" for configuration basics
4. Choose one automation to implement first (recommend starting with Onboarding)
5. Follow that system's setup instructions carefully
6. Test with dummy data before going live

**Regular Maintenance:**
- **Weekly:** Check Slack logging channels for any errors
- **Monthly:** Review execution logs and data quality
- **Quarterly:** Test all systems and update documentation
- **Annually:** Rotate security tokens and conduct major review

### For Users

**You Don't Need to Understand the Technical Details**

As a regular user, you interact with these systems without needing to know how they work:

- **Fill out onboarding forms** – information flows automatically to the right places
- **Use @mentions in Slack** – groups are kept up to date automatically
- **Receive notifications** – when you need to take action
- **Trust the data** – Notion and Slack stay synchronized automatically

If something seems wrong, just contact your administrator.

## System Requirements

### What You Need to Set Up Automations

**Accounts and Permissions:**
- Google Workspace account with Apps Script access
- Notion workspace with admin permissions
- Slack workspace with admin permissions

**Technical Comfort:**
- Ability to follow detailed instructions
- Comfort with copying/pasting code
- Understanding of how to find IDs in URLs
- Patience with multi-step configuration

**Not Required:**
- Programming experience
- Deep technical knowledge
- Understanding of API internals

### What Each Automation Needs

**All Automations Need:**
- Google Apps Script project
- Secure storage of API tokens
- Logging channel in Slack

**Onboarding Automation Needs:**
- Google Form for data entry
- Google Sheet for responses
- Notion People's Directory database
- Notion Team Directory database
- SlackBot for welcome messages

**Slack Groups Sync Needs:**
- Google Sheet with team assignments
- Slack user token with group management permissions
- Active Slack accounts for all users

**Scrum Master Notifications Need:**
- Notion Team Directory with Status property
- Notion People's Directory with email addresses
- Slack accounts for all Scrum Masters

## Getting Help

### Resources Included in This Documentation

- **Detailed troubleshooting sections** in each document
- **Common problems and solutions** in the Setup Guide
- **Step-by-step setup instructions** for every system
- **Best practices** for testing and maintenance

### When You Need Additional Help

**Check the Logs First:**
Most issues can be diagnosed by reading Apps Script execution logs or Slack logging channels. They tell you exactly what went wrong.

**Search the Documentation:**
Use your browser's find function (Ctrl+F or Cmd+F) to search all documents for keywords related to your issue.

**Contact Your IT Team:**
If you can't resolve the issue, contact your technical staff with:
- The specific error message (copy-paste it)
- Which automation is affected
- What you were trying to do
- What you've already tried

**External Communities:**
For technical questions about the platforms themselves:
- Google Apps Script Community
- Notion Developers Slack
- Slack API Community

## Document Maintenance

These documents should be treated as living documentation that evolves with the systems.

### When to Update

**Update Immediately When:**
- You change how an automation works
- You add new features or functionality
- You discover a new common issue and its solution
- Authentication endpoints or API methods change

**Review Periodically:**
- Quarterly: Check for outdated screenshots or instructions
- Annually: Comprehensive review of all documentation

### How to Update

1. Make changes directly in the documentation files
2. Include the date of changes at the bottom
3. Note the name of who made the changes
4. Communicate significant updates to all administrators

### Version History

**Version 1.0 - October 2025**
- Initial comprehensive documentation
- All four systems documented
- Setup and troubleshooting guide created
- Designed for non-technical readers

---

## Flowchart: Complete System Integration

Below is a simplified view of how all systems work together:

```
                    ┌─────────────────┐
                    │  Google Forms   │
                    │  (Data Entry)   │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Google Sheets   │
                    │  (Processing)   │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Apps Script    │
                    │  (Automation    │
                    │    Engine)      │
                    └────────┬────────┘
                             │
                ┌────────────┼────────────┐
                │            │            │
                ▼            ▼            ▼
         ┌──────────┐ ┌──────────┐ ┌──────────┐
         │  Notion  │ │  Slack   │ │  Slack   │
         │  (Store  │ │ (Groups) │ │(Messages)│
         │   Data)  │ │          │ │          │
         └──────────┘ └──────────┘ └──────────┘
               │            │            │
               └────────────┼────────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │   Users See:    │
                   │ • Updated DBs   │
                   │ • Right Groups  │
                   │ • Notifications │
                   └─────────────────┘
```

## Contact Information

**For Technical Questions:**
Contact Grey-box IT Administration Team

**For Process Questions:**
Contact Operations Team or HR Team (depending on the specific automation)

**For Urgent Issues:**
If an automation is causing problems, any administrator can disable it immediately:
1. Go to Apps Script → Triggers
2. Delete the problematic trigger
3. Notify the IT team
4. The issue will be resolved before re-enabling

---

*Thank you for taking the time to understand our automation systems. These tools save our team countless hours and ensure consistency across our organization. With proper setup and maintenance, they'll serve us reliably for years to come.*

**Last Updated:** October 2025  
**Documentation Prepared By:** Grey-box Technical Documentation Team  
**Next Review Date:** January 2026

