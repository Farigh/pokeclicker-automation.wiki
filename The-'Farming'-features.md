This page is about the following features of the 'Automation' panel:<br>
![Farming buttons](resx/features-farming.png)

### :large_orange_diamond: The 'Farming' feature

Enabling this feature will automatically harvest crops as soon as they ripe.<br>
If any slot is available, the selected berry (through the in-game menu) will be planted automatically.

### :large_orange_diamond: The 'Farming' advanced settings

The advanced settings panel can be accessed by clicking the ![arrow](resx/menu-settings-button.png) button.<br>
Access to any other settings panel will be forbidden as long as another panel is open.

#### :large_blue_diamond: The 'Catch wandering pokémons' setting

Since version 0.10.20 of the game, wandering pokémons are not automatically caugth anymore.<br>
The player needs to click on the farming plot to try to capture the pokémon on it.

Enabling this setting will automatically click on any plot containing a wandering pokémon.<br>
The in-game catching filters will then be used to choose which ball to use.<br>
:warning: If no filter matches the pokémon, it will flee and won't be captured.

#### :large_blue_diamond: The 'Focus on unlocking plots and new berries' setting

Enabling this setting will change the default behavior:
  - It will not use the selected berry anymore
  - It aims at unlocking the farming plots in priority
  - Then it will focus on unlocking new berries

The following berries unlock are automated:
  - All Gen 1 berries
  - All Gen 2 berries
  - All Gen 3 berries
  - All Gen 4 berries
  - All Gen 5 berries
  - The Enigma berry (requires a linked discord account)

#### :large_blue_diamond: The 'Update oak item loadout when needed' setting

Enabling this setting will automatically update the player's Oak items loadout if a berry unlock requires a specific item to be equipped.<br>
It will also remove any item that would cause unwanted mutation in some setups.

#### :large_blue_diamond: The 'Harvest berries as late as possible' setting

By default, the automation harvests berries as soon as they ripe.<br>
Enabling this setting will harvest them right before they die.<br>
:information_source: This setting does have any effect when the `Focus on unlocking plots and new berries` setting is enabled.

#### :large_blue_diamond: The 'Apply rich mulch before harvesting' setting

Enabling this setting will apply rich mulch to the plot right before harvesting the berry.<br>
:information_source: Mulch will only be applied if the player has some in stock and the plot does not already have some mulch applied.

#### :large_blue_diamond: The 'Use shovels to remove unwanted berries' setting

Enabling this setting will use a shovel on any berry that is not expected in the current strategy.<br>
:information_source: A shovel will only be used if the player has some in stock and the berry is not ready for harvest yet.

#### :large_blue_diamond: The 'Berry to farm' setting

This drop-down list allows you to choose which berry must be harvested.<br>
:information_source: This setting does have any effect when the `Focus on unlocking plots and new berries` setting is enabled.