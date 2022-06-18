This page is about the following features of the 'Automation' panel:<br>
![Auto attack and best route buttons](resx/features-focus.png)

### :large_orange_diamond: The 'Focus on' feature

This feature regroups many topics the automation can focus on.<br>
You can select a topic using the drop-down list.<br>
Enabling this feature will automatically start the selected focus topic.

#### :large_blue_diamond: The 'Experience' topic

Enabling this focus topic will automatically move the player to the best available route for EXP.<br>
Such route is the highest unlocked one with max HP lower than Click Attack (so that any encounter can be defeated in one click).

#### :large_blue_diamond: The 'Money' topic

Enabling this focus topic will automatically move the player to the available Gym with best money income per game tick (50ms).<br>
In fact, Gyms gives way more money than routes.

#### :large_blue_diamond: The 'Dungeon Tokens' topic

Enabling this focus topic will automatically move the player to the available route with the best dungeon tokens income per game tick (50ms).

Ultraballs will automatically be selected to catch already caught pokemons.<br>
If the player does not have any, the automation will automatically buy some.<br>
If the player does not have enough money to buy Ultraballs, the automation will fallback to farm money using the same strategy as the ['Money' topic](#large_blue_diamond-the-money-topic)

#### :large_blue_diamond: The 'Achievements' topic

Enabling this focus topic will automatically target and complete achievements.<br>
This can be useful to increase the Achievements Bonus percentage (which improves the click attack, for example).

The following achievement types are automated:
  - Route kill
  - Gym clear
  - Dungeon clear (follows the same strategy as the ['Dungeon Tokens' topic](#large_blue_diamond-the-dungeon-tokens-topic), if the player does not have enougth dungeon tokens)

They are prioritized by region (earlier region first), then following this order:
  - Route kill
  - Gym clear
  - Dungeon clear

#### :large_blue_diamond: The '\<Type\> Gems' topics

Enabling a '\<Type\> Gems' focus topic will automatically move the player to the available route with best gems income of the given type per game tick (50ms).
