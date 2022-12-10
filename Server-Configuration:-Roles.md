# Moderator Role
Common role for all moderators. Leyla will mention this role in various situations.

⚠ _Required for bot operation._

# Verification Role
If your server uses a manual verification system, you can give this role to people by right clicking them.

# Silence Role
When manually silencing or when anti-spam is triggered by a user, this role will be given to them.

Please make sure to set its permissions according to your needs.

**Example:** Everyone has access to six channels, verified members have access to ten. You will want the `Verification Role` to grant read permissions to those additional four channels, while the Silence Role takes away write permissions from all ten. The silence role will also give the user access to one additional channel (TODO link to channel) only they and the moderators can read and write in.

Of course, this is only one way to handle the silence role, but in my experience it is how most servers handle silence roles and how I advise you to as well.

ℹ️ _This role is only visible if `Leyla Spam` is part of your server._

# Raid Role
If `Raid Mode` is on, all members joining the server will be assigned this role. Please make sure to set its permissions according to your needs.

Anyone who was detected to be part of the same raid will also be given this role when `Raid Mode` is turned on.

You **can** set this to be the same role as the `Silence Role`. If you do, the silence and raid channel (TODO link to channels) should also be pointing towards the same. **Do not** use two different channels and give the silence and raid roles access to both, this is bad! Either have them entirely separated or entirely merged.

ℹ️ _This role is only visible if `Leyla Spam` is part of your server._