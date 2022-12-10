Leyla features an advanced, modular anti-spam system that can be configured according to your servers' needs.

The anti-spam module is based on a pressure system. Each message a user sends generates pressure. Sending longer messages, repeated messages, messages with images, or messages with mentions in them generates more pressure at once. The pressure value decays over time. If too much pressure is generated and the set threshold is surpassed, the anti-spam detection triggers and the user gets silenced.

# Base Pressure
The base pressure of a message. This is the amount of pressure added to a user when they send a message.

**Default value:** 10

ℹ️ _All other pressure values are added on top of this base pressure for a message._

# Image Pressure
The pressure added to a user per image/link (attachment/embed) in a message. Added on top of base pressure.

**Default value:** 8.3

**Formula:** `(Max Pressure - Base Pressure) / 6`

**Result:** Anyone posting six or more images/links at once will be silenced.

# Length Pressure
The pressure added to a user per character in a message. Added on top of base pressure.

**Default value:** 0.00625

**Formula:** `(Max Pressure - Base Pressure) / 8000`

**Result:** Messages can be 2000 characters without, and 4000 characters with Nitro. Members without Nitro posting three 2000 character or members with Nitro posting two 4000 character messages will be silenced.

# Line Pressure
The pressure added to a user per newline in a message. Added on top of base pressure.

**Default value:** 0.714

**Formula:** `(Max Pressure - Base Pressure) / 70`

**Result:** Anyone posting more than 70 newlines in a single message will be silenced.

# Ping Pressure
The pressure added to a user per ping in a message. Added on top of base pressure.

**Default value:** 2.5

**Formula:** `(MaxPressure - BasePressure) / 20`

**Result:** Anyone pinging 20 people at once will be silenced.

# Repeat Pressure
The pressure added to a user when they send a message that is the same as the previous one. Added on top of base pressure.

**Default value:** 10

**Formula:** `Base Pressure`

**Result:** Repeated messages generate twice the base pressure.

# Max Pressure
The maximum pressure a user can have. If a user exceeds this, they will be silenced using the [Silence Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#silence-role).

**Default value:** 60

The default value will silence anyone spamming six short messages in succession.

# Pressure Decay
The amount of pressure a user loses per second.

This absolutely must be higher than 0, otherwise a member's pressure value will never decrease, silencing everyone after they've sent a few messages.

**Default value:** 2.5

Each second, a member's pressure will decay by this value. Using the default values, it would take a member twelve seconds to get back to a pressure value of 0 after sending three messages.

# Delete Messages
If this is on, all messages that caused a user to get silenced will be deleted.

**Default value:** No

# Silence Message

The message to send in the `Silence Channel` when a user is silenced.

When Leyla's anti-spam triggers and silences a user, it can optionally mention the user with a message in the [Silence Channel](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Channels#silence-channel). You can set that message here. Leyla will not send a message if this value is empty.

**Default value:** None (no message will be sent)

# Timeout

Optionally use Discord's built-in timeout feature. Not recommended.

If you do not use s [Silence Channel](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Channels#silence-channel) and [Silence Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#silence-role), you can alternatively have Leyla use Discord's built-in timeout feature. Do **not** use both systems at the same time.

**Default value:** None (timeout will not be used)