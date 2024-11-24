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
