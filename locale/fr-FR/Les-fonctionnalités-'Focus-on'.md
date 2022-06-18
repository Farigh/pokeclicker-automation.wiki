Cette page traite des fonctionnalités suivantes du panneau 'Automation' :<br>
![Auto attack and best route buttons](resx/features-focus.png)

### :large_orange_diamond: La fonctionnalité 'Focus on'

Cette fonctionnalité regroupe plusieurs objectifs possibles.<br>
L'objectif peut être sélectionné via le menu déroulant associé au bouton.<br>
Activer cette fonctionnalité démarrera le comportement associé à l'objectif choisi.

### :large_blue_diamond: L'objectif 'Experience'

Activer cet objectif déplacera automatiquement le joueur sur la meilleure route disponible pour engranger de l'XP.<br>
Une telle route est défini comme la plus haute route débloquée, dont la vie maximum des pokémons ne dépasse pas la valeur d'attaque au clic du joueur<br>
(ce afin de pouvoir vaincre n'importe quelle rencontre en un seul clic).

### :large_blue_diamond: L'objectif 'Money'

Activer cet objectif déplacera automatiquement le joueur dans la meilleure arène disponible pour engranger de l'argent.<br>
En effet, les arènes donnent bien plus d'argent que les routes.

### :large_blue_diamond: L'objectif 'Dungeon Tokens'

Activer cet objectif déplacera automatiquement le joueur sur la meilleure route disponible pour engranger des Dungeon tokens.

Des Ultraballs seront automatiquement sélectionnées pour attraper des pokémons déjà capturés.<br>
Si le joueur n'en a pas, elles seront automatiquement achetées.<br>
Si le joueur n'a pas assez d'argent pour en acheter, la stratégie de l'[objectif 'Money']((#large_blue_diamond-l-objectif-money)) sera mise en oeuvre pour engranger l'argent suffisante.

### :large_blue_diamond: L'objectif 'Achievements'

Activer cet objectif sélectionnera et complétera automatiquement les trophées disponibles.<br>
Cela peut être utile pour améliorer les pourcentages d'`Achievements Bonus` (qui influent sur l'attaque au clic, par exemple).

Les trophées suivants sont pris en charge :
  - Route kill
  - Gym clear
  - Dungeon clear (en suivant la même stratégie que pour l'[objectif 'Dungeon Tokens'](#large_blue_diamond-l-objectif-dungeon-tokens), si le joueur n'a pas suffisamment de dungeon tokens)

Ils sont priorisé par région (la plus basse en premier), puis dans cet ordre :
  - Route kill
  - Gym clear
  - Dungeon clear

### :large_blue_diamond: Les objectifs 'Achievements'

Activer cet objectif déplacera automatiquement le joueur sur la meilleure route disponible pour engranger des gemmes du type choisi.
