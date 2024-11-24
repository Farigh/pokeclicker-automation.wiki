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
