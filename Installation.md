# Installation

To install this mod, download the latest release from the Vintage Story ModDB releases page found here: https://mods.vintagestory.at/expandedstomach#tab-files

1. Either choose the 1-click install option or download the file manually (for a server).
2. Place the .zip file in your Vintage Story mods folder. DO NOT un-zip the file or it will not work
3. Start the game and enable the mod in the mod menu.

Choosing the 1-click install option will do most of this process for you.

# Uninstallation

To uninstall this mod and remove all attributes that could affect gameplay:
1. Before removing the mod, be sure to run the following commands for each player that is utilizing the mod:  
  * `/es debug setstomachsize [playername] 0` - This will reset the stomach size to the absolute minimum it can be.  
  * `/es debug setfatlevel [playername] 0.001` - This will reset the fat level to near zero (to force any potential drawbacks to recalculate)  
  * `/es debug setfatlevel [playername] 0.0` - This will completely remove any fat level from the player to ensure a clean slate when the mod is uninstalled.  
2. Remove the mod file from your mods folder or deselect it in the mod menu.
3. Restart the server/game.

You may try simply removing the mod without running the commands, but there may be a potential for any calculated drawbacks not to be removed properly.