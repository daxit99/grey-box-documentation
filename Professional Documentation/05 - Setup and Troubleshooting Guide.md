# Grey-box Automation System — Setup & Troubleshooting Guide

## Introduction

This guide provides comprehensive setup instructions and troubleshooting solutions for all Grey-box automation systems. Whether you're setting up a new automation, maintaining existing systems, or resolving issues, this document will help you get everything working smoothly.

This guide is written for administrators who may not have deep technical backgrounds. Every step is explained clearly with context about why it matters.

## General Setup Requirements

Before setting up any automation, ensure you have the following prerequisites in place.

### Required Accounts and Access

**Google Workspace**
- Active Google Workspace account
- Permission to create and edit Google Sheets
- Access to Google Apps Script (Extensions → Apps Script in any Google Sheet)
- Understanding of how to create Google Forms (for onboarding automation)

**Notion**
- Admin access to your Notion workspace
- Permission to create integrations (Settings & Members → Integrations)
- Ability to create and modify databases
- Understanding of Notion's property types and relations

**Slack**
- Admin access to your Slack workspace
- Permission to create and install apps (via api.slack.com/apps)
- Ability to generate OAuth tokens
- Access to create channels for logging and notifications

### Technical Skills Needed

**For Initial Setup:**
- Comfortable copying and pasting code
- Ability to follow step-by-step instructions carefully
- Understanding of where to find URLs and IDs
- Patience with configuration (it's detailed but straightforward)

**For Maintenance:**
- Ability to read log files and identify error messages
- Basic understanding of when to update tokens and configurations
- Willingness to check documentation when issues arise

**For Troubleshooting:**
- Methodical approach to testing (change one thing at a time)
- Ability to search logs for specific keywords
- Understanding that most issues are configuration problems, not code bugs

### Recommended Approach

**Start Small**
Don't try to set up all four automation systems at once. Pick one that solves your most pressing problem and get it working perfectly before moving to the next.

**Use Test Data**
Create test databases, test sheets, and test Slack channels. Run your automations with dummy data first to ensure everything works before connecting real organizational data.

**Document As You Go**
Keep notes on every token you create, every ID you copy, and every decision you make. Future you (or your successor) will be grateful.

**Ask for Help**
If you get stuck, check the troubleshooting sections. If that doesn't help, look at the execution logs—they usually reveal the problem. Don't hesitate to reach out to other technical staff.

## Common Configuration Steps

Several setup steps are common across all automation systems. Let's cover these once in detail.

### Creating Google Apps Script Projects

Apps Script is where the automation code lives. Here's how to create a project:

**From a Google Sheet (for sheet-connected automations):**
1. Open your Google Sheet
2. Go to Extensions → Apps Script
3. This opens the Apps Script editor in a new tab
4. The project is automatically linked to your sheet
5. Delete the default `myFunction()` code
6. Paste in the automation code
7. Click the disk icon to save
8. Name the project something descriptive

**Standalone (for Notion-only automations):**
1. Go directly to script.google.com
2. Click "New Project"
3. The Apps Script editor opens
4. Follow steps 5-8 above

**Important Details:**
- Apps Script projects auto-save every few seconds, but manual saves are good practice
- Project names are for your reference only—they don't affect functionality
- You can have multiple script files in one project (use the + icon next to Files)

### Configuring Script Properties

Script Properties are where you store sensitive information like API tokens and database IDs. They're stored securely and separately from your code.

**How to Add Properties:**
1. In the Apps Script editor, click the gear icon (Project Settings)
2. Scroll down to "Script Properties"
3. Click "Add script property"
4. Enter the property name exactly as specified in the setup docs (case-sensitive!)
5. Enter the property value (usually a token or ID)
6. Click "Add script property"
7. Repeat for all required properties

**Best Practices:**
- Copy-paste tokens carefully—they're long and easy to typo
- Double-check property names—even small mistakes cause failures
- Don't include quotes around the values (the UI handles that)
- Keep a secure backup of your tokens in a password manager

**Common Properties:**

| Property Name | What It Is | Where to Get It |
|---------------|------------|-----------------|
| `SLACK_BOT_TOKEN` | Bot OAuth token | Slack app → OAuth & Permissions |
| `SLACK_USER_TOKEN` | User OAuth token | Slack app → OAuth & Permissions |
| `NOTION_API_KEY` | Integration token | Notion → Settings → Integrations |
| `SPREADSHEET_ID` | Sheet identifier | Google Sheet URL |
| `NOTION_TEAM_DB_ID` | Database identifier | Notion database URL |
| `LOGGING_CHANNEL_ID` | Slack channel ID | Right-click channel → View details |

### Creating Notion Integrations

Notion integrations are how Apps Script communicates with your Notion workspace.

**Step-by-Step:**
1. Open Notion in your browser
2. Go to Settings & Members (in the sidebar)
3. Click "Integrations" in the left menu
4. Click "Develop your own integrations"
5. Click "+ New integration"
6. Give it a clear name (e.g., "Onboarding Automation" or "Team Sync Bot")
7. Select the workspace where your databases live
8. Under "Capabilities," ensure "Read content" is enabled (and "Update content" if the automation writes to Notion)
9. Click "Submit"
10. Click "Show" next to "Internal Integration Token"
11. Click "Copy" to copy the token
12. Store this token immediately in your password manager and Apps Script properties

**Critical Next Step - Share Databases:**
Creating an integration doesn't automatically give it access to your databases. You must explicitly share each database:

1. Open the database you want the integration to access
2. Click the "..." menu in the top right of the database
3. Scroll down to "Connections"
4. Click "Add connections"
5. Find and select your integration from the list
6. Repeat for every database the automation needs to access

**Troubleshooting:**
- If the script says "database not found," you probably forgot to share the database
- Integrations can access only databases explicitly shared with them, not all databases in the workspace
- If you delete and recreate an integration, you'll get a new token—update Script Properties

### Creating Slack Apps and Tokens

Slack apps are how Apps Script sends messages and manages groups in Slack.

**Creating the App:**
1. Go to api.slack.com/apps in your browser
2. Click "Create New App"
3. Choose "From scratch" (not "From manifest")
4. Give the app a clear name (e.g., "User Group Sync" or "Scrum Notifier")
5. Select your Slack workspace from the dropdown
6. Click "Create App"

**Adding OAuth Scopes:**
Scopes define what your app is allowed to do. Different automations need different scopes:

1. In your app's settings page, find "OAuth & Permissions" in the left sidebar
2. Scroll down to the "Scopes" section
3. You'll see two types: "Bot Token Scopes" and "User Token Scopes"

**Bot Token Scopes** (for sending messages):
- `chat:write`: Allows the bot to post messages

**User Token Scopes** (for group management):
- `usergroups:read`: Read existing user groups
- `usergroups:write`: Create and update user groups
- `users:read`: Look up basic user information
- `users:read.email`: Look up users by email address

**Installing the App:**
1. After adding scopes, go to "Install App" in the left sidebar
2. Click "Install to Workspace"
3. Review the permissions the app is requesting
4. Click "Allow"
5. You'll be taken back to the app settings

**Getting Your Tokens:**
1. Go to "OAuth & Permissions"
2. At the top, you'll see two tokens:
   - **Bot User OAuth Token** (starts with `xoxb-`)
   - **User OAuth Token** (starts with `xoxp-`)
3. Click "Copy" for each token and store them immediately

**Important Security Notes:**
- Treat these tokens like passwords—they grant access to your Slack workspace
- Never commit tokens to version control systems (like GitHub)
- Rotate tokens periodically (annually is a good practice)
- If a token is compromised, revoke it immediately and generate a new one

### Finding Notion Database IDs

Every Notion database has a unique identifier. Here's how to find it:

**Method 1 - From the Database URL:**
1. Open the database as a full page in Notion (click the database title if it's inline)
2. Look at the browser's address bar
3. The URL looks like: `https://www.notion.so/workspace/DATABASE_ID?v=VIEW_ID`
4. The database ID is the long string of letters and numbers between the workspace name and the `?v=`
5. It's exactly 32 characters with no hyphens (though Notion may display it with hyphens for readability)

**Example:**
URL: `https://www.notion.so/grey-box/70779d3ee3cf467b9b86171acabc3321?v=abc123`
Database ID: `70779d3ee3cf467b9b86171acabc3321`

**Method 2 - Copy the Database Link:**
1. Click the "..." menu on the database
2. Select "Copy link"
3. Paste it somewhere to see the full URL
4. Extract the database ID as described above

**Common Mistakes:**
- Including the `?v=` and view ID (only copy the database ID part)
- Confusing the workspace name with the database ID
- Using the page ID of the page containing the database (instead of the database itself)

### Finding Slack Channel IDs

Slack channel IDs are needed for logging channels and notification destinations.

**How to Find a Channel ID:**
1. Open Slack in your browser or desktop app
2. Right-click on the channel name in the sidebar
3. Select "View channel details"
4. Scroll down in the "About" tab
5. At the bottom, you'll see "Channel ID"
6. Click to copy it (or manually copy the ID shown)

**What Channel IDs Look Like:**
- Start with the letter `C` (for public channels) or `G` (for private channels)
- Followed by 8-10 alphanumeric characters
- Example: `C01234ABCDE` or `G98765ZYXWV`

**Alternative Method:**
1. Open the channel in Slack
2. Look at the URL in your browser
3. The channel ID is at the end: `slack.com/archives/C01234ABCDE`

**Important:**
- You need the channel ID, not the channel name
- Channel names can be changed; IDs are permanent
- The bot must be a member of the channel to post to it (use `/invite @BotName`)

### Setting Up Trigger Schedules

Triggers tell Google Apps Script when to run your automation code automatically.

**Creating a Time-Based Trigger:**
1. In Apps Script, click the clock icon in the left sidebar (Triggers)
2. Click "+ Add Trigger" in the bottom right
3. Configure the trigger:
   - **Choose which function to run:** Select your main function (like `runScript` or `notifyScrumMasterOfCompletedMandates`)
   - **Choose which deployment should run:** Select "Head"
   - **Select event source:** Choose "Time-driven"
   - **Select type of time based trigger:** Choose how often it should run:
     - **Hour timer:** Runs every hour, every 2 hours, etc. Good for frequent checks.
     - **Day timer:** Runs once per day at a specified time range. Good for daily notifications.
     - **Week timer:** Runs once per week on a specific day and time. Good for weekly summaries.
     - **Month timer:** Runs once per month. Good for monthly cleanups.
   - **Select time of day** (for day timers): Choose a time range (e.g., 9am-10am)
4. Click "Save"

**Understanding Time Ranges:**
- Google Apps Script doesn't run at an exact time
- A "9am-10am" trigger runs sometime between 9 and 10 (Google chooses randomly within the hour)
- This is normal and prevents thousands of scripts from running at exactly 9:00:00

**Creating a Form Submit Trigger (for onboarding):**
1. In Apps Script connected to a form-linked sheet, go to Triggers
2. Click "+ Add Trigger"
3. Configure:
   - **Function:** Select your onFormSubmit function
   - **Event source:** Select "From spreadsheet"
   - **Event type:** Select "On form submit"
4. Click "Save"

**Managing Triggers:**
- You can have multiple triggers for one project
- To delete a trigger, go to Triggers and click the three dots → "Delete trigger"
- Check the "Executions" page (next to Triggers) to see when triggers have run

**Best Practices:**
- Start with less frequent triggers (daily) and increase frequency if needed
- Don't set triggers more frequently than necessary (it wastes Google resources)
- Use the execution history to see if your chosen frequency is appropriate
- Consider timezone—Apps Script uses your Google account's timezone setting

## System-Specific Setup Guides

For detailed setup instructions specific to each automation, refer to the individual system documentation. Here's a quick reference:

### Onboarding Automation
**Documentation:** See "Onboarding Automation" document

**Setup Summary:**
1. Create Google Form with onboarding fields
2. Link form to Google Sheet
3. Create Notion databases (People's Directory, Team Directory)
4. Create Notion integration and share databases
5. Create Apps Script project in the sheet
6. Configure Script Properties (Notion token, database IDs)
7. Set up form submit trigger

**First Test:**
Submit a test form response and verify it appears in Notion

### Slack User Groups Sync
**Documentation:** See "Slack User Groups Sync" document

**Setup Summary:**
1. Prepare Google Sheet with mandate data (Email, Status, Team columns)
2. Create Slack app with user group permissions
3. Create Apps Script project (can be standalone or sheet-attached)
4. Configure Script Properties (Slack tokens, sheet ID)
5. Set up time-based trigger

**First Test:**
Run the script manually with 2-3 test users and verify groups are created in Slack

### Scrum Master Notifications
**Documentation:** See "Scrum Master Notifications" document

**Setup Summary:**
1. Verify Notion databases have required structure (Team Directory with Status and Scrum Master)
2. Create Notion integration and share databases
3. Create Slack app with messaging permissions
4. Create standalone Apps Script project
5. Configure Script Properties (Notion token, Slack token, database IDs)
6. Set up daily trigger

**First Test:**
Mark a test team as "Done" in Notion and verify the Scrum Master receives a DM

## Common Issues and Solutions

This section covers problems that can occur across any of the automation systems.

### Authentication and Permission Issues

**Issue: "Exception: Authorization is required to perform that action"**

**What It Means:**
The Apps Script project hasn't been authorized to access Google services, Notion, or Slack.

**How to Fix:**
1. In Apps Script, click the "Run" button to manually execute the function
2. A dialog appears asking for authorization
3. Click "Review permissions"
4. Select your Google account
5. You may see a warning "This app isn't verified"—click "Advanced" then "Go to [Project Name] (unsafe)"
6. Review the permissions and click "Allow"
7. The script will now have permission to run

**Why This Happens:**
Google requires explicit user authorization for scripts that access external services or send emails. This is a security feature.

**Issue: "Exception: Invalid authentication credentials"**

**What It Means:**
The Notion or Slack token in your Script Properties is incorrect, expired, or has been revoked.

**How to Fix:**
1. Go to the service (Notion or Slack) and verify the token is still valid
2. Generate a new token if necessary
3. Update the Script Properties with the correct token
4. Run the script again

**Common Causes:**
- Typo when copying the token
- Accidentally copied extra spaces before or after the token
- Token was revoked by an admin
- Notion integration or Slack app was deleted

**Issue: "Missing required scopes"**

**What It Means:**
Your Slack app doesn't have the necessary permissions (scopes) to perform the requested action.

**How to Fix:**
1. Go to api.slack.com/apps and select your app
2. Go to "OAuth & Permissions"
3. Check the "Scopes" section against the required scopes in the setup documentation
4. Add any missing scopes
5. At the top of the page, you'll see a banner saying "Reinstall your app"
6. Click to reinstall the app (this updates the permissions)
7. Copy the new token (it may have changed)
8. Update Script Properties if the token changed

### Configuration Issues

**Issue: "Cannot find database" or "Database not found"**

**What It Means:**
The database ID is incorrect, or the Notion integration doesn't have access to the database.

**How to Fix:**
1. Verify the database ID in Script Properties matches the actual database ID from Notion's URL
2. Open the database in Notion
3. Click "..." → "Connections"
4. Verify your integration is listed
5. If not, click "Add connections" and select your integration
6. Run the script again

**Issue: "User not found" or "Cannot find user with email"**

**What It Means:**
The script is trying to look up a Slack user by email, but no user exists with that email address.

**How to Fix:**
1. Check the spelling of the email in your source data (Google Sheet or Notion)
2. In Slack, search for the person and check their profile to see their actual email
3. Update the source data to match exactly
4. Verify the person has an active Slack account
5. Check that the Slack app has `users:read.email` scope

**Issue: "Invalid channel ID"**

**What It Means:**
The channel ID in Script Properties is incorrect, or the bot doesn't have access to that channel.

**How to Fix:**
1. Verify the channel ID by right-clicking the channel in Slack → View details
2. Update Script Properties if the ID is wrong
3. Ensure the bot is a member of the channel: `/invite @BotName`
4. If it's a private channel, the bot must be explicitly invited

### Execution Issues

**Issue: Script runs but nothing happens**

**What It Means:**
The script executed without errors, but didn't find any data to process or the conditions weren't met.

**How to Fix:**
1. Check Apps Script logs (View → Logs or Execution log)
2. Look for messages indicating why nothing was processed:
   - "No users with Active status found"
   - "All teams already notified"
   - "No completed teams found"
3. Verify your source data meets the conditions (Active status, Done status, etc.)
4. Check the "Last Update" timestamp logic (the script may be skipping unchanged records)

**Issue: "Service invoked too many times in a short time"**

**What It Means:**
You've hit Google Apps Script's quota limits (too many executions or API calls in a short period).

**Quotas:**
- Script runtime: 6 minutes per execution (for free accounts)
- URL Fetch calls: 20,000 per day
- Script executions: 90 minutes of total runtime per day

**How to Fix:**
1. Reduce the frequency of your triggers
2. Optimize the script to process data in batches
3. Add delays between API calls if making many requests
4. For large datasets, consider upgrading to Google Workspace Enterprise (higher quotas)

**Issue: "Exceeded maximum execution time"**

**What It Means:**
The script ran for more than 6 minutes and was automatically stopped.

**How to Fix:**
1. Reduce the amount of data processed per run
2. Set up incremental processing (using "Last Update" timestamps)
3. Process data in batches—run more frequently with smaller batches
4. Add progress tracking so the script can resume where it left off
5. Optimize API calls (batch requests instead of individual calls)

### Data and Logic Issues

**Issue: Duplicate entries or notifications**

**What It Means:**
The script is processing the same data multiple times, creating duplicates.

**How to Fix:**
1. Check if the duplicate detection logic is working (like `notifiedCompletedTeamIds`)
2. Verify Script Properties are being saved correctly
3. Ensure only one trigger is configured (delete duplicate triggers)
4. Add or improve de-duplication logic in the script

**Issue: Wrong people added to groups**

**What It Means:**
The script is reading incorrect data from the source or the logic is misinterpreting the data.

**How to Fix:**
1. Review the source data (Google Sheet or Notion) for accuracy
2. Check for typos in team names or email addresses
3. Verify the script's filtering logic (status checks, team name matching)
4. Run the script manually and watch the logs to see what it's processing
5. Update the source data and run again

**Issue: Old data not being cleaned up**

**What It Means:**
The script adds people to groups but doesn't remove people who've left or changed teams.

**How to Fix:**
This is usually intentional (the scripts don't remove people to avoid accidents). To clean up:
1. Use the group deactivation function (for Slack groups sync)
2. Manually review and remove old members periodically
3. Consider implementing a cleanup script that runs less frequently
4. Update source data status to "Archived" or "Completed" to exclude people from processing

### Logging and Monitoring Issues

**Issue: No logs appearing in Slack channel**

**What It Means:**
The logging function isn't able to post to the designated Slack channel.

**How to Fix:**
1. Verify `LOGGING_CHANNEL_ID` in Script Properties is correct
2. Ensure the bot is a member of the channel: `/invite @BotName`
3. Check that the bot token has `chat:write` scope
4. Test by manually calling `logToSlack("Test message")` in Apps Script
5. Check Apps Script logs to see if there's an error when trying to log

**Issue: Too many log messages**

**What It Means:**
The script is logging excessively, cluttering the Slack channel.

**How to Fix:**
1. Adjust the logging level in the script (log only warnings and errors, not every info message)
2. Use the Apps Script Logger for detailed logs and Slack only for important events
3. Create separate log levels (info, warning, error, critical)
4. Configure which levels go to Slack vs. script logs only

## Testing Best Practices

Before running any automation in production, follow these testing guidelines.

### Create a Test Environment

**For Notion:**
- Create duplicate databases with "_TEST" in the name
- Populate with fictional data (don't use real people initially)
- Share these test databases with your integration

**For Slack:**
- Create test channels with "_test" suffix
- Use your own account for testing (you'll receive the messages)
- Create test user groups (they can be deleted easily after testing)

**For Google Sheets:**
- Duplicate your production sheet and add "_TEST" to the name
- Use the test sheet for initial script development
- Update Script Properties to point to test IDs

### Testing Checklist

Before going live, verify:

**Configuration:**
- [ ] All Script Properties are set correctly
- [ ] All tokens are valid and have required scopes
- [ ] All database IDs are correct
- [ ] All channel IDs are correct
- [ ] The trigger is configured with appropriate frequency

**Functionality:**
- [ ] Script runs without errors in manual execution
- [ ] Script processes test data correctly
- [ ] Expected actions occur in the target systems (Notion, Slack)
- [ ] Logs appear in both Apps Script and Slack
- [ ] Error handling works (test with intentionally bad data)

**Edge Cases:**
- [ ] Test with empty data (no users, no teams, etc.)
- [ ] Test with invalid emails
- [ ] Test with missing required fields
- [ ] Test with very large datasets (if applicable)
- [ ] Test with special characters in names and emails

**Duplicate Prevention:**
- [ ] Run the script twice with the same data—second run should skip duplicates
- [ ] Verify persistence mechanisms are working (Script Properties)

**Rollback Plan:**
- [ ] Know how to disable the trigger quickly if something goes wrong
- [ ] Keep a backup of Script Properties
- [ ] Know how to manually undo changes (delete created groups, etc.)

### Monitoring After Launch

After going live, monitor closely for the first week:

**Daily Checks:**
- Review the Slack logging channel
- Check Apps Script execution history for failures
- Spot-check that data is flowing correctly
- Ask users if they're receiving expected notifications

**Weekly Reviews:**
- Analyze execution logs for patterns
- Check for any recurring errors or warnings
- Verify data accuracy in destination systems
- Collect feedback from users

**Adjustments:**
- Fine-tune trigger frequency based on actual data volume
- Adjust logging levels if too verbose or not verbose enough
- Optimize script performance if runs are slow
- Update documentation based on real-world experience

## Maintenance Schedule

To keep all automation systems running smoothly, follow this maintenance schedule.

### Daily (Automated)

These happen automatically if you've set up logging:

- Slack logging channel captures operational events
- Apps Script records execution history
- Errors are logged immediately when they occur

### Weekly (5-10 minutes)

**Review Logs:**
- Scan the Slack logging channel for error or warning messages
- Check Apps Script execution history—verify all runs succeeded
- Investigate any unusual patterns

**Spot Check:**
- Verify 2-3 recent entries to ensure data is flowing correctly
- Check that Slack groups are up to date
- Verify notifications are being sent

### Monthly (30 minutes - 1 hour)

**Data Quality:**
- Review source data (Google Sheets, Notion) for inconsistencies
- Check for duplicate or outdated entries
- Verify all active users have valid email addresses

**Configuration:**
- Verify all tokens are still valid (they should be, but check periodically)
- Review Script Properties to ensure nothing has been accidentally changed
- Check that all integrations are still connected to databases

**Performance:**
- Review execution times—are scripts taking longer than before?
- Check quota usage in Apps Script dashboard
- Look for opportunities to optimize

**User Feedback:**
- Ask Scrum Masters if they're receiving notifications appropriately
- Check with team leads about Slack group accuracy
- Address any confusion or issues raised by users

### Quarterly (2-3 hours)

**Comprehensive Testing:**
- Run each automation with test data to ensure full functionality
- Test error handling by intentionally providing bad data
- Verify all edge cases still work

**Code Review:**
- Review the automation scripts for any needed improvements
- Check if organizational processes have changed (requiring script updates)
- Look for opportunities to add new features or automations

**Cleanup:**
- Archive old Slack groups that are no longer needed
- Clean up test data from development
- Purge old notification records from Script Properties (if they're taking up space)

**Documentation:**
- Update documentation to reflect any changes made
- Record any new issues discovered and their solutions
- Update contact information if administrators have changed

### Annually (Half day)

**Security Refresh:**
- Rotate all Notion integration tokens
- Rotate all Slack app tokens
- Review and update all Script Properties
- Audit who has access to edit the Apps Scripts

**Major Review:**
- Evaluate if current automations meet organizational needs
- Consider new automations that would add value
- Review all documentation for accuracy and completeness
- Train any new administrators on the systems

**Strategic Planning:**
- Discuss with leadership if organizational changes will affect automations
- Plan for any major updates or migrations
- Budget for any needed infrastructure changes
- Document lessons learned over the past year

## Getting Help

When you encounter an issue not covered in this guide:

### Step 1: Check the Logs

**Apps Script Execution Log:**
1. In Apps Script, click "Executions" (left sidebar)
2. Find the most recent execution
3. Click on it to see detailed logs
4. Read from top to bottom to understand what happened
5. Look for the first error message—that's usually the root cause

**Slack Logging Channel:**
1. Open the designated logging channel
2. Look for messages around the time the issue occurred
3. Error messages here are usually higher-level summaries

### Step 2: Search This Documentation

Use your browser's search function (Ctrl+F or Cmd+F) to search all documentation for keywords related to your issue:

- Error message text (even partial)
- Function names mentioned in errors
- Concepts related to your problem (e.g., "duplicate", "authentication", "rate limit")

### Step 3: Systematic Troubleshooting

**Isolate the Problem:**
- Is it all executions or just one?
- Does it happen with all data or just specific entries?
- Did it start happening recently or has it never worked?

**Test Components Individually:**
- Can you successfully call the Notion API directly? (Test with manual API call)
- Can you look up a test user in Slack? (Test with known good email)
- Is the source data valid? (Check for typos, empty fields)

**Change One Thing at a Time:**
- Fix one potential issue and test again
- Don't change multiple things before testing
- Document what you changed in case you need to revert

### Step 4: Consult the Community

**Google Apps Script Community:**
- Stack Overflow (tag: google-apps-script)
- Google Apps Script Community (support.google.com/apps-script)

**Notion API Community:**
- Notion Developers Community on Slack
- Notion API Documentation and Examples

**Slack API Community:**
- Slack API Community on Slack
- Slack API Documentation

**What to Include When Asking for Help:**
- Exact error message (copy-paste, not paraphrased)
- Relevant code snippet (if you modified the script)
- What you've already tried
- Sanitized log output (remove sensitive tokens/IDs)
- Description of expected vs. actual behavior

### Step 5: Contact Internal Technical Staff

If the issue is specific to your organization's setup:

- Contact your IT or technical team
- Provide documentation of the issue and your troubleshooting steps
- Share access to the Apps Script project (if appropriate)
- Explain the business impact so they can prioritize appropriately

## Appendix: Quick Reference

### Critical IDs and Where to Find Them

| What You Need | Where to Find It |
|---------------|------------------|
| Notion Database ID | Database URL (32-character string before `?v=`) |
| Notion Integration Token | Notion → Settings → Integrations → Your integration → Show token |
| Google Sheet ID | Sheet URL (string between `/d/` and `/edit`) |
| Slack Channel ID | Right-click channel → View details → scroll down |
| Slack Bot Token | api.slack.com/apps → Your app → OAuth & Permissions → Bot User OAuth Token |
| Slack User Token | api.slack.com/apps → Your app → OAuth & Permissions → User OAuth Token |

### Required Slack Scopes by Automation

**Onboarding Automation:**
- Bot: `chat:write`

**Slack Groups Sync:**
- Bot: `chat:write`
- User: `usergroups:read`, `usergroups:write`, `users:read`, `users:read.email`

**Scrum Master Notifications:**
- Bot: `chat:write`, `users:read.email`

**Logging Utilities:**
- Bot: `chat:write`

### Common Script Property Names

- `SLACK_BOT_TOKEN`
- `SLACK_USER_TOKEN`
- `NOTION_API_KEY`
- `SPREADSHEET_ID`
- `SHEET_NAME`
- `NOTION_TEAM_DB_ID`
- `NOTION_PEOPLE_DB_ID`
- `LOGGING_CHANNEL_ID`
- `LAST_RUN_TIME`
- `notifiedCompletedTeamIds`

### Useful Apps Script Functions

**Manual Testing:**
```javascript
// Test Slack user lookup
function testSlackLookup() {
  const email = "test@grey-box.ca";
  const userId = getUserIdByEmail(email, SLACK_BOT_TOKEN);
  Logger.log("User ID: " + userId);
}

// Test Notion database query
function testNotionQuery() {
  // Add test code here based on your specific automation
  Logger.log("Test results");
}

// Test logging
function testLogging() {
  logToSlack("This is a test message from Apps Script");
}
```

### Emergency Procedures

**If Something Goes Very Wrong:**

1. **Disable the trigger immediately:**
   - Apps Script → Triggers → Click three dots → Delete trigger

2. **Assess the damage:**
   - Check what the script did (review logs)
   - Identify what data or groups were affected

3. **Manual cleanup (if needed):**
   - Remove accidentally created Slack groups
   - Delete duplicate Notion entries
   - Correct data in source systems

4. **Fix the root cause:**
   - Correct the configuration or code issue
   - Test thoroughly with test data

5. **Re-enable carefully:**
   - Create the trigger again
   - Monitor the first few executions closely

6. **Document the incident:**
   - Record what went wrong
   - Document the fix
   - Update documentation or add warnings

---

*This guide covers setup and troubleshooting for all Grey-box automation systems. For detailed information about specific automations, refer to their individual documentation.*

*Last Updated: October 2025*
*Maintained by: Grey-box IT Administration Team*

