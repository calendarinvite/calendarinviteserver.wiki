[AWS CALENDAR INVITE SERVER](https://www.calendarinvite.com/s/calendar-invite-server/?utm_source=substack&utm_medium=menu)
Don't Panic - Sending Millions of Calendar Invites is permitted on AWS

Why Send Calendar Invites ? - Permission based Calendar Invites are better than emails for Event based Marketing
[GREG HANCHIN](https://substack.com/@calendarinvite)
FEB 23, 2025

![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb7adadd5-ef52-43a1-8f42-5cab588bddf3_1770x1071.png)
Create,Read,Update and Delete for Calendar Invite Server (CIS) is done by the Calendar Clients of the Organizers.

The Calendar Invite Pipeline for SES

Sending a calendar invite to the AWS SES mailbox for the Calendar Invite Server (CIS) gets data into the pipeline and assigns an Event UID for the calendar invite data. The sender's email becomes the Organizer's Name in the Database.
Anytime the data is changed in the organizer's Calendar Client and saved, it is resent to the AWS SES email box and updated in the Calendar Invite Server pipeline. 

We mechanically mimic the Calendar Client to the AWS Serverless Functions we have built for Create, Read, Update and Delete, starting with using the email address you configure for your users to send their calendar invites to be processed using a series of functions we expose in the Calendar Invite Server code through the APIS and LAMBDA functions available on [GitHub](https://github.com/calendarinvite/calendarinviteserver).

![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F91d74757-f574-458b-988d-ffc470953866_1343x769.png)
The AWS Calendar Invite Server Pipeline

In the NBA game schedule in this posting, we sent the calendar invites to the AWS SES box configured called create@calendarsnack.com and displayed the data in the Dashboard for Sending and Data Collection of the Calendar Invites for customer campaigns using there AWS Server-less stack.

![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F30f73bb7-c390-412a-927f-7882f9fcfb29_1342x762.png)

An alternative to sending the single Calendar Invite to the configured Email box is a batch method of saving a List of Events as a CVS with the correct labels as an attachment file and sending it to the Email Box as a registered organizer. 
This function takes the File, parses the events using the Calendar Invite ETL Functions we built, and preps the data for the same APIs.
Think of the Worlds Sporting Events for Professional, College, and High School as an example of streaming to the Upcoming Events Page from bulk uploading tens of thousands of events in an automated pipeline.


![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc7aa0948-499e-480b-bffe-d30ee048f76e_1344x759.png)


The Calendar Receipt data is tracked for each of the independent calendar invites sent.

Event Organizer Dashboard


![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F635b6d8b-a75c-44f7-aecd-7ae374d64770_1072x609.png)


Once the data is in the Calendar Invite Sever you can now use the API’s and Functions to send calendar invite using AWS SES.
We include these four solution as a starter in the Calendar Invite Server application front end. I walk through these below. 

How - Embedded Calendar Invite Pages

![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F75645d48-f3f8-4fca-a628-934bc23ece43_1158x658.png)


The Get API request is formatted with the VUE.JS application to insert the Calendar Invites into the page in chronicle order with the exposed calendar invite details. The Email Box is adjacent to the Calendar Invite data on the page. When a customer puts the email address in the box, they can click the button and receive the calendar invite from the Calendar Invite API #3. 
How? - I generated the Upcoming Events Pages in the Calendar Invite Server interface which took less than 5 minutes to generate and get the URLS to publish and promote the events coming up. 

[See the NBA Calendar Invite Page here](https://app.calendarsnack.com/invite/9q0v3mdc2rqbuic5lfbvgk0jp8lobous852dfq81/upcoming/up001?img1=true&link1=https%3A%2F%2Fcalendarsnack.com%2Fwp-content%2Fuploads%2F2023%2F05%2Fgeneric-logo-3.png&img2=true&link2=https%3A%2F%2Fcalendarsnack.com%2Fwp-content%2Fuploads%2F2024%2F03%2Fbehnam-norouzi-2_l3lUpn4vE-unsplash-scaled.jpg&opt1=darkred&opt2=true&opt3=true&opt4=true&opt5=true&opt6=true&opt7=true&opt8=true&opt9=true&opt10=true)

How - Sending Calendar Invites in a Batch 


![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1fd30e36-247a-4209-b72b-72c2a7c8f71a_1343x748.png)


The Get API request is formatted with the VUE.JS application to insert a Email List into the browser with a wait command of two seconds to insert the email address into the Calendar Invite Send API #3. 
How? I took my email list and saved as .TXT and uploaded to the interface and then selected my event and then gave the send button interface a “YES” to validate the send. 
Big How? This interface above was built to send in batches of 1,000 in the browser. It works really well for quick jobs such as sending out a calendar invite instead of a reminder email. 
We do have another drop box concept interface that is designed to send 10,000 in a batch which we have done for customers. That is not exposed here. 
It’s part of the Calendar Invite Server API’s and Lambdas if you purchase the Calendar Invite Server. 
Think MailChimp, Send Grid, AWS PinPoint Large List Managers. This is the large untapped market to send millions of calendar invites by OEMS and Email Marketing Agencies that we built the AWS Calendar Invite Server for.

How - RSVP Button 

![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F28eeb8bd-3812-4913-be3f-57d7f630d7ca_1343x756.png)


10 years ago we created the RSVP Button. 
That was prior to the AWS build we are in now. 1 Millions Calendar Invite Sends, 4000 free customers across the world on AWS SES. 18 Countries. Using native language to populate the Calendar Invites is still a cool to see. 


![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcc21a5b5-e0b9-4fa8-9159-d7b6039ac199_1336x757.png)


How - Send a calendar invite to the AWS SES Mailbox. This kicks off a function in the Calendar Invite Server and sends back to the organizer email address the RSVP Button code is ready to embed into the email marketing platform. 
When the CTA embed is inserted into the Email Marketing platform a Calendar Invite is sent and tracked and the user is sent to a landing page of their choice. 


![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6b6b0db1-87a8-40ec-b6db-d5e693a7cced_1347x765.png)


Once the RSVP Button code is deployed it’s run through the standard testing process with the Email Marketing Vendors prior to sending. 
If there are any changes needed then the Organizer can go back and tweak those in the calendar invite sent to the calendar invite server and those changes will flow to the RSVP Button.

How - Calendar Invite data is collected and Reported


![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F687955bd-a5c2-49e3-9578-03a3f54b2997_1342x754.png)


The Calendar Invite Server APIs and Functions collect and store Calendar Invite Receipt Data in the AWS storage layer from any Calendar Invites sent on the AWS SES account. 
Anytime the data is changed on the Calendar Invite sent from the Organizer to the Calendar Invite Server, the AWS data pipeline is updated and the new Calendar Invite data is sent to customers Calendar Client that received a calendar invite from the AWS UID registered with service. Data Changes, Event Updates, Venue Changes and Time Changes. 
All that data is gathered in the Data reporting panels and APIs in the example above. 

How - Calendar Invite Server Data for Organizers and Domain works


![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F327dcb50-b4b5-4906-bfb6-f0c5a3cc140b_1341x758.png)

Users within the AWS Domain can see the individual data sets in the Dashboards as well as the Domain Super User. Or all User data within the domain. 

![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5883898d-2d7d-449e-8ce4-a23cb99201b7_1355x753.png)


The detailed breakdown within the search window of all events and detailed search in the search bar.

 
![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1393f769-4925-4fd9-8a1c-0b6167edd629_1335x756.png)


Here is a more detailed view for an event I sent to earlier today as we staged data for the demo and screen shots.