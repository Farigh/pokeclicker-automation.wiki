Ce menu ne présente qu'un seul panneau :<br>
![Le panneau 'Dungeon Fight'](resx/dungeon-fight-menu.png)

Ce dernier n'est affiché que lorsque le joueur se trouve à l'entré d'un donjon.<br>

Activer le mode 'Auto Fight' lancera automatiquement le donjon et le mènera à bien.<br>
Si vous désirez activer l'attaque au clic automatique, il faudra utiliser l'option présente dans le menu Automation.

Activer le mode 'Stop on _pokeball colorée_' arrêtera automatiquement le lancement de donjon lorsque tous les pokémons de ce dernier auront été attrapés.<br>
Il est possible de cliquer sur la pokéball pour passer de l'arrêt sur capture à l'arrêt sur chromatique puis sur obscur et enfin sur chromatique obscur.<br>
![Modes d'arrêt](resx/dungeon-fight-menu-stop-on-states.png)

#### :large_blue_diamond: Stratégie de complétion par défaut

<details><summary>Cliquez pour afficher/masquer</summary>

<br>Pour completer le donjon, la stratégie suivante est utilisée, par défaut :<br>
![Explication de la stratégie de complétion du donjon](resx/dungeon-strategy-default.gif)<br>
_(Chaque pose dans l'animation correspond à un combat inévitable)_

</details>

#### :large_blue_diamond: Stratégie de complétion amélioré avec la lampe torche

<details><summary>Cliquez pour afficher/masquer</summary>

<br>Après 200 complétions, le joueur débloque la lampe torche pour le donjon courant.<br>

L'automatisation tire partie du champ de vision additionnel et se comporte plus intelligemment :<br>
![Explication de la stratégie de complétion du donjon avec une lampe torche](resx/dungeon-strategy-with-flashlight.gif)<br>
_(Chaque pose dans l'animation correspond à un combat inévitable)_

</details>

### :large_blue_diamond: Les paramètres avancés de la fonctionnalité 'Auto Fight'

Le panneau de paramètres avancés est accessible via le bouton ![arrow](resx/menu-settings-button.png).<br>
L'accès aux autres panneaux de paramètres sera impossible tant qu'un autre panneau est ouvert.

Ces paramètres influent sur la stratégie de complétion du donjon.<br>
Il y a quelques paramètres disponibles :<br>
![Dungeon fight menu](resx/dungeon-fight-menu-settings.png)<br><br>
  - `Pokéball to equip for the boss`<br>
    Cette liste déroulante permet de choisir la pokéball à équiper avant de démarrer la bataille contre le boss du donjon.<br>
    La pokéball qui était équipé avant le combat sera automatiquement restaurée après l'animation de capture du boss.<br>
    Si l'option `None` est choisi, la pokéball définie en jeu sera utilisée, aucun changement n'aura lieu.
  - `Lowest chest rarity to pick up`<br>
    Cette liste déroulante permet de choisir la rareté minimum de coffre que l'automatisation doit ramasser.<br>
    Toute rareté inferieure à celle sélectionnée sera ignorée.<br>
    Si l'option `Skip all` est choisi, tous les coffres seront ignorés et l'automatisation s'attaquera directement au boss.
  - `Skip as many fights as possible`<br>
    L'activer récupérera les coffres (sauf activation de l'autre option) et combattra le boss dès que la case de ce dernier sera révélée.
  - `Skip the boss fight`<br>
    Activer cette option entrainera une sortie du donjon, dès que les autres objectifs seront complétés, sans combattre le boss.
