8-Send Event Update - Technical Overview
Overview
The Send Event Update function in the Calendar Invite Server (CIS) is responsible for processing and sending updated calendar invitations to attendees. It ensures that attendees receive properly formatted iCal updates when event details change.
AWS Services Utilized
●	AWS Lambda: Handles event update processing.
●	Amazon SES (Simple Email Service): Sends calendar update emails to attendees.
●	Amazon SQS (Simple Queue Service): Manages event update requests.
●	Amazon DynamoDB: Stores attendee records and event update history.
Functionality Breakdown
1. Event Processing Flow
1.	Trigger: The function is triggered by an SQS event notification.
2.	Extract Update Details:
○	Retrieves event update data from the SQS message.
3.	Send Update:
○	Generates a properly formatted iCal update.
○	Sends the update via SES.
4.	Cleanup:
○	Deletes successfully processed messages from SQS.
2. Key Functions
lambda_handler(event, _)
●	Iterates through each record in the SQS event.
●	Calls process_request_from to handle each update request.
process_request_from(record)
●	Extracts event update details.
●	Sends the update notice to the attendee.
●	Deletes the processed message from SQS.
send_update(request)
●	Formats and sends an iCal update via SES.
●	Uses the subject CalendarSnack Event Updated: <event summary>.
get_ical(request)
●	Generates an iCal formatted event update.
delete_successfully_processed_sqs(message)
●	Removes successfully processed messages from SQS to prevent retries.
3. Data Handling
DynamoDB Records
●	Attendee Record:
○	pk: event#<uid>
○	sk: attendee#<email>
○	Stores attendee information and update history.
Environmental Variables Used
●	REGION: AWS Region for execution.
●	DYNAMODB_TABLE: Name of the DynamoDB table.
●	SENDER: Email address used for sending updates.
●	RSVP_EMAIL: Email used for collecting RSVP responses.
●	SQS_URL: URL of the SQS queue for processing event updates.
Error Handling
●	Invalid Update Requests: If a required field is missing, the request is logged and skipped.
●	Email Sending Failures: Logged for troubleshooting but do not halt execution.
●	Exception Logging: Logs errors to facilitate debugging.
Summary
The Send Event Update function ensures attendees receive timely and accurate event updates. AWS Lambda, SES, SQS, and DynamoDB work together to efficiently deliver and track event modifications.
