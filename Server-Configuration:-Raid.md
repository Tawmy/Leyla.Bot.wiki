# Raid Mode
Whether raid mode is enabled. When raid mode is enabled, new members will be assigned the [Raid Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#raid-role) as soon as they join the server.

# Raid Size
The amount of members that must join the server within the `Raid Time` to trigger raid mode.

# Raid Time
The amount of minutes in which `Raid Size` members must join the server to trigger raid mode.

Both of these values work together to provide a threshold at which Leyla's raid detection triggers. When **n** (`Raid Size`) people join in **m** minutes, Leyla will group these users together and detect them as a raid.

# Raid Message

The message to send in the `Raid Channel` when a user is assigned the `Raid Role`.

When new members join the server while [Raid Mode](link here) is active, they will be thrown into the [Raid Channel](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Channels#raid-channel) using the [Raid Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#raid-role). Leyla can optionally mention those new members in said channel with this message. Leyla will not send a message if this option is not set. When multiple people are thrown into the [Raid Channel](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Channels#raid-channel) because [/raid on](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Commands:-Leyla-Spam#on) was run, the role will be mentioned instead to avoid multiple pings at once.

# Lockdown Duration

The amount of minutes to lock down the server for when a raid is detected. The verification level will be set to `High` and reset afterwards.

The verification level is a built-in Discord feature. `High` means a member must have been on the server for ten minutes before they can chat, so you would not usually want to use this unless there is a raid happening.

# Notify Moderators
Leyla will always send a message in the [Mod Channel](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Channels#mod-channel) when a raid is detected. If this option is enabled, Leyla will mention the [Moderator Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#moderator-role) alongside said message.