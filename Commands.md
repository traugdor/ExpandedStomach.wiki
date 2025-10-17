# Commands
The mod adds several commands that can be used to manage and monitor your expanded stomach:

## Main Command

- `/es` - Base command for all ExpandedStomach functionality

### Debug Subcommands
These commands are only available in single player or when run by a server op.

- `/es debug printInfo [player]` - Displays information about a player's stomach and fat level
- `/es debug setFatLevel [player] [level]` - Sets the fat level of a player (0.0-1.0)
- `/es debug setStomachLevel [player] [level]` - Sets the stomach fullness level of a player (0.0-1.0)
- `/es debug setStomachSize [player] [size]` - Sets the stomach size of a player (500-5500)
- `/es debug printConfig` - Displays the current configuration settings
- `/es debug setConfig [key] [value]` - Update the value of a configuration setting without rebooting the server.

### Client-side commands
Some of the commands above can also be executed on the client side if you are on a multiplayer server. Use the prefix `.es` instead of `/es`.

- `.es debug printInfo` - Displays information about the player's stomach and fat levels.
- `.es debug printConfig` - Displays the current configuration settings for your client.
- `.es debug setConfig [key] [value]` - Update the value of a configuration setting without rebooting your client.