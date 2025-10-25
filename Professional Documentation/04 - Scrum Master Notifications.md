# Scrum Master Notification System

## Overview

The Scrum Master Notification System automatically monitors your Notion Team Directory for completed projects and sends direct messages to the responsible Scrum Masters. This ensures project closures don't slip through the cracks and prompts appropriate cleanup actions like archiving Slack user groups.

Instead of manually tracking which projects have finished and remembering to notify the right people, this system does it automatically—ensuring timely follow-up every time.

## Why This System Exists

### The Challenge

When projects or mandates reach completion, several administrative tasks need attention:

- Slack user groups for the project should be evaluated for deactivation
- Team members should be thanked and released to new assignments
- Project documentation should be finalized and archived
- Success metrics should be collected and recorded

However, in busy organizations, completed projects often sit in a "Done" state for weeks without proper closure because:

- No one is systematically monitoring completion status
- Scrum Masters have many responsibilities and can't check manually every day
- There's no automatic notification when status changes to "Done"
- By the time someone notices, memories have faded and proper closure is harder

### The Solution

This automation acts as a vigilant assistant that monitors Notion continuously. The moment a team's status changes to "Done," it identifies the Scrum Master responsible for that team and sends them a personalized Slack message.

The Scrum Master receives timely notification with specific information about what needs attention, creating accountability and ensuring nothing falls through the cracks.

## How It Works (Simple Explanation)

Imagine a team called "WiL IT Volunteers 2024" just completed their mandate. Here's what happens automatically:

**Step 1:** Someone updates the team's status in Notion's Team Directory to "Done." This might happen immediately when the final deliverable is submitted, or during a regular status review.

**Step 2:** The notification script runs on its regular schedule (perhaps daily or several times per day).

**Step 3:** The script queries Notion's Team Directory, asking: "Show me all teams with status 'Done'."

**Step 4:** For each completed team found, the script looks at the "Scrum Master" field—a relation that links to a person in the People's Directory.

**Step 5:** The script follows that relation, fetching the Scrum Master's full record from the People's Directory.

**Step 6:** From that record, the script extracts the Scrum Master's organizational email address.

**Step 7:** Using that email, the script asks Slack: "What's this person's user ID?"

**Step 8:** With the user ID in hand, the script sends a direct message to the Scrum Master with details about the completed team and suggested next steps.

**Step 9:** The script records that this team has been notified, so the same Scrum Master doesn't receive duplicate messages on subsequent runs.

**Step 10:** All actions are logged to both the Apps Script logs and a designated Slack channel for transparency.

## Visual Process Flow

```
┌──────────────────────────────────────────────────┐
│                                                  │
│  ⏰ Script Trigger Activates                    │
│     (Time-based schedule, e.g., daily)           │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  📚 Load List of Already-Notified Teams         │
│     (From Script Properties)                     │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔍 Query Notion Team Directory                 │
│     Filter: Status = "Done"                      │
│     Retrieve: Team Name, Scrum Master relation   │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  📋 Notion Returns Completed Teams              │
│                                                  │
│     Example results:                             │
│     • WiL IT Volunteers 2024 (ID: abc123)       │
│     • Community Outreach Q4 (ID: def456)        │
│     • UCW Summer Project (ID: ghi789)           │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔁 For Each Completed Team...                  │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  ❓ Check: Have We Already Notified?            │
│     (Is this team ID in our list?)               │
│                                                  │
└──────────┬──────────────────┬────────────────────┘
           │                  │
      Yes  │                  │  No
           ▼                  ▼
┌──────────────────┐  ┌─────────────────────┐
│                  │  │                     │
│  ⏭️  Skip This   │  │  ✅ Process This    │
│     Team         │  │     Team            │
│     (Already     │  │     (New            │
│      notified)   │  │      completion)    │
│                  │  │                     │
└──────────────────┘  └──────────┬──────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔗 Extract Scrum Master Relation ID            │
│     (Team points to a person in People's Dir)    │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  👤 Fetch Scrum Master's Record from Notion     │
│     Query People's Directory by relation ID      │
│     Retrieve: Name, Email (Org)                  │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  ✉️  Extract Email Address                      │
│     Get the "Email (Org)" property value         │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔍 Look Up Slack User ID                       │
│     Slack API: users.lookupByEmail               │
│     Input: Scrum Master's email                  │
│     Output: Slack user ID (e.g., U01234ABCD)    │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  💬 Send Direct Message via Slack               │
│     Slack API: chat.postMessage                  │
│                                                  │
│     Message content:                             │
│     "Hi [Name], the team '[Team Name]' has      │
│      been marked as Done. Please review and     │
│      consider disabling the Slack user group    │
│      if applicable."                             │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  ✅ Mark Team as Notified                       │
│     Add team ID to notified list                 │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  📝 Log Action                                  │
│     • Script Logger (technical details)          │
│     • Slack channel (operational summary)        │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔁 Continue to Next Team                       │
│     (Until all completed teams processed)        │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  💾 Save Updated Notified List                  │
│     (Back to Script Properties for persistence)  │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  📊 Log Completion Summary                      │
│     "Processed X teams, sent Y notifications"    │
│                                                  │
└──────────────────────────────────────────────────┘
```

## System Components Explained

### 1. Notion Team Directory Database

**Purpose:** This Notion database tracks all teams, projects, or mandates in your organization, including their current status and responsible parties.

**Required Properties:**

**Team Name (Title Property)**
The primary identifier for the team. This is what appears in the notification to the Scrum Master, so it should be clear and descriptive.

Examples:
- "WiL IT Volunteers 2024"
- "Community Outreach Fall Cohort"
- "UCW Summer Development Project"

**Status (Status or Select Property)**
Indicates the current state of the team or project. The script specifically looks for teams where this property equals "Done" (the exact value is configurable in the script).

Common status values:
- "Active" (currently working)
- "Planning" (not yet started)
- "On Hold" (temporarily paused)
- "Done" (completed—this triggers notifications)
- "Archived" (closed and archived)

**Scrum Master (Relation Property)**
Links to one or more people in the People's Directory database. The script uses the first person in this relation as the notification recipient.

**Important:** This must be a relation to the People's Directory, not just text. Relations allow the script to follow the link and retrieve full contact information.

**Other Properties (Optional):**
You can include additional properties like:
- Start Date
- End Date
- Department
- Team Members (relation)
- Project Description

These don't affect the notification system but provide useful context for team management.

### 2. Notion People's Directory Database

**Purpose:** This database contains detailed information about everyone in the organization. It's the target of the "Scrum Master" relation in the Team Directory.

**Required Properties:**

**Name (Title Property)**
The person's full name, used in notification messages.

**Email (Org) (Email Property)**
The person's organizational email address. This is critical—it must exactly match their Slack email for the lookup to work.

**Important:** The property must be named exactly "Email (Org)" (or you can configure the script to look for a different property name). The script extracts this value to look up the person in Slack.

**Other Properties (Optional):**
The People's Directory typically includes many other properties:
- Role
- Department
- Status
- Start Date
- Phone Number
- Manager (relation)
- Skills

These don't directly affect notifications but make the database more useful for organizational management.

### 3. Google Apps Script (Automation Engine)

**Purpose:** This script orchestrates the entire notification process, coordinating between Notion and Slack.

**Key Functions:**

**notifyScrumMasterOfCompletedMandates() - Main Orchestrator**
This is the entry point that runs when the script is triggered. It:
- Loads configuration from Script Properties
- Retrieves the list of already-notified teams
- Queries Notion for completed teams
- Processes each team (checking if notification needed)
- Sends notifications via Slack
- Updates the list of notified teams
- Logs all activity

**buildNotionFilterPayload(startCursor, filterProperty, filterValue) - Query Builder**
Constructs the JSON payload sent to Notion's database query API. The payload includes:
- A filter to find only teams with the specified status
- Pagination cursor (for handling large datasets)
- Which properties to retrieve in the response

This function abstracts the complexity of Notion's API query format.

**fetchNotionDataWithRetry(apiUrl, headers, payload) - Notion API Caller**
Sends the query to Notion using the resilient `fetchWithRetry` function. It:
- Makes the HTTP POST request to Notion's API
- Handles authentication (includes the Notion API key in headers)
- Parses the JSON response
- Validates that the response is successful
- Throws descriptive errors if something goes wrong

**processNotionResponse(responseJson) - Response Validator**
Checks that Notion's response has the expected structure and doesn't contain error objects. Notion sometimes returns HTTP 200 but includes error information in the JSON body—this function catches those cases.

**extractRelationIds(property, propertyName) - Relation Parser**
Notion relation properties have a specific JSON structure. This function navigates that structure and extracts the array of related page IDs. For the Scrum Master relation, it returns the person's Notion page ID.

**fetchPageProperty(pageId, propertyToExtract, notionApiKey) - Property Fetcher**
Given a Notion page ID (like the Scrum Master's person record), retrieves that full page and extracts a specific property value. Used to get the Scrum Master's email from their People's Directory entry.

**extractPropertyValue(property, propertyName) - Property Parser**
Notion properties have different structures depending on their type (Title, Email, Status, Select, etc.). This function handles all common property types and returns the plain text value. For an email property, it returns the email string.

**getUserIdByEmail(email, token) - Slack User Lookup**
Queries Slack's `users.lookupByEmail` API to convert an email address to a Slack user ID. Returns the user ID or null if not found.

**sendDirectMessageToUser(userId, message, token) - Slack DM Sender**
Sends a direct message to a specific Slack user using the `chat.postMessage` API. Returns true on success, false on failure.

**fetchWithRetry(url, options, maxRetries) - Resilient HTTP Client**
All API calls go through this function for automatic error handling:
- Retries on rate limits (429), respecting Retry-After header
- Retries on server errors (5xx) with exponential backoff
- Logs all retry attempts
- Throws errors after max retries exhausted

**logToSlack(message) - Dual Logger**
Logs messages to both Apps Script Logger (for technical review) and a designated Slack channel (for operational monitoring). Timestamps all messages.

**validateEmail(email) - Email Validator**
Performs basic regex validation on email addresses to catch obvious formatting issues before attempting Slack lookup.

### 4. Script Properties (Persistent Storage)

**Purpose:** Store configuration and state between script executions.

**Configuration Properties:**

**NOTION_API_KEY**
Your Notion integration token (starts with `secret_`). The integration must have read access to both the Team Directory and People's Directory.

**NOTION_TEAM_DB_ID**
The unique identifier of your Team Directory database in Notion. Found in the database URL.

**SLACK_BOT_TOKEN**
Your Slack bot token (starts with `xoxb-`). Must have `chat:write` and `users:read.email` permissions.

**SLACK_LOGGING_CHANNEL_ID**
The ID of the Slack channel where operational logs should be posted (e.g., `C01234ABCDE`).

**State Properties:**

**notifiedCompletedTeamIds**
A JSON-encoded array of Notion page IDs representing teams that have already been notified. Prevents duplicate notifications.

Example stored value:
```json
["abc123def456", "ghi789jkl012", "mno345pqr678"]
```

The script reads this at the start of each run, skips teams in the list, adds newly notified teams, and saves the updated list at the end.

### 5. Notion API Integration

**Purpose:** The bridge for querying and reading data from your Notion workspace.

**Key API Endpoints Used:**

**POST /v1/databases/{database_id}/query**
Queries a database with filters and returns matching pages. The script uses this to find all teams with status "Done."

Request includes:
- Authentication header with Notion API key
- JSON body with filter criteria
- Pagination cursor if retrieving multiple pages of results

Response includes:
- Array of matching pages with their properties
- Pagination information (next cursor if more results exist)
- Metadata about the database

**GET /v1/pages/{page_id}**
Retrieves a specific page by its ID. The script uses this to fetch the full Scrum Master record from the People's Directory.

Response includes all properties of the page with their full values.

**Authentication:**
All requests include an `Authorization: Bearer {NOTION_API_KEY}` header. The Notion integration must be explicitly shared with both databases (done in Notion's database settings).

**Rate Limits:**
Notion's API has rate limits (typically 3 requests per second). The `fetchWithRetry` function handles 429 responses by waiting and retrying.

### 6. Slack API Integration

**Purpose:** Look up users and send direct messages.

**Key API Methods Used:**

**users.lookupByEmail**
Converts an email address to a Slack user ID.

Request: `GET /api/users.lookupByEmail?email={email}`
Response: User object with ID, name, and profile information

Common errors:
- `users_not_found`: Email doesn't match any Slack account
- `invalid_auth`: Token is invalid or lacks permissions

**chat.postMessage**
Sends a message to a channel or direct message.

Request: `POST /api/chat.postMessage`
Body includes:
- `channel`: User ID for DMs, channel ID for channels
- `text`: The message content (plain text or markdown)
- Optional: blocks, attachments, etc.

For direct messages, the channel parameter is set to the recipient's user ID. Slack automatically creates or uses the existing DM conversation.

**Authentication:**
Requests include an `Authorization: Bearer {SLACK_BOT_TOKEN}` header. The bot must have appropriate scopes.

**Required Scopes:**
- `chat:write`: Send messages
- `users:read.email`: Look up users by email

## Setting Up the System

### Prerequisites

Ensure you have:

1. **Notion workspace with:**
   - A Team Directory database with Status and Scrum Master properties
   - A People's Directory database with Email (Org) property
   - Admin access to create integrations

2. **Slack workspace with:**
   - Admin access to create apps and generate tokens
   - Scrum Masters having active Slack accounts

3. **Google Apps Script access:**
   - Ability to create standalone Apps Script projects
   - Understanding of how to set Script Properties

### Step 1: Verify Notion Database Structure

**Check Team Directory:**
1. Open your Team Directory in Notion
2. Verify you have a Status property (Status or Select type)
3. Verify you have a Scrum Master property (Relation type)
4. Confirm the Scrum Master relation points to the People's Directory
5. Note the exact name of your completion status (e.g., "Done")

**Check People's Directory:**
1. Open your People's Directory
2. Verify you have an "Email (Org)" property (Email type)
3. Confirm Scrum Masters have valid email addresses filled in
4. Verify these emails match their Slack account emails

### Step 2: Create Notion Integration

1. In Notion, go to Settings & Members → Integrations
2. Click "Develop your own integrations"
3. Create a new integration named "Scrum Master Notifier"
4. Copy the integration token (starts with `secret_`)
5. Under "Capabilities," ensure "Read content" is enabled

### Step 3: Share Databases with Integration

**Share Team Directory:**
1. Open the Team Directory database
2. Click the "..." menu in the top right
3. Scroll to "Connections"
4. Click "Add connections" and select your integration

**Share People's Directory:**
Repeat the same process for the People's Directory.

**Important:** The integration cannot access databases unless explicitly shared with them.

### Step 4: Get Notion Database IDs

**For Team Directory:**
1. Open the database as a full page in Notion
2. Look at the URL: `https://www.notion.so/workspace/DATABASE_ID?v=...`
3. Copy the DATABASE_ID part (32 characters, letters and numbers)

**For People's Directory:**
Repeat the process to get its database ID.

### Step 5: Create Slack App

1. Go to api.slack.com/apps
2. Click "Create New App"
3. Choose "From scratch"
4. Name it "Scrum Master Notifier"
5. Select your workspace

### Step 6: Configure Slack Scopes

1. In your app settings, go to "OAuth & Permissions"
2. Under "Bot Token Scopes," add:
   - `chat:write`
   - `users:read.email`
3. Click "Install to Workspace"
4. Authorize the permissions
5. Copy the "Bot User OAuth Token" (starts with `xoxb-`)

### Step 7: Create Logging Channel

1. In Slack, create a new channel (e.g., #scrum-notifications)
2. Invite your bot to the channel: `/invite @Scrum Master Notifier`
3. Get the channel ID:
   - Right-click the channel name
   - Select "View channel details"
   - Scroll down to find the channel ID (starts with C)

### Step 8: Create Apps Script Project

1. Go to script.google.com
2. Click "New project"
3. Name it "Scrum Master Notifications"
4. Delete the default code
5. Paste in the notification script code
6. Save the project

### Step 9: Configure Script Properties

In Apps Script:

1. Click the gear icon (Project Settings)
2. Scroll to "Script Properties"
3. Add these properties:
   - `NOTION_API_KEY`: Your Notion integration token
   - `NOTION_TEAM_DB_ID`: Your Team Directory database ID
   - `SLACK_BOT_TOKEN`: Your Slack bot token
   - `SLACK_LOGGING_CHANNEL_ID`: Your logging channel ID
   - `notifiedCompletedTeamIds`: Set to `[]` initially

### Step 10: Customize the Script

In the script code, find and update these constants if needed:

**COMPLETED_STATUS_VALUE**
If your completion status is called something other than "Done" (like "Completed" or "Finished"), update this value.

**SM_EMAIL_PROPERTY_IN_PEOPLE_DB**
If your email property in the People's Directory is named something other than "Email (Org)", update this value.

**Notification Message**
Find the message template in the `sendDirectMessageToUser` call and customize the wording to match your organization's tone.

### Step 11: Test the Script

Before automating:

1. Ensure you have at least one team marked "Done" in Notion
2. Verify that team has a Scrum Master assigned
3. Verify the Scrum Master has an email in the People's Directory
4. In Apps Script, select `notifyScrumMasterOfCompletedMandates` from the function dropdown
5. Click "Run"
6. Authorize the script when prompted
7. Check Execution Log for any errors
8. Check your logging Slack channel for the summary
9. Check that the Scrum Master received the DM

If everything works, you're ready to automate.

### Step 12: Set Up Automated Trigger

1. In Apps Script, click the clock icon (Triggers)
2. Click "Add Trigger"
3. Configure:
   - Function: `notifyScrumMasterOfCompletedMandates`
   - Deployment: Head
   - Event source: Time-driven
   - Type: Day timer
   - Time of day: Choose a time (e.g., 9am-10am for morning notifications)
4. Save the trigger

The script will now run automatically every day.

**Alternative Scheduling:**
- For more frequent checks, use "Hour timer" and select interval
- For less frequent checks, use "Week timer" for weekly notifications

## Common Use Cases

### Scenario 1: Mandate Completion

**Context:** A volunteer team called "WiL IT Volunteers 2024" has completed their 4-month mandate. The project coordinator updates the status in Notion.

**Process:**
1. Coordinator changes status from "Active" to "Done" in Team Directory
2. Later that day (or within hours), the notification script runs
3. Script finds the completed team and identifies the Scrum Master (Maria)
4. Maria receives a Slack DM: "Hi Maria, the team 'WiL IT Volunteers 2024' has been marked as Done. Please review the team and consider deactivating the associated Slack user group if applicable."
5. Maria reviews the team's work, thanks the volunteers, and deactivates the `@wil-it-volunteers2024` Slack group
6. The team ID is stored, so Maria won't receive duplicate notifications

**Time Saved:** Instead of checking Notion daily or relying on someone to remember to notify her, Maria is alerted automatically.

### Scenario 2: Multiple Completions

**Context:** Three different projects finish within the same week.

**Process:**
1. All three are marked "Done" in Notion at different times
2. The next time the script runs, it processes all three
3. Each project's Scrum Master receives their own personalized notification
4. All three Scrum Masters can close out their projects promptly
5. The logging channel shows a summary: "Processed 3 teams, sent 3 notifications"

**Benefit:** Even with multiple completions, nothing gets missed and each Scrum Master gets timely notification.

### Scenario 3: Scrum Master Change Before Completion

**Context:** A project's Scrum Master changes mid-project. The new SM is updated in Notion.

**Process:**
1. The Scrum Master relation in Team Directory is updated to point to the new SM
2. When the project completes, the script reads the current Scrum Master
3. The notification goes to the new SM (not the old one)
4. The right person receives the closure responsibility

**Benefit:** The system always notifies the current Scrum Master, even if assignments have changed.

### Scenario 4: Missing Email

**Context:** A team is marked "Done" but the Scrum Master's People's Directory entry doesn't have an email filled in.

**Process:**
1. Script finds the completed team
2. Script retrieves the Scrum Master's record
3. Script attempts to extract the email but finds it empty
4. Script logs a warning: "Scrum Master for team 'XYZ' has no email address. Skipping notification."
5. Message is logged to both Apps Script logs and Slack logging channel
6. An admin sees the log and adds the missing email
7. On the next run, the script successfully sends the notification

**Benefit:** The system doesn't fail silently—it logs issues clearly for human intervention.

### Scenario 5: Duplicate Prevention

**Context:** A team was marked "Done" last week and the Scrum Master was notified. The team's status hasn't changed.

**Process:**
1. The script runs today and finds the team (still marked "Done")
2. Script checks its list of already-notified teams
3. Finds this team's ID in the list
4. Skips the team without sending another notification
5. Logs: "Team 'ABC' already notified, skipping"

**Benefit:** Scrum Masters don't receive annoying duplicate notifications for the same completed team.

## Advanced Features

### Pagination Support

If you have many completed teams, Notion might return results in multiple pages. The script handles this automatically:

**How It Works:**
- Notion returns up to 100 results per query
- If there are more results, the response includes a `next_cursor`
- The script makes another query with that cursor to get the next page
- This continues until all results are retrieved

**Benefit:** The system works whether you have 5 completed teams or 500.

### Customizable Notification Message

The message sent to Scrum Masters can be customized to match your organization's needs. Find the message template in the code and modify it to include:

- Specific instructions (links to runbooks, for example)
- Your organization's terminology
- Additional context from the team record
- Formatting with markdown for better readability

**Example Customization:**
```javascript
const message = `Hi ${scrumMasterName}! 👋

The team *${teamName}* has been marked as Done in our Team Directory.

*Next steps:*
1. Review the team's deliverables and outcomes
2. Thank team members for their contributions
3. Consider deactivating the \`@${teamHandle}\` Slack user group
4. Update project documentation: [Link to docs]

Questions? Reach out in #project-management.`;
```

### Multiple Scrum Masters

Currently, the script notifies the first person in the Scrum Master relation. If you want to notify all Scrum Masters (in cases where multiple people share responsibility):

**Modification:**
Instead of taking the first relation ID, loop through all relation IDs and send a notification to each person.

### Status Change History

You could extend the system to track when teams moved to "Done" status by adding timestamps to the notification record. This provides historical data on project completion rates.

### Integration with Other Systems

The notification could trigger additional automations:

- Automatically create a project retrospective template in Notion
- Add a task to an archive checklist
- Update a project portfolio dashboard
- Send an email summary to senior leadership

## Troubleshooting Guide

### Problem: No Notifications Being Sent

**Possible Causes:**
- No teams are marked "Done" in Notion
- All "Done" teams have already been notified
- The script isn't running (trigger not configured)

**How to Fix:**
1. Check Notion to see if any teams have the completion status
2. Check Apps Script Executions to see if the script is running on schedule
3. Check the Apps Script logs to see what the script is finding
4. Temporarily mark a test team as "Done" to verify the flow

### Problem: Scrum Master Didn't Receive DM

**Possible Causes:**
- Scrum Master's email in Notion doesn't match their Slack email
- Scrum Master doesn't have a Slack account
- Slack API call failed
- The bot doesn't have permission to DM this user

**How to Fix:**
1. Check the Apps Script logs for the specific error
2. Verify the email in Notion matches Slack exactly
3. Check the Slack logging channel for error messages
4. Manually verify the Scrum Master can receive DMs from bots (some Slack settings restrict this)
5. Test the `getUserIdByEmail` function manually with that email

### Problem: Error "Notion Database Not Found"

**Possible Causes:**
- The `NOTION_TEAM_DB_ID` is incorrect
- The Notion integration doesn't have access to the database
- The database was deleted or moved

**How to Fix:**
1. Verify the database ID in Script Properties matches the database URL
2. Check that the integration is connected to the database (in Notion, database settings → Connections)
3. Verify the integration token hasn't been revoked

### Problem: Error "Invalid Notion Integration Token"

**Possible Causes:**
- The token was entered incorrectly
- The token was revoked
- The integration was deleted

**How to Fix:**
1. Go to Notion's integration settings and verify the token
2. Copy the token carefully (it's long and easy to miss characters)
3. Re-save it in Script Properties
4. If necessary, create a new integration and update all references

### Problem: Some Teams Not Being Found

**Possible Causes:**
- The status value in Notion doesn't exactly match `COMPLETED_STATUS_VALUE` in the script
- Status property name is different than expected
- The filter is case-sensitive

**How to Fix:**
1. Check the exact spelling and capitalization of your completion status in Notion
2. Update the `COMPLETED_STATUS_VALUE` constant in the script to match exactly
3. Check that the Status property is named correctly

### Problem: Duplicate Notifications Sent

**Possible Causes:**
- The `notifiedCompletedTeamIds` property isn't being saved properly
- Multiple instances of the script are running
- The team was unmarked and remarked as "Done"

**How to Fix:**
1. Check Script Properties to see if `notifiedCompletedTeamIds` is being updated
2. Verify only one trigger is configured for this script
3. Check the Apps Script logs to see if the save operation is succeeding
4. Consider adding team name + timestamp to the notification to help identify duplicates

### Problem: Script Times Out

**Possible Causes:**
- Too many completed teams to process in one run
- Notion or Slack API is slow to respond
- The script is hitting rate limits repeatedly

**How to Fix:**
1. Run the notification script more frequently (process fewer teams per run)
2. Add pagination limits to process a maximum number of teams per run
3. Check Notion and Slack status pages for API issues
4. Review retry logic to ensure it's not waiting too long

## Maintenance and Best Practices

### Regular Maintenance Tasks

**Weekly:**
- Review the Slack logging channel for any unusual errors
- Verify notifications are being sent successfully
- Check that completed teams are being marked as notified

**Monthly:**
- Review the list of notified teams (in Script Properties)
- Consider archiving or clearing very old entries
- Verify Scrum Masters are receiving and acting on notifications
- Check execution logs for any patterns of failures

**Quarterly:**
- Test the entire flow with a dummy team
- Verify database structures haven't changed
- Check that all Scrum Masters still have valid Slack accounts
- Review and update the notification message if needed

**Annually:**
- Rotate Notion integration token
- Rotate Slack bot token
- Review the script code for optimization opportunities
- Update documentation to reflect any changes

### Best Practices

**Maintain Clean Data:**
- Ensure every team has a Scrum Master assigned
- Keep email addresses up to date in the People's Directory
- Use consistent status values (don't have "Done", "Complete", and "Finished")
- Regularly review and update team statuses

**Monitor Proactively:**
- Set up Slack notifications for the logging channel
- Check logs before and after major Notion changes
- Test after adding new Scrum Masters
- Keep a record of when the script fails and why

**Document Your Process:**
- Write instructions for Scrum Masters on what to do when notified
- Document what "Done" means in your organization
- Create runbooks for common script issues
- Keep track of customizations you've made

**Plan for Transitions:**
- Update Scrum Master assignments before people leave
- Have a backup Scrum Master for critical teams
- Document the notification system for future admins
- Test the system when organizational structure changes

### Security Considerations

**Protect Your Tokens:**
- Store tokens only in Script Properties, never in code
- Don't share tokens with unauthorized people
- Rotate tokens periodically
- Revoke tokens immediately if compromised

**Limit Access:**
- Only give Apps Script editing access to authorized admins
- Use Google Workspace permissions to control script access
- Limit Notion integration permissions to only what's needed (read-only is sufficient)
- Monitor Apps Script execution logs for unusual activity

**Privacy:**
- The system sends notifications only to the assigned Scrum Master (not broadcast)
- Email addresses are used only for Slack lookup, not stored elsewhere
- Consider data privacy regulations when storing notification history
- Document what data is collected and how it's used

## Benefits Summary

**For Scrum Masters:**
- Immediate notification when teams complete
- No need to manually monitor Notion daily
- Clear prompt to take closure actions
- Historical record of notifications received

**For Project Coordinators:**
- Confidence that completions won't be overlooked
- Automatic handoff to Scrum Master for closure
- Reduced need to manually notify people
- Clear accountability for follow-up

**For Leadership:**
- Visibility into project completions (via logging channel)
- Assurance that closure processes are followed
- Metrics on completion rates and response times
- Audit trail of all notifications sent

**For the Organization:**
- Systematic project closure process
- Reduced administrative overhead
- Timely cleanup of resources (like Slack groups)
- Professional, consistent communication
- Nothing falls through the cracks

---

*This documentation covers the Scrum Master Notification system. For information about other Grey-box automation systems, see the related documentation.*

