# Slack User Groups Sync — Diagnostic Checklist

> **Purpose:** A systematic checklist to diagnose issues with the Slack User Groups synchronization system. Follow this step-by-step when the automation isn't working as expected.

---

## 🎯 How to Use This Checklist

1. **Work through sections in order** - don't skip ahead
2. **Check one box at a time** - verify each item before moving on
3. **Stop at the first failure** - that's likely your issue
4. **Record results** - note what you find for future reference
5. **Refer to Troubleshooting Guide** - for detailed fixes

**Estimated Time:** 10-15 minutes for complete diagnostic

---

## ✅ Phase 1: Basic Configuration (5 minutes)

### 1.1 Apps Script Exists

- [ ] Open Mandate Sheet in Google Sheets
- [ ] Go to **Extensions → Apps Script**
- [ ] Verify code is present (not an empty project)
- [ ] Note the project name: ___________________________

**If failed:** Code needs to be deployed. Get code from backup and paste it into Apps Script editor.

---

### 1.2 Script Properties Configured

- [ ] In Apps Script, click **Project Settings** (⚙️ gear icon)
- [ ] Scroll down to **"Script Properties"** section
- [ ] Verify these properties exist (check each):

| Property Name | Exists? | Has Value? | Notes |
|---------------|---------|------------|-------|
| `SLACK_USER_TOKEN` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | Starts with `xoxp-` |
| `SLACK_BOT_TOKEN` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | Starts with `xoxb-` |
| `SPREADSHEET_ID` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | Long alphanumeric string |
| `SHEET_NAME` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | Tab name from sheet |
| `LAST_RUN_TIME` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | Number (or `0`) |

- [ ] **All 5 properties exist with values**

**If failed:** Add missing properties. See Troubleshooting Guide Section 2.1.

---

### 1.3 Spreadsheet ID is Correct

- [ ] Open your Mandate Sheet
- [ ] Copy the URL from browser address bar
- [ ] Extract the SPREADSHEET_ID from URL:
  ```
  https://docs.google.com/spreadsheets/d/[SPREADSHEET_ID]/edit
  ```
  Extracted ID: ___________________________

- [ ] Compare to `SPREADSHEET_ID` in Script Properties
- [ ] **They match exactly**

**If failed:** Update Script Properties with correct ID.

---

### 1.4 Sheet Name is Correct

- [ ] Look at the bottom of your Mandate Sheet
- [ ] Note the tab name (e.g., "Sheet1", "Mandate Data", etc.)
  Actual tab name: ___________________________

- [ ] Compare to `SHEET_NAME` in Script Properties  
  Value in properties: ___________________________

- [ ] **They match exactly** (case-sensitive!)

**If failed:** Update Script Properties with correct sheet name.

---

## ✅ Phase 2: Data Structure (3 minutes)

### 2.1 Required Columns Exist

- [ ] Open Mandate Sheet
- [ ] Check Row 1 (headers)
- [ ] Verify these columns exist (check each):

| Required Column Name | Exists? | Exact Spelling? | Column Letter |
|---------------------|---------|-----------------|---------------|
| `Email (Org)` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | ____ |
| `Mandate (Status)` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | ____ |
| `Team (Current)` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | ____ |
| `Last Update` | ☐ Yes / ☐ No | ☐ Yes / ☐ No | ____ |

- [ ] **All 4 columns exist with exact spelling**

**If failed:** Rename columns or update script to match your column names.

---

### 2.2 Data is Present

- [ ] Check the Mandate Sheet has data rows (not just headers)
- [ ] Count rows with data: _____ rows

- [ ] Pick one row and verify it has:
  - [ ] Email address in "Email (Org)" column
  - [ ] Status value in "Mandate (Status)" column
  - [ ] Team name(s) in "Team (Current)" column
  - [ ] Date in "Last Update" column

- [ ] **At least one complete row exists**

**If failed:** Add test data or verify correct sheet is being referenced.

---

### 2.3 Active Users Exist

- [ ] Count how many users have status = "Active"
  Number of active users: _____

- [ ] Verify at least one user has:
  - Status: **NOT** "Completed", "Archived", or "To Verify"
  - Team (Current): Has team name(s), not blank
  - Last Update: Recent date

- [ ] **At least one user meets criteria**

**If failed:** Change user statuses to "Active" or add test active user.

---

## ✅ Phase 3: Slack Configuration (4 minutes)

### 3.1 Slack App Exists

- [ ] Go to **api.slack.com/apps**
- [ ] Log in with Slack admin account
- [ ] Verify an app exists for this automation
  App name: ___________________________

- [ ] **App exists and is installed to workspace**

**If failed:** Create Slack app. See Setup Guide.

---

### 3.2 Required Scopes are Configured

- [ ] In Slack app settings, go to **"OAuth & Permissions"**
- [ ] Check **"User Token Scopes"** section:

| Required Scope | Present? |
|---------------|----------|
| `usergroups:read` | ☐ Yes / ☐ No |
| `usergroups:write` | ☐ Yes / ☐ No |
| `users:read` | ☐ Yes / ☐ No |
| `users:read.email` | ☐ Yes / ☐ No |

- [ ] Check **"Bot Token Scopes"** section:

| Required Scope | Present? |
|---------------|----------|
| `chat:write` | ☐ Yes / ☐ No |

- [ ] **All 5 scopes are present**

**If failed:** Add missing scopes, then **reinstall app** (critical step!).

---

### 3.3 Tokens are Valid

- [ ] In Slack app → OAuth & Permissions
- [ ] Verify tokens are not showing as "Revoked"
- [ ] Copy **Bot User OAuth Token**
- [ ] Paste in Script Properties as `SLACK_BOT_TOKEN`
- [ ] Copy **User OAuth Token** (may need to scroll down)
- [ ] Paste in Script Properties as `SLACK_USER_TOKEN`

- [ ] **Tokens are active and correctly stored**

**If failed:** Reinstall app to get new tokens, update Script Properties.

---

### 3.4 Test Slack Connection

- [ ] In Apps Script, add this test function:
  ```javascript
  function testSlackConnection() {
    const testEmail = "YOUR_EMAIL@grey-box.ca"; // Replace with your actual email
    const userId = getUserIdByEmail(testEmail, SLACK_USER_TOKEN);
    Logger.log("Slack User ID: " + userId);
  }
  ```

- [ ] Replace `YOUR_EMAIL@grey-box.ca` with your actual Slack email
- [ ] Select `testSlackConnection` from function dropdown
- [ ] Click **Run**
- [ ] Check **Execution log** (View → Logs)
- [ ] **See your Slack user ID (like U01234ABCD)**

**If failed:** Check token validity and scopes. See Troubleshooting Guide Section 2.2-2.3.

---

## ✅ Phase 4: Execution & Triggers (3 minutes)

### 4.1 Script Authorization

- [ ] In Apps Script, select `runScript` from dropdown
- [ ] Click **Run** button
- [ ] If authorization dialog appears:
  - [ ] Click "Review Permissions"
  - [ ] Click "Advanced" → "Go to [Project] (unsafe)"
  - [ ] Click "Allow"

- [ ] **Script is authorized to run**

**If failed:** Complete authorization flow. See Troubleshooting Guide Section 1.3.

---

### 4.2 Manual Execution Works

- [ ] Run the script manually (Run button)
- [ ] Wait for completion (watch progress at bottom)
- [ ] Status shows: ☐ Completed successfully / ☐ Failed

**If completed:**
- [ ] Go to **View → Logs** (or Execution log)
- [ ] Review logs for errors or warnings
  - Number of teams found: _____
  - Number of users processed: _____

**If failed:** Note the error message and check Troubleshooting Guide Section 2.

---

### 4.3 Trigger is Configured

- [ ] In Apps Script, click **Triggers** icon (⏰ clock)
- [ ] Verify at least one trigger exists
- [ ] Check trigger configuration:
  - Function: ☐ `runScript`
  - Event source: ☐ Time-driven
  - Type: ☐ Hour timer / ☐ Day timer (note which)
  - Frequency: _____________________

- [ ] **Active trigger exists**

**If failed:** Create trigger. See Troubleshooting Guide Section 1.1.

---

### 4.4 Recent Automatic Execution

- [ ] Click **Executions** icon (looks like a list) in Apps Script
- [ ] Check when last execution occurred
  Last run: ___________________________
  Status: ☐ Completed / ☐ Failed

- [ ] **Execution occurred within expected timeframe**

**If failed:** Check trigger is active. Wait for next scheduled run.

---

## ✅ Phase 5: Results Verification (2 minutes)

### 5.1 Groups Created in Slack

- [ ] Open Slack workspace
- [ ] In any message box, type `@` to see user group suggestions
- [ ] Look for team groups from your Mandate Sheet
  Example groups found: ___________________________

- [ ] **At least one group appears**

**If failed:** Check execution logs. See Troubleshooting Guide Section 3.

---

### 5.2 Correct Members in Groups

- [ ] In Slack, type `@[groupname]` (replace with actual group)
- [ ] Click on the group mention to see members
- [ ] Compare members to Mandate Sheet "Team (Current)" column
- [ ] Verify people who should be in group are present

- [ ] **Members match expectations**

**If failed:** Check for email mismatches. See Troubleshooting Guide Section 4.

---

## 📊 Diagnostic Results Summary

### Overall Status

☐ **ALL CHECKS PASSED** - System is functioning correctly

☐ **SOME CHECKS FAILED** - Issues identified (list below)

### Issues Found

| Phase | Check # | Issue Description | Action Required |
|-------|---------|-------------------|-----------------|
| _____ | _____ | _________________ | _______________ |
| _____ | _____ | _________________ | _______________ |
| _____ | _____ | _________________ | _______________ |

---

## 🔧 Next Steps

### If All Checks Passed But Issues Persist

Review these additional scenarios:

1. **Last Run Time Issue**
   - Set `LAST_RUN_TIME` to `0` in Script Properties
   - Update "Last Update" column for users to current date
   - Run script manually

2. **Admin Groups Filtered**
   - Check if team names contain "admin"
   - These are intentionally skipped by design

3. **Performance Issues**
   - Check execution time in Executions log
   - If approaching 6 minutes, see Troubleshooting Section 5

### If Checks Failed

1. **Prioritize failures** - fix configuration issues first (Phase 1-3)
2. **Refer to Troubleshooting Guide** - use section numbers noted above
3. **Test after each fix** - don't fix multiple things at once
4. **Re-run this checklist** - after fixes to verify resolution

### If You Need Help

Gather this information before asking:
- [ ] Completed this checklist with results marked
- [ ] Screenshot of failed execution log
- [ ] Exact error message (copy-paste)
- [ ] When the issue started (date/time)

---

## 🧪 Test User Template

Use this template to create a test user for verification:

| Email (Org) | Mandate (Status) | Team (Current) | Last Update |
|-------------|------------------|----------------|-------------|
| your-email@grey-box.ca | Active | Test Team 2025 | [Today's Date] |

**Steps:**
1. Add this row to your Mandate Sheet
2. Run script manually
3. Check Slack for `@test-team-2025` group
4. Verify you are a member
5. Delete test row and group after successful test

---

## 📝 Diagnostic Log

**Date:** ___________________________  
**Performed By:** ___________________________  
**Reason for Diagnostic:** ___________________________  

**Summary of Findings:**

___________________________________________________________________________

___________________________________________________________________________

___________________________________________________________________________

**Actions Taken:**

___________________________________________________________________________

___________________________________________________________________________

___________________________________________________________________________

**Resolution Status:** ☐ Resolved / ☐ Partially Resolved / ☐ Escalated

**Follow-up Required:** ☐ Yes / ☐ No

**Notes:**

___________________________________________________________________________

___________________________________________________________________________

---

*Use this checklist whenever the Slack Groups Sync automation isn't working as expected. It provides a systematic approach to identifying and resolving issues quickly.*

*Last Updated: [Date]*  
*Maintained by: Grey-box IT Team*

