Notify Organizer of Successful Event Creation - Technical Overview
Overview
The Notify Organizer of Successful Event Creation function in the Calendar Invite Server (CIS) informs event organizers when their event has been successfully created. This notification ensures transparency and confirms that the event has been properly registered in the system.
AWS Services Utilized
●	AWS Lambda: Handles event processing and notification dispatch.
●	Amazon SES (Simple Email Service): Sends confirmation emails to organizers.
●	Amazon SQS (Simple Queue Service): Manages event creation messages in the queue.
●	AWS CodeCommit: Stores the email notification template.
Functionality Breakdown
1. Event Processing Flow
1.	Trigger: The function is triggered by an SQS event notification.
2.	Extract Event Details:
○	Retrieves event details from the SQS message.
○	Loads the email template from AWS CodeCommit.
3.	Send Notification:
○	Sends a confirmation email via SES to notify the organizer.
4.	Cleanup:
○	Deletes successfully processed messages from SQS.
2. Key Functions
lambda_handler(event, _)
●	Iterates through each record in the SQS event.
●	Calls process_request_from to handle the event notification.
process_request_from(record)
●	Extracts event details from the message.
●	Loads the email template from CodeCommit.
●	Sends the email notification to the organizer.
●	Deletes the processed message from SQS.
get_event_notification_email_template(event)
●	Retrieves the email template from AWS CodeCommit.
●	Dynamically replaces placeholders ({mailto}, {summary}, {uid}, {events}) with event-specific details.
delete_successfully_processed_sqs(message)
●	Removes successfully processed messages from SQS to prevent retries.
3. Data Handling
Email Notification Format
●	Recipient: The email address of the event organizer (mailto field).
●	Template: Stored in AWS CodeCommit.
●	Subject: Defined by SUBJECT environmental variable.
●	Sender: Defined by SENDER environmental variable.
Environmental Variables Used
●	REGION: AWS Region for execution.
●	SUBJECT: Subject line for the email notification.
●	SENDER: Sender email address for notifications.
●	NEW_EVENT_NOTIFICATION_EMAIL: Path to the email template in CodeCommit.
●	CODECOMMIT_REPO: Name of the CodeCommit repository storing the template.
●	SQS_URL: URL of the SQS queue for event notifications.
Error Handling
●	Failed Email Notifications: Logged for troubleshooting, but failures do not impact CIS functionality.
●	Missing Email Templates: If the template is unavailable, an error is logged and the message remains in SQS for retry.
●	Exception Logging: Logs errors to facilitate debugging.
Summary
The Notify Organizer of Successful Event Creation function ensures that organizers receive confirmation when an event is successfully created. This improves system transparency and user confidence. AWS Lambda, SES, SQS, and CodeCommit work together to efficiently deliver these notifications.
