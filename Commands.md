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
- `/es debug setConfig [key] [value]` - Allows for an easier to way to change a configuration setting. A reboot is required once the value changes, since Vintage Story does not automatically broadcast configuration changes to the players once the game or server starts.