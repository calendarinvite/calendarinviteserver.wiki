4-Update Event - Technical Overview

Overview
The Update Event function in the Calendar Invite Server (CIS) is responsible for modifying existing event details, ensuring that updated event data is recorded in the system and notifications are sent to affected attendees.
AWS Services Utilized
●	AWS Lambda: Handles event update processing.
●	Amazon SQS (Simple Queue Service): Manages event update requests.
●	Amazon DynamoDB: Stores and updates event records.
●	Amazon SNS (Simple Notification Service): Publishes update notifications.
Functionality Breakdown
1. Event Processing Flow
1.	Trigger: The function is triggered by an SQS event notification.
2.	Retrieve Existing Event:
○	Queries DynamoDB to fetch the original event details.
3.	Compare and Update:
○	Checks if any event details have changed.
○	Updates the event record if modifications exist.
4.	Send Notifications:
○	Publishes update requests to SNS.
5.	Cleanup:
○	Deletes successfully processed messages from SQS.
2. Key Functions
lambda_handler(event, _)
●	Iterates through each record in the SQS event.
●	Calls process_request_from to update the event record.
process_request_from(record)
●	Extracts update details from the request.
●	Queries DynamoDB to fetch the original event.
●	Updates the event if necessary.
●	Publishes an SNS notification.
●	Deletes the processed message from SQS.
get_event_uid_from(uid)
●	Queries DynamoDB to retrieve the original event record.
event_updated(original_event, new_event)
●	Compares the new and original event to determine if an update is needed.
update_event(original_event, new_event)
●	Updates the event record in DynamoDB.
●	Increments the event sequence number.
send_notification_of_updated(event)
●	Publishes an SNS message to notify attendees of the update.
delete_successfully_processed_sqs(message)
●	Removes successfully processed messages from SQS to prevent retries.
3. Data Handling
DynamoDB Records
●	Event Record:
○	pk: event#<uid>
○	sk: event#<uid>
○	Stores event metadata including timestamps, status, and organizer details.
Environmental Variables Used
●	REGION: AWS Region for execution.
●	DYNAMODB_TABLE: Name of the DynamoDB table.
●	SQS_URL: URL of the SQS queue for processing event updates.
●	EVENT_UPDATED: SNS topic ARN for update notifications.
Error Handling
●	Invalid Update Requests: If a required field is missing, the request is logged and skipped.
●	DynamoDB Update Failures: Logged for troubleshooting but do not halt execution.
●	Exception Logging: Logs errors to facilitate debugging.
Summary
The Update Event function ensures that changes to event details are recorded and communicated efficiently. By leveraging AWS Lambda, SQS, DynamoDB, and SNS, this function automates the update process while maintaining data integrity and attendee awareness.
