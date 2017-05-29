Add mysql server name to here.

`$connection=mysql_connect ("MYSQLSERVERNAME", $username, $password);`

Down below is specified what is being pushed to XML file that index.html(view markers) if you have edited [Createmarkers](https://github.com/DotPte/Pointermap/wiki/Editing-CreateMarkers.html) you shuld do same edits to here.

`$name = $_GET['name'];`

`$address = $_GET['address'];`

`$subject = $_GET['subject'];`

`$lat = $_GET['lat'];`

`$lng = $_GET['lng'];`

`$type = $_GET['type'];`

If you add something thats being saved, add string for that `mysql_real_escape_string($Example),` you also need to add `'%s',` one for every string, also add that id to row `" (id, name, address, subject, lat, lng, type ) " .`

`$query = sprintf("INSERT INTO markers " .`

`(id, name, address, subject, lat, lng, type )`

`" VALUES (NULL, '%s', '%s', '%s', '%s', '%s', '%s');",`

`mysql_real_escape_string($name),`

`mysql_real_escape_string($address),`

`mysql_real_escape_string($subject),`

`mysql_real_escape_string($lat),`

`mysql_real_escape_string($lng),`

`mysql_real_escape_string($type));`