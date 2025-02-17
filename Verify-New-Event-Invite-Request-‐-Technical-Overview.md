Verify New Event Invite Request - Technical Overview
Overview
The Verify New Event Invite Request function in the Calendar Invite Server (CIS) ensures that event invitations are authorized before they are sent to attendees. It validates organizer status, invite limits, and potential restrictions to prevent unauthorized or excessive event invites.
AWS Services Utilized
●	AWS Lambda: Handles invite verification processing.
●	Amazon SQS (Simple Queue Service): Manages event invite verification requests.
●	Amazon DynamoDB: Stores event and organizer data for validation.
●	Amazon SNS (Simple Notification Service): Publishes notifications for verified invites.
Functionality Breakdown
1. Event Processing Flow
1.	Trigger: The function is triggered by an SQS event notification.
2.	Retrieve Event Details:
○	Queries DynamoDB to fetch event and organizer information.
3.	Validation Checks:
○	Ensures the invitee has not blocked the organizer.
○	Verifies that the organizer account is not suspended.
○	Checks bulk invite authorization and invite limits.
4.	Approve or Deny Invite:
○	If all validations pass, the request is approved and published to SNS.
○	If any validation fails, the request is denied.
5.	Cleanup:
○	Deletes successfully processed messages from SQS.
2. Key Functions
lambda_handler(event, _)
●	Iterates through each record in the SQS event.
●	Calls process_request_from to validate the event invite request.
process_request_from(record)
●	Extract event invite details.
●	Queries DynamoDB to fetch event information.
●	Runs validation checks to determine whether the invite should be sent.
●	Deletes the processed message from SQS.
verified_to_send(request, event)
●	Check if the invitee has blocked the organizer.
●	Verifies that the organizer's account is active.
●	Ensures bulk sending requests meet authorization and invite limits.
attendee_has_blocked(organizer, attendee)
●	Queries DynamoDB to check if an attendee has blocked the organizer.
account_is_suspended_for(organizer)
●	Check if the organizer's account is marked as suspended in DynamoDB.
bulk_validation_failed(origin, organizer, event)
●	Ensures bulk invite requests comply with organizer permissions and event invite limits.
send_notification_of_verified(request, event)
●	Publishes an SNS message to approve and process the event invite.
delete_successfully_processed_sqs(message)
●	Removes successfully processed messages from SQS to prevent retries.
3. Data Handling
DynamoDB Records
●	Event Record:
○	pk: event#<uid>
○	Stores event metadata, including invite limits and organizer details.
Environmental Variables Used
●	REGION: AWS Region for execution.
●	DYNAMODB_TABLE: Name of the DynamoDB table.
●	SQS_URL: URL of the SQS queue for processing event invite verification.
●	NEW_EVENT_INVITE: SNS topic ARN for approved invites.
Error Handling
●	Invalid Invite Requests: The request is logged and skipped if a required field is missing.
●	Authorization Failures: The request is denied and logged if an organizer or invitee is restricted.
●	Exception Logging: Logs errors to facilitate debugging.
Summary
The Verify New Event Invite Request function ensures that event invites are properly validated before sending. By leveraging AWS Lambda, SQS, DynamoDB, and SNS, this function prevents unauthorized or excessive invite sending while maintaining event integrity.
