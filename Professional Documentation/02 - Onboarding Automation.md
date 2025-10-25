# Automated Onboarding System

## Overview

The Automated Onboarding System transforms how Grey-box brings new team members into the organization. Instead of manually copying information between systems, this automation instantly moves new hire data from a simple Google Form into Notion databases and triggers personalized Slack welcome messages.

New team members experience a seamless, professional onboarding process while administrative staff save hours of repetitive data entry work.

## How It Works (Simple Explanation)

Imagine you're welcoming a new team member named Sarah. Here's what happens automatically:

**Step 1:** Sarah (or HR) fills out the onboarding form with basic information: name, email, role, department, and start date.

**Step 2:** The moment the form is submitted, a behind-the-scenes script activates, reading all of Sarah's information.

**Step 3:** The script creates a new entry in Notion's People Directory with all of Sarah's details, properly formatted and organized.

**Step 4:** Simultaneously, the script updates the Team Directory in Notion, linking Sarah to her team and department.

**Step 5:** SlackBot automatically sends Sarah a warm welcome message with helpful onboarding information.

All of this happens in seconds, completely automatically.

## Visual Process Flow

```
┌──────────────────────────────────────────────────┐
│                                                  │
│  📝 New Hire Fills Onboarding Form              │
│     (Name, Email, Role, Department, etc.)       │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  📊 Google Sheets Receives Form Response        │
│     (Data stored in "Notion Database" sheet)    │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  ⚙️  Apps Script Trigger Activates              │
│     (Runs automatically on form submission)      │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  🔍 Script Validates Information                │
│     • Checks all required fields are filled      │
│     • Formats dates and text properly            │
│     • Validates email format                     │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  📤 Script Sends Data to Notion API             │
│     (Secure authenticated request)               │
│                                                  │
└──────────┬───────────────────┬───────────────────┘
           │                   │
           ▼                   ▼
┌──────────────────┐  ┌─────────────────────┐
│                  │  │                     │
│  👥 People's     │  │  👥 Team           │
│     Directory    │  │     Directory      │
│                  │  │                     │
│  New entry       │  │  Team link         │
│  created with    │  │  created           │
│  full profile    │  │                     │
│                  │  │                     │
└──────────────────┘  └─────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  💬 SlackBot Retrieves Data from Notion         │
│     (Reads new team member information)          │
│                                                  │
└─────────────────┬────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────┐
│                                                  │
│  ✉️  Welcome Message Sent to New Hire           │
│     • Personalized greeting                      │
│     • Team information                           │
│     • Next steps and resources                   │
│                                                  │
└──────────────────────────────────────────────────┘
```

## System Components Explained

### 1. Google Form (Onboarding Form)

**Purpose:** This is where new team member information enters the system. It's designed to be simple and quick to fill out.

**Typical Fields:**
- Full Name
- Personal Email
- Organizational Email
- Phone Number
- Role/Position
- Department
- Team Assignment
- Start Date
- Manager Name
- Employment Type (Full-time, Part-time, Contract, Volunteer)

**Who Uses It:** HR staff, department managers, or new team members themselves (depending on your organization's process).

### 2. Google Sheets (Notion Database Sheet)

**Purpose:** This sheet acts as the temporary holding area for form responses and the trigger point for automation.

**What Happens Here:**
- Every form submission creates a new row automatically
- Each row contains all the information from one form submission
- The Apps Script monitors this sheet continuously
- Once processed, the data remains as a backup record

**Important Note:** Users don't need to touch this sheet directly. It updates automatically when forms are submitted.

### 3. Google Apps Script (Automation Engine)

**Purpose:** This is the invisible worker that makes everything happen automatically.

**Key Functions:**

**Data Validation**
The script checks that all required information is present and properly formatted. If something is missing or incorrect, it logs the issue for human review rather than creating incomplete records.

**Format Transformation**
Google Forms, Notion, and Slack all expect data in slightly different formats. The script translates between these formats automatically, ensuring compatibility.

**API Communication**
The script speaks to Notion's API using secure authentication tokens, sending properly formatted requests to create or update database entries.

**Error Handling**
If Notion's servers are temporarily unavailable or return an error, the script logs the issue and can retry the operation automatically.

### 4. Notion API

**Purpose:** This is the communication bridge between Google Apps Script and your Notion workspace.

**How It Works:**
- The script sends an HTTPS request with the new team member's data
- Notion's API validates the request and authentication
- If everything is correct, Notion creates or updates the database entries
- The API sends back a confirmation with the unique IDs of created records

**Security:** The API uses a secret integration token that only your Apps Script has access to. This ensures no unauthorized systems can add or modify data.

### 5. People's Directory (Notion Database)

**Purpose:** This is your organization's central directory of all team members, past and present.

**Information Stored:**
- Personal details (name, contact information)
- Role and position information
- Department and team assignments
- Start date and employment status
- Onboarding completion status
- Manager relationships
- Skills and certifications

**Benefits:**
- Single source of truth for all personnel information
- Easy to search and filter
- Can generate reports and views for different departments
- Tracks historical information even after people leave

### 6. Team Directory (Notion Database)

**Purpose:** This database organizes people into teams, departments, and projects.

**How It Links:**
The Team Directory doesn't duplicate information from the People's Directory. Instead, it creates "relations" (links) to people. Think of it as a filing system that organizes the same people into different groups.

**Example:**
Sarah might appear in:
- The "Marketing Team" entry
- The "Q1 Product Launch" project entry
- The "Montreal Office" location entry

All of these entries link back to her single record in the People's Directory.

**Benefits:**
- See all team members at a glance
- Easily move people between teams
- Track team composition over time
- Generate org charts and team views

### 7. SlackBot Integration

**Purpose:** This component reads information from Notion and generates welcome messages in Slack.

**How It Works:**
- The SlackBot monitors the People's Directory for new entries
- When it detects a new team member, it retrieves their information
- It generates a personalized message using a template
- The message is sent as a direct message to the new team member

**Message Content Typically Includes:**
- Warm welcome greeting with the person's name
- Their role and team information
- Who their manager is
- Links to onboarding resources
- Next steps they should take
- Who to contact with questions

## Setting Up the Automation

### Prerequisites

Before setting up the automation, ensure you have:

1. **Google Workspace Access**
   - Permission to create Google Forms
   - Access to create and edit Google Sheets
   - Ability to create Apps Script projects

2. **Notion Workspace Access**
   - Admin permissions to create integrations
   - Ability to create or modify databases
   - Understanding of database structure

3. **Slack Workspace Access**
   - Permission to create or configure bots
   - Ability to generate API tokens
   - Access to test with actual users

### Step 1: Create the Google Form

Create a new Google Form with all the fields you need for onboarding. Make sure to clearly label required fields versus optional ones.

**Best Practices:**
- Keep the form as short as possible
- Use dropdown menus for standardized fields (like departments)
- Include help text for fields that might be confusing
- Set email validation on email fields
- Make only truly essential fields required

### Step 2: Link Form to Google Sheet

When creating the form, link it to a Google Sheet (Google Forms has this option built in). Name the sheet something clear like "Notion Database" or "Onboarding Responses."

### Step 3: Create Notion Databases

Set up two databases in Notion:

**People's Directory:**
Create properties that match your form fields. Common properties include:
- Name (Title property)
- Email (Org) (Email property)
- Role (Text property)
- Department (Select property)
- Start Date (Date property)
- Status (Status property)

**Team Directory:**
Create properties to organize teams:
- Team Name (Title property)
- Team Members (Relation to People's Directory)
- Department (Select property)
- Status (Status property)

### Step 4: Create Notion Integration

In Notion, go to Settings & Members → Integrations → Create new integration. Give it a name like "Onboarding Automation" and note the integration token (it looks like `secret_XXX...`). You'll need this later.

**Important:** After creating the integration, you must explicitly share both databases with it. Go to each database, click the "..." menu, and add your integration under "Connections."

### Step 5: Install the Apps Script

In your Google Sheet, go to Extensions → Apps Script. This opens the script editor. Paste in the onboarding automation code.

### Step 6: Configure Script Properties

In the Apps Script editor, go to Project Settings → Script Properties. Add these properties:

- `NOTION_API_KEY`: Your Notion integration token
- `PEOPLE_DB_ID`: The database ID of your People's Directory
- `TEAM_DB_ID`: The database ID of your Team Directory
- `SLACK_BOT_TOKEN`: Your Slack bot token (if using Slack integration)

**Finding Notion Database IDs:**
Open the database in Notion and look at the URL. The database ID is the long string of letters and numbers:
`notion.so/workspace/DATABASE_ID?v=...`

### Step 7: Set Up the Trigger

In Apps Script, go to Triggers (clock icon on the left). Create a new trigger with these settings:

- Function: `onFormSubmit` (or whatever your main function is named)
- Deployment: Head
- Event source: From spreadsheet
- Event type: On form submit

This tells Apps Script to run your automation code every time someone submits the onboarding form.

### Step 8: Test the System

Submit a test form response with fictional data. Watch what happens:

1. Check the Google Sheet to see the response recorded
2. Check Apps Script logs (View → Logs) to see if the script ran
3. Check Notion to see if the new entries were created
4. Check Slack (if configured) to see if the welcome message was sent

If anything doesn't work, the logs will tell you what went wrong.

## Common Use Cases

### Scenario 1: New Full-Time Employee

**Context:** HR is onboarding a new software developer named Alex who starts next Monday.

**Process:**
1. HR fills out the onboarding form with Alex's information
2. Alex's profile appears instantly in the People's Directory
3. Alex is automatically linked to the "Software Development" team in Team Directory
4. Alex receives a Slack welcome message with first-day instructions
5. HR sees Alex appear in all the right Notion databases and can proceed with other onboarding tasks

**Time Saved:** What used to take 15-20 minutes of manual data entry now takes 30 seconds.

### Scenario 2: Volunteer Onboarding

**Context:** Grey-box is bringing on 15 new volunteers for a community project.

**Process:**
1. Each volunteer receives a link to the onboarding form
2. They fill it out individually (or batch submission is done by coordinator)
3. All 15 profiles are created in Notion simultaneously
4. All are linked to the "Volunteers 2025" team automatically
5. Each receives a personalized welcome message in Slack
6. The volunteer coordinator sees everyone properly organized in Notion

**Time Saved:** What used to take hours of manual work now completes in minutes, and volunteers get immediate confirmation they're properly onboarded.

### Scenario 3: Contractor Assignment

**Context:** A contractor named Jordan is joining for a 3-month project.

**Process:**
1. The project manager submits Jordan's information via the form
2. Jordan's profile is created with "Contractor" employment type
3. Jordan is linked to both the specific project team and the general contractors group
4. Jordan receives a welcome message with project-specific information
5. The profile includes the contract end date for easy tracking

**Time Saved:** No back-and-forth emails with HR. Jordan is set up and welcomed immediately.

## Troubleshooting Guide

### Problem: Form Submitted but Nothing Happened

**Possible Causes:**
- The Apps Script trigger isn't set up correctly
- The script doesn't have permission to run
- An error occurred during execution

**How to Fix:**
1. Go to Apps Script and check Executions (left sidebar)
2. Look for the most recent run and check if it succeeded or failed
3. If it failed, click on it to see the error message
4. Common fixes:
   - Re-authorize the script if permissions expired
   - Check that all Script Properties are correctly set
   - Verify the Notion integration has access to both databases

### Problem: Entry Created in Notion but Information is Wrong

**Possible Causes:**
- Form fields don't match the expected Notion properties
- Data transformation logic needs adjustment
- Form submission contained unexpected values

**How to Fix:**
1. Check the mapping in the Apps Script between form fields and Notion properties
2. Verify field names match exactly (including capitalization and spaces)
3. Look at the raw form response in Google Sheets to see what was actually submitted
4. Adjust the script's mapping logic if needed

### Problem: Slack Welcome Message Wasn't Sent

**Possible Causes:**
- SlackBot isn't configured to monitor the People's Directory
- The new team member doesn't have a Slack account yet
- The Slack bot token is invalid or lacks permissions

**How to Fix:**
1. Verify the new team member has an active Slack account
2. Check that their email in Notion exactly matches their Slack email
3. Verify the Slack bot has `chat:write` and `users:read.email` permissions
4. Check Slack bot logs for error messages
5. Test the bot manually by having it look up the user by email

### Problem: Duplicate Entries Were Created

**Possible Causes:**
- The form was submitted multiple times
- The script ran multiple times for a single submission
- Manual entry was created before the automation ran

**How to Fix:**
1. Check the Google Sheets responses tab to see if there are duplicate submissions
2. Delete duplicate entries manually in Notion
3. Consider adding duplicate detection logic to the script
4. Train users not to submit the form multiple times

### Problem: Script is Slow or Times Out

**Possible Causes:**
- Notion API is experiencing delays
- The script is making too many API calls
- Internet connectivity issues

**How to Fix:**
1. Check Notion's status page to see if they're having issues
2. Optimize the script to make fewer API calls if possible
3. Add error handling to retry failed requests
4. Consider breaking up large operations into smaller batches

## Maintenance and Updates

### Regular Maintenance Tasks

**Monthly:**
- Review execution logs for any recurring errors
- Check that form submissions are processing successfully
- Verify Notion database structures haven't been accidentally modified

**Quarterly:**
- Review and update welcome message templates if needed
- Check that all Script Properties and tokens are still valid
- Test the entire flow with a dummy submission

**Annually:**
- Rotate Notion integration tokens for security
- Rotate Slack bot tokens
- Review the entire process for improvement opportunities
- Update documentation if any processes have changed

### When to Update the Script

You may need to modify the Apps Script code when:

- Adding new fields to the onboarding form
- Changing Notion database structures
- Adding new team categories or departments
- Modifying business logic (like status values or validation rules)
- Integrating with additional systems

**Important:** Always test changes in a development environment before updating the production script. Keep a backup of the working code.

## Benefits Summary

**For HR and Admin Staff:**
- Eliminate repetitive data entry
- Reduce onboarding time from hours to minutes
- Minimize human error in data transfer
- Focus on high-value interpersonal aspects of onboarding

**For New Team Members:**
- Immediate confirmation they're in the system
- Professional, consistent onboarding experience
- Quick access to organizational information
- Clear sense of their role and team from day one

**For Managers:**
- New team members appear in systems immediately
- No delays waiting for HR to process paperwork
- Accurate team rosters in Notion
- Easy to track who's starting when

**For the Organization:**
- Scalable onboarding that works for 1 person or 100
- Complete audit trail of all onboarding activity
- Consistent process followed every time
- Data stays synchronized across all systems

---

*This documentation covers the onboarding automation system. For information about other Grey-box automation systems, see the related documentation.*

