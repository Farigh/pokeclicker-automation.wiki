This menu only has one panel:<br>
![Dungeon fight menu](resx/dungeon-fight-menu.png)

This panel will only be shown if the player is currently in a dungeon location.

Turning on the 'Auto Fight' feature will automatically enter and complete the dungeon.<br>
If you want an auto click-attack feature, use the one from the Automation panel.

Turning on the 'Stop on _filled pokeball_' feature will automatically stop the automation once all pokémon in this dungeon are caught.<br>
Clicking on the pokeball will switch from normal to shiny to shadow to shadow shiny pokémon:<br>
![Stop on states](resx/dungeon-fight-menu-stop-on-states.png)

#### :large_blue_diamond: Default completion strategy

<details><summary>Click to expand/collapse</summary>

<br>While completing the dungeon, the following strategy will be used by default:<br>
![Dungeon strategy](resx/dungeon-strategy-default.gif)<br>
_(Each pause in the animation correspond to an unskippable battle)_

</details>

#### :large_blue_diamond: Flashlight enhanced completion strategy (more than 200 clears)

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
  - `Lowest chest rarity to pick up`<br>
    Any chest with a rarity lower than the selected one will be ignore.<br>
    If `Skip all` is selected, it will ignore any chests and fight the boss directly.
  - `Skip as many fights as possible`<br>
    This will pickup the chests (if not disabled) and fight the boss as soon as the boss tile is revealed, avoiding any encounter that can be ignored.
  - `Skip the boss fight`<br>
    This will exit the dungeon once all other conditions are met, without fighting the boss.
