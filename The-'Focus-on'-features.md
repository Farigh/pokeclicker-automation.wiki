This page is about the following features of the 'Automation' panel:<br>
!['Focus on' list and buttons](resx/features-focus.png)

### :large_orange_diamond: The 'Focus on' feature

This feature regroups many topics the automation can focus on.<br>
You can select a topic using the drop-down list.<br>
Enabling this feature will automatically start the selected focus topic.

### :large_orange_diamond: The 'Focus on' advanced settings

The advanced settings panel can be accessed by clicking the ![arrow](resx/menu-settings-button.png) button.<br>
Access to any other settings panel will be forbidden as long as another panel is open.

Settings are divided into multiple tabs, based on their responsibilities.<br>
The 'General' tab includes settings that are applied by every Focus topics.<br>
The other tabs includes settings that only concerns their corresponding topic.

#### :large_blue_diamond: The 'General' settings tab

**The 'Pokeball to use for catching' setting:**

This setting allows the player to choose which pokéball should be equipped when performing tasks that involves catching pokémon.<br>
This setting will not be considered for quest requiring a specific pokéball.

**The 'Optimize oak item loadout' setting:**

Enabling this setting will automatically update the player's Oak items loadout to benefit the current task.

#### :large_blue_diamond: The 'Quests' settings tab

!['Focus on' settings Quests tab](resx/features-focus-quests.png)

This tab lists every possible quest types of the game.<br>
The user can choose which one to enable and which one to skip.
By default, every quests are enabled.

If a quest is disabled, it will not be automated, even if it's already in the active list.<br>
If every enabled quests are completed, the list will automatically be refreshed.

#### :large_blue_diamond: The 'Achievements' settings tab

!['Focus on' settings Achievements tab](resx/features-focus-achievements.png)

This tab lists settings tied to the Achievements focus topic.<br>

Toggling the `Complete Magikarp Jump achievements last` setting will deprioritize the Magikarp Jump region.<br>
Achievements from this region will be completed last.

It also lists every automatable achievement types.<br>
The user can choose which one to enable and which one to skip.
By default, every achievements are enabled.

#### :large_blue_diamond: The 'Pokérus Cure' settings tab

!['Focus on' settings Pokérus Cure tab](resx/features-focus-pokerus-cure.png)

This tab lists settings tied to the Pokérus Cure focus topic.<br>

Toggling the `Use Beastballs to catch UltraBeast pokémons` setting will allow the automation to use Beastballs to catch UltraBeast pokémons.<br>
If you disable this feature or don't have any Beastballs, the focus will ignore UltraBeast pokémons.

Toggling the `Skip Alternate form pokémons` setting will skip any Contagious pokémon alternate form.<br>
For instance, Bulbasaur will be caught but its clone alternate form will be ignored.

Toggling the `Include mimic pokémons from dungeon chests` setting will include mimic pokémon hidding in chests.<br>
This will force chest opening in dungeons.

### :large_orange_diamond: The 'Focus on' topics

This functionality regroups multiple topics:<br>
!['Focus on' buttons and drop-down list](resx/features-focus-list.png)<br>
Only one topic can be active at a time.

#### :large_blue_diamond: The 'Experience' topic

Enabling this focus topic will automatically move the player to the best available route for EXP.<br>
Such route is the highest unlocked one with max HP lower than Click Attack (so that any encounter can be defeated in one click).

#### :large_blue_diamond: The 'Money' topic

Enabling this focus topic will automatically move the player to the available Gym with best money income per game tick (50ms).<br>
In fact, Gyms gives way more money than routes.

#### :large_blue_diamond: The 'Dungeon Tokens' topic

Enabling this focus topic will automatically move the player to the available route with the best dungeon tokens income per game tick (50ms).

The selected `Pokeball to use for catching` will automatically be selected to catch already caught pokémons.<br>
If the player does not have any, the automation will automatically buy some.<br>
If the player does not have enough money to buy some, the automation will fallback to farm money using the same strategy as the ['Money' topic](#large_blue_diamond-the-money-topic)

#### :large_blue_diamond: The 'Quests' topic

:information_source: _This topic is hidden until the pokeclicker `Quests` panel is unlocked._

Enabling this focus topic will automatically claim any completed quest.<br>
New quests will be selected automatically, following those priorities:
  - `Catch 1 shiny Pokémon.` quests
  - `Capture or hatch <number> <type> type Pokémon.` quests
  - `Capture or hatch <number> Pokémon.` quests
  - `Use <number> <ball-type>s.` quests
  - `Gain <number> dungeon tokens.` quests
  - `Equip the <oak-item> and <objective>` quests
  - `Gain <number> <type> gems.` quests
  - `Defeat the <dungeon-name> dungeon in <region-name> <number> times.` quests
  - `Capture <number> Shadow Pokémon.` quests
  - `Defeat <gym-name> in <region-name> <number> times.` quests
  - `Defeat <number> Pokémon on <route-name>.` quests
  - `Clear <number> stages in Battle Frontier.` quests
  - `Gain <number> PokéDollars.` quests
  - `Hatch <number> Eggs.` quests
  - `Harvest <number> <berry-name> berries at the farm.` quests
  - `Gain <number> Farm Points.` quests
  - `Mine <number> item(s) in the Underground.` quests
  - `Mine <number> layer(s) in the Underground.` quests
  - Any other quests

The oak items loadout will automatically be updated based on the currently focused quest.<br>
Pokeballs will automatically be equipped and refilled for quests involving pokémon capture.

Enabling this mode will automatically disable most of the other modes, and some of their settings.<br>
Their button will be greyed and the disabled setings will be crossed out:<br>
![Disabled menus](resx/disabled-menu.png)

#### :large_blue_diamond: The 'Achievements' topic

Enabling this focus topic will automatically target and complete achievements.<br>
This can be useful to increase the Achievements Bonus percentage (which improves the click attack, for example).

The following achievement types are automated:
  - Route kill
  - Gym clear
  - Dungeon clear (follows the same strategy as the ['Dungeon Tokens' topic](#large_blue_diamond-the-dungeon-tokens-topic), if the player does not have enough dungeon tokens)

They are prioritized by region (earlier region first), then following this order:
  - Route kill
  - Gym clear
  - Dungeon clear

#### :large_blue_diamond: The 'Pokérus cure' topic

:information_source: _This topic is hidden until the pokeclicker feature is unlocked._

Enabling this focus topic will automatically move to routes or dungeons where infected pokémons can be caught.
An infected pokémon becomes cured past 50 EVs.

The selected `Pokeball to use for catching` will automatically be selected to catch already caught contagious pokémons.<br>
If the player does not have any, the automation will automatically buy some.<br>
If the player does not have enough money to buy some, the automation will fallback to farm money using the same strategy as the ['Money' topic](#large_blue_diamond-the-money-topic)<br>
The same goes for Dungeon Tokens when needed.

#### :large_blue_diamond: The 'Shadow purify' topic

:information_source: _This topic is hidden until the pokeclicker feature is unlocked._

Enabling this focus topic will automatically move to dungeons where Shadow pokémons can be caught.

The selected `Pokeball to use for catching` will automatically be selected to catch an uncaught Shadow pokémons.<br>
If the player does not have any, the automation will automatically buy some.<br>
If the player does not have enough money to buy some, the automation will fallback to farm money using the same strategy as the ['Money' topic](#large_blue_diamond-the-money-topic)<br>
The same goes for Dungeon Tokens when needed.

The Purify Chamber will be used as soon as its flow is maxed-out.<br>
If the player is in a dungeon, it will wait for the dungeon to end before doing so.

#### :large_blue_diamond: The '\<Type\> Gems' topics

:information_source: _This topic is hidden until the pokeclicker feature is unlocked._

Enabling a '\<Type\> Gems' focus topic will automatically move the player to the available gym with the best gems income of the given type per game tick (50ms).<br>
If no gym is available, the route with the best gems income of the given type will be used.
