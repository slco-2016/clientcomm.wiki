# Purpose of section
The intent of this section is to describe each table and how it relates to other tables in the database. Observations on opportunities for improvement will also be made for each table. I will aim to list the tables alphabetically here.

## Alerts feed
The alerts feed table is pretty straightforward. It's purpose is to hold all alerts that are read by users. 

* `alert_id`: Unique id for the alert
* `user`: Foreign key pointing to a user `id` (who the alert is intended for)
* `created_by`: Another foreigh key pointing to who created the alert
* `subject`: Text that shows up bold and large for the user to see when reviewing alerts
* `message`: The extended alert text when the alert is viewed
* `open`: Boolean value, indicates whether or not the message has already been viewed (once true, alert is not shown again to that user)
* `created`: Date time for when the alert was created