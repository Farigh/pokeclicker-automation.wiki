:warning: The menu might not look the same on a fresh save.<br>
The features are only unlocked once the in-game related one is.

### :large_orange_diamond: The main menu

The main menu is composed of two panels:<br>
|         The 'Automation' panel         |          The 'Trivia' panel          |
|----------------------------------------|--------------------------------------|
| <p align="center">![Automation menu](resx/main-menu.png)</p> | <p align="center">![Trivia menu](resx/trivia-menu.png)</p> |

#### :large_blue_diamond: The 'Automation' panel

The 'Automation' panel is composed of the following features (click the links to go to their dedicated wiki page):
  - [The 'Auto attack' feature](The-'Auto-attack'-feature) (only shown if the no-click challenge is not active)
  - [The 'Focus on' features](The-'Focus-on'-features)
  - [The 'Hatchery' features](The-'Hatchery'-features) (only shown if the in-game feature is unlocked)
  - [The 'Mining' feature](The-'Mining'-feature) (only shown if the in-game feature is unlocked)
  - [The 'Farming' feature](The-'Farming'-feature) (only shown if the in-game feature is unlocked)
  - [The 'Auto Shop' feature](The-'Auto-Shop'-feature) (only shown if the in-game Poké Mart is unlocked)
  - [The 'Upgrades' features](The-'Upgrades'-features) (only shown if the in-game feature is unlocked)
  - [The automation notification](#large_blue_diamond-The-automation-notification-setting)

#### :large_blue_diamond: The automation notification setting

This button can be used to enable/disable automation in-game notifications.

The advanced settings panel can be accessed by clicking the ![arrow](resx/menu-settings-button.png) button.<br>
Access to any other settings panel will be forbidden as long as another panel is open.

The advanced settings can be used to enable/disable notifications of some modules independently.

#### :large_blue_diamond: The 'Trivia' panel

The 'Trivia' panel presents the following information:
  - The roaming pokémons with a button to move to the corresponding route (only shown if at least one roaming pokémon is present)<br>
    A caught status, similar to the one used by the game, is displayed.<br>
    Hovering the text will display a tooltip showing the currently roaming pokémons and their caught status:<br>
    ![Roamers tooltip](resx/roamers-tooltips.png)

  - The possible evolution through stones (only shown if at least one pokémon can be caught this way)<br>
    You can click on a stone to open the corresponding item page directly

  - The bulletin boards available quests (only shown if at least one quest available)<br>
    Hovering the text will display a tooltip showing the currently available quest, and their location:<br>
    ![Bulletin boards tooltip](resx/bulletin-board-tooltips.png)

  - The 'Go to' location:<br>
    Clicking the button will move the player to the selected location.<br>
    The drop-down list shown all available (unlocked) location in the current region.<br>
    A ⚔-prefixed location is a dungeon<br>
    A 🏫-prefixed location is a town

### :large_orange_diamond: The 'Gym Fight' menu

This menu ony has one panel:<br>
![Gym fight menu](resx/gym-fight-menu.png)

This panel will only be shown if the player is currently in a town location that has at least one gym unlocked.<br>
In case of multiple available gyms (the league for example), the drop-down list can be used to choose the contestant to fight.

Turning on the 'AutoFight' feature will automatically enter the gym.<br>
If you want an auto click-attack feature, use the one from the Automation panel.

### :large_orange_diamond: The 'Dungeon Fight' menu

This menu only has one panel:<br>
![Dungeon fight menu](resx/dungeon-fight-menu.png)

This panel will only be shown if the player is currently in a dungeon location.

Turning on the 'AutoFight' feature will automatically enter and complete the dungeon.<br>
If you want an auto click-attack feature, use the one from the Automation panel.

Turning on the 'Stop on _filled pokeball_' feature will automatically stop the automation once all pokémon in this dungeon are caught.<br>
Clicking on the pokeball will switch from normal to shiny to shadow to shadow shiny pokémon:<br>
![Stop on states](resx/dungeon-fight-menu-stop-on-states.png)

#### :large_orange_diamond: Default completion strategy

<details><summary>Click to expand/collapse</summary>

<br>While completing the dungeon, the following strategy will be used by default:<br>
![Dungeon strategy](resx/dungeon-strategy-default.gif)<br>
_(Each pause in the animation correspond to an unskippable battle)_

</details>

#### :large_orange_diamond: Flashlight enhanced completion strategy (more than 200 clears)

<details><summary>Click to expand/collapse</summary>

<br>After 200 clears, the player unlocks the flashlight for the current dungeon.<br>

The automation takes advantage of the additional field of view and behave in a smarter way:<br>
![Dungeon strategy with flashlight](resx/dungeon-strategy-with-flashlight.gif)<br>
_(Each pause in the animation correspond to an unskippable battle)_

</details>

#### :large_blue_diamond: The 'Dungeon Fight' advanced settings

The advanced settings panel can be accessed by clicking the ![arrow](resx/menu-settings-button.png) button.<br>
Access to any other settings panel will be forbidden as long as another panel is open.

Those settings changes the dungeon completion strategy.<br>
There are a few settings available:<br>
![Dungeon fight advanced settings](resx/dungeon-fight-menu-settings.png)<br><br>
  - `Pokéball to equip for the boss`<br>
    This will equip the selected pokéball right before entering the boss fight.<br>
    The previously equipped pokéball will automatically be restored after the boss catch animation.<br>
    If `None` is selected, the in-game user-defined pokéball will be used, no switch will be performed.
  - `Skip as many fights as possible`<br>
    This will pickup the chests (if not disabled) and fight the boss as soon as the boss tile is revealed, avoiding any encounter that can be ignored.
  - `Skip chests pickup`<br>
    This will ignore any chests and fight the boss directly.
  - `Skip the boss fight`<br>
    This will exit the dungeon once all other conditions are met, without fighting the boss.
