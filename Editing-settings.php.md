This depends on server settings, but this user has to be privelege to edit data table that is being used for saving pointermap data, and i don't recommend using root for this one, while its information that cant be accessed on web browser by default. I recommend making user just for editing pointermap data.

Here you assing credentials for pointermap to use.

`$username="USER";`

`$password="PASSWORD";`

`$database="DATABASE";`

Database value depends if mysql is running on local or remote server. In remote server scenario use url to login page.