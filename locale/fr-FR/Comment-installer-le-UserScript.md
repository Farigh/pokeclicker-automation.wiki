### :large_orange_diamond: Charger le UserScript automatiquement

Un UserScript peut être chargé automatiquement lors de l'affichage d'une page donnée.

Plusieurs extension navigateur permettent de faire cela, une des plus populaire étant TamperMonkey:<br>
![TamperMonkey example](resx/TamperMonkey.png)

### :large_orange_diamond: Le script Automation-UserScript.js

Le fichier [Automation-UserScript.js](../blob/master/Automation-UserScript.js) s'occupe de charger l'ensemble
de la collection de script nécessaires au bon fonctionnement de Pokeclicker-Automation.

Si vous utiliser une extension navigateur, il est déjà configuré pour s’exécuter automatiquement pour le site https://www.pokeclicker.com

Il est également conçu pour charger la dernière version disponible.<br>
Si vous ne désirez pas qu'il prenne automatiquement la dernière version, vous pouvez définir en valeur de `releaseLabel` un tag ou un sha1 de commit de ce référentiel git, au lieu de master.

#### :large_blue_diamond: Configurer le comportement par défaut

Certaines fonctionnalités sont activées par défaut.<br>
Ce comportement peut être modifié en changeant la valeur `var disableFeaturesByDefault = false;` en `var disableFeaturesByDefault = true;`, ce qui désactivera par défaut toutes les fonctionnalités.

Certains paramètres de fonctionnalités sont également activés par défaut.<br>
Ce comportement peut être modifié en changeant la valeur `var disableSettingsByDefault = false;` en `var disableSettingsByDefault = true;`, ce qui désactivera par défaut tous les paramètres des fonctionnalités.