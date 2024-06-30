Cette page traite des fonctionnalités suivantes du panneau 'Automation' :<br>
![Les boutons de la fonctionnalité 'Hatchery'](resx/features-hatchery.png)

### :large_orange_diamond: La fonctionnalité 'Hatchery'

Activer cette fonctionnalité ajoutera automatiquement les pokémons au niveau maximum (100) dans la couveuse.<br>
Le pokémon ayant la plus haute valeur de 'breeding efficiency' sera utiliser en priorité.

Afin de ne pas réduire inutilement la valeur d'attaque des pokémons, le fonctionnalité de fil d'attente n'est pas exploitée.<br>
Cela permet également au joueur de placer lui-même des pokémons dans la file. Ces derniers seront ajouter à la couveuse en priorité.

### :large_orange_diamond: Les paramètres avancés de la fonctionnalité 'Hatchery'

Le panneau de paramètres avancés est accessible via le bouton ![flèche](resx/menu-settings-button.png).<br>
L'accès aux autres panneaux de paramètres sera impossible, tant qu'un autre panneau est ouvert.

#### :large_blue_diamond: Le paramètre 'Hatch Fossils that can breed an uncaught pokémon'

Activer ce paramètre ajoutera des fossiles à la couveuse, avant d'ajouter des pokémons.<br>
Uniquement les fossiles dont le pokémon associé n'a pas encore été capturé seront ajoutés.<br>
Uniquement un seul fossile du même type sera utilisé, étant donné qu'un fossile ne permet l'acquisition que d'un unique pokémon.

#### :large_blue_diamond: Le paramètre 'Hatch Eggs that can breed an uncaught pokémon'

Activer ce paramètre ajoutera des œufs à la couveuse, avant d'ajouter des fossiles ou des pokémons.<br>
Uniquement des œufs dont au moins un pokémon associé n'a pas encore été capturé seront ajoutés.<br>
Uniquement un seul œuf du même type sera utilisé simultanément, afin d'éviter tout gaspillage de ressource.

#### :large_blue_diamond: Le paramètre 'Sorting on attribute'

Ce paramètre permet de modifier l'attribut sur lequel le tri est effectué.<br>
Les mêmes paramètres que ceux de l'application pokéclicker sont disponible.<br>
Cependant, le paramètre `Breeding efficiency` prend également en compte le malus régional, s'il est sélectionné via le paramètre dédié.

#### :large_blue_diamond: Le paramètre 'Prioritize pokémon of the following category'

Ce paramètre permet de déterminer la catégory à considérer en priorité lors de l'ajout de pokémon à la couveuse.

#### :large_blue_diamond: Le paramètre 'Prioritize pokémon from the following region'

Ce paramètre permet de déterminer la région à considérer en priorité lors de l'ajout de pokémon à la couveuse.

#### :large_blue_diamond: Le paramètre 'Prioritize pokémon of the following type'

Ce paramètre permet de déterminer le type à considérer en priorité lors de l'ajout de pokémon à la couveuse.

#### :large_blue_diamond: Le paramètre 'Regional attack debuff to consider'

Ce paramètre permet de définir le malus régional à prendre en compte.<br>
Ce dernier est utilisé dans les calculs permettant de déterminer le pokémon le plus pertinent à incubé, en accord avec l'attribut de tri sélectionné.

#### :large_blue_diamond: Le paramètre 'Consider shiny pokemons last'

Activer ce paramètre n'ajoutera pas de pokémons chromatiques à la couveuse, à moins qu'aucun pokémon non-chromatique ne soit disponible.<br>
Ceci peut être utile si vous cherchez à compléter votre pokédex de pokémons chromatiques.

#### :large_blue_diamond: Le paramètre 'Consider alternate forms last'

Activer ce paramètre n'ajoutera pas de forme de pokémon alternatives à la couveuse, à moins qu'aucune forme non-alternative de pokémon ne soit disponible.<br>
Ceci peut être utile si vous cherchez à compléter les trophées des pokémons chromatiques, les formes alternatives ne rentrant pas en compte pour ces derniers.

#### :large_blue_diamond: Le paramètre 'Focus on spreading the Pokérus'

Activer ce paramètre ajoutera en priorité des pokémons permettant de maximiser la contagion de nouveaux pokémons avec le Pokérus.<br>
Les autres paramètres seront toujours pris en compte, cependant, les pokémons sains seront choisis en priorité, et par rapport aux pokémons contagieux déjà présents dans la couveuse.
Si aucun pokémon contagieux n'est présent, l'automatisation en ajoutera un nouveau.

#### :large_blue_diamond: Le paramètre 'Focus on mega evolution requirements unlock'

Activer ce paramètre ajoutera en priorité des pokémons nécessitant d'atteindre un certain montant d'attaque pour pouvoir accéder à une méga-évolution.

#### :large_blue_diamond: Le paramètre 'Don't consider already unlocked mega evolutions'

:information_source: Ce paramètre n'est présent que lorsque le challenge 'évolution réelles' est activé.

En mode évolution réelle, les pokémons de base perdent leur stats lorsqu'ils évoluent.<br>
Afin de faciliter le déblocages des méga-évolutions, activer ce paramètre empêchera l'automatisation de sélectionner un pokémon de base dont la méga-évolution est déjà disponible, lorsque le paramètre [Focus on mega evolution requirements unlock](#large_blue_diamond-le-paramètre-focus-on-mega-evolution-requirements-unlock) est activé.
