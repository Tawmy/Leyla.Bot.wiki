# AniList
Get various data from AniList.

## Anime
Get information about the given anime from AniList.

**Syntax:** `/anilist anime: text`

**Example:** `/anilist anime: Toradora`

**Visible to:** Everyone

## Manga
Get information about the given manga from AniList.

**Syntax:** `/anilist manga: text`

**Example:** `/anilist manga: Toradora`

**Visible to:** Everyone

## Character
Get information about the given character from AniList.

**Syntax:** `/anilist character: text`

**Example:** `/anilist character: Aisaka Taiga`

**Visible to:** Everyone

***

# Command Logs
Leyla records all command calls. This helps both moderators and myself with troubleshooting if anyone has issues using commands.

## Recent
Shows recent user logs from all users.

**Syntax:** `/commandlogs recent n: number`

**Examples:** `/commandlogs recent` `/commandlogs recent n: 20`

**Visible to:** Everyone

## User
Shows ten most recent logs for given user.

**Syntax:** `/commandlogs user: User`

**Example:** `/commandlogs Tawmy`

**Visible to:** Everyone

***

# Configuration
Configure bot settings.

**Syntax:** `/configure`

**Example:** `/configure`

**Visible to:** Just you

***

# Moderation
Miscellaneous moderation commands.

## Verify
User Context Menu

// TODO

**Visible to:** Everyone

## Silence
Silences the given member using the [Silence Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#silence-role).

**Syntax:** `/silence member: Member`

**Example:** `/silence member: Tawmy`

**Visible to:** Everyone

## Unsilence
Unsilences the given user by removing the [Silence Role](https://github.com/Leyla-Labs/Leyla.Bot/wiki/Server-Configuration:-Roles#silence-role).

**Syntax:** `/unsilence member: Member`

**Example:** `/unsilence member: Tawmy`

**Visible to:** Everyone

***

# Quotes
Quote members to have the memory last forever.

## Show
Shows a specific quote.

**Syntax:** `/quote show user: User n: long`

**Example:** `/quote show user: Tawmy n: 8`

**Visible to:** Everyone

## List
Lists all quotes from given user.

**Syntax:** `/quote list user: User`

**Example:** `/quote list user: Tawmy`

**Visible to:** Just you

## Random
Shows a random quote.

**Syntax:** `/quote random`

**Example:** `/quote random`

**Visible to:** Everyone

## Search
Search through all quotes containing query.

**Syntax:** `/quote search query: text`

**Example:** `/quote search query: look at all those chickens`

**Visible to:** Everyone