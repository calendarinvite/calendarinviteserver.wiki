6- Stage Attendees for Cancelled Event - Technical Overview
Overview
The Stage Attendees for Cancelled Event function in the Calendar Invite Server (CIS) is responsible for identifying all attendees of a cancelled event and queuing cancellation notifications for processing. This ensures that all invitees receive proper cancellation notifications in a structured and automated manner.
AWS Services Utilized
●	AWS Lambda: Handles event attendee staging.
●	Amazon SQS (Simple Queue Service): Manages event cancellation requests.
●	Amazon DynamoDB: Retrieves attendee records for a specific event.
●	Amazon SNS (Simple Notification Service): Publishes cancellation notifications.
Functionality Breakdown
1. Event Processing Flow
1.	Trigger: The function is triggered by an SQS event notification.
2.	Retrieve Attendee List:
○	Queries DynamoDB to fetch attendees of the cancelled event.
3.	Queue Cancellations:
○	Formats attendee details for cancellation.
○	Publishes cancellation requests to SNS.
4.	Cleanup:
○	Deletes successfully processed messages from SQS.
2. Key Functions
lambda_handler(event, _)
●	Iterates through each record in the SQS event.
●	Calls process_request_from to stage attendee cancellation requests.
process_request_from(record)
●	Extracts event cancellation details.
●	Queries attendee records from DynamoDB.
●	Queues cancellations for all affected attendees.
●	Deletes the processed message from SQS.
get_attendee_list(uid)
●	Queries DynamoDB to retrieve all attendees for the cancelled event.
queue_cancellation_for_processing(event, attendees)
●	Publishes an SNS message for each attendee to notify them of the cancellation.
delete_successfully_processed_sqs(message)
●	Removes successfully processed messages from SQS to prevent retries.
3. Data Handling
DynamoDB Records
●	Attendee Record:
○	pk: event#<uid>
○	sk: attendee#<email>
○	Stores attendee information and participation status.
Environmental Variables Used
●	REGION: AWS Region for execution.
●	DYNAMODB_TABLE: Name of the DynamoDB table.
●	SQS_URL: URL of the SQS queue for processing event cancellations.
●	EVENT_CANCELLATION_REQUEST: SNS topic ARN for cancellation notifications.
Error Handling
●	Missing Attendee Records: If no attendees are found, the function logs the issue and exits.
●	SNS Publishing Failures: Logged for troubleshooting but do not halt execution.
●	Exception Logging: Logs errors to facilitate debugging.
Summary
The Stage Attendees for Cancelled Event function ensures that all affected attendees are notified when an event is cancelled. By leveraging AWS Lambda, SQS, DynamoDB, and SNS, this function automates the cancellation notification process for efficiency and reliability.
