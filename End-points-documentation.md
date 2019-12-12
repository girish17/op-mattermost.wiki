op-mattermost uses following RESTful HTTP endpoints
* `GET /` - Prints a friendly message and returns status `200 OK` on success
* `POST /` - Hits when the slash command `logtime` is invoked. Does validation for _hours_ entered and calls internal methods. Returns `200 OK` on success with appropriate response text, `400 Bad request` for invalid request.
* `POST /logTime` - Hits when dialog submit request is made on click of submit button for Mattermost [dialog](https://docs.mattermost.com/developer/interactive-dialogs.html). 
* `POST /projSel` - Invoked on selection of project in the select box.
* `GET /getLogo` - Used for rendering OpenProject logo in the dialog as an icon.