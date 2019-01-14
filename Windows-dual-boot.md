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

1. Distro: dire qu'on installe Ubuntu. A l'Install Party, on installe rien d'autre; en permanence, on pourrait faire d'autres distributions si on a le temps et la motivation (ça n'est jamais arrivé :p )
2. **Ne pas** chiffrer le `/home` sauf si demande explicite de l'utilisateur (+ de risques de pertes de données)

C) Faire de la place
=================

1. S'assurer d'avoir de la place sur le disque dur
2. Réduire la partition via "Gestionnaire de Disques" (diskmgmt / compmgmt.msc)
3. Si ça ne fonctionne pas alors qu'il y a de la place sur le disque dur, essayer une défragmentation/optimisation (peut être *très* long)
4. Dans le cas où le Gestionnaire de disque de Windows bug (affiche moins de mémoire disponible qu'il devrait y en avoir), continuer l'installation comme si de rien n'était, puis démarrer sur Ubuntu et faire la partition à partir de GParted (se trouve dans la page de recherche d'Ubuntu très facilement).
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

E) Booter sur la clé
=================

1. Appuyer sur Shift (maj gauche) quand vous cliquez sur le bouton “Redémarrer” puis aller dans Troubleshoot puis
UEFI Firmware Settings.
2. Désactiver Secure Boot si possible (pas indispensable, mais ça simplifie le chargement de drivers non-libres et évite parfois des problèmes)
3. Disable Fast Boot : Vérifier si le Fast Boot est bien désactivé, il arrive que même si on le désactive à partir de Windows, il reste quand même activé dans l'UEFI.
4. Mettre la clé USB en priorité dans l’ordre de Boot. Si l’USB n’est pas proposé, essayer de redémarrer après
avoir désactivé le Secure Boot. (la clé doit avoir été insérée avant le redémarrage pour pouvoir apparaître dans l'UEFI)
5. Il se peut qu’il faille créer la Boot Entry soi-même (e.g. ASUS), pour cela, il faut le faire pointer vers
/boot/BOOTx86_64.efi (plus de détails dans le section Troubleshooting).
6. Remarque sur le SecureBoot: Ce n’est pas requis de désactiver SecureBoot dans le firmware pour
Ubuntu 12.04.2 (64 bit versions) et plus récente si l’ordi a la “recommended Microsoft Third-Party
Marketplace keys” dans son firmware. S’il y a un problème, il faut déclarer un launchpad bug dans le
shim package. Cependant, on doit dans tous les cas désactiver le SecureBoot après l’étape Boot Repair. (Traduction : désactivez-le si vous pouvez,  au pire ça coute rien)
7. Maintenant, on reboot et ça devrait booter sur la clé.
8. Choisir “Try Ubuntu ...” au lieu de “Installer directement” pour avoir accès à GParted.
9. Checker qu’on a bien booté en EFI avec `[ -d /sys/firmware/efi ] && echo "EFI mode" || echo "Legacy mode"`

Partitionner
===============

Lancez GParted depuis le bureau. Créez-y les partitions comme discuté au point C)5). Faites aussi une Partition EFI de 250MB : pour le format, choisissez “EFI boot partition”. Si cette option ne s’affiche pas, vérifiez que vous avez booté votre clef
USB avec le UEFI enabled et si ça marche toujours pas, vérifiez que votre clef USB a été faite avec dd (voir
http://askubuntu.com/questions/562982/ubuntu-14-04-single-boot-with-uefi-mode-enabled/
563004#563004).

Note: 

Il existe deux écoles pour la partition EFI: 
+ la première recommande de créer une seconde partition EFI séparée (de 250MB) sur laquelle on va installer grub.
+ La deuxième préconise d'installer grub sur la même partition EFI que celle utilisée par Windows.

En pratique, cela revient au même. L'installateur Ubuntu n'écrase pas la partition EFI de Windows. Il installe simplement l'exécutable de grub à coté de celui du Windows Boot Manager. Inversement, Windows n'écrase pas non plus la partition EFI.
De plus, il faut se méfier et faire preuve de la plus grande rigueur lorsqu'on ne trouve pas de partition EFI préalablement à l'installation: cela veut dire que le disque est en mode MBR. Dans ce cas de figure, créer une partition efi est dangereux; Windows ne bootera plus par la suite et il faudra faire un boot-repair.

Si il y a deux disques durs/SSD
-------------------------------

Mettre de préférence le `/` sur le SSD (20 à 50 GB) et mettre le `/home` sur le disque dur.

Dans tous les cas, mettre le support de boot sur le même périphérique que windows (donc habituellement sur le SSD). Pour un UEFI, ça veut dire utiliser la partition EFI de Windows ou bien créer une nouvelle partition UEFI sur le même périphérique que celle de Windows. Pour un BIOS ("legacy"), ça veut dire mettre le `/boot` sur ce périphérique, et mettre ce périphérique comme boot pour grub (donc choisir `/dev/sda` ou `/dev/sdb` ou ..., et pas une partition (donc pas de `/dev/sda1`).

Se connecter (si nécessaire)
============

En wifi, si supporté, sinon en ethernet => avoir un PC qui redirige le wifi + un switch + des cables.

Vérifier que windows marche toujours
==============================

Redémarrer sous windows

Tester si linux démarre correctement
==================

Terminer l’installation et redémarrer en retirant la clef USB quand c’est demandé. Normalement le
grub s’affiche, Linux et Windows devraient être affichés. Choisir Linux et checker s’il boot correctement.
Checker que Linux est bien en EFI avec
`$ [ -d /sys/firmware/efi ] && echo ‘‘EFI mode’’ || echo ‘‘Legacy mode’’`

Post-install
============

Retourner sur Linux et checker :
— Wifi (si nécessaire, rooter une connection via partage de connection USB avec smartphone pour
télécharger le bon drivers réseau)
— Son
— Luminosité
— ...
Démarrez “Additionnal drivers” pour installer des drivers supplémentaires (e.g. wifi, carte graphique).

Horloge: mauvaise heure dans Windows
------------------------------------

Toutes les infos sont sur https://wiki.archlinux.org/index.php/Time#Time_standard

En résumé: si Windows >= 7 et Ubuntu >= 16.04, Windows est par défaut en localtime et ubuntu en UTC. Cela pose problème quand on passe de l'un à l'autre. Pour éviter, deux solutions: mettre Ubuntu en localtime ou windows en UTC. Mettre ubuntu en localtime pose souvent des problèmes (ex.: changement d'heure, les 2 OS changent l'heure, ou changement de fuseau horaire...). Il vaut mieux passer Windows en UTC pour cela:
executer dans `cmd.exe`, en tant qu'administrateur:
```
reg add "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /d 1 /t REG_DWORD /f
```
(on peut aussi ouvrir regedit et ajouter la clé "à la main".

Si cela ne marche pas, remplacer `DWORD` par `QWORD` (ce serait peut-être le cas sur les Windows 10, 64 bits).

(Détails sur https://wiki.archlinux.org/index.php/Time#UTC_in_Windows)

Drivers graphiques
------------------

To know which are your graphics cards, do
`$ lspci | grep -e "VGA\|3D\|Display"`
or
`$ xrandr --listproviders # may not show cards that are off or for which the driver is not loaded`




Sources
=======

+ http://askubuntu.com/questions/221835/installing-ubuntu-on-a-pre-installed-windows-with-uefi
+ https://help.ubuntu.com/community/UEFI
+ http://askubuntu.com/questions/562982/ubuntu-14-04-single-boot-with-uefi-mode-enabled/563004#563004