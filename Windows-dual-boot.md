A) Prise d'informations
==================

1. Architecture: x86_64 à priori (sauf pour PCs très vieux => parfois x86 ou tablettes: ARM). Processeur i3/i5/i7 -> tjs x86_64
2. Secure boot: aller dans start menu, lancer powershell en admin et run `Confirm-SecureBootUEFI`. Résultats possibles:
  + True: le secure boot est activé
  + False: le secure boot est désactivé
  + Cmdlet not supported on this platform: secure boot n'est pas supporté
3. Méthode de partitionnement: GPT ou MBR.
a priori: >= Windows 8 -> GPT, sinon MBR. Néanmoins, il existe encore des ordinateurs qui utilisent MBR, même sous Windows 10. Il est très important de vérifier cela au préalable.
  + Lancer l'invite de commande
  + run `diskpart` et ensuite run `list disk`
  + Le résultat indique si le disque sur lequel on veut installer Ubuntu est en GPT par une étoile. Sinon, il est en MBR.
  + Si le disque est en MBR: **ne surtout pas ajouter de partition EFI** lors de l'installation d'Ubuntu, au risque de rendre le PC impossible à booter par la suite. (Cf. Install party)

B) Choix de l'utilisateur
====================

1. Distro: dire qu'on installe Ubuntu. A l'Install Party, on installe rien d'autre; en permanence, on pourrait faire d'autres distributions si on a le temps et la motivation (ça n'arrive pas souvent :p )
2. **Ne pas** chiffrer le `/home` sauf si demande explicite de l'utilisateur (+ de risques de pertes de données)

C) Faire de la place
=================

1. S'assurer d'avoir de la place sur le disque dur
2. Réduire la partition via "Gestionnaire de Disques" (diskmgmt / compmgmt.msc)
3. Si ça ne fonctionne pas alors qu'il y a de la place sur le disque dur, essayer une défragmentation/optimisation (peut être *très* long)
4. Dans le cas où le Gestionnaire de disque de Windows bug (affiche moins de mémoire disponible qu'il devrait y en avoir), continuer l'installation comme si de rien n'était, puis démarrer sur Ubuntu et faire la partition à partir de GParted (se trouve dans la page de recherche d'Ubuntu très facilement). **Attention**, c'est une lotterie : parfois ceci va faire du mal à l'installation de Windows (mais en même temps il n'y a pas d'autre solution, donc elle va devoir souffrir pour rester belle).
5. Taille à réduire :
a) pour `/`: minimum 16 GB, mais très short 30GB est bien (l'intérêt de cette partition est d'y installer l'OS).
b) SWAP: souvent 4GB si assez d'espace disque (Permet d'étendre la RAM de l'ordinateur lorsque celui-ci en a besoin)
Taille de la ram ? Si bcp (usage normal : 8 GB suffisent) -> Pas besoin de swap
c) `/home` séparée ou pas: de préférence, faire `/home` séparée, si assez d'espace disque (genre 30 GB pour `/` et 30 GB pour `/home` minimum)
Intérêt: avec un `/home` séparé, on peut réinstaller facilement sans perdre de données.
6. A ce stade, le gestionnaire de disques Windows vous affiche donc une cinquantaine de GB d'espace libre non alloué (en noir), selon les choix pris au point 5).

D) Préparer Windows
===============

A faire depuis Windows même : 

1. Désactiver le fast boot: `Control panel -> Power Options -> Choose what the power button does -> Change settings that are currently unavailable` (`Panneau de configuration -> Choisir les options d'alimentation -> Choisir ce que le bouton fait -> Changer les options non-disponibles`)
2. Désactiver hibernation: Aller dans le cmd (ou Invite de commande) en tant qu'administrateur (pour se faire : un clic droit sur l'icône du cmd puis sélectionnez "lancer en tant qu'administrateur") puis tapez `powercfg.exe -h off`
3. **Mettre l'horloge en UTC** (voir sur la page Troubleshooting : "Horloge: mauvaise heure dans Windows"). Afin de gagner du temps dans l'installation, il est plus intéressant de le faire **AVANT** d'avoir installé Ubuntu, bien que ce ne soit pas strictement nécessaire. Pensez aussi à désactiver la mise à jour automatique de l'heure à partir du réseau dans les options de Windows.
4. Vérifier si bitlocker (chiffrement du disque dur) est activé. Si oui, le désactiver (chercher bitlocker dans la barre de recherche du menu démarrer). A vérifier tout particulièrement sur les nouveaux PC Dell, qui ont souvent cette option activée par défaut. Si cela n'est pas fait, alors on ne pourra plus booter sous Windows si le secureboot est désactivé.
5. Si le disque dur est en mode RAID (et pas AHCI), suivre les insctructions à cette addresse afin de le passer en AHCI. Si ce n'est pas fait, le disque ne sera pas visible depuis la clé USB. (https://triplescomputers.com/blog/uncategorized/solution-switch-windows-10-from-raidide-to-ahci-operation/)

E) Booter sur la clé
=================

1. Appuyer sur Shift (maj gauche) quand vous cliquez sur le bouton “Redémarrer” puis aller dans Troubleshoot puis
UEFI Firmware Settings.
2. Désactiver Secure Boot si possible (pas indispensable, mais ça simplifie le chargement de drivers non-libres et évite parfois des problèmes)
3. Disable Fast Boot : Vérifier si le Fast Boot est bien désactivé, il arrive que même si on le désactive à partir de Windows, il reste quand même activé dans l'UEFI.
3. Passer l'interface SATA en AHCI si elle est en mode RAID (si l'option est présente).
4. Mettre la clé USB en priorité dans l’ordre de Boot. Si l’USB n’est pas proposé, essayer de redémarrer après
avoir désactivé le Secure Boot. (la clé doit avoir été insérée avant le redémarrage pour pouvoir apparaître dans l'UEFI)
5. Il se peut qu’il faille créer la Boot Entry soi-même (e.g. ASUS), pour cela, il faut le faire pointer vers
/boot/BOOTx86_64.efi (plus de détails dans le section Troubleshooting).
6. Remarque sur le SecureBoot: Ce n’est pas requis de désactiver SecureBoot dans le firmware pour
Ubuntu 12.04.2 (64 bit versions) et plus récente si l’ordi a la “recommended Microsoft Third-Party
Marketplace keys” dans son firmware. S’il y a un problème, il faut déclarer un launchpad bug dans le
shim package. Cependant, on doit dans tous les cas désactiver le SecureBoot après l’étape Boot Repair.
(Traduction : désactivez-le si vous pouvez,  au pire ça coute rien)
7. Maintenant, on reboot et ça devrait booter sur la clé.
8. Choisir “Try Ubuntu ...” au lieu de “Installer directement” pour avoir accès à GParted.
9. Checker qu’on a bien booté en EFI avec `[ -d /sys/firmware/efi ] && echo "EFI mode" || echo "Legacy mode"`

F) Lancer l'installation
=================

1. Lancer l'installation depuis l'icône sur le bureau
2. Lors du choix des partitions/disques, choisir “Installation personnalisée” ou “Autre chose”
3. Créer une partition ext4 pour le point de montage `/` et une pour le point de montage `/home` (suivre les choix discutés au point B)5) ). Attention Important : Choisir comme type principal "primaire" si l'ordinateur a un UEFI, "Logique" si l'ordinateur a un BIOS.
4. Pour l’installation du Boot Loader :
Il existe deux écoles pour la partition EFI: 
+ la première recommande de créer une seconde partition EFI séparée (de 250MB) sur laquelle on va installer grub.
+ La deuxième préconise d'installer grub sur la même partition EFI que celle utilisée par Windows (qui est déjà présente dans la liste).

En pratique, cela revient au même. L'installateur Ubuntu n'écrase pas la partition EFI de Windows. Il installe simplement l'exécutable de grub à coté de celui du Windows Boot Manager. Inversement, Windows n'écrase pas non plus la partition EFI.
Cependant, il faut se méfier et faire preuve de la plus grande rigueur lorsqu'on ne trouve **PAS** de partition EFI préalablement à l'installation: cela veut dire que le disque est en mode MBR. Dans ce cas de figure, créer une partition EFI est dangereux; Windows ne bootera plus par la suite et il faudra faire un boot-repair. (Mais ça, vous le savez déjà si vous avez lu attentivement le point A) ;) )

En bas de la fenêtre, choisissez votre partition de type “EFI” (ou celle de Windows selon votre choix) et surtout pas la racine du disque dur /dev/sda.

5. Si il y a deux/plusieurs disques sur l'ordinateur :
Mettre de préférence le `/` sur le SSD (20 à 50 GB) et mettre le `/home` sur le disque dur.
Dans tous les cas, mettre le support de boot sur le même périphérique que Windows (donc habituellement sur le SSD).
+ Pour un UEFI, ça veut dire utiliser la partition EFI de Windows ou bien créer une nouvelle partition UEFI sur le même périphérique que celle de Windows (voir point 4)).
+ Pour un BIOS ("legacy"), ça veut dire mettre une partition `/boot` sur ce périphérique, et mettre ce périphérique comme boot pour grub (donc, dans le champ en bas de la fenêtre, choisir `/dev/sda` ou `/dev/sdb` ou ..., et **PAS** une partition (donc pas de `/dev/sda1`) (contrairement, donc, au point 4)).

6. Lors du choix du mot de passe utilisateur : ne **SURTOUT PAS** utiliser la touche CAPS LOCK pour l'enregistrement du mot de passe sur Ubuntu, son comportement semble parfois être bugué (elle ne fait pas la même chose que Shift gauche comme attendu). Utiliser la touche Shift à la place, ça évite de devoir reset le mot de passe ensuite ! (La touche CAPS LOCK fonctionnera correctement à l'avenir, seul le programme d'installation est bugué)

G) Se connecter à Internet (si nécessaire)
============

En wifi, si supporté, sinon en ethernet le temps d'installer les drivers wifi (voir la section Troubleshooting).
Pour l'Install Party, cela implique d'avoir un PC qui redirige le wifi + un switch + des câbles.

H) Tester si Linux démarre correctement
==================

1. Terminer l’installation et redémarrer en retirant la clé USB quand c’est demandé. Normalement le
grub s’affiche, Linux et Windows devraient être affichés. Choisir Linux et checker s’il boot correctement.
Checker que Linux est bien en EFI avec
`$ [ -d /sys/firmware/efi ] && echo ‘‘EFI mode’’ || echo ‘‘Legacy mode’’`
2. Checker : son, luminosité, ...
3. Démarrez “Additionnal drivers” pour installer des drivers supplémentaires (e.g. wifi, carte graphique). En cas de soucis avec les drivers graphiques, voir la section Troubleshooting.
4. Il peut être intéressant d'installer Grub Customizer pour mettre Windows en boot par défaut dans Grub (c'est ce que les gens veulent généralement). 
```
sudo add-apt-repository ppa:danielrichter2007/grub-customizer
sudo apt update
sudo apt install grub-customizer
```
L'interface de Grub Customizer est très intuitive et permet de customiser l'écran d'accueil Grub de manière intensive.

I) Vérifier que Windows marche toujours
==============================

1. Redémarrer sous Windows
2. A ce moment, corriger l'heure de Windows si cela n'a pas été fait avant.

Sources
=======

+ http://askubuntu.com/questions/221835/installing-ubuntu-on-a-pre-installed-windows-with-uefi
+ https://help.ubuntu.com/community/UEFI
+ http://askubuntu.com/questions/562982/ubuntu-14-04-single-boot-with-uefi-mode-enabled/563004#563004
+ https://launchpad.net/~danielrichter2007/+archive/ubuntu/grub-customizer