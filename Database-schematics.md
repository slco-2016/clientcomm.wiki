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

## Groups

## IBM Sentiment Analysis

## Messages

## Notifications

## Organization Owners

## Organizations

## Outbound voice messages

## Phone numbers

## Password Resets

## Recordings

## Tag Relations

## Tags

## Template Use

## Templates
