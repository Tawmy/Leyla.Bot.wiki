# AniList
Get various data from AniList.

## Anime
Get information about the given anime from AniList.

**Syntax:** `/anilist anime title: text`

**Example:** `/anilist anime title: Toradora`

**Visible to:** Everyone

![](https://leyla-labs.github.io/Leyla.Bot.Resources/wiki/gif/anilist_anime.gif)

## Manga
Get information about the given manga from AniList.

**Syntax:** `/anilist manga title: text`

**Example:** `/anilist manga title: Toradora`

**Visible to:** Everyone

![](https://leyla-labs.github.io/Leyla.Bot.Resources/wiki/gif/anilist_manga.gif)

## Character
Get information about the given character from AniList.

**Syntax:** `/anilist character name: text`

**Example:** `/anilist character name: Aisaka Taiga`

**Visible to:** Everyone

![](https://leyla-labs.github.io/Leyla.Bot.Resources/wiki/gif/anilist_character.gif)

***

# Command Logs
Leyla records all command calls. This helps both moderators and myself with troubleshooting if anyone has issues using commands.

## Recent
Shows recent user logs from all users.

**Syntax:** `/commandlogs recent n: number?`

**Examples:** `/commandlogs recent` `/commandlogs recent n: 20`

**Visible to:** Just you

## User
Shows ten most recent logs for given user.

**Syntax:** `/commandlogs user: User`

**Example:** `/commandlogs Tawmy`

**Visible to:** Just you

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

**Visible to:** Just you

***

# Quote Management
Manage quotes using these commands. These should be restricted to your moderators.

## Add
Quote the selected message. A prompt will appear in case you want to fix any typos.
Message Context Menu

// TODO

**Visible to:** Everyone

## Edit
Edit the given quote.

**Syntax:** `/quotem edit user: User n: number`

**Example:** `/quotem edit user: Tawmy n: 3`

**Visible to:** Just you

## Delete
Delete the given quote.

**Syntax:** `/quotem delete user: User n: number`

**Example:** `/quotem delete user: Tawmy n: 3`

**Visible to:** Just you

***

# Self-Assign Menus
Self-assign menus let users assign roles to themselves using simple dropdown menus.

## Create
Create a new self-assign menu.

**Syntax:** `/menu create title: text description: text?`

**Examples:** `/menu create title: Event Roles` `/menu create title: Games description: Get pinged about game updates`

**Visible to:** Just you

## List
List all self-assign menus.

**Syntax:** `/menu list`

**Example:** `/menu list`

**Visible to:** Just you

## Rename
Renames the given self-assign menu.

**Syntax:** `/menu rename title: text`

**Example:** `/menu rename title: Event Rloes`

**Visible to:** Just you

## Manage
Manage the given self-assign menu. You will be able to set the menus' roles using a dropdown.

**Syntax:** `/menu manage title: text`

**Example:** `/menu manage title: Event Roles`

**Visible to:** Just you

## Delete
Delete the given self-assign menu.

**Syntax:** `/menu delete title: text`

**Example:** `/menu delete title: Event Roles`

**Visible to:** Just you

## Post
Posts a self-assign menu in the given channel.

**Syntax:** `/menu post title: text channel: Channel`

**Example:** `/menu post title: Event Roles channel: #get-your-roles`

**Visible to:** Everyone

***

// TODO remaining commands