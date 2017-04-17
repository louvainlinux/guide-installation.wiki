Ce guide permet d'installer Linux à coté de Mac OS, en laissant le choix au démarrage.

- Si ce n'est pas la dernière version (ce guide suppose qu'on utilise Sierra, 10.12) dites bien aux gens que ça pourrait poser problème… Je soupçonne que 10.13 va utiliser AFS au lieu de HFS+ comme file system; ça pourrait poser problème.

- Si FileVault est activé (souvent le cas) il n'est pas possible de repartitionner.
	* Pour vérifier l'état ou le désactiver : Préférences Système -> Sécurité & Vie Privée -> FileVault
	* Si il est activé, le désactiver et demander aux gens de repasser plus tard (ça prend plusieurs heures. Ils peuvent continuer à utiliser leur ordi, l'allumer et l'éteindre comme ils veulent.)

- Libérer autant d'espace disque que néccessaire avec le gestionnaire de disque Apple et le mettre en "Espace libre" ou "Free Space”. Pour ce faire, cliquer sur le disque (en général, le plus haut et contient "APPLE" dans le nom.) puis sur "partitionner". Formater en FAT32 (MS-DOS Fat) afin de reconnaître facilement par après. Il faut potentiellement laisser plus d'espace libre qu'avec Windows, vu que Linux ne peut accéder qu'en lecture seule à la partition Mac OS.

- Telecharger l'EFI pour pouvoir choisir l'OS au démarrage sans l'installer (pour connaître la version de Mac OS: icône de pomme en haut à gauche de l'écran -> À propos de ce Mac) :
	* Pour les versions antérieurs à Yosemite (10.10) : http://refit.sourceforge.net/

	* Pour les version supérieurs ou égales à Yosémite (10.10) : http://sourceforge.net/projects/refind/

- Décompresser le .zip. Le laisser dans le dossier Downloads.

- Redémarrer en Recovery mode (appuyer sur pomme-R (=cmd-R) au moment ou il s’allume.)

- Lancer le terminal (Utilities -> Terminal), se rendre dans le dossier décompressé (typiquement, `/Volume/Macintosh\ HD/Users/<user>/Downloads`).
	* Taper `csrutil disable` (désactive la protection rootless)
	* Redémarrer, toujours en recovery mode
	* Taper `./refind-install`

- Ensuite on peut booter sur une clef usb. (Il faut peut-être appuyer sur alt ou cmd au démarrage.)

- Lancer l'installation de linux (le type de clavier pour les macbooks est : French Macintosh)

- Suivre la procédure habituelle d'installation jusqu'au choix d'installation
	- Choisir "Installation personnalisée" ou "Autre chose" (!!! surtout pas une autre option !!!)
		* Supprimer la partition FAT32 créée précédemment
		* Créer une partition de type BIOS ou BIOS-grub de minimum 1Mb (10Mb c'est bien)
		* Créer une partition swap comme habituellement (ou non si pas nécessaire ou si trop peu de place)
		* Créer une partition root (la partition /) avec le reste
		* **Choisir comme "Boot Loader" la partiton root (/)** et surtout pas la racine du disque dur comme sur une installation avec windows ("/dev/sda"). (!!! Very important !!!)

	- Lancer l'installation
	- Terminer l'installation de façon classique
	- Retirer la clé USB

- Redémarrer
	* Normalement, Linux va démarrer directement.
	* Redémarrer en appuyant sur alt pour voir si Mac OS fonctionne toujours bien.
	* Redémarrer en recovery et re-lancer `./refind-install`; ceci permet d'avoir le choix au démarrage entre Mac OS et Linux.
	* Taper `csrutil enable`

- Il y a moyen d'accéder en lecture seule à la partion HFS+ depuis Linux.
	* Suivre [cette procédure](http://www.chanhvuong.com/2568/revert-mac-os-x-yosemite-core-storage-back-to-mac-os-extended-hfs/) pour désactiver CoreStorage, si il est effectivement activé. (Ça va assez vite.)
	* Il y a moyen de monter le volume en lecture seule, cependant Mac OS gère aussi les permissions comme Linux (et pas comme Windows…) du coup l'UID de l'utilisateur sous Mac ne correspond pas à celui d'Ubuntu. -> Solution : sous mac, faire une chmod -R 775 du ~. (La bonne solution serait de changer l'uid de l'user d'ubuntu, mais le problème c'est que l'user n'apparaissait plus dans lightdm (impossible de se connecter avec l'interface graphique du coup.)