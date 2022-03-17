## Javascript
## PHP
### secrets.php

The most important file

This file gets used by all other files as it contains all login credentials for the database. Also contains useful functions. If you are planning on hosting a copy of the site, a file called `php/secretsTemplate.php` needs to be filled in and then renamed to `secrets.php`.

`$hostname, $username, $password, $database` - These variables need to be filled in with login info for your MySQL database. You'll know these. Without connecting to a database, all online functionality will sadly be gone.

`privateIDGenerator` - When uploading a private list, this function is used to generate the ID of the hidden list with which it will be accessed with. You'll need to create your own function.

This function does not need to always create the same ID using the same parameters.



`passwordGenerator` - When uploading a list, this function is used to generate the password for editing and for checking the password when trying to edit a list. You'll need to create your own function.

The same parameters must always create the same password.

As the passwords are not stored on the servers, you can take locally run this function with the necessary parameters to get the password of a list. 

`sanitizeInput` - Used for preventing cross-site scripting. It tries to remove all tags.

`doRequest` - Executes a given SQL query template and returns the output of the query. Used to prevent SQL injection.

***

`getComments.php` - Fetches comments from the server, returns a JSON

Comments are fetched using a GET request with a single parameter
* `listid` - The ID of the list

If an error occurs, a return code will be sent:
* `0` - Connection failed
* `1` - Empty/Bad request
* `2` - No comments on list
* `3` - Bad ID (when list ID -1), -1 is a default ID that gets overwritten when loading a page with the list. If a problem on the page occurs, ID will stay -1

***


