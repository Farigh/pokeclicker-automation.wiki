Cette page traite des fonctionnalités suivantes du panneau 'Automation' :<br>
![Daily quests buttons](resx/features-daily-quests.png)

### :large_orange_diamond: La fonctionnalité 'AutoQuest'

Activer cette fonctionnalité réclamera automatiquement la récompense des quêtes journalières complétées.<br>
De nouvelles quêtes seront ajoutées automatiquement, en suivant cette ordre de priorité :
  - Les quêtes de type `Catch 1 shiny Pokémon.`
  - Les quêtes de type `Capture <nombre> <type> type Pokémon.`
  - Les quêtes de type `Capture <nombre> Pokémon.`
  - Les quêtes de type `Use <nombre> <type-de-ball>s.`
  - Les quêtes de type `Gain <nombre> dungeon tokens.`
  - Les quêtes de type `Equip the <oak-item> and <objectif>`
  - Les quêtes de type `Gain <nombre> <type> gems.`
  - Les quêtes de type `Defeat the <dungeon-name> dungeon in <nom-de-region> <nombre> times.`
  - Les quêtes de type `Defeat <nom-d'arène> in <nom-de-region> <nombre> times.`
  - Les quêtes de type `Defeat <nombre> Pokémon on <nom-de-route>.`
  - Les quêtes de type `Gain <nombre> PokéDollars.`
  - Les quêtes de type `Hatch <nombre> Eggs.`
  - Les quêtes de type `Harvest <nombre> <nom-de-baie> berries at the farm.`
  - Les quêtes de type `Gain <nombre> Farm Points.`
  - Les quêtes de type `Mine <nombre> item(s) in the Underground.`
  - Les quêtes de type `Mine <nombre> layer(s) in the Underground.`
  - Any other quests

Le set d'objet du professeur Chêne sera automatiquement mise à jour en fonction de la quête en cours.<br>
Lors de quêtes visants à capturer des pokémons, des pokéballs seront automatiquement équipées, et si l'utilisateur n'en a plus, elles seront achetées.

Le fait d'activer ce mode rendra impossible l'usage de la majorité des autres modes.<br>
Leur bouton sera d'ailleurs grisé :<br>
![Disabled menus](resx/disabled-menu.png)

### :large_orange_diamond: La fonctionnalité 'Use/buy _Petite recharge_'

Activer cette fonctionnalité achetera et utilisera automatiquement des petites recharges pour restaurer l'énergie de la mine.<br>
Ceci ne sera fait que lorsqu'un quête active concerne cette fonctionnalité.
