Now we'll go through the steps to write a simple application named "My Status". The application will allow a user of a Forum to enter a status code and text describing their current activity, for example, (busy, "At work") or (not busy, "Walking the dog").

Any member of the Forum may update their status at any time. The Forum administrator can view a list of the forum members and their current status.

For this application, we'll need the following:
* Type
  * MyStatusCode enum containing status code values
* Model
  * MyStatus property model
  * MyStatusList list model
  * MyStatusForm form model
* Tasks
  * MY_STATUS -- The user's current status with links to other tasks
  * MY_STATUS_UPDATE -- The update state form
  * MY_STATUS_LIST -- The administrator's list of all users' status
* View
  * my-status -- view for the MY_STATUS task 
  * my-status-update -- view for the MY_STATUS_UPDATE task
  * my-status-list -- view for the MY_STATUS_LIST task


