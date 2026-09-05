Cette page traite des fonctionnalités suivantes du panneau 'Automation' :<br>
![Les boutons de la fonctionnalité 'Focus on'](resx/features-focus.png)

### :large_orange_diamond: La fonctionnalité 'Focus on'

Cette fonctionnalité regroupe plusieurs objectifs possibles.<br>
L'objectif peut être sélectionné via le menu déroulant associé au bouton.<br>
Activer cette fonctionnalité démarrera le comportement associé à l'objectif choisi.

### :large_orange_diamond: Les paramètres avancés de la fonctionnalité 'Focus on'

Le panneau de paramètres avancés est accessible via le bouton ![flèche](resx/menu-settings-button.png).<br>
L'accès aux autres panneaux de paramètres sera impossible, tant qu'un autre panneau est ouvert.

Les paramètres sont répartis en plusieurs onglets, en fonction de leur responsabilités.<br>
L'onglet 'General' inclut les paramètres s'appliquant à l'ensemble des objectifs.<br>
Les autres onglets incluent les paramètres ne s'appliquant qu'à l'objectif du même nom.

#### :large_blue_diamond: L'onglet de paramètres 'General'

**Le paramètre 'Pokeball to use for catching' :**

Ce paramètre permet au joueur de choisir quelle pokéball équiper pour réaliser des tâches impliquant la capture de pokémon.<br>
Ce paramètre ne sera pas pris en compte pour les quêtes nécessitant une pokéball spécifique.

**Le paramètre 'Optimize oak item loadout'**

Activer ce paramètre mettra automatiquement à jour l'inventaire des objets du professeur Chêne du joueur pour qu'ils bénéficient au mieux à la tâche en cours.

#### :large_blue_diamond: L'onglet de paramètres 'Quests'

![Onglet de paramètres 'Focus on' Quests](resx/features-focus-quests.png)

Cet onglet liste l'ensemble des types de quête présents dans le jeu.<br>
Il est possible de choisir quelle quête activer, et quelle quêtes ignorer.<br>
Par défaut, toutes les quêtes sont activées.

Si une quête est désactivée, elle ne sera pas automatisée, même si elle se trouve déjà dans la liste des quêtes actives.<br>
Lorsque toutes les quêtes activées sont complétées, la liste des quêtes restantes sera automatiquement rafraîchie.

#### :large_blue_diamond: L'onglet de paramètres 'Achievements'

!['Onglet de paramètres 'Focus on' Achievements](resx/features-focus-achievements.png)

Cet onglet liste l'ensemble des paramètres liés à l'objectif des trophées.<br>

Activer l'option `Complete Magikarp Jump achievements last` dépriorisera la région Magikarp Jump.<br>
Les trophées liés à cette région seront alors complétés en dernier.

Il liste également l'ensemble des types de trophées automatisables.<br>
Il est possible de choisir quel trophée activer, et quel trophée ignorer.<br>
Par défaut, toutes les trophées sont activées.

#### :large_blue_diamond: L'onglet de paramètres 'Pokérus Cure'

!['Onglet de paramètres 'Focus on' Pokérus Cure](resx/features-focus-pokerus-cure.png)

Cet onglet liste l'ensemble des paramètres liés à l'objectif de guérison du Pokérus.<br>

Activer l'option `Use Beastballs to catch UltraBeast pokémons` permettra à l'automatisation d'utiliser des Beastballs pour capturer des pokémons Ultra-Chimère.<br>
Si vous désactivez l'option, ou que vous ne possédez pas de Beastballs, l'automatisation ignorera simplement ce type de pokémon.

Activer l'option `Skip Alternate form pokémons` ne considérera que les formes standards des pokémons et ignorera leur forme alternatives.<br>
Par exemple, Bulbizarre sera capturée, mais sa forme clone sera ignorée.

Activer l'option `Include mimic pokémons from dungeon chests` incluera les pokémons mimic qui se cachent dans les coffres.<br>
Cela forcera également forcera l'ouverture des coffres dans les donjons.

### :large_orange_diamond: Les objectifs de la fonctionnalité 'Focus on'

Cette fonctionnalité regroupe de multiple objectifs possibles :<br>
![Les boutons et la liste déroulante](resx/features-focus-list.png)<br>
Seul un objectif peut être actif à la fois.

#### :large_blue_diamond: L'objectif 'Experience'

Activer cet objectif déplacera automatiquement le joueur sur la meilleure route disponible pour engranger de l'XP.<br>
Une telle route est défini comme la plus haute route débloquée, dont la vie maximum des pokémons ne dépasse pas la valeur d'attaque au clic du joueur<br>
(ce afin de pouvoir vaincre n'importe quelle rencontre en un seul clic).

#### :large_blue_diamond: L'objectif 'Money'

Activer cet objectif déplacera automatiquement le joueur dans la meilleure arène disponible pour engranger de l'argent.<br>
En effet, les arènes donnent bien plus d'argent que les routes.

#### :large_blue_diamond: L'objectif 'Dungeon Tokens'

Activer cet objectif déplacera automatiquement le joueur sur la meilleure route disponible pour engranger des Dungeon tokens.

Les pokéballs définie via l'option `Pokeball to use for catching` seront automatiquement sélectionnées pour attraper des pokémons déjà capturés.<br>
Si le joueur n'en a pas, elles seront automatiquement achetées.<br>
Si le joueur n'a pas assez d'argent pour en acheter, la stratégie de l'[objectif 'Money'](#large_blue_diamond-lobjectif-money) sera mise en oeuvre pour engranger l'argent suffisante.

#### :large_blue_diamond: L'objectif 'Quests'

:information_source: _Cet objectif est caché tant que le panneau `Quests` de pokeclicker n'a pas été débloqué._

Activer cet objectif réclamera automatiquement la récompense des quêtes complétées.<br>
De nouvelles quêtes seront ajoutées automatiquement, en suivant cette ordre de priorité :
  - Les quêtes de type `Catch 1 shiny Pokémon.`
  - Les quêtes de type `Capture or hatch <number> <type> type Pokémon.`
  - Les quêtes de type `Capture or hatch <number> Pokémon.`
  - Les quêtes de type `Use <number> <ball-type>s.`
  - Les quêtes de type `Gain <number> dungeon tokens.`
  - Les quêtes de type `Equip the <oak-item> and <objective>`
  - Les quêtes de type `Gain <number> <type> gems.`
  - Les quêtes de type `Defeat the <dungeon-name> dungeon in <region-name> <number> times.`
  - Les quêtes de type `Capture <number> Shadow Pokémon.`
  - Les quêtes de type `Defeat <gym-name> in <region-name> <number> times.`
  - Les quêtes de type `Defeat <number> Pokémon on <route-name>.`
  - Les quêtes de type `Clear <number> stages in Battle Frontier.`
  - Les quêtes de type `Gain <number> PokéDollars.`
  - Les quêtes de type `Hatch <number> Eggs.`
  - Les quêtes de type `Harvest <number> <berry-name> berries at the farm.`
  - Les quêtes de type `Gain <number> Farm Points.`
  - Les quêtes de type `Mine <number> item(s) in the Underground.`
  - Les quêtes de type `Mine <number> layer(s) in the Underground.`
  - Any other quests

Le set d'objet du professeur Chêne sera automatiquement mise à jour en fonction de la quête en cours.<br>
Lors de quêtes visant à capturer des pokémons, des pokéballs seront automatiquement équipées, et si l'utilisateur n'en a plus, elles seront achetées.

Le fait d'activer ce mode rendra impossible l'usage de la majorité des autres modes et certains de leurs paramètres.<br>
Leur bouton sera d'ailleurs grisé et leurs paramètres désactivés barrés :<br>
![Menu avec éléments désactivés](resx/disabled-menu.png)

#### :large_blue_diamond: L'objectif 'Achievements'

Activer cet objectif sélectionnera et complétera automatiquement les trophées disponibles.<br>
Cela peut être utile pour améliorer les pourcentages d'`Achievements Bonus` (qui influent sur l'attaque au clic, par exemple).

Les trophées suivants sont pris en charge :
  - Route kill
  - Gym clear
  - Dungeon clear (en suivant la même stratégie que pour l'[objectif 'Dungeon Tokens'](#large_blue_diamond-lobjectif-dungeon-tokens), si le joueur n'a pas suffisamment de dungeon tokens)

Ils sont priorisé par région (la plus basse en premier), puis dans cet ordre :
  - Route kill
  - Gym clear
  - Dungeon clear

#### :large_blue_diamond: L'objectif 'Pokérus cure'

:information_source: _Cet objectif est caché tant que la fonctionnalité de pokeclicker n'a pas été débloquée._

Activer cet objectif déplacera automatiquement le joueur sur une route ou un donjon présentant des pokémons contagieux.
Un pokémon infecté devient guéri dès qu'il dépasse les 50 EVs.

Les pokéballs définie via l'option `Pokeball to use for catching` seront automatiquement sélectionnées pour attraper des pokémons déjà capturés contagieux.<br>
Si le joueur n'en a pas, elles seront automatiquement achetées.<br>
Si le joueur n'a pas assez d'argent pour en acheter, la stratégie de l'[objectif 'Money'](#large_blue_diamond-lobjectif-money) sera mise en oeuvre pour engranger l'argent suffisante.<br>
Il en va de même si le joueur n'as pas assez de jeton de donjon alors qu'un donjon doit être réalisé.

#### :large_blue_diamond: L'objectif 'Shadow purify'

:information_source: _Cet objectif est caché tant que la fonctionnalité de pokeclicker n'a pas été débloquée._

Activer cet objectif déplacera automatiquement le joueur sur un donjon présentant des pokémons Obscur.

Les pokéballs définie via l'option `Pokeball to use for catching` seront automatiquement sélectionnées pour attraper des pokémons Obscur non capturés.<br>
Si le joueur n'en a pas, elles seront automatiquement achetées.<br>
Si le joueur n'a pas assez d'argent pour en acheter, la stratégie de l'[objectif 'Money'](#large_blue_diamond-lobjectif-money) sera mise en oeuvre pour engranger l'argent suffisante.<br>
Il en va de même si le joueur n'as pas assez de jeton de donjon alors qu'un donjon doit être réalisé.

La Chambre de Purification sera automatiquement utilisée dès que sont flot sera au maximum.<br>
Si le joueur est dans un donjon a ce moment la, l'utilisation se fera à la fin de ce dernier.

#### :large_blue_diamond: Les objectifs '\<Type\> Gems'

:information_source: _Cet objectif est caché tant que la fonctionnalité de pokeclicker n'a pas été débloquée._

Activer cet objectif déplacera automatiquement le joueur dans la meilleure arène disponible pour engranger des gemmes du type choisi.<br>
Si aucune arène n'est disponible, le joueur sera déplacé sur la meilleure route disponible.
