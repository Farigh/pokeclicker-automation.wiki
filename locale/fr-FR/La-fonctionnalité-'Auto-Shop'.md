Cette page traite des fonctionnalités suivantes du panneau 'Automation' :<br>
![Le bouton de la fonctionnalité 'Auto Shop'](resx/features-shopping.png)

### :large_orange_diamond: La fonctionnalité 'Auto Shop'

Activer cette fonctionnalité achètera automatiquement, toutes les 10s, les items tel que défini dans les paramètres avancés.

### :large_orange_diamond: Les paramètres avancés de la fonctionnalité 'Auto Shop'

Le panneau de paramètres avancés est accessible via le bouton ![flèché](resx/menu-settings-button.png).<br>
L'accès aux autres panneaux de paramètres sera impossible, tant qu'un autre panneau est ouvert.

#### :large_blue_diamond: Le paramètre 'Stop buying if the player has less than \<number\> pokédollars'

La valeur définie dans ce champ éditable empêchera l'achat d'objets qui ferait passer le solde de pokédollars du joueur en dessous de ce seuil.

#### :large_blue_diamond: Les paramètres 'Buy \<nombre\> \<objet\> until \<nombre\> at max \<nombre\> pokédollars'

Pour chaque objet proposé dans le Poké Mart, l'utilisateur peut activer l'achat automatique via le switch présent en debut de ligne.

Le premier champ éditable permet de définir le nombre d'objets à acheter à la fois.<br>
Le deuxième champ éditable permet de définir le nombre d'objets en dessous duquel il faut en racheter.<br>
Le dernier champ éditable permet de définir le coût unitaire maximum pour lequel un achat doit être réalisé.

Par exemple, si l'utilisateur défini les paramètres suivants :<br>
![`Buy 100 pokéballs until the player has 10000 at max base price 1000 pokédollars`](resx/shopping-settings-example.png)<br>
Un achat de 100 pokéballs sera automatiquement réalisé toutes les 10s, à moins que :
  - Le joueur possède ait 10000 pokéballs en stock
  - Le prix unitaire de base des pokéballs dépasse 1000 pokéballs
  - Le joueur n'ait pas assez pour acheter 100 pokéballs
  - Acheter 100 pokéballs ferait passer le solde du joueur en dessous de la valeur minimum définie.

##### :small_orange_diamond: La notion de 'max base price'

Il s'agit du prix unitaire d'achat d'un objet.<br>
Elle est affichée dans le menu du magasin en jeu lorsque l'utilisateur achète un objet à la fois.<br>
Pour la plupart des objets, à chaque fois que le joueur en achète un, le prix augmente un peu.<br>
Par exemple, acheter 100 Superballs fera monter le prix de 500 à 523 pokédollars :<br>
![Le prix augmente de 500 à 523](resx/shopping-price-example.png)<br>
Le prix redescend chaque fois que le joueur bat un pokémon.

Tenter d'entrer une valeur inférieur au prix unitaire minimum possible affichera le texte en rouge :<br>
![Texte devenu rouge à cause d'une valeur invalide](resx/shopping-invalid-base-price-example.png)<br>
Si l'utilisateur défini une valeur invalide, et qu'il ne modifie pas cette dernière dans la seconde qui suite, la valeur sera automatiquement changé pour la valeur minimum possible.

##### :small_orange_diamond: Le processus de sauvegarde des paramètres

Les champs éditables sont automatiquement sauvegardés après que l'utilisateur n'ai pas touché à un champ d'un même objet dans les 3s.<br>
L'utilisateur est informé de la sauvegarde de ses modifications via une coche verte :<br>
![La coche verte affichée en fin de ligne](resx/shopping-save-checkmark-example.png)
