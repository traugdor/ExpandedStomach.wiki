# Expanded Stomach Features

## Secondary Stomach System
The secondary stomach system is the backbone of this mod. Initially the player starts with only 500 extra satiety that they can consume before needing to eat again. This is extra satiety on top of the 1500 satiety the player normally has (or more if mods are installed that would increase the maximum satiety amount). There is no meter for this system, no visible display, just messages that pop up when certain thresholds are met after eating. This additional satiety is the reason the mod is called "Expanded Stomach". If this stomach is kept to 50% capacity or higher for an extended period of time then an internal value called `strain` is incremented. The higher this strain value, the more likely the player will experience a drawback of overeating! The extra stomach space will never be smaller than 500, but it can grow...

## Drawback System
Eating more than the normal Seraph does not come without some repercussions. Overeating on a consistent basis can cause negative effects. The probability of these effects are calculated over a 7-day rolling average that tracks if you overate, and how long you kept your Expanded Stomach full. The outcome of these calculations is a value called `strain`. The higher the `strain` number, the higher the probability that the player will experience a negative effect. The idea is that if you just eat and eat and never burn off those calories either by running, working, or healing from wounds, then you will start to experience some of the negative effects that come with overeating in real life. List of potential effects:
* Weight gain even when not intentionally overeating
* Loss of speed and agility through weight gain

## Stomach Size
Eating more than the normal Seraph, however, *does* come with some benefits! Overeating on a regular (but controlled) basis allows your stomach to tune itself to your eating habits. It does this by growing to match the amount of food you normally eat. This expansion is calculated over a 7-day rolling average that tracks if you overate, and by how much. The idea is that if you eat a LOT of food in one sitting and burn off those extra calories, you will eventually be rewarded with an oversized stomach that can hold even more! This will allow you to go even longer without eating at the cost of needing extra food to be completely filled. The amount that the stomach will expand or shrink is calculated as roughly the difference between the current stomach size and two times the 7-day average. On easier difficulties, this number is doubled and on harder difficulties, this number is halved.

## 7-day Average System
This 7-day average system has been mentioned twice now. Here is an explanation of how it works with a few examples:

1. Scenario:
  The player has just started the game. They have 500 extra satiety to work with in the expanded stomach. They get down to 770 normal satiety (1500-730 = 770) and eat a bowl of stew that is worth 1080 satiety points. 1080 - 730 = 350 satiety left in the bowl. Instead of having a fraction of a serving left in the bowl, the player can then try to eat again and will consume the remaining 350 satiety into the expanded stomach. This will raise the max capacity used for the day to 350. Because 350 is more than 50% of the maximum capacity, this amount of food will increase strain but not by a significant amount, so the chances of building negative effects is very low (the game just started, so the player hasn't had enough time to develop bad habits). The new average is calculated as ((previous average x 6) + maximum capacity used that day) / 7.  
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
  The player has been playing for a while. For the last 7 days, the player has completely filled their expanded stomach. The rolling 7-day average will be recalculated every day, using the following graphic. Because of the way the rolling 7-day average accounts for the previous 6 days average, it takes a full 7 days for the stomach to grow in size. Keep in mind that while this is the fastest way for the stomach to grow, it's also the fastest way to acquire negative effects since the strain will be very high as well.
  
<img width="269" height="266" alt="{4AF653E3-96D3-4647-8AC9-CDEE01EA600D}" src="https://github.com/user-attachments/assets/47894168-f6fd-46ac-aa84-dc6db9b40972" />
  
3. Scenario: 
  The player has been playing for a while. For the last 14 days, they have been eating normally, just finishing meals, but never eating much more than they need. Here's an example of how the 7-day average would be calculated over the course of those days.

<img width="269" height="306" alt="{A7C91056-6878-4B39-8AB2-54FBBEF536D0}" src="https://github.com/user-attachments/assets/d8dd4dd4-5334-4584-ab49-5fa01864812e" />

In this case, stomach growth is fairly slow, but comes with relatively few, if any, drawbacks. Since the player is only eating what they need (and not completely stuffing themselves), when they're actually hungry (1000 satiety or below), the strain that is acquired will be relatively low and have a chance to wear off entirely before the next meal. The result is a very low strain number, if there's any strain at all, which means a very low risk of acquiring drawbacks.

## Configurable difficulty
Expanded Stomach comes with a configuration file with several default values built in. Most are pretty self-explanatory but are discussed individually on the Config File page. One configuration is the difficulty of the mod: `easy` mode allows the player to experience roughly double the stomach size increases they normally would with a 25% reduced chance for weight gains and a 25% increased chance for weight losses; `hard` mode allows the player to experience roughly half the stomach size increase they normally would with a 25% increased chance for weight gains and a 25% reduced chance for weight losses.

## Immersive messages
Expanded Stomach delivers the player immersive messages to tell them a bit about what is going on instead of using multiple bars that might clutter the interface or conflict with status bars added by a different mod. These immersive messages can be toggled, and will trigger during the following events:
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

## Mod Compatibility
Expanded Stomach is tested and guaranteed to work with the following mods:
1. XSkills
2. Hydrate or Diedrate
3. Tasshroom's Bodyfat Mod
4. Expanded Foods
5. A Culinary Artillery