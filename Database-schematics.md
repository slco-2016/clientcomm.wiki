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
* `client`: Foreign key (Fkey) pointing to a client account from the `clients` table
* `closeout_status`: Survey result, string status text
* `most_common_method`: Survey result, string status text
* `likelihood_success_without_cc`: Survey result, ordinal (1-5)
* `helpfulness_of_cc`: Survey result, string status text
* `most_often_discussed`: Survey result, string input
* `created`: Date time of when row was created/inserted

## Clients
Clients are those who are in communication with the primary users of the application (case managers). 

* `clid`: Unique id, derived from "client" and "id"
* `cm`: User (case manager) who is responsible for client; hold over from previous naming convention
* `first`: Client's first name
* `middle`: Client's middle name
* `last`: Client's last name
* `dob`: Date of birth (date time, though it should really just be date)
* `otn`: Offender tracking number, this is Salt Lake County Fellowship specific and should be generalized to be 1 of 2 available identifying IDs that can be added to the client
* `so`: Sherriff's number, this is Salt Lake County Fellowship specific and should be generalized to be 1 of 2 available identifying IDs that can be added to the client
* `active`: Boolean indicating whether the client is currently on an active account
* `updated`: Date time for when client last had either communication inbound or when that client was updated in terms of attribute edits
* `created`: Date time
* `color_tag`: If `null` the color is automatically rendered as gray, otherwise it is a foreign key linking to the color tag table that is available to case managers as a grouping mechanism

## Users table
This is the primary users table and is named `cms`. This is a name that needs an update as it refers to case managers (hence, the "c" and "m"). "Users" would be a better name. Either way, the users table is also the table associated with user accounts and the table that clients point to, to determine where they "belong" in terms of what department, organization, etc. Transferring a user from one person or department to another consists of changing the user id that it is pointing it to, to one that is associated with a different account and department, etc.

* `cmid`: User (case manager) id
* `org`: Fkey pointing to a an organization table row
* `first`: First name
* `middle`: Middle name
* `last`: Last name
* `email`: Email address
* `pass`: Password
* `position`: Text entry that user can modify themselves to describe their role in the organization
* `admin`: Boolean that defaults to `false`, deprecated (was used to determine if account was administrative or not, may be used in the future for accounts that have more database administrative duties)
* `active`: Boolean that defaults to `true`, states whether account is active or not, if account not active, then the case manager can't log in to it
* `superuser`: Boolean that defaults to `false`, deprecated (but may be utilized later)
* `updated`: Date time
* `created`: Date time
* `class`: String value that needs to be one of these options: owner, supervisor, support, primary. Owners run the organization and can see and have administrative rights over all departments. Supervisors have the same authority but can only see their own department. Support staff can facilitate account management across all departments in an organization. Primary users are standard users using ClientComm to communicate with their caseload.
* `department`: Fkey pointing to the department that owns the user
* `is_away`: Boolean that defaults to `false`, but when true will trigger automatic response to messages when contact is made to that case manager (user)
* `away_message`: The message that is sent to a client when they reach out to a user that their `is_away` attribute is set to `true`
* `email_alert_frequency`: An integer value that sets how often (in hours) that a user wants to receive updates on whether they have a message or not from at least one of their clients

## Color tags table
Color tags (table name `color_tags`) are created by a user to help them organize their clients. When they are viewing their clients, they can add a client to a certain color tag that they have created, thereby color coding the client. Users can create as many color tags as they would like and are free to select the color as they see fit.

![Color creator](https://github.com/slco-2016/wiki-images/blob/master/images/color-tag-create.png?raw=true)
Above: Image shows what the interface looks like when creating a new message.

* `color_tag_id`: Unique row id.
* `name`: Text name for the color tag. Viewable by the user/creator of the tag.
* `color`: A string that provides an `rgb` value which is inserted in the `CSS` to change the color of (and, thus, tag) the client.
* `created_by`: Who created the tag. This user is the one who can edit the tag and how tags are selected and attributed to clients.
* `active`: Boolean value. Inactive color tags are not removed but are no longer visible to the user. We keep them to track use of colors and tags.
* `created`: Date time value.

## Communication connections
This table (name `commconns`) connections unique communication methods with clients. That is when a new communication method is created for a client, 2 things are created. First, a communication (`comms` table) had a row added with the `value` of that communication (e.g. a phone number if it is a cell or landline). Then, a `commconn` row is created that points to both that client and that `comms` table row that has the phone number. If another client also has that number added to their profile, then a new `commconns` row is created where the `comms` table row it points to is the same as the one that was created for the first client.

* `commconnid`: Unique row id.
* `client`: Foreign key that points to the users table (which is currently named `cms` for case managers).
* `comm`: Foreign key that points to the `comm` table. This links the table row to a specific communication device.
* `retired`: Date time value. If the value is `null`, then the `commconn` is still in use. We ignore `retired` values when showing current communication options for a given client.
* `created`: Date time value.

## Communications
This table (name `comms`) has unique communication values only. No two phone numbers, for example, are the same here. This table is not linked with clients and instead relies on the `commconns` table to link a unique communication method with a client.

* `commid`: Unique id for row in table.
* `type`: String value that is from a set of options (categories). Options are `cell`, `landline`, `email`.
* `value`: String value that has either the phone number of the email address for that communication.
* `description`: A name for the device (it will default to the name of the first `commconn` that is created for a `comm`).
* `updated`: Date time value.
* `created`: Date time value.

## Conversations
Table is named `convos`. Table links messages to clients and case managers. Conversations are between two foreign keys: a case manager (user) and a client. Transfer series of text messages from one case manager to another by simply repointing the value in the user/case manager column.

* `convid`: Unique id for conversation table row.
* `cm`: User that the conversation points to (this is a foreign key). The use of the letters "c" and "m" is because we had prior referred to users as case managers.
* `client`: Foreign key for client.
* `subject`: The name of the conversation. Oftentimes, names are created automatically, but the user often has the option to create it themselves. Subject can be visible to the client if the medium supports a subject (for example, emails do).
* `open`: Boolean value. New messages are attached to the currently open conversation (only one conversation should be open at a time). If no conversations are open, then a new one is automatically created between that client and that user.
* `accepted`: Boolean value. If a conversation is not accepted, the user is forced to accept or reject that conversation. No new messages are sent to that case manager's conversation if there is an identical conversation going on with another client (involving the same communication methods and client) at that time.
* `updated`: Date time value. If a conversation is more than five days old (since last update) when a new message arrives (and the conversation is still open), then a new message is automatically created.
* `created`; Date time value.

## C-Tracks Integration
This table should likely be removed from a more generalized release. The intent of this table is to perform data analysis from data pulled from C-Tracks (the Salt Lake County case management system) with ClientComm data. A similar table should be created for each city or county that ClientComm is deployed in to allow for cross analysis against the main system. That said, perhaps these should be built on a case-by-case basis and not integrated into the system.

* `id`: A unique identifier for this table.
* `imported`: 
* `oi_clid`: Foreign key that points to the `clients` table.

## Department Supervisors
Table is named `department_supervisors`. The purpose of this table is to keep track who is set up as a supervisor in charge of a department. Each department needs at least one supervisor.

* `supervisor_id`: Unique id for each row, incrementing.
* `department`: Foreign key points to the `departments` table.
* `supervisor`: Foreign key pointing to who that user is that is the supervisor of the department.
* `active`: Boolean value. We don't delete users that are turned off or removed from being supervisor just for record keeping purposes.
* `created`: Date time value.

## Departments
Table name is `departments`.

* `department_id`: Department id is a unique row id.
* `organization`: Foreign key pointing to an organization table.
* `name`: String value for the name of a department. This is editable by the owner(s) of the organization.
* `phone_number`: This is a foreign key pointing to the phone numbers table which associated a phone number with a certain department. A phone number can be associated with more than one department in an organization.
* `created_by`: Foreign key pointing to who created the row.
* `active`: Boolean that indicates whether a department is currently active. All users within a department must be moved to another department before it can be closed.
* `created`: Date time value.

## Emails
Table is named `emails`. The table is a support table for messages that helps when viewing all messages that are associated with a conversation (or all conversation messages in a stream with a client and a user). Emails table is pointed to by a messages table row (many message table rows may point to the same email). Emails table rows are pointed to by the `attachments` table.

* `id`: Unique row id.
* `raw`: A JSON object that is the content of the post request from Mailgun to ClientComm's webhook.
* `cleanBody`: Just the message string portion of the email text.
* `from`: What email (in string form) this message is from.
* `to`: Another JSON object, this time as a list of email address that are who this message was sent to (each list object contains two keys, `address` and `name`).
* `created`: Date time value.
* `messageId`: For reference from Mailgun.

## Group Members
Table is names `group_members`. This table acts a link, managing who (clients) is in a given group. Clients can be in many groups at the same time.

* `group_member_id`: Primary key.
* `group`: Foreign key that points to a row in the `groups` table. 
* `client`: Foreign key that points to a row in the `clients` table.
* `active`: Boolean value indicating if this is a current situation. If a client is removed from a group, the row is changed from `active` being `true` to being `false`. 
* `created`: Date time value.

## Groups
Table name is `groups`. This table keeps track of what groups have been created by users (case managers). Clients are attached to a group with the `group_members` table (see above table description).

* `group_id`: Unique id.
* `name`: String value, created by the user who makes the new group.
* `user`: Foreign key pointing to who created the group (a user, case manager). Whoever created a group is the only one that can edit that group as well. Groups are only visible to the user that created them.
* `active`: Boolean indicating whether a group is in use or has been discarded.
* `created`: Date time value.
* `last_used`: Date time value.

## IBM Sentiment Analysis
Table is named `ibm_sentiment_analysis`. Table keeps track of IBM values that are required. 

* `ibm_sentiment_analysis_id`: Unique id.
* `sentiment`: Text string. Three options are provided and recorded as a result of IBM's API: "negative," "positive," and "neutral." 
* `ibm_request_sid`: A unique id that links the analysis to IBM's response (which was bundled into the Twilio post to ClientComm).
* `tw_sid`: The Twilio id that was provided identifying, uniquely, the message that was send to ClientComm via their post request/webhook.

## Knex migrations
Two tables will be created by Knex - `knex_migrations` and `knex_migrations_lock`. These two tables will manage the migrations that are held in the `migrations/` folder in the root of ClientComm's repository. This information is automatically created and managed by the Knex library. If you want to learn more about the table schema and about the library more broadly, visit its [main site](knexjs.org).

## Messages
Table name is `msgs`. This table handles all messages received from or sent to a client. Messages link to conversations, as well as the `emails` table (which then holds more information about emails and attachments).

* `msgid`: Unique id.
* `convo`: Foreign key that points to a row in the `convos` table (conversations).
* `comm`: Foreign key that points to a communication in `comms` table. When retrieving information about the communication a message used, the `comms` table row must first be retrieved and then the relevant communication connection for that client from the `commconns` table.
* `content`: This is the message body and contains text if the message was a phone call (if it was successfully transcribed) or if it was sent via Twilio's SMS.
* `inbound`: A boolean value that indicates whether the message was sent by or from a client.
* `read`: A boolean value that indicates whether or not the message has been read yet.
* `tw_sid`: An id that is used by Twilio to reference that message in perpetuity.
* `tw_status`: A string value that indicates the last known/received status of the message being sent or received through Twilio.
* `created`: Date time value.
* `status_cleared`: Boolean that defaults to `false`. When `false`, a scheduled job will check the messages Twilio id and make sure that the message was either successfully or unsuccessfully completed. It will continue to check until the message is more than 5 minutes old, at which point it will mark the value here as `true` and send an email warning the user who created it that something is amiss.
* `email_id`: This will point to an email row from the `emails` table if the message is not a standard SMS but instead an email. It will be `null` otherwise.
* `sent_to`: This value will show what number or email that the message was sent to. This can be helpful for understanding what department (by phone number associated) the message was intended for. This is default `null`.
* `recording_id`: A foreign key that is defaulted to `null`. The key will point to the `recordings` table which includes information for sharing a link to an S3 bucket that will host the message left by the client.

## Notifications
Table name is `notifications`. Table includes a list of all notifications that were created. When the send date is reached, this prompts the creation of and sending out of a new message on behalf of the case manager, automatically.

* `notificationid`: Unique id.
* `cm`: Points to the user (initials stand for case manager) who this message will be sent on behalf of.
* `client`: Points to the client who will be receiving this message.
* `comm`: Points to the communication method (device) that the message will be sent to.
* `subject`: This string value is the subject and will only be visible to the client if they are communicating via email. Otherwise, it is just for record keeping purposes on behalf of the user (case manager).
* `message`: This is text that contains the message body to be sent out.
* `created`: Date time value.
* `updated`: Date time value.
* `send`: When in GMT the message should be sent.
* `repeat`: Currently unused aspect of the table. The idea will be to support a message being repeated for `x` days before the final send date. Defaults to `false`. Boolean true would result in following the frequency indicated in the next column.
* `frequency`: This is not currently used and is left `null`. The idea would be to use this column to indicate the number of times that the message would want to be repeated before the date here.
* `sent`: Boolean indicating whether this message was successfully sent or not. If it was, then this is set to `true` (it defaults to `false`). Once it is true, we don't check it any more to see if it needs to be sent/repeated/etc.
* `closed`: Another boolean that is default to `false`. If it is true, then we ignore it, even if it is not yet sent. This would be a case of a user cancelling an upcoming notification.
* `repeat_terminus`: A date time value that would be used in assisting the operations of a repeat notification strategy. Default is `null`.
* `ovm_id`: This foreign key points to the outbound voice messages table. This table holds links to voice recordings. This value would be not `null` in the case of a 

## Organization Owners
Still debating if this table needs to exist. Table name is `organization_owners`. We currently do not use it but the idea is that it would function pretty similarly to the department supervisors table and allow there to be many owners of an organization. Currently, we just tag a client as "owner" and that class allows them to have all the perks of being an owner of the organization they are a part of. I see this table as potentially being redundant. For these same reasons, the department supervisors table might also be redundant.

## Organizations
Table name is `orgs`. This table is intended to create and manage all the different organizations within a given instance of this application. This allows for multi-tenancy.

* `orgid`: Unique id.
* `name`: String value created by an owner for an organization being created.
* `phone`: Value that defaults to `null`. If it is not null, it will be the value that the Twilio redirect will redirect to in situation where an error occurs and the application needs to push the client calling in out to the front desk help. The number for Salt Lake County, for example, should be their front desk number.
* `email`: Master email (might likely be the email for the owner of the organization).
* `expiration`: Date time value that is currently not used but would be for terms to make sure that an organization is allowed to continue to use the application over time.
* `allotment`: Integer that could be used to cap the number of users (case managers) on a given organization's account.
* `created`: Date time value.
* `tz`: The time zone that the organization is based in. All messages to and from the organization, as well as all notifications time settings will be set in accordance with this time zone.

## Outbound voice messages
Table is name `outbound_voice_messages`. This is a special table for voice message recordings that are set to be sent out. It, like emails, are then attached to messages table rows.

* `id`: Unique id.
* `delivery_date`: Date that the voice message is intended to be sent.
* `last_delivery_attempt`: Date time value.
* `recording_key`: Key for S3 bucket.
* `call_sid`: Twilio id.
* `RecordingSid`: Twilio id.
* `delivered`: Boolean value.
* `commid`: Communication method used (or planned to be used).
* `updated`: Date time value.
* `created`: Date time value.

## Phone numbers
At the moment, this table is manually updated with new rows by the developer who purchases new numbers on Twilio and then adds the related information from that to the table in a new row. The table is called `phone_numbers`.

* `phone_number_id`: Unique id.
* `organization`: Foreign key, points to an organizations from the `orgs` table.
* `created`: Date time value.
* `value`: Integer that holds the 11 number length value of the number.

## Password Resets
This table handles all password resets, which are instigated by a user when they can not remember or otherwise want to reset their password. The link for the ability to create a new password is sent to their email. That unique value is held for 24 hours in our database, as well. The table is called `pwresets`.

* `pwresid`: Unique id.
* `cmid`: User (case manager, as they were previously called) id. This is a foreign key that points to the `cms` table.
* `uid`: Unique key that is matched with the one provided in the emailed link to allow a client to reset their password.
* `email`: String value.
* `created`: Date time value.
* `expiration`: Date time value. Should be 24 hours after it was created.

## Recordings
This table handles all voice recordings (voice messages) related to ClientComm that are stored in the related AWS S3 bucket(s).

* `id`: Unqiue id.
* `recording_key`: Key for the AWS S3 bucket.
* `call_to`: The number that the voice call is going to (11 digit number).
* `RecordingSid`: Twilio id for the recording from their post request.
* `transcription`: Text string. Usually this only works on voice messages under 30 seconds long that are inbound. See Twilio's [documentation](https://www.twilio.com/docs/api/rest/transcription) for more details.
* `comm_id`: Foreign key pointing to communication method used from `comms` table.
* `updated`: Date time value, defaults to `null`.
* `created`: Date time value.

## Tag Relations
Table name is `tag_relations`. This table has not been operationalized yet. The idea would be that a tag relation would be created linking a tag to something - be it an organization, a conversation, a template, whatever. This is why each of those primary "nouns" from the application are listed as a column option here in this table. 

* `tag_relation_id`: Unique id.
* `tag`: Foreign key to a tag.
* `created_by`: Foreign key to a user.
* `org`: Foreign key to an organization from `orgs` table.
* `casemanager`: Foreign key to a user. Defaults to `null`.
* `client`: Foreign key to a client. Defaults to `null`.
* `convo`: Foreign key to a conversation. Defaults to `null`.
* `commconn`: Foreign key to a communication connection. Defaults to `null`.
* `template`: Foreign key to a template. Defaults to `null`.
* `created`: Date time value.

## Tags
Table name is `tags`. This is currently not being used in the app but would allow (with the other template tables) for the user to tag just about anything they wanted to.

* `tag_id`: Unique id.
* `org`: Foreign key to an organization.
* `casemanager`: Foreign key that points to a user (who created it).
* `tag_name`: Created by the user who makes the tag.
* `created`: Date time value.

## Template Use
Table name is `template_use`. This table could be used to keep track of every time a template is used and help manager track utilization of templates by the users in their organization but currently it is not in use.

* `template_use_id`: Unique id.
* `template`: Foreign key pointing to a template from the `templates` table.
* `used_on`: Date time value.
* `used_by`: Foreign key that points to a user (e.g. case manager).
* `sent_to`: Foreign key pointing to the client the template was used on.

## Templates
Table name is `templates`.

* `template_id`: Unique id.
* `org`: Foreign key that points to an organization.
* `casemanager`: Foreign key that points to a user (e.g. case manager).
* `client`: Foreign key pointing to a client (`null` by default and not usually used).
* `content`: The body of the template, which is what is auto-population into the message when a template is selected to be used.
* `created`: Date time value.
* `updated`: Date time value.
* `active`: Boolean indicating that 
* `title`: Text that names the template, created by the user who made the template.
