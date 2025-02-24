9- Send Event Cancellation - Technical Overview
Overview
The Send Event Cancellation function in the Calendar Invite Server (CIS) handles the process of notifying attendees about canceled events. It ensures that cancellation emails are sent in iCal format and updates the event status accordingly.
AWS Services Utilized
●	AWS Lambda: Handles event cancellation processing.
●	Amazon SES (Simple Email Service): Sends cancellation emails to attendees.
●	Amazon SQS (Simple Queue Service): Manages cancellation requests.
●	Amazon DynamoDB: Stores attendee and event records.
Functionality Breakdown
1. Event Processing Flow
1.	Trigger: The function is triggered by an SQS event notification.
2.	Extract Event Details:
○	Retrieves cancellation request details from the SQS message.
3.	Send Cancellation:
○	Generates an iCal formatted cancellation notice.
○	Sends the cancellation email via SES.
4.	Cleanup:
○	Deletes successfully processed messages from SQS.
2. Key Functions
lambda_handler(event, _)
●	Iterates through each record in the SQS event.
●	Calls process_request_from to handle each cancellation request.
process_request_from(record)
●	Extracts cancellation details.
●	Sends the cancellation notice to the attendee.
●	Deletes the processed message from SQS.
send_cancellation(request)
●	Formats and sends an iCal cancellation via SES.
●	Uses the subject CalendarSnack Event Cancelled: <event summary>.
get_ical(request)
●	Generates an iCal formatted cancellation invite.
delete_successfully_processed_sqs(message)
●	Removes successfully processed messages from SQS to prevent retries.
3. Data Handling
DynamoDB Records
●	Attendee Record:
○	pk: event#<uid>
○	sk: attendee#<email>
○	Stores attendee information and cancellation status.
Environmental Variables Used
●	REGION: AWS Region for execution.
●	DYNAMODB_TABLE: Name of the DynamoDB table.
●	SENDER: Email address used for sending cancellations.
●	RSVP_EMAIL: Email used for collecting RSVP responses.
●	SQS_URL: URL of the SQS queue for processing event cancellations.
Error Handling
●	Invalid Cancellation Requests: If a required field is missing, the request is logged and skipped.
●	Email Sending Failures: Logged for troubleshooting but do not halt execution.
●	Exception Logging: Logs errors to facilitate debugging.
Summary
The Send Event Cancellation function enables seamless processing of event cancellations, ensuring attendees are promptly notified. AWS Lambda, SES, SQS, and DynamoDB work together to efficiently deliver and track cancellation notifications.
