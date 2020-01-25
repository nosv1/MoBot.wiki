### Video: [MoBot Commands: Google Sheets to Discord](https://youtu.be/iKHpn0ma6es)
***
### Create a Table
**Format:** `@MoBot#0697 table create [spreadsheet_url]`  
**Input:** `@MoBot#0697 table create https://docs.google.com/spreadsheets/d/17hl8bxAvtSMqWPMFtihj5l4l_F8cET_-tqFDQrrXpe0/edit?folder=1S-97wiO-PIlnI7HJr-LBJtDEj2SJJmKr#gid=0`  
**Output:** MoBot displays an editor to allow defining a table.  
  
**Notes:**
  * If MoBot does not have permissions to view the table, it will send the user a private message with the email to share the Google Spreadsheet with.
***
### Edit/Delete a Table
**Format:** `@MoBot#0697 table edit/delete [table_message_id]`  
**Input:** `@MoBot#0697 table edit 641465342475894809`  
**Output:** MoBot displays an editor to allow editing a table.
***
### Permissions Required
**User Needs:** `Manage Messages`  
**MoBot Needs:** `Send Messages` and `Add Reactions`