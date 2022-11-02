# AniList
Get various data from AniList.

## Anime
Get information about the given anime from AniList.

Syntax: `/anilist anime: text`

Example: `/anilist anime: Toradora`

## Manga
Get information about the given manga from AniList.

Syntax: `/anilist manga: text`

Example: `/anilist manga: Toradora`

## Character
Get information about the given character from AniList.

Syntax: `/anilist character: text`

Example: `/anilist character: Aisaka Taiga`

***

# Command Logs
Leyla records all command calls. This helps both moderators and myself with troubleshooting if anyone has issues using commands.

## Recent
Shows recent user logs from all users.

Syntax: `/commandlogs recent n: number`

Examples: `/commandlogs recent` `/commandlogs recent n: 20`

## User
Shows ten most recent logs for given user.

Syntax: `/commandlogs user: User`

Example: `/commandlogs Tawmy`

***

# Configuration
Configure bot settings.

Syntax: `/configure`

Example: `/configure`

***

# Moderation
Miscellaneous moderation commands.

## Verify
User Context Menu

// TODO

## Silence
Silences the given member using the [Silence Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#silence-role).

Syntax: `/silence member: Member`

Example: `/silence member: Tawmy`

## Unsilence
Unsilences the given user by removing the [Silence Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#silence-role).

Syntax: `/unsilence member: Member`

Example: `/unsilence member: Tawmy`

***

# Quotes
Quote members to have the memory last forever.

## Show
Shows a specific quote. Everyone can see this.

Syntax: `/quote show user: User n: long`

Example: `/quote show user: Tawmy n: 8`

## List
Lists all quotes from given user. Only you can see this.

Syntax: `/quote list user: User`

Example: `/quote list user: Tawmy`

## Random
Shows a random quote. Everyone can see this.

Syntax: `/quote random`

Example: `/quote random`

## Search
Search through all quotes containing query. Only you can see this.

Syntax: `/quote search query: text`

Example: `/quote search query: look at all those chickens`