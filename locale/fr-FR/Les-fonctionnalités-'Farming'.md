Cette page traite des fonctionnalités suivantes du panneau 'Automation' :<br>
![Les boutons de la fonctionnalité 'Farming'](resx/features-farming.png)

### :large_orange_diamond: La fonctionnalité 'Farming'

Activer cette fonctionnalité ramassera automatiquement les pousses qui sont mûres.<br>
Si des emplacements sont disponibles, la baie sélectionnée (dans le menu du jeu) sera plantée automatiquement sur chacune d'elles.

### :large_orange_diamond: Les paramètres avancés de la fonctionnalité 'Farming'

Le panneau de paramètres avancés est accessible via le bouton ![flèche](resx/menu-settings-button.png).<br>
L'accès aux autres panneaux de paramètres sera impossible, tant qu'un autre panneau est ouvert.

#### :large_blue_diamond: Le paramètre 'Catch wandering pokémons'

Depuis la version 0.10.20 du jeu, les pokémons errants ne sont plus automatiquement capturés.<br>
Il est, depuis, nécessaire d'interagir avec l'emplacement de la ferme pour tenter de capturer le pokémon qui s'y trouve.

Activer ce paramètre cliquera automatiquement sur un emplacement possédant un pokémon errant.<br>
Les filtres de capture en jeu seront alors utilisés pour définir la pokéball à utiliser.<br>
:warning: Si aucun filtre ne correspond au pokémon présent, il fuira et ne sera donc pas capturé.

#### :large_blue_diamond: Le paramètre 'Focus on unlocking plots and new berries'

Activer ce paramètre modifie le comportement par défaut de la fonctionnalité 'Farming' :
  - La baie sélectionnée n'est plus utilisée
  - Les plantations se feront de façon à débloquer de nouveaux emplacements de la ferme en priorité
  - Ensuite, l'accent sera mis sur le déblocage de nouvelles baies

Le déblocage des baies suivantes est géré :
  - Toutes les baies de la Gen 1
  - Toutes les baies de la Gen 2
  - Toutes les baies de la Gen 3
  - Toutes les baies de la Gen 4
  - Toutes les baies de la Gen 5
  - La baie Enigma (requière l'association d'un compte discord)

#### :large_blue_diamond: Le paramètre 'Update oak item loadout when needed'

Activer ce paramètre mettra automatiquement à jour les objets du professeur Chêne équipés si le déverrouillage d'une baie requière un objet en particulier.<br>
De même, si un objet équipé est susceptible de causer des mutations non-désirées, il sera automatiquement déséquipé.

#### :large_blue_diamond: Le paramètre 'Harvest berries as late as possible'

Par défaut, l'automatisation récolte les baies dès qu'elles arrivent à maturité.<br>
Activer ce paramètre permet de les récolter juste avant qu'elles ne périssent.<br>
:information_source: Ce paramètre n'a pas d'effet lorsque le mode `Focus on unlocking plots and new berries` est activé.

#### :large_blue_diamond: Le paramètre 'Apply rich mulch before harvesting'

Activer ce paramètre appliquera de l'engrais Fertibondance sur l'emplacement juste avant de récolter une baie.<br>
:information_source: L'engrais ne sera appliqué que si le joueur en possède dans son inventaire et qu'aucun engrais n'a encore été appliqué à l'emplacement.

#### :large_blue_diamond: Le paramètre 'Use shovels to remove unwanted berries'

Activer ce paramètre utilisera une pelle pour retirer toute baie ne correspondant pas à la stratégie en cours.<br>
:information_source: La pelle ne sera utilisée que si le joueur en possède dans son inventaire et que la baie en position ne peux pas encore être récoltée.

#### :large_blue_diamond: Le paramètre 'Berry to farm'

Cette liste déroulante permet de sélectionner quelle baie doit être cultivée.<br>
:information_source: Ce paramètre n'a pas d'effet lorsque le mode `Focus on unlocking plots and new berries` est activé.
