# Installer les émulateurs sur Android TV

Ce tutoriel accompagne le [guide des émulateurs](README.md). Pour chaque projet du guide, il explique où télécharger l'appli officielle, quel fichier prendre, comment l'installer sur une Android TV ou une Google TV, et comment la préparer pour jouer à la manette Xbox Nano.

Les informations ont été vérifiées le **12 novembre 2026** sur les pages officielles de chaque projet : dépôt et page Releases, site du développeur, fiche Play Store ou F-Droid. Quand un point n'a pas pu être vérifié, le tutoriel le dit. Les versions changent vite : regardez toujours la page officielle avant d'installer.

> **Jeux et BIOS :** les émulateurs sont légaux. Utilisez uniquement des jeux et des BIOS copiés depuis vos propres consoles et disques. Pour l'arcade, cela veut dire des ROM extraites de vos propres cartes, ou distribuées gratuitement par leurs ayants droit. Ce tutoriel n'indique aucun site pour en télécharger.

## Sommaire

1. [Avant de commencer](#1-avant-de-commencer)
2. [Les façons d'installer une appli](#2-les-façons-dinstaller-une-appli)
3. [Choisir le bon fichier APK](#3-choisir-le-bon-fichier-apk)
4. [Tableau récapitulatif](#4-tableau-récapitulatif)
5. [Émulateur par émulateur](#5-émulateur-par-émulateur)
6. [À ne pas installer](#6-à-ne-pas-installer)
7. [Problèmes fréquents](#7-problèmes-fréquents)

---

## 1. Avant de commencer

### Connaître sa TV : version d'Android, 32 ou 64 bits

C'est ce qui décide quels émulateurs s'installent : beaucoup d'émulateurs récents n'existent qu'en 64 bits.

- **Version d'Android :** *Paramètres → Préférences de l'appareil → À propos → Version* sur Android TV, *Paramètres → Système → À propos* sur Google TV.
- **32 ou 64 bits :** les menus ne l'affichent pas, et le nom du processeur ne suffit pas. Une box peut avoir un processeur 64 bits et un Android 32 bits. Pour le savoir :
  - installez une appli d'informations système (par exemple CPU-Z) et regardez la liste des ABI prises en charge. Si elle ne contient que `armeabi-v7a` et `armeabi`, Android est en 32 bits ; si elle contient `arm64-v8a`, il est en 64 bits ;
  - depuis un PC avec ADB (voir [2.5](#25-adb-depuis-un-pc)) : `adb shell getprop ro.product.cpu.abilist` donne la même liste ;
  - l'appli [RetroSalon](https://github.com/maythayus/retrosalon) l'affiche à son premier lancement, sur l'écran « Votre TV ».

### Le cas de la Freebox Pop

- **Système :** Android TV 10, avec l'interface Android TV classique et le Play Store.
- **Matériel :** Amlogic S905X2 (4 cœurs Cortex-A53), GPU Mali-G31, 2 Go de RAM, 16 Go de stockage.
- **Android en 32 bits** malgré un processeur 64 bits. Free a expliqué que Google n'autorise pas un système 64 bits avec 2 Go de RAM ([ticket FS#37561](https://dev.freebox.fr/bugs/task/37561)) : ce n'est pas près de changer.
- **Ce que ça change :** prenez partout les APK `armeabi-v7a` ou universels. Les émulateurs qui n'existent qu'en 64 bits ne s'installent pas : Dolphin, Azahar, Eden, tous les émulateurs PS2, Wii U, PS3, Xbox et Windows, et MAME4droid Current.
- **Puissance :** confortable jusqu'à la PlayStation, puis la Dreamcast, les jeux PSP légers et les jeux N64 légers.

### À préparer

- **La manette :** appairez la Xbox Nano en Bluetooth (*Paramètres → Télécommandes et accessoires → Associer un accessoire*). Les étapes détaillées sont dans le [README](README.md#appairer-la-manette).
- **Une clé USB en FAT32**, le format reconnu partout. Elle sert à apporter les APK, les BIOS et les jeux, et soulage le stockage de la TV (16 Go seulement sur la Freebox Pop).
- **Un dossier par console** sur la clé, par exemple `jeux/psx`, `jeux/psp`, `jeux/n64`, et un dossier `bios`.

---

## 2. Les façons d'installer une appli

Essayez-les dans cet ordre. Une règle vaut pour toutes : **une seule source par appli**. Une appli installée depuis GitHub ne peut pas être mise à jour par le Play Store, ni l'inverse, car leurs signatures sont différentes. Pour changer de source, sauvegardez vos données, désinstallez, puis réinstallez.

### 2.1 Le Play Store de la TV

1. Sur l'accueil, ouvrez le **Play Store** (sur Google TV : onglet *Applis* → *Rechercher des applis*).
2. Cherchez l'émulateur par son nom, à la télécommande ou à la voix.
3. Choisissez **Installer**, puis **Ouvrir**.

Si l'appli n'apparaît pas, ce n'est pas forcément une erreur de recherche. Le Play Store de la TV ne montre que les applis que leur développeur a déclarées compatibles avec la TV, et que l'appareil peut faire tourner. Une appli publiée seulement en 64 bits n'est donc pas proposée sur une TV 32 bits. Passez aux méthodes suivantes.

### 2.2 Depuis play.google.com, sur un téléphone ou un PC

Pratique pour lancer l'installation sans taper à la télécommande.

1. Sur le téléphone ou le PC, ouvrez [play.google.com](https://play.google.com) avec **le même compte Google** que la TV.
2. Ouvrez la fiche de l'appli et choisissez **Installer** (ou *Installer sur d'autres appareils*).
3. Choisissez la TV dans la liste. L'installation démarre dès que la TV est allumée et connectée.

Cette méthode ne contourne pas le filtrage : si la TV n'apparaît pas dans la liste, l'appli n'est pas compatible avec elle d'après le Play Store.

### 2.3 Un APK avec l'appli Downloader

La méthode la plus simple sans PC, pour les applis publiées sur GitHub ou sur le site du développeur.

1. Dans le Play Store de la TV, installez **Downloader** (de AFTVnews).
2. Autorisez Downloader à installer des applis (voir [Autoriser l'installation d'APK](#autoriser-linstallation-dapk-sources-inconnues)). Le système peut aussi vous le proposer à la première installation.
3. Ouvrez Downloader et tapez l'adresse de la **page officielle** : la page Releases du projet ou l'adresse directe de l'APK. Vous pouvez naviguer sur la page avec le navigateur intégré.
4. À la fin du téléchargement, choisissez **Install**, puis **Installer** dans la fenêtre du système.
5. Revenez dans Downloader et supprimez l'APK (**Delete**) pour libérer de la place.

Taper une longue adresse à la télécommande est pénible. Pour plusieurs APK, la clé USB ou ADB vont plus vite.

### 2.4 Un APK depuis une clé USB

1. Sur le PC, téléchargez l'APK depuis la page officielle et copiez-le sur la clé USB (FAT32).
2. Branchez la clé sur la TV.
3. Installez un gestionnaire de fichiers depuis le Play Store de la TV. **X-plore File Manager** est prévu pour Android TV. *File Commander* ou *Gestionnaire de fichiers+* peuvent aussi convenir, s'ils apparaissent sur votre TV.
4. Autorisez ce gestionnaire à installer des applis.
5. Dans le gestionnaire, ouvrez la clé, sélectionnez l'APK et choisissez **Installer**.

Si la clé n'est pas reconnue, essayez une clé de 32 Go au plus, en FAT32, ou un autre port USB.

### 2.5 ADB depuis un PC

Le plus rapide pour installer plusieurs APK, et le seul moyen de voir le vrai message d'erreur d'une installation ratée.

1. **Sur le PC :** installez les [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) de Google.
2. **Sur la TV, activez les options pour les développeurs :**
   - Android TV (dont la Freebox Pop) : *Paramètres → Préférences de l'appareil → À propos*, puis appuyez 7 fois sur **Build** jusqu'au message « Vous êtes désormais développeur ».
   - Google TV : *Paramètres → Système → À propos*, puis 7 appuis sur **Build de l'OS Android TV**.
3. **Activez le débogage :** dans *Paramètres → Préférences de l'appareil → Options pour les développeurs* (Google TV : *Paramètres → Système → Options pour les développeurs*), activez **Débogage USB**. Sur beaucoup de box, il suffit aussi pour une connexion par le réseau.
4. **Notez l'adresse IP de la TV :** *Paramètres → Réseau et Internet*, sur le réseau connecté.
5. **Connectez-vous** depuis le PC, puis acceptez la fenêtre « Autoriser le débogage USB ? » sur la TV, en cochant *Toujours autoriser depuis cet ordinateur* :

   ```bash
   adb connect 192.168.1.50:5555
   adb devices
   ```

   Remplacez `192.168.1.50` par l'adresse de votre TV. `adb devices` doit afficher la TV avec l'état `device`.
6. **Installez :**

   ```bash
   adb install -r RetroArch_ra32.apk
   ```

   Pour installer tous les APK d'un dossier, sous PowerShell :

   ```powershell
   Get-ChildItem *.apk | ForEach-Object { adb install -r $_.FullName }
   ```
7. **Quand vous avez fini :** désactivez **Débogage USB** dans les options pour les développeurs, sur toutes les TV, Freebox Pop comprise. Tant qu'il reste actif, n'importe quel appareil de votre réseau peut demander à se connecter à la TV.

Sur les Google TV récentes (Android TV 13 ou plus), on peut aussi utiliser *Débogage sans fil → Associer l'appareil avec un code d'association*, puis `adb pair` avec l'adresse et le code affichés. Ce mode n'existe pas sur la Freebox Pop.

### Autoriser l'installation d'APK (sources inconnues)

Depuis Android 8, l'autorisation se donne **appli par appli** : à Downloader, au gestionnaire de fichiers ou à Obtainium, pas au système entier.

- **Android TV 8 à 11, dont la Freebox Pop :** *Paramètres → Applications → Sécurité et restrictions → Sources inconnues*, puis activez l'appli. Sur certaines box, ce menu est dans *Préférences de l'appareil*.
- **Android TV 12 et plus, Google TV :** *Paramètres → Applis → Sécurité et restrictions → Sources inconnues*. Sur Google TV, ce menu n'apparaît parfois qu'une fois les options pour les développeurs activées.
- **Plus simple :** lancez l'installation. Si le système affiche « votre téléviseur n'est pas autorisé à installer des applis inconnues provenant de cette source », son bouton **Paramètres** mène directement au bon réglage.

Play Protect peut afficher un avertissement pour une appli qui ne vient pas du Play Store. N'installez quand même que si l'APK vient de la page officielle du projet.

**Une fois vos APK installés**, retirez l'autorisation à Downloader et au gestionnaire de fichiers, dans le même menu *Sources inconnues*. Gardez-la seulement pour Obtainium, qui en a besoin pour les mises à jour.

### Ouvrir une appli qui n'a pas d'icône sur l'accueil

Une appli qui n'est pas prévue pour la TV s'installe, mais n'apparaît pas sur l'accueil. Pour l'ouvrir :

- *Paramètres → Applications → Afficher toutes les applis*, sélectionnez l'appli, puis **Ouvrir** ;
- ou le bouton **Ouvrir** juste après l'installation (Downloader, gestionnaire de fichiers) ;
- ou un lanceur de jeux comme Daijishō ou ES-DE, qui ouvre l'émulateur pour vous ;
- ou, depuis un PC : `adb shell monkey -p nom.du.paquet -c android.intent.category.LAUNCHER 1`.

### Garder les APK à jour : Obtainium

Les applis installées depuis GitHub ne se mettent pas à jour toutes seules. [Obtainium](https://github.com/ImranR98/Obtainium/releases) surveille les pages Releases officielles et propose les mises à jour. Il est prévu pour la TV : il a son icône sur l'accueil et se pilote à la télécommande.

1. Installez Obtainium avec Downloader, la clé USB ou ADB. Sur une TV 32 bits, prenez `app-armeabi-v7a-release.apk`.
2. Autorisez-le à installer des applis.
3. **Add App**, tapez l'adresse du dépôt officiel (par exemple `https://github.com/rafaelvcaetano/melonDS-android`), puis réglez le filtre pour qu'il prenne le bon fichier (`armeabi-v7a` ou universel).

F-Droid existe aussi en APK sur [f-droid.org](https://f-droid.org), mais son interface reste pensée pour le tactile.

---

## 3. Choisir le bon fichier APK

Sur une page Releases, lisez le nom des fichiers :

| Dans le nom du fichier | Pour quelle TV |
|---|---|
| `universal`, ou rien (`app-release.apk`) | Toutes : il contient tout, il est juste plus lourd. |
| `armeabi-v7a`, `arm32`, `armv7`, `ra32` | ARM **32 bits** : la Freebox Pop et les TV 32 bits. |
| `arm64-v8a`, `arm64`, `aarch64` | ARM **64 bits** seulement. Sur une TV 32 bits : « Application non installée ». |
| `x86_64`, `x86`, `chromeos` | PC, Chromebook ou émulateur Android. Jamais pour une TV ARM. |
| `.aab`, `.apks`, `.xapk`, `.apkm` | Ce ne sont pas des APK installables tels quels. |

Si une release ne propose que `arm64-v8a`, l'émulateur n'existe pas en 32 bits : il ne tournera pas sur la Freebox Pop.

**Reconnaître un faux APK :**

- il ne vient pas de la page officielle (lien de la fiche du guide, page Releases du projet, F-Droid ou Play Store) ;
- son nom de paquet diffère de l'officiel, ou sa taille est anormale (quelques Mo pour un émulateur qui en pèse des dizaines) ;
- il promet une version « Pro » ou « Gold » débloquée gratuitement ;
- il demande des permissions sans rapport : SMS, contacts, ou accessibilité sans raison expliquée par l'appli officielle ;
- la mise à jour d'une version officielle échoue avec une erreur de signature.

---

## 4. Tableau récapitulatif

**TV 32 bits** : *oui* = vérifié ; *à essayer* = non vérifié, testez la version gratuite ou la fiche Play Store depuis la TV ; *non* = n'existe qu'en 64 bits ou trop lourd. **Icône TV** : l'appli apparaît sur l'accueil Android TV.

| Émulateur | Consoles | Où l'installer | TV 32 bits (Freebox Pop) | Icône TV |
|---|---|---|---|---|
| [RetroArch](#retroarch) | Multi-consoles | retroarch.com, F-Droid, Play Store | **oui** : `RetroArch_ra32.apk` | oui |
| [Lemuroid](#lemuroid) | Multi-consoles | Play Store, GitHub | **oui** | oui |
| [Pizza Boy A / C](#pizza-boy-a--pizza-boy-c) | GBA / GB, GBC | Play Store | peu probable (Android 12L demandé) | non vérifié |
| [John GBA / GBAC](#john-gba--john-gbac) | GBA / GB, GBC | Play Store | à essayer | non vérifié |
| [mGBA](#finalburn-neo-mgba-et-swanstation-cœurs) | GBA, GB, GBC | cœur RetroArch | **oui** | — |
| [MAME4droid](#mame4droid) | Arcade, Neo Geo | Play Store, GitHub | **non** (Current) · à essayer (0.139u1) | non vérifié |
| [FinalBurn Neo](#finalburn-neo-mgba-et-swanstation-cœurs) | Arcade, Neo Geo | cœur RetroArch / Lemuroid | **oui** | — |
| [ES-DE](#es-de) | Lanceur | Patreon (payant) | non vérifié | non vérifié |
| [Daijishō](#daijishō) | Lanceur | Play Store, GitHub | **oui** | oui |
| [Beacon](#beacon-game-launcher) | Lanceur | Play Store (payant) | à essayer | non vérifié |
| [DuckStation](#duckstation) | PS1 | Play Store, bêta sur duckstation.org | **oui** (version Play, si la TV la propose) | non vérifié |
| [SwanStation](#finalburn-neo-mgba-et-swanstation-cœurs) | PS1 | cœur RetroArch | **oui** | — |
| [ePSXe](#epsxe) | PS1 | Play Store (payant) | **oui** | annoncée |
| [PPSSPP](#ppsspp) | PSP | Play Store, ppsspp.org, F-Droid | **oui** | oui |
| [NetherSX2](#nethersx2) | PS2 | GitHub (non officiel, voir sa fiche) | **non** | non vérifié |
| [ARMSX2](#armsx2) | PS2 | GitHub, Play Store | **non** | non |
| [Vita3K](#vita3k) | PS Vita | GitHub | **non** | non vérifié |
| [aPS3e](#aps3e) | PS3 | Play Store, GitHub | **non** | non |
| [M64Plus FZ](#m64plus-fz) | Nintendo 64 | Play Store | à essayer (prévu en 32 bits) | oui |
| [melonDS](#melonds) | DS, DSi | GitHub (32 bits), Play Store (64 bits) | **oui**, avec l'APK GitHub | non |
| [Dolphin](#dolphin) | GameCube, Wii | Play Store, dolphin-emu.org | **non** | oui |
| [Azahar](#azahar) | 3DS | GitHub, Play Store | **non** | oui |
| [Mandarine-Neo, Citra MMJ](#mandarine-neo-et-citra-mmj) | 3DS | GitHub | non en pratique | non vérifié |
| [Cemu](#cemu) | Wii U | GitHub | **non** | non |
| [Eden](#eden) | Switch | Forgejo officiel | **non** | oui |
| [Citron Neo](#citron-neo) | Switch | GitHub | **non** | non vérifié |
| [Yaba Sanshiro 2](#yaba-sanshiro-2) | Saturn | Play Store | à essayer | non vérifié |
| [Flycast](#flycast) | Dreamcast, NAOMI | Play Store, GitHub | **oui** | oui |
| [Redream](#redream) | Dreamcast | Play Store | à essayer | non vérifié |
| [X1 BOX](#x1-box) | Xbox | GitHub (gratuit), Play Store (payant) | **non** | non vérifié |
| [hakuX](#hakux) | Xbox | GitHub | **non** | non vérifié |
| [aX360e](#ax360e) | Xbox 360 | Play Store | **non** | non vérifié |
| [Winlator, Winlator Ludashi](#winlator-et-winlator-ludashi) | Jeux Windows | GitHub | **non** | non vérifié |
| [GameHub](#gamehub) | Jeux Windows, cloud | Play Store | non en pratique | non vérifié |
| [Magic DOSBox](#magic-dosbox) | MS-DOS | Play Store | à essayer | non vérifié |
| [Xbox Cloud Gaming](#xbox-cloud-gaming) | Streaming | xbox.com | pas d'appli officielle | — |

**Pour une Freebox Pop, la sélection conseillée :** RetroArch 32 bits (ou Lemuroid), DuckStation ou ePSXe, PPSSPP, M64Plus FZ, melonDS (APK GitHub), Flycast ou Redream, et Daijishō pour tout lancer depuis un seul écran.

---

## 5. Émulateur par émulateur

Pour chaque émulateur : où l'installer, comment le préparer, et ce qu'il faut savoir. Les noms de menus sont ceux de l'appli, en anglais quand elle n'est pas traduite.

### Rétro et multi-consoles

#### RetroArch

Un seul programme pour la plupart des consoles, grâce à des « cœurs » à télécharger. Gratuit et libre.

**Installer**

- **Sur la Freebox Pop et les TV 32 bits :** `RetroArch_ra32.apk`, depuis [retroarch.com](https://www.retroarch.com/?page=platforms) (rubrique Android). C'est la seule version 32 bits avec le téléchargeur de cœurs complet. Installez-le avec Downloader, la clé USB ou ADB.
- **Sur une TV 64 bits :** `RetroArch_aarch64.apk` ou `RetroArch.apk` (universel) sur le même site, ou la version [F-Droid](https://f-droid.org/packages/com.retroarch/).
- **Play Store :** « RetroArch » (32 et 64 bits) et « RetroArch Plus » (64 bits seulement, Android 8 minimum). Ces deux versions n'ont **pas de téléchargeur de cœurs** : elles contiennent un nombre limité de cœurs. Préférez l'APK du site.

**Préparer**

Les menus ci-dessous sont en anglais, la langue de RetroArch à l'installation. Faites tous les réglages avant de passer l'interface en français (dernière étape).

1. Au premier lancement, acceptez l'accès au stockage. La manette Xbox est reconnue toute seule : un message s'affiche en bas de l'écran.
2. Téléchargez les cœurs : *Main Menu → Online Updater → Core Downloader*. Pour une Freebox Pop :

   | Console | Cœur |
   |---|---|
   | NES | Mesen ou FCEUmm |
   | Super Nintendo | Snes9x |
   | Game Boy, Game Boy Color | Gambatte |
   | Game Boy Advance | mGBA (gpSP, plus léger, en secours) |
   | Master System, Mega Drive, Game Gear, Mega-CD | Genesis Plus GX |
   | PC Engine | Beetle PCE Fast |
   | Arcade, Neo Geo | FinalBurn Neo |
   | PlayStation | SwanStation |
   | Atari 2600 | Stella |
   | Dreamcast | Flycast |
   | MS-DOS | DOSBox Pure |

   Pour la Nintendo 64, le cœur Mupen64Plus-Next existe aussi en 32 bits, mais il est lourd pour une petite box : M64Plus FZ est souvent plus adapté.
3. Toujours dans *Online Updater*, lancez **Update Core Info Files** et **Update Assets**.
4. Copiez vos BIOS dans le dossier *system* : son emplacement est dans *Settings → Directory → System/BIOS*. *Main Menu → Information → Core Information* liste les fichiers attendus par un cœur et dit s'ils sont trouvés.
5. Ajoutez vos jeux : *Import Content → Scan Directory*, puis choisissez le dossier. Une liste par console apparaît dans le menu.
6. Réglez une combinaison de touches pour ouvrir le menu en jeu : *Settings → Input → Hotkeys → Menu Toggle Controller Combo* (par exemple Start + Select).
7. Pour finir, passez en français si vous voulez : *Settings → User Interface → Language*.

**Bon à savoir :** les trois APK du site (`ra32`, `aarch64`, universel) sont trois applis distinctes qui peuvent cohabiter. RetroArch a son icône sur l'accueil TV (vérifié dans son manifeste). Les shaders lourds ralentissent sur les GPU Mali des box.

#### Lemuroid

Le plus simple sur TV : interface dédiée, sans pub, manette reconnue sans réglage. Gratuit et libre.

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=com.swordfish.lemuroid), ou `lemuroid-app-free-dynamic-release.apk` sur la [page Releases](https://github.com/Swordfish90/Lemuroid/releases). L'APK GitHub 1.17.0 contient bien le 32 bits (vérifié) et demande Android 6.0 au minimum.

**Préparer**

1. Au premier lancement, choisissez le dossier de jeux et autorisez l'accès. Lemuroid range les jeux par console.
2. Les cœurs se téléchargent tout seuls au premier jeu de chaque console.
3. Arcade : mettez vos ROM au format FinalBurn Neo (`.zip`) dans le dossier de jeux, avec `neogeo.zip` pour la Neo Geo.
4. BIOS (facultatifs pour la PS1, nécessaires pour le Mega-CD) : dans le même dossier que les jeux.

**Bon à savoir :** ne mélangez pas l'APK GitHub et la version Play Store.

#### Pizza Boy A / Pizza Boy C

Émulateurs très précis : Pizza Boy A pour la GBA, Pizza Boy C pour la Game Boy et la Game Boy Color. Disponibles sur le Play Store uniquement.

**Installer :** essayez d'abord les versions gratuites, [Pizza Boy A Basic](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboygba) et [Pizza Boy C Basic](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboy). Les versions Pro coûtent 5,99 $ chacune (prix relevé sur le Play Store américain). Le guide indique Android 12L minimum (non revérifié) : si c'est exact, Pizza Boy ne s'installe pas sur la Freebox Pop, en Android 10. Prenez alors mGBA dans RetroArch, ou Lemuroid.

**Préparer :** choisissez le dossier des jeux, puis vérifiez les touches de la manette dans les réglages de contrôle. L'interface est pensée pour le tactile : un lanceur comme ES-DE ou Daijishō aide sur TV.

#### John GBA / John GBAC

**Installer :** [John GBA](https://play.google.com/store/apps/details?id=com.johnemulators.johngba) (GBA, 2,99 $, Android 6.0 minimum) ou John GBAC (GB, GBC et GBA), sur le Play Store. Testez avec [John GBA Lite](https://play.google.com/store/apps/details?id=com.johnemulators.johngbalite), gratuite avec pub. Il n'y a plus de version Lite de John GBAC.

**Préparer :** autorisez l'accès au dossier des jeux, puis assignez chaque bouton de la manette dans *Key settings* : l'assignation est manuelle.

### Arcade

#### MAME4droid

**Installer**

- **MAME4droid Current** ([Play Store](https://play.google.com/store/apps/details?id=com.seleuco.mame4d2024) ou [GitHub](https://github.com/seleuco/MAME4droid-Current/releases)) : la version à jour, MAME 0.289. **64 bits seulement et Android 10 minimum** (vérifié dans son code) : elle ne s'installe pas sur la Freebox Pop.
- **MAME4droid 0.139u1** ([Play Store](https://play.google.com/store/apps/details?id=com.seleuco.mame4droid)) : l'ancienne version pour petites box, conçue à l'époque des téléphones 32 bits. Sa compatibilité avec la Freebox Pop n'a pas été vérifiée : essayez la fiche depuis le Play Store de la TV. Elle n'est plus mise à jour depuis 2023 et ne lit que les jeux au format MAME 0.139.

**Préparer**

- **MAME4droid 0.139u1 :** copiez vos ROM au format MAME 0.139 (`.zip`) dans le dossier `MAME4droid/roms` du stockage interne de la TV.
- **MAME4droid Current :** mettez vos ROM au format MAME 0.289 dans un dossier. Au premier lancement, choisissez **External storage**, puis le dossier, puis *Use this folder* et *Allow*. Pour changer plus tard : *Options → Settings → General → Change ROMs path*.
- Dans les deux cas, les fichiers système (comme `neogeo.zip`) vont dans le même dossier que les jeux.

**Bon à savoir :** les ROM doivent correspondre exactement à la version de MAME (0.289 pour Current, 0.139 pour 0.139u1), sinon des jeux manquent ou ne démarrent pas. Sur une petite box, FinalBurn Neo dans RetroArch ou Lemuroid est souvent plus simple.

#### FinalBurn Neo, mGBA et SwanStation (cœurs)

Ce ne sont pas des applis : ce sont des cœurs qui s'utilisent dans RetroArch ou Lemuroid. N'installez aucune appli « mGBA » ou « FinalBurn » du Play Store : il n'en existe pas d'officielle.

- **Dans RetroArch :** *Online Updater → Core Downloader*, puis « Arcade (FinalBurn Neo) », « Nintendo - Game Boy Advance (mGBA) » ou « Sony - PlayStation (SwanStation) ». Les trois existent en 32 bits (vérifié sur le serveur officiel de libretro).
- **Dans Lemuroid :** FinalBurn Neo se télécharge tout seul au premier jeu d'arcade. Pour la GBA et la PlayStation, Lemuroid utilise ses propres cœurs, qui ne sont pas forcément mGBA et SwanStation : rien à configurer.
- **FinalBurn Neo :** utilisez vos ROM au format FinalBurn Neo, avec `neogeo.zip` à côté des jeux ou dans le dossier *system*.
- **mGBA :** `gba_bios.bin` est facultatif, dans le dossier *system*.
- **SwanStation :** un BIOS PS1 est **obligatoire**, dans le dossier *system*. Noms attendus : `scph5500.bin` (Japon), `scph5501.bin` (États-Unis) ou `scph5502.bin` (Europe).

### Lanceurs : une seule interface pour tous les émulateurs

Un lanceur n'émule rien : il affiche tous vos jeux et ouvre le bon émulateur, qui doit être installé à part. C'est aussi un bon moyen d'ouvrir les émulateurs qui n'ont pas d'icône sur l'accueil TV.

#### ES-DE

**Installer :** la version Android est payante et s'achète sur le [Patreon officiel](https://www.patreon.com/es_de), via [es-de.org](https://es-de.org/). Elle est aussi vendue sur le Samsung Galaxy Store et Huawei AppGallery. Elle n'est **pas** sur le Play Store, et le développeur demande de ne pas partager l'APK. Sa compatibilité 32 bits n'est pas documentée : vérifiez avant d'acheter si votre TV est en 32 bits.

**Préparer**

1. L'assistant demande l'accès au stockage, le dossier de données, puis le dossier des jeux (`ROMs`).
2. Acceptez la création d'un sous-dossier par console (`ROMs/psx`, `ROMs/gba`…) et rangez-y vos jeux.
3. ES-DE trouve tout seul les émulateurs installés, y compris `RetroArch_ra32`. Choisissez l'émulateur par console dans les options.
4. Pour MAME4droid Current, réglez son dossier de jeux sur la racine `ROMs`, pas sur `ROMs/arcade` (consigne d'ES-DE).

**Bon à savoir :** ES-DE déconseille RetroArch du Play Store, avec lequel des lancements échouent. Prenez l'APK de retroarch.com.

#### Daijishō

Gratuit, se pilote à la manette.

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=com.magneticchen.daijishou) (version 1.8.1), ou la [page Releases](https://github.com/TapiocaFox/Daijishou/releases), dont les numéros de version diffèrent de ceux du Play Store. L'APK GitHub 1.5.0 a été ouvert et vérifié : il ne contient pas de code natif, donc s'installe en 32 comme en 64 bits ; il demande Android 8.0 et a une icône sur l'accueil TV. La version Play Store n'a pas été ouverte.

**Préparer**

1. Ajoutez une plateforme par console. Daijishō télécharge un modèle qui liste les émulateurs compatibles.
2. Pour chaque plateforme, indiquez le dossier des jeux, puis lancez la synchronisation.
3. Choisissez l'émulateur par défaut (par exemple RetroArch avec un cœur donné, ou PPSSPP).

**Bon à savoir :** Daijishō peut demander l'accès à l'accessibilité. Il ne sert qu'à un verrouillage d'écran facultatif : refusez-le si vous n'utilisez pas cette fonction.

#### Beacon Game Launcher

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=com.radikal.gamelauncher), 2,99 $ (prix relevé sur le Play Store américain), achat unique. Vérifiez que la fiche apparaît dans le Play Store de votre TV avant d'acheter.

**Préparer :** ajoutez vos consoles, puis indiquez pour chacune le dossier des jeux et l'émulateur à lancer.

### PlayStation

#### DuckStation

PlayStation 1, très fidèle. Gratuit, mais ce n'est plus un logiciel libre.

**Installer**

- [Play Store](https://play.google.com/store/apps/details?id=com.github.stenzek.duckstation) : la version stable, compatible 32 bits (armv7) d'après le README officiel. Elle n'est peut-être pas proposée dans le Play Store de la TV, ni depuis play.google.com, qui applique le même filtrage. Dans ce cas, essayez la bêta ci-dessous, ou prenez ePSXe, ou SwanStation dans RetroArch.
- **Bêta officielle** sur [downloads.duckstation.org/android-testing](https://downloads.duckstation.org/android-testing/) : une appli réécrite, avec un mode « Big Picture » prévu pour la TV, Android 7 minimum. Elle s'installe par-dessus la version Play Store, mais ne reprend pas les réglages : exportez-les d'abord. Ses ABI ne sont pas vérifiées. Ne la partagez pas, partagez le lien de la page.

**Préparer**

1. Copiez votre BIOS PS1 (`scph1001.bin`, `scph5501.bin`, `scph5502.bin`…) sur la clé USB.
2. Au premier lancement, l'assistant demande le dossier du BIOS, puis celui des jeux (`.cue`/`.bin`, `.chd`, `.pbp`).
3. Vérifiez les touches de la manette dans les réglages *Controller*.

#### ePSXe

PlayStation 1, léger et éprouvé. Tourne même sur les vieilles box.

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=com.epsxe.ePSXe) uniquement, 3,59 €, Android 5.0 minimum. Le site officiel annonce le support d'Android TV et des processeurs ARMv7 (32 bits). Tout APK « gratuit » trouvé ailleurs est une copie.

**Préparer**

1. Au premier lancement, choisissez le dossier de base d'ePSXe (ou accordez l'accès aux fichiers).
2. Copiez votre BIOS (`SCPH1001.BIN` ou `SCPH7502.BIN`) dans son sous-dossier `bios`. Un BIOS intégré existe, mais il est moins compatible.
3. Dans les préférences, réglez l'entrée sur la manette et vérifiez les touches.
4. **Run Game** liste les jeux trouvés (`.bin`/`.cue`, `.img`, `.iso`).

#### PPSSPP

PSP. Gratuit et libre, entièrement pilotable à la manette, avec une icône sur l'accueil TV.

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=org.ppsspp.ppsspp), ou `ppsspp.apk` sur [ppsspp.org](https://www.ppsspp.org/download/). L'APK contient le 32 et le 64 bits. Android 5.0 minimum. PPSSPP Gold (4,59 €) est une version de soutien, avec les mêmes fonctions. La version F-Droid est en retard (1.19.3). L'APK du site ne se met pas à jour tout seul.

**Préparer**

1. Copiez vos jeux PSP (`.iso`, `.cso`, `.chd`) sur la clé USB.
2. Dans l'onglet *Games*, choisissez **Browse…** (« Parcourir ») et sélectionnez le dossier, puis épinglez-le avec **Pin**.
3. Ajustez les touches si besoin : *Settings → Controls → Control mapping*.

Aucun BIOS n'est nécessaire.

#### NetherSX2

PlayStation 2. **64 bits seulement** : ne s'installe pas sur la Freebox Pop.

**À savoir avant tout :** NetherSX2 n'est pas un émulateur à part entière. C'est l'appli fermée AetherSX2, abandonnée par son auteur, modifiée et re-signée par un tiers : une zone grise juridique, et Play Protect peut afficher un avertissement. **Ce tutoriel recommande plutôt [ARMSX2](#armsx2)**, libre, publié par ses développeurs sur GitHub et sur le Play Store.

**Si vous l'utilisez quand même :** prenez-le uniquement sur la [page Releases du projet](https://github.com/Trixarian/NetherSX2-patch/releases), qui fournit un APK prêt à installer. Ignorez les anciens tutoriels qui demandent de patcher un APK AetherSX2 trouvé sur un miroir. Si AetherSX2 est installé, exportez vos données (*Transfer Data → Export*) puis désinstallez-le d'abord. La fiche « NetherSX2 » du Play Store n'est pas de cet auteur.

#### ARMSX2

PlayStation 2, libre. **64 bits seulement**.

**Installer :** sur une box 64 bits puissante (6 Go de RAM et Vulkan conseillés), `ARMSX2-…-legacy-armv8.0-sdk26.apk` (Android 8 minimum) sur la [page Releases](https://github.com/ARMSX2/ARMSX2/releases), ou la fiche [Play Store](https://play.google.com/store/apps/details?id=come.nanodata.armsx2). Les deux sont des applis distinctes.

**Préparer :** indiquez le BIOS PS2 et le dossier des jeux (`.iso`, `.chd`). Pas d'icône sur l'accueil TV : ouvrez-la depuis les paramètres ou un lanceur.

#### Vita3K

PS Vita, expérimental. **64 bits seulement**, et trop lourd pour une box TV.

**Installer :** `android-latest.apk` dans la release [continuous](https://github.com/Vita3K/Vita3K/releases/tag/continuous) du dépôt principal. Les releases numérotées sont anciennes (2024).

**Préparer :** depuis le menu *Install Firmware*, installez le firmware `PSVUPDAT.PUP`, téléchargé sur le [site officiel de Sony](https://www.playstation.com/en-us/support/hardware/psvita/system-software/), puis le paquet de polices du firmware. Prenez ce dernier uniquement à l'adresse donnée par le [guide officiel de Vita3K](https://vita3k.org/quickstart.html) ou sur un serveur de Sony, jamais sur un site tiers.

#### aPS3e

PlayStation 3. **64 bits seulement**, Android 9 et Vulkan obligatoires : pour un téléphone haut de gamme, pas pour une box TV.

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=aenu.aps3e) (gratuit, sans pub), version Premium à 5,49 € (identique sauf l'icône), ou la [page Releases](https://github.com/aenu1/aps3e/releases).

**Préparer :** *Install Firmware*, puis choisissez `PS3UPDAT.PUP`, le fichier de mise à jour système publié sur le [site officiel de Sony](https://www.playstation.com/en-us/support/hardware/ps3/system-software/). Ajoutez ensuite vos jeux.

### Nintendo

#### M64Plus FZ

Nintendo 64, avec une icône sur l'accueil TV.

**Installer :** [M64Plus FZ](https://play.google.com/store/apps/details?id=org.mupen64plusae.v3.fzurita) (gratuit avec pub) ou [M64Plus FZ Pro](https://play.google.com/store/apps/details?id=org.mupen64plusae.v3.fzurita.pro) (3,99 $), sur le Play Store. Le code est prévu pour le 32 bits, mais l'installation sur Freebox Pop n'a pas été vérifiée. N'utilisez pas les releases GitHub, qui datent de plus de dix ans. Les deux versions sont des applis distinctes : leurs sauvegardes ne sont pas partagées.

**Préparer**

1. Au premier lancement, acceptez l'accès au stockage et choisissez le dossier des jeux (`.z64`, `.n64`, `.v64`, `.zip`).
2. Si la manette n'est pas reconnue : *Settings → Input → Controller profiles*, créez un profil et assignez-le au joueur 1.
3. En cas de bugs graphiques, essayez un autre plugin vidéo (GLideN64 ou Rice). Sur une petite box, gardez la résolution la plus basse et les jeux légers.

Aucun BIOS n'est nécessaire.

#### melonDS

Nintendo DS et DSi. Gratuit et libre.

**Installer**

- **Sur la Freebox Pop et les TV 32 bits :** `app-gitHub-prod-release.apk` sur la [page Releases](https://github.com/rafaelvcaetano/melonDS-android/releases/latest). C'est la seule version qui contient le 32 bits (vérifié). Android 7.0 minimum.
- La version [Play Store](https://play.google.com/store/apps/details?id=me.magnum.melonds) est en 64 bits seulement.
- Les deux versions ont le même nom de paquet mais pas la même signature : désinstallez l'une avant d'installer l'autre.

**Préparer**

1. melonDS n'a pas d'icône sur l'accueil TV : ouvrez-le depuis *Paramètres → Applications*, ou depuis un lanceur.
2. Indiquez le dossier des jeux (`.nds`).
3. Assignez les touches à la manette dans *Settings → Input mapping*, dont une touche pour passer d'un écran à l'autre.
4. Choisissez une disposition des deux écrans adaptée à la TV : côte à côte, ou un grand écran.
5. BIOS facultatifs pour la DS (`bios7.bin`, `bios9.bin`, `firmware.bin`) : sans eux, melonDS utilise ses BIOS libres intégrés. La DSi demande obligatoirement `bios7i.bin`, `bios9i.bin`, le firmware et `nand.bin` de votre propre DSi.

#### Dolphin

GameCube et Wii. **64 bits seulement** : ne s'installe pas sur la Freebox Pop. Une Nvidia Shield ou une box 64 bits puissante est nécessaire.

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=org.dolphinemu.dolphinemu), qui ne cite que la Shield parmi les TV compatibles, ou `dolphin-2609b.apk` sur [dolphin-emu.org](https://dolphin-emu.org/download/). Android 7.0 minimum.

**Préparer**

1. Ajoutez le dossier des jeux (`.iso`, `.rvz`, `.gcz`, `.wbfs`).
2. Configurez la manette dans *GameCube Input* ou *Wii Input* : choisissez *Standard Controller*, puis votre manette.
3. Sur une box modeste, gardez la résolution interne native (1x) et le rendu Vulkan.

Aucun BIOS n'est nécessaire.

#### Azahar

Nintendo 3DS, successeur officiel de Citra. **64 bits seulement**, Android 10 minimum, et un processeur Snapdragon récent en pratique.

**Installer :** `azahar-android-vanilla-….apk` sur la [page Releases](https://github.com/azahar-emu/azahar/releases/latest), ou la fiche [Play Store](https://play.google.com/store/apps/details?id=io.github.lime3ds.android), qui porte encore le nom de paquet de Lime3DS. Ce sont deux applis distinctes qui ne partagent pas leurs données. Méfiez-vous des faux « Azahar » sur les sites d'APK.

**Préparer :** suivez l'assistant (permissions, dossier utilisateur, dossier des jeux), puis assignez la manette dans *Settings → Controls*.

#### Mandarine-Neo et Citra MMJ

Deux autres émulateurs 3DS, publiés sur GitHub ([Mandarine-Neo](https://github.com/ptyfyre/mandarine-neo/releases), [Citra MMJ](https://github.com/weihuoya/citra/releases)). Leur compatibilité 32 bits n'est pas vérifiée, et une box TV est de toute façon trop faible pour la 3DS. Préférez Azahar sur un appareil puissant. Pour Citra MMJ, évitez la variante « Antutu », qui se fait passer pour une autre appli.

#### Cemu

Wii U, portage communautaire de SSimco. **64 bits seulement**, Android 11 et Vulkan obligatoires.

**Installer :** `Cemu-….apk` sur la [page Releases](https://github.com/SSimco/Cemu/releases/latest). Toute appli « Cemu » vendue sur un store est une arnaque.

**Préparer :** ajoutez le dossier des jeux, puis fournissez un fichier `keys.txt` avec les clés de votre propre console si les jeux sont chiffrés.

#### Eden

Nintendo Switch. **64 bits seulement**, et un Snapdragon récent en pratique : pas pour une box TV.

**Installer :** sur le [Forgejo officiel](https://git.eden-emu.dev/eden-emu/eden/releases), prenez `Eden-Android-…-standard.apk` (Android 13 minimum) ou `-legacy` (Android 10 à 12, ou puce non prise en charge). Évitez `-optimized`, qui prend le nom de paquet de Genshin Impact, et `-chromeos`, fait pour les processeurs x86. Eden n'est pas sur le Play Store.

**Préparer :** l'assistant demande `prod.keys` puis le firmware, tous deux tirés de votre propre console. Ajoutez ensuite le dossier des jeux (`.nsp`, `.xci`).

#### Citron Neo

Nintendo Switch, Android 13 minimum. **64 bits seulement**.

**Installer :** `app-mainline-release.apk` dans la release *nightly-android* de [citron-neo/CI](https://github.com/citron-neo/CI/releases). Le site officiel lui-même juge l'avenir du support Android incertain : préférez Eden.

### Sega

#### Flycast

Dreamcast, NAOMI et Atomiswave. Gratuit et libre, avec une icône sur l'accueil TV.

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=com.flycast.emulator), ou `flycast-2.7.apk` sur la [page Releases](https://github.com/flyinghead/flycast/releases). L'APK GitHub contient le 32 et le 64 bits (vérifié). Android 5.0 minimum. Ne mélangez pas les deux sources.

**Préparer**

1. Dans les réglages, ajoutez le dossier des jeux (`.gdi`, `.cue`, `.chd`, `.cdi`).
2. BIOS facultatifs : `dc_boot.bin` et `dc_flash.bin`, dans le sous-dossier `data` du dossier de Flycast. Sans eux, Flycast utilise son BIOS intégré.
3. Dans *Settings → Controls*, vérifiez que la manette est sur le port A.

#### Redream

Dreamcast, très léger : idéal sur les petites box.

**Installer :** [Play Store](https://play.google.com/store/apps/details?id=io.recompiled.redream) uniquement, gratuit. L'option Premium (6 $, achat unique dans l'appli) débloque le rendu en haute définition et plusieurs sauvegardes instantanées.

**Préparer :** décompressez vos jeux, car les `.zip` et `.7z` ne sont pas lus (formats acceptés : `.gdi`, `.cdi`, `.chd`), puis ajoutez le dossier dans la bibliothèque. Le BIOS est facultatif.

#### Yaba Sanshiro 2

Saturn.

**Installer :** [Yaba Sanshiro 2](https://play.google.com/store/apps/details?id=org.devmiyax.yabasanshioro2), gratuit avec pub mais **limité à 3 jeux**, ou [YabaSanshiro 2 Pro](https://play.google.com/store/apps/details?id=org.devmiyax.yabasanshioro2.pro) (4,99 $), sur le Play Store. Testez la version gratuite avant d'acheter.

**Préparer :** indiquez le dossier des jeux (`.cue`/`.bin`, `.chd`, `.iso`) et vérifiez les touches de la manette. Le BIOS Saturn est facultatif.

**Sur la Freebox Pop :** si la fiche n'est pas proposée, les cœurs Saturn de RetroArch (YabaSanshiro ou Beetle Saturn) existent en 32 bits, mais une box modeste peine sur la Saturn.

### Xbox, PC et cloud

Aucun de ces émulateurs ne tourne sur la Freebox Pop : ils demandent un appareil 64 bits puissant, en général un téléphone Snapdragon. Pour jouer à des jeux PC sur la TV, diffusez plutôt l'écran d'un PC avec Steam Link ou Moonlight.

#### X1 BOX

Xbox originale, Android 10, 64 bits et Vulkan 1.1 obligatoires, 4 Go de RAM conseillés.

**Installer :** `app-release.apk` gratuit sur la [page Releases](https://github.com/izzy2lost/xemu/releases), ou la [fiche Play Store](https://play.google.com/store/apps/details?id=com.izzy2lost.x1box) à 7,99 $.

**Préparer :** choisissez le cœur dans *Settings*. Le cœur xemu demande la MCPX Boot ROM, la Flash ROM et une image de disque dur, tirées de votre propre console. Le cœur hakuX ne demande aucun fichier système.

#### hakuX

Xbox originale. Gratuit : seul téléchargement officiel, `hakuX-….apk` sur la [page Releases](https://github.com/rfandango/hakuX/releases). Toute version payante est une arnaque, selon son auteur. Aucun BIOS n'est nécessaire.

#### aX360e

Xbox 360, Play Store uniquement : [aX360e Free](https://play.google.com/store/apps/details?id=aenu.ax360e.free) (avec pub) ou la [version de soutien](https://play.google.com/store/apps/details?id=aenu.ax360e) (6,99 $). La plupart des jeux ne tournent pas à pleine vitesse, même sur un téléphone puissant.

#### Winlator et Winlator Ludashi

Jeux Windows, avec Wine et Box64.

- **[Winlator](https://github.com/brunodev85/winlator/releases)** : `Winlator_….apk`. Le projet ne publie que sur GitHub : les « Winlator » du Play Store ne sont pas officiels.
- **[Winlator Ludashi](https://github.com/StevenMXZ/Winlator-Ludashi/releases)** : Android 9 minimum. Sur une TV, prenez `vanilla-bionic.apk`. Les deux autres fichiers se font passer pour d'autres applis afin de déclencher des modes performance.

**Préparer :** attendez la fin de l'installation initiale, créez un *container*, puis installez-y le jeu. L'interface est faite pour le tactile et la souris : prévoyez une souris sur TV.

#### GameHub

Jeux Windows et cloud gaming, appli fermée de GameSir, sur le [Play Store](https://play.google.com/store/apps/details?id=com.xiaoji.egggame) (vérifiez le nom de paquet `com.xiaoji.egggame` : d'autres applis portent ce nom). Un compte est demandé. La presse a relevé de nombreux traceurs dans l'appli. La version « Lite » qui circule est un APK modifié par un tiers, non officiel : ne l'installez pas. Pour un émulateur Windows libre, prenez Winlator.

#### Magic DOSBox

MS-DOS. Testez [Magic Dosbox Lite](https://play.google.com/store/apps/details?id=bruenor.magicbox.free), gratuite, avant la [version complète](https://play.google.com/store/apps/details?id=bruenor.magicbox) (3,99 $), sur le Play Store. Créez un profil par jeu, montez son dossier comme lecteur C:, puis assignez les touches de la manette aux touches du clavier. Une souris aide beaucoup. Autre solution : le cœur DOSBox Pure de RetroArch, qui existe en 32 bits.

#### Xbox Cloud Gaming

Le streaming des jeux Xbox, avec un abonnement Game Pass qui inclut le cloud (vérifiez la formule sur [xbox.com](https://www.xbox.com/play)).

- **Sur la Freebox Pop et la plupart des Android TV :** il n'y a pas d'appli officielle à ce jour. Microsoft a seulement annoncé une appli pour certaines TV TCL sous Google TV.
- L'appli « Xbox » du Play Store est faite pour les téléphones, pas pour la TV. N'installez pas d'APK Xbox non officiel.
- **Appareils pris en charge sur grand écran :** TV Samsung et LG, Amazon Fire TV, consoles Xbox, PC.

---

## 6. À ne pas installer

Ces projets sont arrêtés ou n'ont plus de source officielle. Les APK qui circulent sous leur nom viennent de sites tiers : ils sont souvent modifiés, parfois piégés.

| Projet | Situation | À installer à la place |
|---|---|---|
| AetherSX2 | Arrêté en 2023, retiré du Play Store | ARMSX2 (64 bits) |
| DraStic | Retiré du Play Store, site officiel inactif | melonDS |
| Lime3DS | Fusionné dans Azahar | Azahar (64 bits) |
| Dolphin MMJR2 | Inactif depuis 2022 | Dolphin |
| Strato, Skyline, Suyu, Sudachi | Arrêtés, aucune release officielle | Eden (64 bits) |
| Mobox | Archivé en juin 2025 | Winlator |
| DosBox Turbo | Retiré du Play Store | Magic DOSBox, ou DOSBox Pure dans RetroArch |
| Dig | Fiche Play Store introuvable | Daijishō ou ES-DE |
| FPse | Toujours vendu ([FPseNG](https://play.google.com/store/apps/details?id=com.emulator.fpse64), 3,59 €), mais peu suivi | DuckStation, ePSXe ou SwanStation |

---

## 7. Problèmes fréquents

| Message ou symptôme | Cause | Solution |
|---|---|---|
| « Application non installée » ou `INSTALL_FAILED_NO_MATCHING_ABIS` | L'APK est en 64 bits (`arm64-v8a`) ou `x86_64`, et la TV en 32 bits. | Prenez l'APK `armeabi-v7a` ou universel. S'il n'existe pas, l'émulateur ne tourne pas sur cette TV. |
| « Le package est en conflit avec un package existant » ou `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | La même appli est déjà installée depuis une autre source (Play Store, F-Droid, GitHub). | Exportez vos sauvegardes, désinstallez, puis réinstallez. Les données de l'appli sont perdues. |
| « Il y a eu un problème lors de l'analyse du package » | Android trop ancien pour cet APK, téléchargement incomplet, ou fichier `.apks`/`.xapk`. | Vérifiez la version d'Android minimum, retéléchargez le vrai `.apk`, ou prenez une version plus ancienne sur la page officielle. |
| « Votre téléviseur n'est pas autorisé à installer des applis inconnues provenant de cette source » | L'appli qui lance l'installation n'a pas l'autorisation. | Appuyez sur **Paramètres** et activez l'autorisation pour cette appli. |
| « Bloquée par Play Protect » | Appli qui ne vient pas du Play Store. | Passez outre seulement si l'APK vient de la page officielle du projet. |
| Espace de stockage insuffisant | Stockage de la TV plein (16 Go sur la Freebox Pop). | Supprimez les APK téléchargés, videz les caches, gardez les jeux sur la clé USB. |
| L'appli est installée mais n'a pas d'icône | Elle n'est pas prévue pour la TV. | Voir [Ouvrir une appli qui n'a pas d'icône](#ouvrir-une-appli-qui-na-pas-dicône-sur-laccueil). |
| L'émulateur ne voit pas les jeux | Depuis Android 11, chaque appli doit recevoir l'accès au dossier. | Ajoutez le dossier des jeux dans les réglages de l'émulateur, avec le sélecteur de dossiers d'Android. |
| Le jeu PS1 ne démarre pas | BIOS manquant ou mal nommé. | Vérifiez le nom du fichier et son dossier, voir la section de l'émulateur. |
| ADB : `unauthorized` | La fenêtre d'autorisation n'a pas été acceptée sur la TV. | Acceptez « Autoriser le débogage USB ? » sur la TV. |
| ADB : `failed to connect` ou `connection refused` | Débogage désactivé, mauvaise adresse IP, ou TV qui n'écoute pas le réseau. | Vérifiez le débogage et l'adresse. Sinon, branchez la TV une fois en USB et tapez `adb tcpip 5555`. Désactivez le débogage après usage. |

---

*Sources principales : pages Releases et dépôts officiels de chaque projet, fiches Google Play et F-Droid, sites des développeurs, documentation Android pour la TV ([developer.android.com](https://developer.android.com/training/tv/get-started/create)), ticket Free [FS#37561](https://dev.freebox.fr/bugs/task/37561). Vérifications faites le 12 novembre 2026, y compris l'ouverture des APK de Lemuroid, Flycast, melonDS et Daijishō pour lire leurs architectures.*
