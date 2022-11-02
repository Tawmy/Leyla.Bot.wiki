Self-hosting is currently not supported. You are still welcome to try, but I will not be able to provide any support.

Leyla is available on [Docker Hub](https://hub.docker.com/r/tawmy/leyla.bot). A Postgres database is required for bot operations. I recommend setting up a Docker Compose file for Leyla and its Postgres database.

## Docker Environment Variables

| Environment Variable | Description                                             | Required                           | Default Value                                                                              |
|----------------------|---------------------------------------------------------|------------------------------------|--------------------------------------------------------------------------------------------|
| MODULES              | Enables or disables modules.                            | Must contain 'main' for operation. | main;logs;spam                                                                             |
| CONNECTION_STRING    | EFCore connection string for Postgres database.         | Yes                                | Host=host.docker.internal;<br/>Database=leyla_dev;<br/>Username=tawmy;<br/>Password=abc123 |
| MAIN_CHANNEL         | Default bot output will be posted in this channel (ID). | Yes                                |                                                                                            |
| TOKEN_MAIN           | Discord token for main bot.                             | Yes                                |                                                                                            |
| TOKEN_LOGS           | Discord token for logs bot.                             | If MODULES contains 'logs'         |                                                                                            |
| TOKEN_SPAM           | Discord token for anti-spam bot.                        | If MODULES contains 'spam'         |                                                                                            |
| ID_MAIN              | Discord ID for main bot.                                | Yes                                |                                                                                            |
| ID_LOGS              | Discord ID for logs bot.                                | If MODULES contains 'logs'         |                                                                                            |
| ID_SPAM              | Discord ID for anti-spam bot.                           | If MODULES contains 'spam'         |                                                                                            |
