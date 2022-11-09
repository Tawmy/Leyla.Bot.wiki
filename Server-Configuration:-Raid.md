# Raid Mode
Whether raid mode is enabled. When raid mode is enabled, new members will be assigned the [Raid Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#raid-role) as soon as they join the server.

# Raid Size
Directly connected with `Raid Time`. See below.

# Raid Time
Directly connected with `Raid Size`.

Both of these values work together to provide a threshold at which Leyla's raid detection triggers. When **n** (`Raid Size`) people join in **m** minutes, Leyla will group these users together and detect them as a raid.

# Raid Message
When new members join the server while [Raid Mode](link here) is active, they will be thrown into the [Raid Channel](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Channels#raid-channel) using the [Raid Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#raid-role). Leyla can optionally mention those new members in said channel with this message. Leyla will not send a message if this option is not set.

# Lockdown Duration
When a raid is detected and this option is set, the server's `Verification Level` (built-in Discord functionality) will be set to `High` for the given number of minutes.

# Notify Moderators
Leyla will always send a message in the [Mod Channel](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Channels#mod-channel) when a raid is detected. If this option is enabled, Leyla will mention the [Moderator Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#moderator-role) alongside said message.