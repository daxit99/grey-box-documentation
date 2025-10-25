# Slack User Groups Sync — Troubleshooting Guide

> **Purpose:** This guide helps you diagnose and fix issues with the Slack User Groups synchronization automation that reads team assignments from the Mandate Sheet and creates/updates Slack user groups accordingly.

---

## 🎯 Quick Status Check

Before diving into detailed troubleshooting, quickly verify the current state of the system.

### ✅ System Health Checklist (2 minutes)

| Check | How to Verify | Expected Result | ✓ |
|-------|---------------|-----------------|---|
| **Script exists** | Open Mandate Sheet → Extensions → Apps Script | Code is present (not empty) | ☐ |
| **Trigger is active** | Apps Script → Triggers (⏰ icon) | At least one trigger listed | ☐ |
| **Recent execution** | Apps Script → Executions | Runs within expected timeframe | ☐ |
| **No critical errors** | Check latest execution log | Status shows "Completed" | ☐ |
| **Groups exist in Slack** | Search @ in Slack | See team groups like @wil-it-vanier | ☐ |
| **Script Properties set** | Apps Script → Project Settings → Script Properties | All 4-5 properties present | ☐ |

**If all boxes are checked:** System is likely working. Issues may be data-related.  
**If any box is unchecked:** Follow the relevant troubleshooting section below.

---

## 🔍 Diagnostic Decision Tree

Follow this flowchart to identify your issue:

```
START: Is the script running at all?
│
├─ NO → Go to Section 1: Script Not Running
│
└─ YES → Does it complete without errors?
    │
    ├─ NO → Go to Section 2: Script Errors
    │
    └─ YES → Are groups being created in Slack?
        │
        ├─ NO → Go to Section 3: Groups Not Created
        │
        └─ YES → Are the right people being added?
            │
            ├─ NO → Go to Section 4: Wrong Members
            │
            └─ YES → System is working!
                     Check Section 5: Performance Issues (if slow)
```

---

## 1️⃣ Section 1: Script Not Running

**Symptom:** No executions appear in Apps Script → Executions, or last execution was days/weeks ago.

### Problem 1.1: No Trigger Configured

**Check:**
```
Apps Script → Triggers (⏰ icon on left sidebar)
Is the list empty?
```

**Cause:** The automation schedule was never set up or was deleted.

**Fix:**
1. Click "Add Trigger" (bottom right)
2. Configure:
   - **Function to run:** `runScript`
   - **Deployment:** Head
   - **Event source:** Time-driven
   - **Type of time based trigger:** Hour timer
   - **Hour interval:** Every hour (or your preference)
3. Click "Save"

**Verification:** Trigger now appears in the list. Wait for the next scheduled run and check Executions.

---

### Problem 1.2: Trigger is Disabled

**Check:**
```
In the Triggers list, is there a trigger but it looks grayed out or has a "disabled" status?
```

**Cause:** Trigger was manually disabled or disabled due to repeated failures.

**Fix:**
1. Delete the disabled trigger (three dots → Delete trigger)
2. Create a new trigger (follow steps in 1.1)

**Note:** If the trigger was auto-disabled due to failures, fix the underlying error first (see Section 2) before creating a new trigger.

---

### Problem 1.3: Authorization Required

**Check:**
```
Try running the script manually:
Apps Script → Select "runScript" from dropdown → Click "Run"
Does a dialog appear asking for authorization?
```

**Cause:** Script hasn't been authorized to access Google services or external APIs.

**Fix:**
1. Click "Review Permissions"
2. Select your Google account
3. You may see "This app isn't verified" → Click "Advanced" → "Go to [Project Name] (unsafe)"
4. Review permissions and click "Allow"
5. Script will now execute

**Verification:** Manual run completes. Check Execution log for results.

---

## 2️⃣ Section 2: Script Errors During Execution

**Symptom:** Executions appear in the log, but status shows "Failed" with error messages.

### Problem 2.1: Missing or Invalid Script Properties

**Error Messages You Might See:**
- "Cannot read property 'getProperty' of null"
- "SLACK_USER_TOKEN is not defined"
- "Invalid authentication credentials"
- "TypeError: Cannot read properties of null"

**Check:**
```
Apps Script → Project Settings (⚙️ gear icon) → Scroll to "Script Properties"
Are these properties present with values?
```

**Required Properties:**

| Property Name | What It Is | How to Get It | Example |
|---------------|------------|---------------|---------|
| `SLACK_USER_TOKEN` | User OAuth token for Slack | api.slack.com/apps → Your App → OAuth & Permissions → User OAuth Token | `xoxp-1234...` |
| `SLACK_BOT_TOKEN` | Bot OAuth token for Slack | api.slack.com/apps → Your App → OAuth & Permissions → Bot User OAuth Token | `xoxb-5678...` |
| `SPREADSHEET_ID` | ID of Mandate Sheet | From sheet URL: `/d/{THIS_PART}/edit` | `1BxiMVs0X...` |
| `SHEET_NAME` | Name of the sheet tab | The tab name at bottom of sheet | `Sheet1` or `Mandate Data` |
| `LAST_RUN_TIME` | Timestamp of last run | Set to `0` initially | `0` or `1698765432000` |

**Fix:**
1. If any property is missing, click "Add script property"
2. Enter the property name EXACTLY as shown (case-sensitive)
3. Enter the correct value (no quotes needed in the UI)
4. Click "Save script properties"
5. Run the script again

**Common Mistakes:**
- Extra spaces before/after the token value
- Using Bot token where User token is needed (or vice versa)
- Wrong sheet ID (from a different/old sheet)
- Sheet name doesn't match actual tab name (case-sensitive!)

---

### Problem 2.2: Slack API Authentication Errors

**Error Messages You Might See:**
- "invalid_auth"
- "token_revoked"
- "not_authed"
- "account_inactive"

**Cause:** Slack tokens are invalid, expired, or revoked.

**Fix:**
1. Go to api.slack.com/apps
2. Select your app (or create one if it doesn't exist)
3. Go to "OAuth & Permissions"
4. Check token validity:
   - If tokens show "Revoked" → Reinstall the app
   - If app was deleted → Create a new app (see Setup Guide)
5. Copy BOTH tokens:
   - Bot User OAuth Token (starts with `xoxb-`)
   - User OAuth Token (starts with `xoxp-`)
6. Update Script Properties with new tokens
7. Run script again

---

### Problem 2.3: Missing Slack Scopes/Permissions

**Error Messages You Might See:**
- "missing_scope"
- "not_allowed_token_type"
- "This method requires scope usergroups:write"

**Cause:** Your Slack app doesn't have the necessary permissions.

**Required Scopes:**

**User Token Scopes:**
- `usergroups:read` - View user groups
- `usergroups:write` - Create and update user groups
- `users:read` - View basic user info
- `users:read.email` - Look up users by email

**Bot Token Scopes:**
- `chat:write` - Post messages to channels (for logging)

**Fix:**
1. Go to api.slack.com/apps → Your App
2. Navigate to "OAuth & Permissions"
3. Scroll to "Scopes"
4. Under "User Token Scopes", add any missing scopes from list above
5. Under "Bot Token Scopes", ensure `chat:write` is present
6. **IMPORTANT:** After adding scopes, you'll see a banner at the top saying "Reinstall your app"
7. Click to reinstall (this applies the new permissions)
8. Copy the NEW tokens (they may have changed)
9. Update Script Properties with new tokens
10. Run script again

---

### Problem 2.4: Cannot Find Spreadsheet

**Error Messages You Might See:**
- "Cannot find spreadsheet"
- "You do not have permission to access the requested document"
- "Exception: Requested entity was not found"

**Cause:** The `SPREADSHEET_ID` in Script Properties is wrong or the script doesn't have access.

**Check:**
1. Open your Mandate Sheet
2. Look at the URL in the browser
3. Format: `https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit`
4. Copy the `SPREADSHEET_ID` part (the long string between `/d/` and `/edit`)

**Fix:**
1. Apps Script → Project Settings → Script Properties
2. Find `SPREADSHEET_ID`
3. Update it with the correct ID from your sheet URL
4. Save
5. Run script again

**Alternative Cause:** Script is standalone (not bound to sheet) and your Google account doesn't have access to the sheet.

**Fix:**
1. Share the Mandate Sheet with the Google account that owns the Apps Script project
2. Or, create the Apps Script project FROM the sheet (Extensions → Apps Script) to bind them

---

### Problem 2.5: Column Names Don't Match

**Error Messages You Might See:**
- "Cannot find column 'Email (Org)'"
- "indexOf is not a function"
- Script runs but processes 0 users

**Cause:** The script expects specific column names, but your sheet has different names.

**Required Column Names (case-sensitive, exact spelling):**
- `Email (Org)` - with space and parentheses
- `Mandate (Status)` - with space and parentheses
- `Team (Current)` - with space and parentheses
- `Last Update` - with space

**Check:**
```
Open Mandate Sheet
Look at Row 1 (column headers)
Do they match EXACTLY as shown above?
```

**Fix Option A (Rename columns):**
1. Rename columns in your sheet to match exactly
2. Run script again

**Fix Option B (Update script):**
1. In Apps Script, find the `readUsers` function
2. Locate these lines:
   ```javascript
   const emailIndex = header.indexOf('Email (Org)');
   const statusIndex = header.indexOf('Mandate (Status)');
   const teamIndex = header.indexOf('Team (Current)');
   ```
3. Change the column names in quotes to match YOUR actual column names
4. Save script
5. Run script again

---

## 3️⃣ Section 3: Script Runs Successfully But Groups Not Created

**Symptom:** No errors in execution log, but Slack groups don't appear or aren't updated.

### Problem 3.1: All Users Filtered Out (Invalid Status)

**Cause:** Script skips users whose status is "To Verify", "Completed", or "Archived". If all your users have these statuses, nobody gets processed.

**Check:**
```
Open Mandate Sheet
Look at "Mandate (Status)" column
What status do most people have?
```

**Fix:**
Change active users' status to "Active" (or any value that's NOT: "To Verify", "Completed", "Archived")

**Verification:** Run script manually and check logs. Should say "Processing user..." for active users.

---

### Problem 3.2: All Users Skipped Due to Last Update Time

**Cause:** Script only processes users whose "Last Update" timestamp is newer than the last script run. If all timestamps are old, everyone is skipped.

**Check Logs:**
```
Apps Script → Executions → Latest execution → View Logs
Look for: "User already processed skipping"
```

**Fix Option A (Quick reset):**
1. Apps Script → Project Settings → Script Properties
2. Find `LAST_RUN_TIME`
3. Change its value to `0`
4. Save
5. Run script (will process everyone)

**Fix Option B (Proper approach):**
1. Open Mandate Sheet
2. Update "Last Update" column to today's date for users who need processing
3. Run script

---

### Problem 3.3: Team Column is Empty

**Cause:** Script reads the "Team (Current)" column, but it's empty or contains only spaces.

**Check:**
```
Open Mandate Sheet
Look at "Team (Current)" column
Do active users have team names listed?
```

**Fix:**
Fill in team names for users. Format:
- Single team: `Marketing`
- Multiple teams: `Marketing, Operations, Development`

---

### Problem 3.4: Admin Groups Being Skipped

**Cause:** By design, the script skips any group name containing "admin" (case-insensitive) to protect administrative groups.

**Check:**
```
Are your team names like "IT Admin" or "System Administrators"?
```

**Expected Behavior:** These groups will be skipped intentionally.

**Fix (if you want to process admin groups):**
1. In Apps Script, find the `readUsers` function
2. Locate this code:
   ```javascript
   if (userGroup === '' || userGroup.toLowerCase().includes('admin')) {
     Logger.log(`skipping ${userGroup} because it's an admin group.`)
     return;
   }
   ```
3. Remove the `|| userGroup.toLowerCase().includes('admin')` part
4. Save and run

**Warning:** Only do this if you're certain you want to automate admin group management.

---

## 4️⃣ Section 4: Groups Created But Wrong Members Added

**Symptom:** Slack groups exist, but people are missing or wrong people are in groups.

### Problem 4.1: User Email Doesn't Match Slack

**Symptoms:**
- Logs show "User not found or error for email: john@example.com"
- Person is in sheet but not in Slack group

**Cause:** The email in "Email (Org)" column doesn't match the person's Slack account email.

**Check:**
1. In Slack, click on the person's profile
2. Look at their email address
3. Compare to what's in the Mandate Sheet "Email (Org)" column
4. Do they match EXACTLY?

**Fix:**
Update the email in the Mandate Sheet to match their Slack email exactly.

---

### Problem 4.2: User Not in Slack Workspace

**Symptoms:**
- Logs show "User not found" for valid emails
- Person doesn't appear when you search for them in Slack

**Cause:** The person doesn't have a Slack account yet or their account is deactivated.

**Fix:**
1. Invite the person to Slack workspace
2. Have them create/activate their account
3. Update "Last Update" column in sheet to trigger reprocessing
4. Run script

---

### Problem 4.3: Data in Sheet is Incorrect

**Cause:** Human error - wrong team assignments, typos in team names, etc.

**Check:**
```
Review the Mandate Sheet data:
- Are team names spelled consistently?
- Are people assigned to correct teams?
- Are there typos or extra spaces?
```

**Fix:**
Correct the data in the sheet and update "Last Update" column for affected users.

---

## 5️⃣ Section 5: Performance & Efficiency Issues

**Symptom:** Script runs but is slow, times out, or uses too many resources.

### Problem 5.1: Script Timeout (Exceeds 6 Minutes)

**Error Message:**
- "Exceeded maximum execution time"

**Cause:** Processing too many users/groups in one run (Google Apps Script has a 6-minute limit per execution).

**Fix:**
1. Increase run frequency but process smaller batches
2. Ensure `LAST_RUN_TIME` logic is working (only processes changed records)
3. Consider batch processing (process max 50 groups per run)

---

### Problem 5.2: Slack Rate Limiting

**Error Message:**
- "rate_limited"
- "Too many requests"

**Cause:** Making too many API calls to Slack too quickly.

**Note:** The script already has retry logic with exponential backoff. If you're still hitting limits:

**Fix:**
1. Reduce script run frequency (e.g., hourly instead of every 15 minutes)
2. Add longer delays between API calls (modify `Utilities.sleep()` values in script)
3. Process fewer groups per run

---

## 🧪 Testing Procedures

Before deploying fixes or new configurations, always test:

### Test 1: Manual Execution Test
```
1. Apps Script → Select "runScript" from dropdown
2. Click "Run"
3. Wait for completion
4. Check Execution log for errors
5. Check Slack for results
```

### Test 2: Single User Test
```
1. Create a test user row in Mandate Sheet:
   - Email: your-email@grey-box.ca
   - Status: Active
   - Team: Test Team 2025
   - Last Update: Today's date
2. Run script manually
3. Verify in Slack:
   - Group "@test-team-2025" was created
   - You are a member of it
4. Delete test group after successful test
```

### Test 3: Debug Function Test
```
Add this function to your script and run it:

function debugTest() {
  Logger.log("=== DIAGNOSTIC TEST ===");
  
  // Test 1: Sheet Access
  try {
    const sheet = SpreadsheetApp.openById(SPREADSHEET_ID).getSheetByName(SHEET_NAME);
    Logger.log("✅ Sheet Access: OK");
    Logger.log("   Sheet name: " + sheet.getName());
    Logger.log("   Row count: " + sheet.getLastRow());
  } catch (e) {
    Logger.log("❌ Sheet Access: FAILED");
    Logger.log("   Error: " + e.toString());
    return;
  }
  
  // Test 2: Read Users
  try {
    const groupsMap = readUsers(sheet);
    Logger.log("✅ Read Users: OK");
    Logger.log("   Teams found: " + groupsMap.size);
    for (let [team, members] of groupsMap.entries()) {
      Logger.log("   - " + team + ": " + members.length + " members");
    }
  } catch (e) {
    Logger.log("❌ Read Users: FAILED");
    Logger.log("   Error: " + e.toString());
    return;
  }
  
  // Test 3: Slack Connection
  try {
    const testEmail = "YOUR_EMAIL@grey-box.ca"; // Replace with real email
    const userId = getUserIdByEmail(testEmail, SLACK_USER_TOKEN);
    Logger.log("✅ Slack Connection: OK");
    Logger.log("   User ID: " + userId);
  } catch (e) {
    Logger.log("❌ Slack Connection: FAILED");
    Logger.log("   Error: " + e.toString());
  }
  
  Logger.log("=== TEST COMPLETE ===");
}
```

Run `debugTest()` and review logs to see which component is failing.

---

## 🚨 Emergency Procedures

### If Script is Causing Problems

**Immediate Action:**
1. Apps Script → Triggers
2. Click three dots (...) next to the trigger
3. Select "Delete trigger"
4. Script will stop running automatically

**Then:**
1. Identify and fix the root cause
2. Test thoroughly with manual runs
3. Re-create the trigger only after confirming fixes work

---

### If Wrong People Were Added to Groups

**Manual Cleanup:**
1. In Slack, find the affected group
2. Type: `/usergroup edit @groupname`
3. Remove incorrect members manually
4. Fix the data in Mandate Sheet
5. Test script with corrected data

---

## 📊 Monitoring & Maintenance

### Daily Monitoring
- Check Slack logging channel for error messages
- Spot-check 2-3 groups to ensure membership is current

### Weekly Review
- Apps Script → Executions: Review past week for failures
- Verify no recurring errors
- Check performance (execution time trending up?)

### Monthly Maintenance
- Review Mandate Sheet data quality
- Verify all active users have valid Slack accounts
- Test with a dummy user to ensure system still works
- Check Script Properties (tokens still valid?)

---

## 📞 Getting Help

### Before Asking for Help, Gather:
1. **Error message** (exact text, copy-paste from execution log)
2. **When it started** (date/time of first failure)
3. **What changed** (any recent updates to sheet, Slack, or script?)
4. **Execution ID** (from Apps Script → Executions)
5. **Screenshot** of execution log (if applicable)

### Internal Escalation Path:
1. **First:** Consult this troubleshooting guide
2. **Second:** Ask in team Slack channel with details above
3. **Third:** Contact IT administration with full diagnostic info

### External Resources:
- **Google Apps Script:** support.google.com/apps-script
- **Slack API:** api.slack.com/docs
- **Stack Overflow:** Tag questions with `google-apps-script` and `slack-api`

---

## 📝 Issue Log Template

When you encounter and fix an issue, document it here:

**Date:**  
**Issue:** Brief description  
**Symptoms:** What users/admins observed  
**Root Cause:** What actually caused it  
**Fix Applied:** What you did to resolve it  
**Prevention:** How to avoid it in the future  
**Time to Resolve:** How long it took  

---

*Last Updated: [Date]*  
*Maintained by: Grey-box IT Team*  
*For questions or updates to this doc, contact: [Your Name/Email]*

