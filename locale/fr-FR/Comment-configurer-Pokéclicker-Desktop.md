### :large_orange_diamond: Charger le script dans l'application Pokéclicker-Desktop

Le UserScript ne fonctionne pas dans l'application officielle [Pokéclicker-Desktop](https://github.com/RedSparr0w/Pokeclicker-desktop).

Cependant, une version modifiée du fichier `app.asar` et des installeurs ont été repackagées pour le permettre.

Ces versions prennent toujours la dernière version disponible de la suite de scripts.<br>
Les mises à jour s'effectuent au demarrage de l'application, s'il y en a.

#### :large_blue_diamond: Utiliser un installeur

Les installeurs sont disponibles [sur cette page](https://github.com/Farigh/pokeclicker-automation-desktop/releases/).<br>
Il existe les versions suivantes :
  - Installeur Windows 64bit
  - Executable Windows portable
  - Paquet Linux x86 64bit pour Debian (amd64.deb) et RedHat (x86_64.rpm)
  - Paquet Linux arm 64bit pour Debian (arm64.deb) et RedHat (aarch64.rpm)

#### :large_blue_diamond: Installer le fichier `app.asar` dans l'application d'origine

Pour installer pokeclicker-automation dans Pokéclicker-Desktop, procéder comme ceci :
  - Télécharger la version modifier du fichier [app.asar](https://github.com/Farigh/pokeclicker-automation-desktop/releases/latest/download/app.asar)
  - Remplacer le fichier `app.asar` dans le dossier d'installation `resources` de l'application Pokéclicker-Desktop par la version modifiée.
  - Démarrer Pokéclicker-Desktop

Le menu de pokeclicker-automation devrait apparaitre automatiquement :
![Pokeclicker-automation running in the desktop app](resx/desktop-version.png)

Note: Ceci n'a été testé que sur la v1.1.0 de Pokéclicker-Desktop pour Windows-x64.
