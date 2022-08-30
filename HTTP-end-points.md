op-mattermost uses following RESTful HTTP endpoints
* `GET /` - Prints a friendly message and returns status `200 OK` on success
* `POST /` - Hits when the slash command `op` is invoked. Returns `200 OK` on success with appropriate response text, `400 Bad request` for invalid request.
* `POST /logTime` - Hits when dialog submit request is made on click of submit button for Mattermost [dialog](https://docs.mattermost.com/developer/interactive-dialogs.html). 
* `POST /projSel` - Invoked on selection of project in the select box.
* `GET /getLogo` - Used for rendering OpenProject logo in the dialog as an icon.
* `POST /getTimeLog` - Used for fetching all time logs of current user from OpenProject
* `POST /delTimeLog` - Used for deleting a time entry logged by current user. Uses `DELETE` HTTP method API of OpenProject.  
* `POST /createWP` - Used to create a new work package for a project in OpenProject
* `POST /saveWP` - Hits when dialog submit request is made on click of submit button for create work package dialog
* `POST /delWP`- Used for deleting a work package. Uses `DELETE` HTTP method API of OpenProject  
* `POST /subscribe` - Used to subscribe to OpenProject notifications in the current Mattermost channel
* `POST /bye` - Bye message to user from the integration