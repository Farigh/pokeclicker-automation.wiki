This page is about the following features of the 'Automation' panel:<br>
![Mining buttons](resx/features-mining.png)

### :large_orange_diamond: The 'Mining' feature

Enabling this feature will automatically mine in the underground, if the player has enough energy.<br>
The following strategy is used, in that order:
  - Survey will be used as soon as available, unless all items were already found
  - If equipped, the battery discharge will be used as soon as charged
  - Bombs will be used as soon as available, unless all items were already found
  - If the bomb's durability is maxed-out, it will be used regardless
  - Then it tries to use the best possible tool to:
    - Complete a partially found item
    - Find a hidden item

### :large_orange_diamond: The 'Mining' advanced settings

The advanced settings panel can be accessed by clicking the ![arrow](resx/menu-settings-button.png) button.<br>
Access to any other settings panel will be forbidden as long as another panel is open.

#### :large_blue_diamond: The 'Only use bombs when no item is visible' setting

Enabling this setting will prevent using bombs if any uncollected item is visible.

The bomb has a high destruction rate when hitting a tile with a visible item.<br>
Enable at your own risks.
