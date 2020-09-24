# A) Dans Windows : Préparation

Dire qu'on installe Ubuntu. À l'Install Party, on n'a pas le temps d'installer autre chose; en permanence, on pourrait faire d'autres distributions si on a le temps et la motivation (ça n'arrive pas souvent :p).

0. **Architecture :** Il y a trois types d'architectures :
    + 64bits / amd64 (pc pas trop vieux) => Installer la dernière version d'Ubuntu LTS
    + 32bits / x86 (machine ancienne) => Plus possible d'installer Ubuntu sur ces machines, renvoyer en perma si la personne veut une autre distro.
    + ARM (Microsoft Surface, Chromebooks) => Très galère, on a pas le temps en Install Party.

1. **Secure boot :** Aller dans start menu, lancer Powershell en admin et run `Confirm-SecureBootUEFI`. Résultats possibles:
    + `True`: le secure boot est activé *(retenez cette information)*
    + `False`: le secure boot est désactivé *(nickel, moins de boulot pour la suite)*
    + `Cmdlet not supported on this platform`: le secure boot n'est pas supporté *(nickel, moins de boulot pour la suite, mais vous allez sans doute vous retrouver avec un BIOS du cul à l'étape B)*

2. **Chiffrement du disque :** Vérifier si Bitlocker (parfois appelé chiffrement du disque) est activé. Si oui, le désactiver (chercher bitlocker/chiffrement dans la barre de recherche). A vérifier tout particulièrement sur les nouveaux PC Dell, qui ont souvent cette option activée par défaut. **Attention :** si cela n'est pas fait, on ne pourra plus booter sous Windows si le Secureboot est désactivé.

3. **Méthode de partitionnement du disque :** GPT ou MBR.
La plupart du temps, GPT si UEFI, et MBR si BIOS. **Cependant**, il y a des exceptions ! Il est donc **essentiel** de vérifier cela au risque de démolir le pc ! *A priori*, si >= Windows 8 -> GPT, sinon MBR *(à nouveau, il y a des exceptions)*.
    + Lancer l'invite de commande en administrateur
    + run `diskpart`, et ensuite `list disk`
    + Le résultat indique si le disque sur lequel on veut installer Ubuntu est en GPT par une étoile. Sinon, il est en MBR.
    + Si le disque est en MBR: **ne surtout pas ajouter de partition EFI** lors de l'installation d'Ubuntu, au risque de rendre le PC impossible à booter par la suite. *(voir plus loin)*

4. S'assurer d'avoir de la place sur le disque dur (on prend généralement 50Go, en précisant aux gens qu'on peut agrandir/réduire à souhait en perma). Typiquement, on regarde cela via l'explorateur de fichiers.

5. **Réduire la partition Windows :** Lancer le gestionnaire de disques via la barre de recherche => `compmgmt` => Gestion des disques. Faire clic droit sur la partition que l'on veut réduire => Réduire le volume. Vous pouvez tout à fait libérer de l'espace sur plusieurs disque (typiquement, si il y a un petit SSD et un gros HDD; libérez alors min. 30Go sur le SSD, et la quantité que vous voulez sur le HDD (il y a svt plein de place, donc partez sur 50Go))  
Parfois, Windows fait des siennes et ne permet pas de réduire autant que l'espace pourtant disponible sur le disque. Dans ce cas, deux options :
    + S'il s'agit d'un HDD, tentez une défragmentation du disque, puis un redémarrage (peut être *très* long)
    + Si ça ne fonctionne toujours pas, il faudra le faire depuis la clé Ubuntu. *(voir plus loin)*

    A ce stade, le gestionnaire de disques Windows devrait donc afficher une cinquantaine de GB d'espace libre non alloué (en noir).

6. **Fast Boot :** Pour désactiver le démarrage rapide et/ou l'hibernation : Control panel => Power Options => Choose what the power button does => Change settings that are currently unavailable (Panneau de configuration => Choisir les options d'alimentation => Choisir ce que le bouton fait => Changer les options non-disponibles)

7. **Hibernation :** Pour désactiver l'hibernation : lancer l'invite de commande en tant qu'administrateur puis run `powercfg.exe -h off`

8. **Mettre l'horloge en UTC :** Afin de gagner du temps après l'installation, il est plus intéressant de le faire AVANT d'avoir installé Ubuntu, bien que ce ne soit pas strictement nécessaire. Il est parfois nécessaire de désactiver la mise à jour automatique de l'heure à partir du réseau dans les options de Windows.
    * Désactiver la mise à jour auto. de l'heure
      + Windows 7 : Clic droit sur l'horloge => Ajuster la date et l'heure => Temps Internet => Changer les paramètres => Décocher "Synchroniser avec un serveur de Temps Internet"
      + Windows 10 : Paramètres => Date & Heure => Désactiver "Régler l'heure automatiquement"
    * Ouvrir l'éditeur de registre (*regedit*)
    * Se rendre dans `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation`
    * Faire un clic droit sur `TimeZoneInformation` et sélectionner Nouveau => Valeur QWORD 64 bits (ou 32 bits si vous êtes sous cette architecture, voir point A) 0.)
    * Nommer la valeur `RealTimeIsUniversal`
    * Double-cliquer sur la valeur créée, et mettre sa valeur à 1 et confirmer.

    Tout ceci permet de contourner un problème à cause duquel la date de Windows se décale d'une heure après l'installation.

9. **Suite :** Insérer la clé USB d'installation, puis accéder au BIOS/UEFI. Pour ce faire, cliquer sur Redémarrer en maintenant la touche `Shift` (Maj. Gauche). Dans le menu qui s'ouvre, aller dans Troubleshooting => Advanced Options => UEFI Firmware Settings

# B) Dans le BIOS/UEFI : Configuration

1. **Fast Boot :** Désactiver l'option Fast Boot si elle est disponible (ce n'est pas la même que celle désactivée dans la section A))

2. **Secure Boot :** Selon le résultat obtenu A) 1., il faudra peut-être désactiver le SecureBoot dans le BIOS/UEFI. Parfois, le SecureBoot est activé mais l'option est grisée. Dans ce cas, tentez d'assigner les User/Master Password du BIOS, cela permet parfois d'activer l'option (n'oubliez pas d'enlever ces mots de passe temporaires ensuite). Il arrive qu'il soit impossible de toucher de toucher à cette option quoi que l'on fasse : dans ce cas, il faudra le désactiver durant l'installation (*voir plus loin*).

3. **Mode d'opération SATA :** <span style="color:red">Ceci est le point le plus important du Wiki, foirer ici peut DÉTRUIRE Windows et le rendre irrécupérable !</span> *(oui, je suis énervé)*  
Les disques peuveut opérer de plusieurs manières :
    + AHCI : ceci est le mode que l'on veut
    + SCSI/IDE/autre : PC du millénaire précédent, aucun idée de si ça va marcher. dans le doute, suivre la procédure du point suivant (***aide souhaitée***)
    + RAIDon/Intel RST : <span style="color:red">ATTENTION</span> Il faut passer vers AHCI, MAIS le faire directement ici va rendre Windows unbootable par la suite ! La procédure à suivre est la suivante :
      + Retourner dans Windows
      + Lancer l'invite de commande en admin, et run `bcdedit /set {current} safeboot minimal` (ou `bcdedit /set safeboot minimal` si cela ne marche pas)
      + Redémarrer vers le BIOS/UEFI
      + Passer le mode d'opération SATA vers AHCI
      + Redémarrer, Windows sera maintenant en `Safe Mode`.
      + Lancer l'invite de commande en admin, et run `bcdedit /deletevalue {current} safeboot` (ou `bcdedit /deletevalue safeboot` si cela ne marche pas)
      + Redémarrer une dernière fois pour vérifier que Windows fonctionne.

4. **Boot order :** Placer la clé USB en premier dans le boot order, puis redémarrer en sauvegardant les modifications.

# C) Sur la clé : Installation

1. Choisir “Try Ubuntu ...” au lieu de “Installer directement” pour avoir accès au terminal et à GParted.

2. Checker si on a booté en EFI (disque en GPT) ou en mode Legacy (disque en MBR) en tapant la commande suivante dans un terminal : `[ -d /sys/firmware/efi ] && echo "EFI mode" || echo "Legacy mode"` *(retenez cette information)*

3. Lancer GParted. Si le disque dur n'est pas visible, c'est que vous n'avez pas suivi correctement le point B) 3. (*je vais venir chez vous, sérieusement, apprenez à lire !*).

4. Si vous n'aviez pas pu réduire la partition Windows depuis `compmgmt`, c'est le moment de le faire : clic droit sur la partition => réduire. **Attention**, c'est une lotterie : parfois ceci va faire du mal à l'installation de Windows (mais en même temps il n'y a pas d'autre solution, donc elle va devoir souffrir pour rester belle).

5. **Création des partitions :** deux cas de figure se présentent selon le résultat du point C) 2. :
    + Vous êtes en mode EFI :
      + Il existe alors une partition FAT32 flaguée efi/boot (Windows Boot Manager).
      + Créer une partition avec l'espace libre restant; Primary, ext4 et mettre `/` comme point de montage.
      + Si on a libéré de l'espace sur le disque dur plus haut, y créer une partition Primary, ext4, et mettre `/home` comme point de montage
    + Vous êtes en mode Legacy :
      + Créer une partition de 512MB; Logical, ext4 et mettre `/boot` comme point de montage.
      + Créer une partition avec l'espace libre restant; Logical, ext4 et mettre `/` comme point de montage.
      + Si on a libéré de l'espace sur le disque dur plus haut, y créer une partition Logical, ext4, et mettre `/home` comme point de montage

6. **Lancer l'installateur :** Cliquer sur l'icône sur le bureau et suivre les instructions à l'écran.
    + S'il n'était pas possible de désactiver le SecureBoot dans le BIOS/UEFI, cocher `Configure Secure Boot` à l'étape correspondante et choisir un mot de passe. Notez-le sur une feuille, il sera utile plus loin. N'utilisez pas de caractères sensibles à la disposition du clavier, vous devrez le rentre dans le BIOS qui ne supporte que la disposition QWERTY !
    + À l'étape du choix des partitions/disques, choisir "Autre chose". Les partitions devraient apparaître correctement si vous avez bien suivi le point précédent.  
    Pour l'installation du boot loader (en bas de l'écran), sélectionnez la partition `Windows Boot Manager` (e.g. /dev/sda1) si vous êtes en mode EFI, ou la racine du disque sur lequel vous avez créé la partition `/boot` (e.g. /dev/sda) si vous êtes en mode Legacy.

7. **Mot de passe utilisateur :** Lors du choix du mot de passe, ne **SURTOUT PAS** utiliser la touche CAPS LOCK pour l'enregistrement du mot de passe sur Ubuntu, son comportement semble parfois être bugué (elle ne fait pas la même chose que Shift gauche comme attendu). Utiliser la touche Shift à la place, ça évite de devoir reset le mot de passe ensuite ! (La touche CAPS LOCK fonctionnera correctement à l'avenir, seul le programme d'installation est bugué)

# D) Finalisation/Vérification

1. Terminer l’installation et redémarrer en retirant la clé USB quand c’est demandé. Normalement le Grub s’affiche, Linux et Windows devraient être affichés. Si le SecureBoot n'avait pas pu être désactivé, et qu'un mot de passe a été créé pendant l'installation *(voir au-dessus)*, un écran bleu apparaîtra au redémarrage. Vous avez alors 10 secondes pour sélectionner l'option `Enroll MOK`. (Si vous loupez cette fenêtre, lancez `sudo mokutil --disable-validation` depuis Ubuntu). Suivez les instructions à l'écran pour désactiver le SecureBoot grâce au mot de passe créé plus haut.
2. Choisir Windows et checker si l'heure est correcte, sinon la corriger maintenant. Puis redémarrer, choisir Linux et checker s’il boot correctement.
3. Checker : son, luminosité, ...
4. Démarrez “Additionnal drivers” pour installer des drivers supplémentaires (e.g. wifi, carte graphique). En cas de soucis avec les drivers graphiques, voir la section Troubleshooting.

Sources
=======

+ http://askubuntu.com/questions/221835/installing-ubuntu-on-a-pre-installed-windows-with-uefi
+ https://help.ubuntu.com/community/UEFI
+ http://askubuntu.com/questions/562982/ubuntu-14-04-single-boot-with-uefi-mode-enabled/563004#563004
+ https://launchpad.net/~danielrichter2007/+archive/ubuntu/grub-customizer
