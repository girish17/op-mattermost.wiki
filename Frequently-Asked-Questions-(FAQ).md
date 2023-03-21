* I am getting `AllowedUntrustedInternalConnections` error in the Developer Console of the web browser, while invoking `\op` command for the integration, how to resolve it?
  - https://github.com/girish17/op-mattermost/discussions/46#discussion-4986179
* How to install without docker?
  - https://github.com/girish17/op-mattermost/discussions/43
* How to send OpenProject notifications to specific Mattermost channel?
  - https://github.com/girish17/op-mattermost/discussions/36
* How to provide secure token management for multiple users?
  - https://github.com/girish17/op-mattermost/discussions/40
* Billable hours is showing as `undefined` after logging time in the time logs. How to fix it?
  - First see if the `billable hours` custom field is created in OpenProject for the required project under `SPENT TIME` head. Then, check for the field `customField1` in the op-mattermost source code. Change it to `customField2` and restart the integration, only if the logs show such a field. The default field is always `customField1`.