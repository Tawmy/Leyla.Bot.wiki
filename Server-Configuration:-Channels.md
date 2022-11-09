# Mod Channel
Leyla will post system messages and certain messages from the [Logs](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Modules#leyla-logs) module, like member join and leave messages.

⚠ _This channel is required for bot operation._

# Log Channel
Leyla Logs will post various log messages in this channel, like message deletions and edits.

ℹ️ _This channel is only visible if `Leyla Logs` is part of your server._

# Archive Channel
Leyla Logs will post channel archives in this channel. Please read the documentation for the archive command _// TODO link here_ for more details.

ℹ️ _This channel is only visible if `Leyla Logs` is part of your server._

# Silence Channel
Members with the [Silence Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#silence-role) will have access to this channel. It is intended for communication between silenced members and the moderation team.

ℹ️ _This channel is only visible if `Leyla Spam` is part of your server._

# Raid Channel
Members with the [Raid Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#raid-role) will have access to this channel. It is intended for communication between new members that have been detected to be part of a raid and the moderation team.

### Why should I separate my raid and silence channels?
Imagine you have a notorious server member your team decided to silence for a week. Through the `Silence Role`, they will only be able to access the `Silence Channel`. If a raid happens on day 4, all the members of the raid will be thrown into the `Silence Channel` along that one silenced member. The raid members will be able to see your communication with the silenced member while the silenced member will see the entire raid going down.

You **can** get away with not having this separated if your server is small. For good practice I recommend separating them from the very beginning.

ℹ️ _This channel is only visible if `Leyla Spam` is part of your server._