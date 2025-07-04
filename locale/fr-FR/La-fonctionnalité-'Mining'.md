Cette page traite des fonctionnalités suivantes du panneau 'Automation' :<br>
![Les boutons de la fonctionnalité 'Mining'](resx/features-mining.png)

### :large_orange_diamond: La fonctionnalité 'Mining'

Activer cette fonctionnalité minera automatiquement dans le mode Underground, si le joueur possède assez d'énergie.<br>
La stratégie de minage suivante est utilisée, dans cet ordre :
  - Le scanner sera utilisé dès que possible, sauf si tous les objets ont été trouvés
  - Si elle est équipé, la fonction décharge de la batterie sera utilisé dès que chargée
  - Les bombes sont utilisées dès que possible, sauf si tous les objets ont été trouvés
  - Si la durabilité des bombes est au maximum, elles sont utilisées quoi qu'il arrive
  - Ensuite, le meilleur outils est utilisé pour :
    - Completer tout objet qui est partiellement révélé
    - Trouver les objets encore cachés

### :large_orange_diamond: Les paramètres avancés de la fonctionnalité 'Mining'

Le panneau de paramètres avancés est accessible via le bouton ![flèche](resx/menu-settings-button.png).<br>
L'accès aux autres panneaux de paramètres sera impossible, tant qu'un autre panneau est ouvert.

#### :large_blue_diamond: Le paramètre 'Only use bombs when no item is visible'

Activer ce paramètre empêchera l'utilisation de la bombe dès lors qu'un objet non-collecté est visible.

La bomb a un taux de destruction des objets qu'elle touche très élevé.<br>
Activez cette options à vos propres dépens.