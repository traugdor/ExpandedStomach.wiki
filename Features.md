# Expanded Stomach Features

## Secondary Stomach System
The secondary stomach system is the backbone of this mod. Initially the player starts with only 500 extra satiety that they can consume before needing to eat again. This is extra satiety on top of the 1500 satiety the player normally has (or more if mods are installed that would increase the maximum satiety amount). This additional satiety is the reason the mod is called "Expanded Stomach", and the additional satiety may be tracked either by a meter (default) or via immersive messages when certain satiety thresholds are met.

## Drawback System
Eating more than the normal Seraph does not come without some repercussions. Overeating on a consistent basis can cause negative effects. The probability of these effects are calculated over time using a system that tracks if you overate, and how long you kept your Expanded Stomach full. The outcome of these calculations is a value called `strain`. The higher the `strain` number, the higher the probability that the player will experience a negative effect. The frequency that the `strain` value increments can be lowered by doing things in the game that would normally drain satiety, e.g., sprinting, mining, smithing, or healing wounds to name a few. A few potential effects:
* Weight gain even when not intentionally overeating
* Loss of speed and agility through weight gain
* Temporary loss of speed when stomach is mostly full

The value of the internal `strain` number accumulates when the player is over 50% capacity in their stomach and only begins to decrease once the stomach is less than 50% full. The `strain` value will only decrease to about 50% where it will remain steady unless the player overeats again or starts to actively diet (expanded stomach completely empty, normal satiety bar below 1000). When the `strain` value starts to decrease, then the player will start to see a reduction of the negative effects of overeating, such as weight loss, movement speed returning to normal, etc.

Should the player eat to 90% of their stomach capacity or more, then they will incur a movement speed penalty to mimic real world expectations of a real person's movements being less agile with an over-full belly. This penalty will last for a minute or until the contents of the stomach drops below 90%, whichever is last.

## Benefits
Eating more than the normal Seraph, however, ***does*** come with some benefits! Overeating on a regular (but controlled) basis allows your stomach to tune itself to your eating habits. It does this by growing to match the amount of food you normally eat. This expansion is calculated over a 7-day rolling average that tracks if you overate, and by how much. The idea is that if you eat a LOT of food in one sitting and burn off those extra calories, you will eventually be rewarded with an oversized stomach that can hold even more! This will allow you to go even longer without eating at the cost of needing extra food to be completely filled. The amount that the stomach will expand or shrink is calculated as roughly the difference between the current stomach size and two times the 7-day average. On easier difficulties, this number is doubled and on harder difficulties, this number is halved. This change is capped to 100 units by default to avoid the stomach size increases and decreases becoming exponential. Another benefit of overeating is that as the player gains more fat, they also gain an increased cold resistance allowing them to stay outdoors in the winter for longer periods of time, and can use fat reserves to go longer between meals when necessary.

## 7-day Average System
This 7-day average system has been mentioned twice now. Here is an explanation of how it works with a few examples:

1. Scenario:
  The player has just started the game. They have 500 extra satiety to work with in the expanded stomach. They get down to 770 normal satiety (1500-730 = 770) and eat a bowl of stew that is worth 1080 satiety points. 1080 - 730 = 350 satiety left in the bowl. Instead of having a fraction of a serving left in the bowl, the player can then try to eat again and will consume the remaining 350 satiety into the expanded stomach. This will raise the max capacity used for the day to 350. Because 350 is more than 50% of the maximum capacity, this amount of food will increase strain but not by a significant amount, so the chances of building negative effects is very low (the game just started, so the strain value will be very small). The new average is calculated as ((previous average x 6) + maximum capacity used that day) / 7.  
  ((0 x 6) + 350) / 7 = ?  
  (0 + 350) / 7 = ?  
  350 / 7 = 50
  &nbsp;  
  &nbsp;  
  Now we calculate the new stomach size as current size + (2 x 7-day average - current size.)  
  500 + (2 x 100 - 500) =  
  500 + (200 - 500) =  
  500 - 300 = 200  
  &nbsp;  
  &nbsp;  
  Because 200 is less than the initial 500, we do not shrink the stomach size to match.  

2. Scenario:
  The player has been playing for a while. For the last 7 days, the player has completely filled their expanded stomach. The rolling 7-day average will be recalculated every day. Because of the way the rolling 7-day average accounts for the previous 6 days average, it takes a full 7 days for the stomach to grow.
  
3. Scenario: 
  The player has been playing for a while. For the last 14 days, they have been eating normally, just finishing meals, but never eating much more than they need. The stomach size may grow or shrink in response to the 7-day average before eventually normalizing to a size that is comfortable for the user.

## Configurable difficulty
Expanded Stomach comes with a configuration file with several default values built in. Most are pretty self-explanatory but are discussed individually on the Config File page. One configuration is the difficulty of the mod: `easy` mode allows the player to experience roughly double the stomach size increases they normally would with a 25% reduced chance for weight gains, a 25% increased chance for weight losses, and a limit of 200 for possible capacity change at the daily check; `hard` mode allows the player to experience roughly half the stomach size increase they normally would(so +-50 units rather than +-100) with a 25% increased chance for weight gains and a 25% reduced chance for weight losses.

## Immersive messages
Expanded Stomach allows the player to choose to receive immersive messages instead to tell them a bit about what is going on instead of using multiple bars that might clutter the interface or conflict with status bars added by a different mod. These immersive messages can be toggled, and will trigger during the following events:
1. Player's body fat percentage exceeds or falls below:  
  a. 25%  
  b. 50%  
  c. 75%  
4. Player's body fat percentage reaches 100%
5. Player's body fat percentage reaches 0%
6. Player's stomach size will increase
7. Player's stomach size will shrink
8. Player's stomach size is at the maximum (5500)
9. Player eats an amount that fills the expanded stomach to a percentage of its maximum capacity:  
  a. Between 0-25%  
  b. Over 25%  
  c. Over 50%  
  d. Over 75%  
  e. 100%  

These messages are configurable using the language JSON file found in the assets folder of the mod files.
These messages will not appear if the bar is visible.

## Information HUD Fat Level readout
Expanded Stomach will allow you to tell at a glance which players on a multiplayer server have the highest fat levels.

Possible readouts and value thresholds:
* Normal - 0% to 10% fat level
* Slightly Overweight - 10% to 20% fat level
* Overweight - 20% to 35% fat level
* Fat - 35% to 75% fat level
* Obese - Any value over 75% fat level

## Toggle-able Expanded Stomach bar

In lieu of the immersive messages mentioned above, the mod comes with a hunger bar that shows the exact levels of food in the expanded stomach. This bar can be toggled on or off in the client configuration which can be edited with a client-side command

## Mod Compatibility
Expanded Stomach is tested and guaranteed to work with the following mods:
1. XSkills
2. Hydrate or Diedrate
3. Expanded Foods
4. A Culinary Artillery
5. Brain Freeze
6. Slow Tox
7. SleepNeed
8. Vigor
9. Body Heat Bar (and fix)

Expanded Stomach is **incompatible** with the following:
1. Smooth Digestion (outdated; no longer needed in Vintage Story versions 1.21.2 and beyond)

Expanded Stomach is **designed for use** with the following:
1. Hungry While Injured -- A utility mod that helps enforce the player's need for food to regenerate health. Normal hunger ticks will continue while the player is injured.