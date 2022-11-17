Cette page traite des fonctionnalités suivantes du panneau 'Automation' :<br>
![Les boutons de la fonctionnalité 'Mining'](resx/features-mining.png)

### :large_orange_diamond: La fonctionnalité 'Mining'

Activer cette fonctionnalité minera automatiquement dans le mode Underground, si le joueur possède assez d'énergie.<br>
La stratégie de minage suivante est utilisée :
  - Les bombes sont utilisées tant qu'au moins une case de chaque objet n'a pas été révélé
  - Le marteau est ensuite utilisé si au moins trois cases d'objets peuvent être cassées d'un même usage.
  - Pour finir, le piolet est utilisé sur les cases à révéler restantes

### :large_orange_diamond: Les paramètres avancés de la fonctionnalité 'Mining'

Le panneau de paramètres avancés est accessible via le bouton ![fléche](resx/menu-settings-button.png).<br>
L'accès aux autres panneaux de paramètres sera impossible, tant qu'un autre panneau est ouvert.

#### :large_blue_diamond: Le paramètre 'Automatically use restore items'

Activer ce paramètre consommera n'importe quel objet de restauration disponible, dès que l'énergie du joueur descend en dessous de dix.<br>

#### :large_blue_diamond: Le paramètre 'Only use restore items when a mining quest is active'

Activer ce paramètre limitera la consommation d'objet de restauration.<br>
Ces dernier ne seront utilisés que s'il y a au moins une quest impliquant le minage d'active.<br>
Le fait qu'une telle quête ait été ajouté manuellement par le joueur, ou automatiquement par la fonctionnalité 'Focus on Quests' n'impacte pas ce comportement.
