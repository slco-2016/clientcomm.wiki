# Purpose of section
The intent of this section is to describe each table and how it relates to other tables in the database. Observations on opportunities for improvement will also be made for each table. I will aim to list the tables alphabetically here.

## Alerts feed
The alerts feed table is pretty straightforward. It's purpose is to hold all alerts that are read by users. Table name is `alerts_feed`. 

* `alert_id`: Unique id for the alert
* `user`: Foreign key pointing to a user `id` (who the alert is intended for)
* `created_by`: Another foreigh key pointing to who created the alert
* `subject`: Text that shows up bold and large for the user to see when reviewing alerts
* `message`: The extended alert text when the alert is viewed
* `open`: Boolean value, indicates whether or not the message has already been viewed (once true, alert is not shown again to that user)
* `created`: Date time for when the alert was created

## Attachments
The attachments table (table name `attachments`) is intended to hold links to S3-stores files that hold attachments submitted to ClientComm from Mailgun. In the future this should also hold multimedia that is sent and received through Twilio.

* `id`: Unique id for this table.
* `'key`: Key that allows access to the S3 file
* `contentType`: e.g. Image (PNG), etc.
* `created`: Date time
* `email_id`: From the `emails` table, a many-to-one relationship linking attachments to an email (which in turn points to a messages row)

In the future, we also need to add support to point directly to a message in situations where a message is received with multimedia from Twilio, for example.

## Close out surveys
Table name is `client_closeout_surveys`. This table arguably could be removed from the application. When a user (a case manager, typically) closes out a client or transfers them, they are prompted to perform a short survey. This survey helps us understand ClientComm's impact and feeds into useful metrics for the administrator, such as the gauge that lists what percent of the clients that were closed out were closed out successfully (as self reported by the case managers). 

* `survey_id`: Unique id
* `client`: Foreign key pointing to a client account from the `clients` table
* `closeout_status`: Survey result, string status text
* `most_common_method`: Survey result, string status text
* `likelihood_success_without_cc`: Survey result, ordinal (1-5)
* `helpfulness_of_cc`: Survey result, string status text
* `most_often_discussed`: Survey result, string input
* `created`: Date time of when row was created/inserted