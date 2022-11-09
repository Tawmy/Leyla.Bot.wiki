# Moderator Role
Common role for all moderators. Users with this role will have control over moderation functions of the bot.

⚠ _This role is required for bot operation._

# Verification Role
If you have a verification system set up, you can set the verification role here. You will then be able to verify members simply by right clicking them in chat. // TODO more details

# Silence Role
Leyla will give this role to anyone caught by its anti-spam functions. Please make sure to set its permissions according to your needs.

**Example:** Everyone has access to six channels, verified members have access to ten. You will want the `Verification Role` to grant read permissions to those additional four channels, while the Silence Role takes away write permissions from all ten. The silence role will also give the user access to one additional channel (TODO link to channel) only they and the moderators can read and write in.

Of course, this is only one way to handle the silence role, but in my experience it is how most servers handle silence roles and how I advise you to as well.

ℹ️ _This role is only visible if `Leyla Spam` is part of your server._

# Raid Role
Leyla will give this role to anyone caught by its anti-raid functions. Please make sure to set its permissions according to your needs.

You **can** set this to be the same role as the `Silence Role`. If you do, the silence and raid channel (TODO link to channels) should also be pointing towards the same. **Do not** use two different channels and give the silence and raid roles access to both, this is bad! Either have them entirely separated or entirely merged.

ℹ️ _This role is only visible if `Leyla Spam` is part of your server._