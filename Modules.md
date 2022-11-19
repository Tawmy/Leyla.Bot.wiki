Leyla is split into three modules.

### Why?
As explained by [Privacy First](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles), Leyla is built on the principle of requesting only the most minimal permissions it needs to operate. Since functions like logs, anti-spam, and anti-raid need lots of permissions and are not at all required by all servers, I have split them into modules.

# [Leyla](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Module:-Leyla)
This is Leyla, the main instance of the bot. It needs to be on your server to function, even if you only need one of the other modules. The vast majority of functionality will be available with just this module.

### Required Permissions
* Use Slash Commands
  * Self-explantory. The entire bot is built on these.
* Send Messages
  * Only required for your private moderator channel(s). In public channels, you can deny this permission.
* Embed Links
  * Only required for your private moderator channel(s). In public channels, you can deny this permission. // TODO check if true

Leyla will ask for these permissions automatically when you add her to your server. These are just for reference.

# Leyla Logs
This module is only for logging purposes. It has no commands, and its configuration is done through the main `Leyla` module.

### Required Permissions
* Read Messages
* Send Messages
* // TODO complete list

### Optional Permissions
* // TODO complete list

This list is currently incomplete as the module is as well.

Leyla will ask for these permissions automatically when you add her to your server. These are just for reference.

# [Leyla Spam](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Module:-Spam)
This module is for both anti-spam and anti-raid functions. It adds various commands, and its configuration is done through the main `Leyla` module.

### Required Permissions
* // TODO

### Optional Permissions
* // TODO

Leyla will ask for these permissions automatically when you add her to your server. These are just for reference.