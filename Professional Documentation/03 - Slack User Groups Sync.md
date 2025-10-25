# Slack User Groups Synchronization System

## Overview

The Slack User Groups Synchronization System keeps your Slack workspace organized by automatically creating and managing user groups based on team assignments stored in Google Sheets. Instead of manually creating groups and adding members one by one, this system reads your team structure from a spreadsheet and ensures Slack perfectly reflects your current organizational makeup.

When someone joins a new team, changes teams, or leaves the organization, their Slack group memberships update automatically—no administrative overhead required.

## Why This System Exists

### The Challenge

Organizations using Slack often struggle with user group management. As teams grow and change, keeping groups current becomes increasingly difficult:

- Creating a new group and adding 15 members takes 10-15 minutes
- When someone switches teams, they often remain in old groups
- Inactive groups clutter the workspace
- No one is quite sure if group memberships are accurate
- Mentioning a team in Slack might miss people or include people who left

### The Solution

This automation system treats your Google Sheet as the "source of truth" for team composition. The script reads the sheet, compares it to Slack's current state, and makes whatever updates are necessary to bring Slack into alignment.

The result: Your Slack groups always perfectly match your actual team structure, updated automatically whenever the sheet changes.

## How It Works (Simple Explanation)

Imagine your organization has three teams: Marketing, Development, and Operations. Here's what happens:

**Step 1:** Team assignments live in a Google Sheet called the "Mandate Sheet." Each row represents one person, with columns for their email, status, and which teams they belong to.

**Step 2:** The automation script runs on a schedule (perhaps every hour, or triggered manually when major changes happen).

**Step 3:** The script reads through every person in the sheet, noting which teams each person belongs to. A person can be on multiple teams—that's handled automatically.

**Step 4:** For each team name found, the script checks: "Does this Slack user group already exist?"

**Step 5:** If the group doesn't exist, the script creates it with the appropriate name and handle. If it does exist, the script moves on to membership management.

**Step 6:** The script looks up each person's Slack user ID using their email address.

**Step 7:** For each group, the script compares who should be in the group (according to the sheet) versus who actually is in the group (according to Slack).

**Step 8:** People who should be in the group but aren't are added. People who are in the group but shouldn't be are left alone (removing people is done manually to avoid accidentally removing important members).

**Step 9:** The script logs all actions to both Google's logging system and a designated Slack channel, providing complete transparency.

**Step 10:** Groups that no longer have any members can be deactivated (archived) automatically.

## Visual Process Flow

```
┌──────────────────────────────────────────────────┐
│                                                  │
│  📊 Google Sheet (Mandate Sheet)                │
│     Contains: Email, Status, Team(s)            │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  ⏰ Script Trigger Activates                    │
│     (Time-based or manual execution)             │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  📖 Read All User Data from Sheet               │
│     • Parse each row                             │
│     • Extract email and teams                    │
│     • Filter out archived/completed users        │
│     • Skip admin groups                          │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🗂️  Build Team-to-Members Map                  │
│                                                  │
│     Example output:                              │
│     Marketing → [alice@, bob@, carol@]          │
│     Development → [dave@, elena@]               │
│     Operations → [frank@, alice@]               │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔁 For Each Team in Map...                     │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  ❓ Check: Does This Group Exist in Slack?      │
│                                                  │
└──────────┬──────────────────┬────────────────────┘
           │                  │
      No   │                  │  Yes
           ▼                  ▼
┌──────────────────┐  ┌─────────────────────┐
│                  │  │                     │
│  ➕ Create       │  │  ✅ Group Exists    │
│     New Group    │  │     Continue        │
│                  │  │                     │
└────────┬─────────┘  └──────────┬──────────┘
         │                       │
         └───────────┬───────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔍 Look Up Slack User IDs                      │
│     For each email in the team list             │
│     • Query Slack API: users.lookupByEmail      │
│     • Retrieve the user's unique Slack ID       │
│     • Handle users not found                     │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  👥 Get Current Group Members                   │
│     Query Slack for who's currently in group     │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔀 Compare Lists                               │
│                                                  │
│     Should be in group: [Alice, Bob, Carol]      │
│     Currently in group: [Alice, Bob]             │
│                                                  │
│     → Need to add: [Carol]                       │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  ➕ Add New Members to Group                    │
│     Slack API: usergroups.users.update           │
│     Send combined list of existing + new         │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  📝 Log All Actions                             │
│     • Script logger (for technical review)       │
│     • Slack channel (for team visibility)        │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔁 Repeat for Next Team                        │
│     Until all teams processed                    │
│                                                  │
└──────────────────────────────────────────────────┘
```

## System Components Explained

### 1. Google Sheet (Mandate Sheet)

**Purpose:** This is your organization's master record of who works on which teams. It's the single source of truth that drives all Slack group management.

**Required Columns:**

**Email (Org)**
The person's organizational email address. This must exactly match their Slack email for the lookup to work. This is how the script connects sheet entries to Slack accounts.

**Mandate (Status)**
The person's current status in the organization. Common values include:
- "Active" (currently working)
- "To Verify" (pending confirmation)
- "Completed" (finished their work)
- "Archived" (no longer active)

The script automatically skips anyone whose status is "To Verify," "Completed," or "Archived," ensuring inactive people aren't added to groups.

**Team (Current)**
The team or teams this person belongs to. Multiple teams are separated by commas. For example:
- "Marketing" (one team)
- "Marketing, Operations" (two teams)
- "Development, IT Infrastructure, Security" (three teams)

The script reads this field, splits it by commas, and adds the person to all appropriate groups.

**Last Update**
A timestamp showing when this person's record was last modified. The script uses this to process only recently changed records, making it more efficient.

**Example Sheet Structure:**

| Email (Org) | Mandate (Status) | Team (Current) | Last Update |
|-------------|------------------|----------------|-------------|
| alice@grey-box.ca | Active | Marketing, Operations | 2025-10-20 |
| bob@grey-box.ca | Active | Marketing | 2025-10-18 |
| carol@grey-box.ca | Completed | Marketing | 2025-09-15 |
| dave@grey-box.ca | Active | Development | 2025-10-22 |

In this example:
- Alice would be added to both Marketing and Operations groups
- Bob would be added to the Marketing group
- Carol would be skipped (status is "Completed")
- Dave would be added to the Development group

### 2. Google Apps Script (Automation Engine)

**Purpose:** This script is the brain of the system, orchestrating all the steps required to keep Slack synchronized with the sheet.

**Key Functions:**

**runScript() - Main Orchestrator**
This is the entry point that runs when the script is triggered. It coordinates all the other functions in the proper sequence, handles errors, and ensures complete execution.

**readUsers(sheet) - Data Parser**
Reads the entire sheet and builds an organized map of teams to members. This function is smart about filtering:
- Skips people with invalid statuses
- Skips records that haven't been updated since the last run
- Ignores any group with "admin" in the name (to prevent accidentally managing admin groups)
- Handles multiple team assignments per person
- Trims whitespace from team names to avoid issues

The function returns a data structure like:
```
{
  "Marketing": ["alice@grey-box.ca", "bob@grey-box.ca"],
  "Development": ["dave@grey-box.ca"],
  "Operations": ["alice@grey-box.ca"]
}
```

**createUserGroup(name, token) - Group Creator**
Creates a new Slack user group with the specified name. Before creating, it checks if the group already exists to avoid duplicates. The function generates a Slack-compatible "handle" for the group (the short name used for @mentions).

**checkForExistingGroups(name, token) - Group Finder**
Queries Slack for all existing user groups and searches for one matching the given name. Returns the group ID if found, or false if it doesn't exist. This prevents duplicate group creation.

**getUserIdByEmail(email, token) - User Lookup**
Takes an email address and asks Slack, "Who is this person?" Slack returns the person's unique user ID, which is required for all group membership operations. If the email isn't found (maybe the person doesn't have a Slack account yet), the function logs a warning and returns null.

**getUserGroupMembers(userGroupId, token) - Membership Query**
For a given group, retrieves the list of all current members (as user IDs). This allows the script to compare who should be in the group versus who actually is.

**addUsersToUsergroup(userGroupId, userIds, token) - Membership Manager**
Adds new users to a group. Importantly, this function doesn't remove existing members—it combines the current member list with the new users to add. This prevents accidentally removing people who were added manually or by another process.

**fetchWithRetry(url, options, maxRetries) - Resilient API Caller**
All API calls go through this function, which handles errors gracefully:
- If Slack returns a rate limit error (429), it waits the specified time and retries
- If Slack's servers return an error (5xx), it waits with exponential backoff and retries
- If network issues occur, it retries up to the maximum retry count
- All retry attempts are logged for visibility

This ensures temporary glitches don't cause the script to fail.

**logToSlack(message) - Logging System**
Sends log messages to both the Apps Script log (for technical review) and a designated Slack channel (for team visibility). Critical errors that stop script execution are always logged to Slack.

**generateSlackHandle(name) - Handle Generator**
Converts a team name into a Slack-compatible handle. Handles can only contain lowercase letters, numbers, hyphens, underscores, and periods. The function:
- Converts to lowercase
- Replaces spaces with hyphens
- Removes invalid characters
- Prevents consecutive separators
- Truncates to Slack's length limit
- Generates a default handle if the cleaned result is empty

For example:
- "Marketing Team" becomes "marketing-team"
- "IT & Operations" becomes "it-operations"
- "Sales (West)" becomes "sales-west"

### 3. Slack API Integration

**Purpose:** The Slack API is how the script communicates with your Slack workspace to create groups, manage members, and look up users.

**Key API Methods Used:**

**usergroups.list**
Returns all user groups in the workspace. Used to check if a group already exists before creating it.

**usergroups.create**
Creates a new user group with a specified name and handle. Requires a user token with `usergroups:write` permission.

**usergroups.users.list**
Returns all members of a specific user group (as a list of user IDs). Used to determine who's currently in a group.

**usergroups.users.update**
Updates a group's membership. Despite the name "update," this is actually a full replacement—you must provide the complete list of all members (existing plus new). That's why the script always combines current members with new members.

**users.lookupByEmail**
Finds a user's Slack ID based on their email address. This is the critical function that connects sheet entries to Slack accounts.

**Authentication:**
The script uses two types of tokens:
- **User Token** (starts with `xoxp-`): Used for group management operations
- **Bot Token** (starts with `xoxb-`): Used for logging messages to channels

Both are stored securely in Script Properties.

### 4. Script Properties (Configuration Storage)

**Purpose:** Sensitive information like API tokens and database IDs are stored in Script Properties rather than hard-coded in the script. This keeps them secure and makes them easy to update without modifying code.

**Stored Properties:**

**SLACK_USER_TOKEN**
The user OAuth token with permissions to manage user groups. This token requires these scopes:
- `usergroups:read` (to check existing groups)
- `usergroups:write` (to create and update groups)
- `users:read` (to look up users)
- `users:read.email` (to search by email)

**SLACK_BOT_TOKEN**
The bot token used for posting log messages to Slack channels. Requires `chat:write` scope.

**SPREADSHEET_ID**
The unique identifier of the Google Sheet containing the mandate data. Found in the sheet's URL.

**SHEET_NAME**
The name of the specific sheet tab within the spreadsheet (e.g., "Sheet1" or "Mandate Data").

**LAST_RUN_TIME**
A timestamp of when the script last ran successfully. Used to process only records that have changed since the last run, improving efficiency.

### 5. Logging and Monitoring

**Purpose:** Complete visibility into what the script is doing, what worked, and what failed.

**Logging Destinations:**

**Apps Script Logger**
Detailed technical logs visible in the Apps Script editor under Executions. Shows every step: reading data, API calls, decision logic, and results. Useful for debugging and understanding exactly what happened.

**Slack Logging Channel**
High-level operational logs sent to a dedicated Slack channel. Team members can see:
- When the script ran
- How many groups were processed
- How many members were added
- Any errors or warnings
- Summary of actions taken

**Log Message Types:**

**Info:** Normal operational messages ("Processing group 'Marketing'," "Added 3 users")

**Warning:** Non-critical issues that didn't stop execution ("User john@example.com not found in Slack")

**Error:** Problems that prevented part of the script from working ("Failed to create group 'Sales' after 3 retries")

**Critical:** Failures that stopped the entire script ("Cannot connect to Slack API")

## Setting Up the System

### Prerequisites

Before starting setup, ensure you have:

1. **Google Workspace access** with permission to create and edit Apps Script projects
2. **Slack workspace admin access** to create apps and generate tokens
3. **A properly structured Google Sheet** with the required columns
4. **Understanding of your team structure** and naming conventions

### Step 1: Prepare Your Google Sheet

Create or identify the Google Sheet that will serve as your source of truth. Ensure it has these exact column headers:
- "Email (Org)"
- "Mandate (Status)"
- "Team (Current)"
- "Last Update"

Populate the sheet with your current team members. Make sure:
- Email addresses match exactly what people use in Slack
- Status values are consistent (use a dropdown to standardize)
- Team names are spelled consistently
- The "Last Update" column has valid dates

### Step 2: Create a Slack App

In your Slack workspace, go to api.slack.com/apps and create a new app:

1. Click "Create New App"
2. Choose "From scratch"
3. Name it something like "User Group Sync"
4. Select your workspace

### Step 3: Configure OAuth Scopes

In your app's settings:

1. Go to "OAuth & Permissions"
2. Scroll to "Scopes"
3. Under "User Token Scopes," add:
   - `usergroups:read`
   - `usergroups:write`
   - `users:read`
   - `users:read.email`
4. Under "Bot Token Scopes," add:
   - `chat:write`

### Step 4: Install the App and Get Tokens

1. Go to "Install App" in the sidebar
2. Click "Install to Workspace"
3. Authorize the permissions
4. Copy both tokens:
   - "OAuth Access Token" (the user token, starts with `xoxp-`)
   - "Bot User OAuth Token" (starts with `xoxb-`)

Store these securely—you'll need them in the next step.

### Step 5: Create a Slack Logging Channel

In Slack, create a new private channel (e.g., #automation-logs). Add yourself and any other admins who should see script activity. Get the channel ID (right-click the channel → View channel details → scroll down).

### Step 6: Set Up the Apps Script Project

In your Google Sheet:

1. Go to Extensions → Apps Script
2. Delete the default code
3. Paste in the Slack sync script code
4. Save the project with a clear name like "Slack Group Sync"

### Step 7: Configure Script Properties

In the Apps Script editor:

1. Go to Project Settings (gear icon)
2. Scroll to "Script Properties"
3. Add these properties:
   - `SLACK_USER_TOKEN`: Your user token from Step 4
   - `SLACK_BOT_TOKEN`: Your bot token from Step 4
   - `SPREADSHEET_ID`: Your sheet ID (from the URL)
   - `SHEET_NAME`: The name of your sheet tab
   - `LAST_RUN_TIME`: Set to `0` initially
   - `LOGGING_CHANNEL_ID`: Your Slack channel ID from Step 5

### Step 8: Test with a Small Dataset

Before processing your entire organization:

1. Create a test sheet with just 2-3 people and 1-2 teams
2. Update the `SHEET_NAME` property to point to your test sheet
3. In Apps Script, select the `runScript` function from the dropdown
4. Click "Run"
5. You'll be prompted to authorize the script—approve it
6. Watch the execution log to see what happens
7. Check Slack to see if the groups were created and members added
8. Check your logging channel for the summary

If everything worked, you're ready for production.

### Step 9: Set Up Automated Triggers

For the script to run automatically:

1. In Apps Script, click the clock icon (Triggers)
2. Click "Add Trigger"
3. Configure:
   - Function: `runScript`
   - Deployment: Head
   - Event source: Time-driven
   - Type: Hour timer (or your preferred frequency)
   - Hour interval: Every hour (or your preferred interval)
4. Save the trigger

Now the script will run automatically at your specified interval.

### Step 10: Monitor Initial Runs

Watch the first few automatic executions closely:

- Check the logging Slack channel after each run
- Review the Apps Script execution logs for errors
- Verify that groups are being maintained correctly
- Adjust the run frequency if needed

## Common Use Cases

### Scenario 1: New Team Formation

**Context:** Grey-box is launching a new project called "Community Outreach" with 8 team members from various departments.

**Process:**
1. In the Google Sheet, update the "Team (Current)" column for all 8 people to include "Community Outreach"
2. Update the "Last Update" column to today's date
3. Wait for the next script run (or trigger it manually)
4. The script creates the "Community Outreach" group in Slack
5. All 8 members are added automatically
6. The team can immediately start using @community-outreach in Slack

**Time Saved:** What used to take 15 minutes of manual group creation now happens automatically in seconds.

### Scenario 2: Person Joins Multiple Teams

**Context:** Sarah is joining both the Marketing and Operations teams as a cross-functional coordinator.

**Process:**
1. Update Sarah's row in the sheet: Team (Current) = "Marketing, Operations"
2. Update the "Last Update" date
3. The script runs and sees Sarah needs to be in two groups
4. Sarah is added to both @marketing and @operations groups
5. She can now be reached via both group mentions

**Benefit:** No risk of forgetting to add her to one of the groups—the script handles both automatically.

### Scenario 3: Team Member Leaves

**Context:** John has completed his volunteer mandate and is leaving the organization.

**Process:**
1. Change John's status to "Completed" in the sheet
2. Update the "Last Update" date
3. The script runs and sees John's status excludes him from processing
4. John is not added to any new groups
5. John remains in existing groups (removal is handled manually or by the deactivation function)

**Note:** The script intentionally doesn't remove people to avoid accidental removals. If you want to clean up old members, use the deactivation function or remove them manually.

### Scenario 4: Reorganization

**Context:** The IT team is splitting into "IT Infrastructure" and "IT Development" teams.

**Process:**
1. In the sheet, update everyone's teams from "IT" to either "IT Infrastructure" or "IT Development"
2. Update all affected "Last Update" dates
3. The script runs and creates both new groups
4. Everyone is added to their appropriate new group
5. The old "IT" group can be manually archived or will be deactivated by the cleanup function

**Time Saved:** What could take hours of manual group management happens automatically.

### Scenario 5: Bulk Onboarding

**Context:** 25 new volunteers are joining for a summer program.

**Process:**
1. Add all 25 volunteers to the sheet with Status "Active" and Team "Volunteers 2025"
2. Set today's date in "Last Update" for all of them
3. The script runs and:
   - Creates the "Volunteers 2025" group (if it doesn't exist)
   - Adds all 25 members to the group
4. The entire cohort can be mentioned in Slack with one @volunteers-2025 mention

**Time Saved:** What could take an hour or more happens in one script execution.

## Advanced Features

### Incremental Processing

The script uses the "Last Update" timestamp to process only records that have changed since the last run. This makes the script much faster when you have hundreds or thousands of team members but only a few changes each day.

**How It Works:**
- The script stores the timestamp of its last successful run in Script Properties
- On each run, it compares each row's "Last Update" to this stored timestamp
- Only rows with newer timestamps are processed
- After successful completion, the script updates the stored timestamp to now

**Benefit:** Instead of processing 500 people every hour, it might only process the 3 that actually changed.

### Admin Group Protection

The script automatically skips any group name containing "admin" (case-insensitive). This prevents the script from accidentally managing sensitive administrative groups.

**Examples of protected groups:**
- "Admin Team"
- "wil-it-admin"
- "administrators"
- "System Admins"

**Why This Matters:** Admin groups often have carefully controlled membership. Automated management could accidentally add or remove people from these sensitive groups, so the script leaves them alone entirely.

### Group Deactivation

The system includes a function (not run by default) that can deactivate Slack groups that no longer have any members according to the sheet.

**How It Works:**
- The `deactivateUserGroups()` function compares all Slack groups to the sheet
- Groups that exist in Slack but aren't mentioned anywhere in the sheet are identified
- These "orphaned" groups can be automatically deactivated (archived)
- Already-inactive groups are skipped
- A summary shows how many groups were deactivated

**When to Use:** Run this function occasionally to clean up old project groups, completed mandate groups, or other temporary groups.

**Caution:** This is a cleanup function. Make sure the sheet accurately reflects all groups you want to keep before running it.

### Rate Limit Handling

Slack's API has rate limits to prevent abuse. The script handles these automatically:

**Tier 2 Methods** (like user lookups): Limited to 20 requests per minute
- The script includes small delays between operations
- If a 429 (rate limit) error occurs, the script reads the "Retry-After" header
- It waits the specified time before retrying
- This happens transparently without script failure

**Exponential Backoff:** For server errors (5xx), the script waits progressively longer between retries:
- First retry: wait 2 seconds
- Second retry: wait 4 seconds
- Third retry: wait 8 seconds
- Fourth retry: wait 16 seconds

**Benefit:** The script can process large datasets even within API rate limits, retrying intelligently when necessary.

## Troubleshooting Guide

### Problem: Script Says "User Not Found" for Valid Email

**Possible Causes:**
- The email in the sheet doesn't exactly match the Slack email
- The person doesn't have a Slack account yet
- The person's Slack account uses a different email

**How to Fix:**
1. Check the person's Slack profile to see their email address
2. Update the sheet to match exactly (including capitalization, though Slack is usually case-insensitive)
3. If they don't have a Slack account, create one or mark their status as "To Verify" until they do
4. Check the Apps Script logs to see the exact email that failed

### Problem: Group Was Created but No Members Were Added

**Possible Causes:**
- All members' email lookups failed
- The script hit an error after group creation but before member addition
- Slack's API experienced issues during member addition

**How to Fix:**
1. Check the Apps Script logs to see which step failed
2. Look at the Slack logging channel for error details
3. Verify that the members actually exist in Slack
4. Run the script again—it will skip group creation (group already exists) and retry member addition

### Problem: Script Times Out or Runs Very Slowly

**Possible Causes:**
- Processing too many people at once (first run with a large dataset)
- Slack API is responding slowly
- Too many API retries due to rate limits

**How to Fix:**
1. For initial setup, process in batches (set up 50 people at a time, for example)
2. Increase the frequency of runs but process fewer changes each time
3. Check Slack's status page (status.slack.com) for API issues
4. Review the script logs to see where time is being spent

### Problem: People Are in Wrong Groups

**Possible Causes:**
- The sheet data is incorrect
- Someone manually added people to groups
- The "Last Update" timestamp wasn't updated when data changed

**How to Fix:**
1. Review the sheet data to ensure team assignments are correct
2. Update the "Last Update" column to today for affected people
3. Run the script again—it will add people to correct groups
4. Manually remove people from wrong groups (the script doesn't remove)

### Problem: Duplicate Groups Were Created

**Possible Causes:**
- Group names in the sheet aren't consistent (e.g., "Marketing" vs "Marketing Team")
- Timing issue where two script instances ran simultaneously
- Manual group creation happened at the same time as the script

**How to Fix:**
1. Standardize group names in the sheet (use search and replace)
2. Manually merge the duplicate groups in Slack
3. Ensure only one script trigger is configured
4. Consider using a dropdown in the sheet to enforce consistent team names

### Problem: Admin Groups Were Modified

**Possible Causes:**
- The admin group name doesn't contain the word "admin"
- The protection logic was bypassed somehow

**How to Fix:**
1. Manually restore the admin group to its correct state
2. Ensure admin group names contain "admin" somewhere
3. Consider adding additional protection logic for specific group IDs if needed

### Problem: No Logs Appear in Slack Channel

**Possible Causes:**
- The `LOGGING_CHANNEL_ID` is incorrect
- The bot token doesn't have access to the channel
- The bot hasn't been added to the channel

**How to Fix:**
1. Verify the channel ID is correct (right-click channel → View details)
2. In Slack, manually invite the bot to the channel: `/invite @User Group Sync`
3. Check that the bot token has `chat:write` scope
4. Test by manually running `logToSlack("Test message")` in Apps Script

### Problem: "Invalid Authentication" Errors

**Possible Causes:**
- Tokens are incorrect or expired
- Tokens don't have the required scopes
- Script Properties weren't configured

**How to Fix:**
1. Verify all Script Properties are set correctly
2. Check tokens haven't been revoked in Slack
3. Regenerate tokens if necessary (you'll need to reinstall the Slack app)
4. Verify the user token has all four required scopes

## Maintenance and Best Practices

### Regular Maintenance Tasks

**Weekly:**
- Review the Slack logging channel for any recurring errors or warnings
- Verify that new team members are being added to groups correctly
- Check that the script execution logs show successful runs

**Monthly:**
- Review group memberships in Slack for accuracy
- Clean up any duplicate or outdated groups manually
- Update the script if new teams or naming conventions have emerged

**Quarterly:**
- Run the deactivation function to archive unused groups
- Review the sheet structure for data quality issues
- Check that all active team members have valid Slack accounts
- Test the script with a few manual changes to ensure it's still working

**Annually:**
- Rotate Slack tokens for security best practices
- Review and optimize the script code if organizational needs have changed
- Update documentation to reflect any process changes

### Best Practices

**Keep Sheet Data Clean:**
- Use data validation (dropdowns) for the Status and Team columns
- Standardize team names and stick to them
- Update "Last Update" dates whenever you make changes
- Don't leave blank rows in the middle of data

**Use Descriptive Group Names:**
- Make group names clear and searchable
- Use consistent prefixes for related groups (e.g., "wil-it-", "wil-operation-")
- Avoid special characters that might cause handle generation issues
- Keep names relatively short (under 25 characters when possible)

**Monitor Regularly:**
- Check the Slack logging channel at least weekly
- Set up notifications for critical errors
- Review Apps Script execution logs when errors occur
- Keep a record of when you make major changes

**Document Changes:**
- If you modify the script, document what you changed and why
- Keep a backup of the working script before making changes
- Test modifications in a development environment first
- Communicate changes to other admins

**Plan for Growth:**
- Design team naming conventions that scale
- Consider how many groups you'll have in 6 months or a year
- Think about whether current status values cover all future scenarios
- Document your processes so others can maintain the system

### Security Considerations

**Protect Your Tokens:**
- Never share Slack tokens with anyone outside the admin team
- Don't commit tokens to version control systems
- Store them only in Script Properties
- Rotate them if you suspect they've been compromised

**Limit Script Access:**
- Only give Apps Script editing access to trusted admins
- Use Google Workspace permissions to control who can view the sheet
- Consider making the sheet view-only for most users, with a form for requesting changes

**Audit Trail:**
- The logging system creates an audit trail of all group changes
- Preserve logs for compliance purposes if required by your organization
- Review logs periodically for unusual activity

**Testing Environment:**
- Create a test Slack workspace for testing major changes
- Use a separate test sheet to avoid affecting production data
- Test token permission changes in the test environment first

## Benefits Summary

**For Administrators:**
- Eliminate hours of manual group management each month
- Reduce human error in group memberships
- Maintain accurate group structure as the organization evolves
- Clear visibility into all group changes through logging

**For Team Leads:**
- Confidence that @mentions reach everyone on the team
- No need to remember to add new team members to groups
- Easy communication with entire teams or projects
- Groups reflect current reality, not outdated structure

**For Team Members:**
- Automatic inclusion in relevant groups
- No waiting for manual group additions
- Receive team communications immediately upon joining
- Removed from groups they no longer need

**For the Organization:**
- Scalable group management that grows with the organization
- Consistent process followed every time
- Complete audit trail of group changes
- Time saved scales linearly with organizational growth

---

*This documentation covers the Slack User Groups Synchronization system. For information about other Grey-box automation systems, see the related documentation.*

