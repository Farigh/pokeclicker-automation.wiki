:warning: Le menu peut ne pas correspondre lors d'une partie fraichement démarrée.<br>
Les fonctionnalités de ce dernier ne sont visibles que lorsque l'élément correspondant en jeu est débloqué.

### :large_orange_diamond: Le menu principal

Le menu principal est composé de deux panneaux :<br>
|         Le panneau 'Automation'        |          Le panneau 'Trivia'         |
|----------------------------------------|--------------------------------------|
| <p align="center">![Automation menu](resx/main-menu.png)</p> | <p align="center">![Trivia menu](resx/trivia-menu.png)</p> |

#### :large_blue_diamond: Le panneau 'Automation'

Le panneau 'Automation' est composé des fonctionnalités suivantes (cliquez sur les liens pour vous rendre sur la page du wiki qui leur est dédiée) :
  - [La fonctionnalité 'Auto attack'](La-fonctionnalité-'Auto-attack') (uniquement visible si le challenge désactivant les clics n'est pas activé)
  - [Les fonctionnalités 'Focus on'](Les-fonctionnalités-'Focus-on')
  - [La fonctionnalité 'Hatchery'](La-fonctionnalité-'Hatchery') (uniquement visible une fois la fonctionnalité en jeu débloquée)
  - [La fonctionnalité 'Mining'](La-fonctionnalité-'Mining') (uniquement visible une fois la fonctionnalité en jeu débloquée)
  - [La fonctionnalité 'Farming'](La-fonctionnalité-'Farming') (uniquement visible une fois la fonctionnalité en jeu débloquée)
  - [La fonctionnalité 'Auto Shop'](La-fonctionnalité-'Auto-Shop') (uniquement visible une fois le Poké Mart débloqué en jeu)
  - [Les fonctionnalités 'Upgrades'](Les-fonctionnalités-'Upgrades') (uniquement visible une fois la fonctionnalité en jeu débloquée)
  - [Les options de notifications](#large_blue_diamond-Les-options-de-notifications)

#### :large_blue_diamond: Les options de notifications

Ce bouton permet d'activer/désactiver les notifications liées à l'automatisation.

Le panneau de paramètres avancés est accessible via le bouton ![flèche](resx/menu-settings-button.png).<br>
L'accès aux autres panneaux de paramètres sera impossible, tant qu'un autre panneau est ouvert.

Les paramètres avancés permettent de configurer plus finement la désactivation de certaines notifications.

#### :large_blue_diamond: Le panneau 'Trivia'

Le panneau 'Trivia' présente les informations suivantes :
  - 'Roamers' indique que des pokémons errants sont présents, avec un bouton pour se rendre sur la route associée (n'est affiché que lorsqu'au moins un pokémon errant est présent)<br>
    Un status de capture, similaire à celui utilisé par le jeu, est affiché.<br>
    Passer la souris sur le texte quelques secondes affichera une bulle d'aide affichant quels sont les pokémons errants présents, ainsi que leur status de capture :<br>
    ![Exemple d'info-bulle](resx/roamers-tooltips.png)

  - 'Possible evolution' affiche la liste des pierres d'évolutions qui permettent de faire évoluer des pokémons possédés vers une forme non-possédée.<br>
    (n'est affiché que si au moins une pierre est concernée)<br>
    Il est possible de cliquer directement sur l'image de la pierre dans le menu pour être directement redirigé vers le menu associé.

  - 'Quest available 📖' signifie que des panneaux d'affichage proposent de nouvelles quêtes (n'est affiché que lorsqu'au moins une quête est disponible).<br>
    Passer la souris sur le texte affichera une bulle d'aide détaillant les listes des panneaux ainsi que leur localisation :<br>
    ![Exemple d'info-bulle](resx/bulletin-board-tooltips.png)

  - 'Go to' est un bouton qui permet de se déplacer directement à la position sélectionnée (via la liste déroulante).<br>
    La liste déroulante contient l'ensemble des destinations disponibles (et débloquées) sur la région actuelle.<br>
    Une destination préfixée ⚔ est un donjon<br>
    Une destination préfixée 🏫 est une ville

### :large_orange_diamond: Le menu 'Gym Fight'

Ce menu ne présente qu'un seul panneau :<br>
![Gym fight menu](resx/gym-fight-menu.png)

Ce dernier n'est affiché que lorsque le joueur se trouve dans un ville qui possède au moins une arène (et que ce dernier est débloqué).<br>
Dans le cas où la ville présente plusieurs arènes, le menu déroulant permet de sélectionner l'adversaire à affronter (par exemple, lors de la ligue).

Activer le mode 'AutoFight' lancera automatiquement le combat avec l'adversaire choisi.<br>
Si vous désirez activer l'attaque au clic automatique, il faudra utiliser l'option présente dans le menu Automation.

### :large_orange_diamond: Le menu 'Dungeon Fight'

Ce menu ne présente qu'un seul panneau :<br>
![Le menu 'Dungeon Fight'](resx/dungeon-fight-menu.png)

Ce dernier n'est affiché que lorsque le joueur se trouve à l'entré d'un donjon.<br>

Activer le mode 'AutoFight' lancera automatiquement le donjon et le mènera à bien.<br>
Si vous désirez activer l'attaque au clic automatique, il faudra utiliser l'option présente dans le menu Automation.

Activer le mode 'Stop on _pokeball colorée_' arrêtera automatiquement le lancement de donjon lorsque tous les pokémons de ce dernier auront été attrapés.<br>
Il est possible de cliquer sur la pokéball pour passer de l'arrêt sur capture à l'arrêt sur chromatique puis sur obscur et enfin sur chromatique obscur.<br>
![Modes d'arrêt](resx/dungeon-fight-menu-stop-on-states.png)

#### :large_orange_diamond: Stratégie de complétion par défaut

<details><summary>Cliquez pour afficher/masquer</summary>

<br>Pour completer le donjon, la stratégie suivante est utilisée, par défaut :<br>
![Explication de la stratégie de complétion du donjon](resx/dungeon-strategy-default.gif)<br>
_(Chaque pose dans l'animation correspond à un combat inévitable)_

</details>

#### :large_orange_diamond: Stratégie de complétion amélioré avec la lampe torche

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
  - `Skip as many fights as possible`<br>
    L'activer récupérera les coffres (sauf activation de l'autre option) et combattra le boss dès que la case de ce dernier sera révélée.
  - `Skip chests pickup`<br>
    Activer cette dernière ignorera tous les coffres révélés et s'attaquera directement au boss.
  - `Skip the boss fight`<br>
    Activer cette option entrainera une sortie du donjon, dès que les autres objectifs seront complétés, sans combattre le boss.
