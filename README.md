# HR New Hiring Email Workflow

## Overview
This workflow functions as a lightweight HR assistant that captures new employee forms OR offboarding forms. It categorizes the form, updates the HR registry on Google Sheets, alerts the team via Slack, and auto-generates either welcome emails or an offboarding checklist via Gmail.

## Nodes Used
- **Webhook - New Employee Form**: Triggers when HR pushes a form submission.
- **IF - New Hire or Offboard?**: Conditional logic to route the request depending on its nature.
- **Google Sheets - Add to HR Registry**: Logs employee detail/statuses in a central HR sheet.
- **Gmail**: Sends a Welcome Email for new hires or Offboarding Tasks for leavers.
- **Slack - Announce New Hire**: Shares the addition of a new staff member to the company channel.
- **Code - Build Offboarding Checklist**: Programmatically constructs offboarding actions via JavaScript.

## Setup Requirements
- Google OAuth (Sheets & Gmail)
- Slack credentials
