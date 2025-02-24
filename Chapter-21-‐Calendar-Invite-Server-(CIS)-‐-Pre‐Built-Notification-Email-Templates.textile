21 -Calendar Invite Server (CIS) - Pre-Built Notification Email Templates
Overview

The Calendar Invite Server (CIS) includes a set of pre-built notification email templates designed to provide event-related updates to users. These templates are essential for communicating event creation, status updates, attendee reports, and other key notifications. The emails are structured in HTML and styled for optimal rendering in email clients.
Location in CICD File Structure
The email templates are located in the following directory within the CIS CICD structure:
Location: ../cis-cicd/data/email-templates
These templates can be modified to reflect each implementation's own branding and language.
Email Template Breakdown
1. Event Limit Reached Notification
●	Purpose: Notifies users when they have exceeded their event creation limit.
●	Key Features:
○	Friendly message informing users of the limit.
○	Encourages users to upgrade or manage their event usage.
○	Provides links to support and documentation.
2. Failed Event Notification
●	Purpose: Alerts users that an event creation attempt has failed.
●	Key Features:
○	Clearly states the error and potential causes.
○	Recommends retrying event creation using supported email clients.
○	Provides support and troubleshooting resources.
3. New Event Notification
●	Purpose: Confirms successful creation of a new event in CIS.
●	Key Features:
○	Displays key event details (Event Name, Organizer, EventID).
○	Provides direct links to event management pages.
○	Encourages users to start inviting attendees.
4. Successful Enrollment Notification
●	Purpose: Confirms that a user has successfully subscribed or registered for CIS services.
●	Key Features:
○	Acknowledges enrollment and welcomes the user.
○	Includes links to helpful resources such as documentation and pricing.
○	Serves as a reference for users regarding their subscription.
5. Attendee Report Notification
●	Purpose: Delivers a report on attendee activity for a specific event.
●	Key Features:
○	Includes key event details (Event ID).
○	Provides an attached CSV report with attendee data.
○	Explains how to use the data for engagement analysis.
6. Development Version - New Event Notification
●	Purpose: A development/test version of the new event notification.
●	Key Features:
○	Similar to the New Event Notification but linked to a test environment.
○	Allows developers to test event creation workflows before production deployment.
Common Design Elements
●	HTML Structure: Each template is written in XHTML 1.0 Transitional for maximum compatibility.
●	Responsive Design: Uses inline styles for email client consistency.
●	Branding: Includes Calendar Snack (to be updated for CIS branding) logos and color schemes.
●	Dynamic Data: Some templates include placeholders (e.g., {uid}, {summary}, {mailto}) for dynamically inserting event-specific details.
●	Footer & Legal Notices: Each email includes a footer with a disclaimer, copyright notice, and support links.
Next Steps
●	Branding Update: Replace "Calendar Snack" references with "Calendar Invite Server".
●	Testing: Ensure all templates render properly in common email clients.
●	Customization Options: Provide guidelines for users to modify templates as needed.
This document serves as a technical reference for integrating and managing CIS email notifications.
