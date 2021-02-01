The `op-mattermost` project contains several directories and files inside them. To build new features, following files shall be modified:
* [index.js](https://github.com/girish17/op-mattermost/blob/master/index.js) - Contains port configuration for the express server. Default port is set to **3000**. To change it another port, modify `process.env.PORT` variable in the `.env` file in the project home directory.
* [resource/routes.js](https://github.com/girish17/op-mattermost/blob/master/resource/routes.js) - Contains the RESTful endpoints for handling HTTP requests. The endpoints are described [here](HTTP-end-points).
* [resource/message.js](https://github.com/girish17/op-mattermost/blob/master/resource/message.js) - Contains the `Message` class used to post ephemeral messages in Mattermost.
* [resource/uiActions.js](https://github.com/girish17/op-mattermost/blob/master/resource/uiActions.js) - Contains methods used to handle GUI actions such as showing menu buttons, select project, select work package, save time dialog and save work package dialog elements. Additionally, it contains a method to handle submissions made through save dialogs.
* [resource/util.js](https://github.com/girish17/op-mattermost/blob/master/resource/util.js) - Contains utility methods to do validation for date and hours. Also, contains methods that create and return JSON objects for the provided parameters.

### How these files are connected?

index.js -> routes.js -> uiActions.js <- util.js, message.js

### Miscellaneous files

* [configure.sh](https://github.com/girish17/op-mattermost/blob/master/configure.sh) - Contains Bash shell script to generate the `.env` file that is used in the above files for referring to environment variables.