Leyla features an anti-raid system designed to be both effective and easy to use. Nobody wants a learning curve for a feature moderators need to use as quickly as possible.

### Do I need this module?
Discord does not feature any moderation utilities for dealing with spam or raids. This module makes up for that. If you moderate a community that tends to get spammed by individuals or raided by groups, you will want this module.

# Submodule: Anti-Spam

// TODO 

# Submodule: Anti-Raid

Leyla keeps track of new members joining the server. When `n` members join in `m` minutes (eg. 3 members join in 5 minutes), Leyla detects this as a raid and notifies the moderation team about it. `n` and `m` can be freely customised according to your server's needs.

If configured, Leyla can raise your server's `Verification Level` (built-in Discord feature) to `High` when a raid is detected. New members will then have to be part of the server for ten minutes before they can chat, giving you more time to judge how to proceed.

The moderation team will need to decide whether to enable `Raid Mode`. There will be times new members joining as a group will be falsely detected as a raid, so Leyla never acts on these findings on her own. A moderator will have to use [/raid on](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Commands:-Leyla-Spam#on) to enable `Raid Mode`.

While `Raid Mode` is active, any new members joining the server will be assigned the [Raid Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#raid-role) and with that will be restricted to the [Raid Channel](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Channels#raid-channel). In here, the new members can freely talk to the moderation team and whether the new members are legit or malicious actors should become clear quickly.

While a raid is going on, you can always check who was detected to be part of the raid using [/raid list](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Commands:-Leyla-Spam#list).

Once the storm has passed, `Raid Mode` can be disabled using [/raid off](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Commands:-Leyla-Spam#off).

### Note for large raids
It is possible the bot may get overloaded during a massive raid (100+ accounts) because of Discord's rate limiting. **As a last resort**, you can use [/raid ban](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Commands:-Leyla-Spam#ban) to ban every single member who was detected to be part of the raid. There is always a possibility a legitimate member happened to join at the same time a raid happened, so to avoid accidentally banning anyone, avoid using this command whenever possible. **Again, only use this as an absolute last resort!**