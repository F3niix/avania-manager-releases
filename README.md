# Avania ~ Manager

Avania ~ Manager est une application Windows gratuite qui aide à gérer Project Zomboid : vos mods et profils de mods, le Workshop Steam, vos sauvegardes, les modpacks de la communauté Avania et la liste des serveurs multijoueurs.

C'est un projet communautaire indépendant de F3niix, non affilié à The Indie Stone ni à Valve.

## Télécharger la version 1.0.3

**[Télécharger Avania-Manager-1.0.3-Setup.exe](https://github.com/F3niix/avania-manager-releases/releases/download/v1.0.3/Avania-Manager-1.0.3-Setup.exe)**

- Taille : 16,0 Mo (16 782 457 octets)
- SHA-256 : `fee0898823754c8cd518a27b8526e0ddae466606fcc09180974091689b81d284`
- Notes de version : [page de la version 1.0.3](https://github.com/F3niix/avania-manager-releases/releases/tag/v1.0.3)
- Toutes les versions : [page des publications](https://github.com/F3niix/avania-manager-releases/releases)

Si vous avez la version 1.0.0 ou 1.0.2, vous n'avez rien à télécharger : l'application vous propose la mise à jour elle-même, et elle ne l'installe que lorsque vous le demandez.

**Vous avez déjà la version 1.1.0 ?** Elle ne proposera pas la 1.0.3 : fermez l'application, puis lancez [l'installeur 1.0.3](https://github.com/F3niix/avania-manager-releases/releases/download/v1.0.3/Avania-Manager-1.0.3-Setup.exe). Choisissez « Ne pas désinstaller » et gardez le dossier proposé : vos données et vos réglages sont conservés.

### Vérifier le fichier téléchargé (facultatif)

Dans PowerShell, depuis le dossier où se trouve le fichier :

```powershell
Get-FileHash .\Avania-Manager-1.0.3-Setup.exe -Algorithm SHA256
```

Le résultat doit être identique à l'empreinte SHA-256 ci-dessus. S'il diffère, ne lancez pas le fichier et signalez-le.

## Configuration requise

- Windows 10 ou Windows 11, 64 bits (x64). L'application a été essayée sous Windows 11.
- Le moteur d'affichage Microsoft Edge WebView2. Il est déjà présent dans Windows 11 ; s'il manque, l'installeur le télécharge auprès de Microsoft (connexion à Internet nécessaire).
- Project Zomboid, version Steam, pour les fonctions liées au jeu.
- Une connexion à Internet pour le Workshop, la liste des serveurs, les modpacks de la communauté et les mises à jour.
- Aucun droit d'administrateur : l'installation se fait pour votre seul compte Windows.

## Installer

1. Téléchargez `Avania-Manager-1.0.3-Setup.exe` avec le lien ci-dessus.
2. Lancez-le et suivez l'installeur, en français.

### Si Windows affiche « Windows a protégé votre PC »

L'installeur n'est pas signé numériquement (voir plus bas). Le filtre SmartScreen de Windows peut alors afficher « Windows a protégé votre PC » pour un programme qu'il connaît encore peu. Pour continuer :

1. Cliquez sur **Informations complémentaires**.
2. Vérifiez que le fichier est bien `Avania-Manager-1.0.3-Setup.exe`, téléchargé depuis cette page.
3. Cliquez sur **Exécuter quand même**.

Ne le faites que pour un fichier téléchargé depuis cette page, et dont l'empreinte SHA-256 correspond.

### Windows 11 : « Contrôle intelligent des applications »

Sur certains PC sous Windows 11, le « Contrôle intelligent des applications » (Sécurité Windows › Contrôle des applications et du navigateur) est activé. Il peut bloquer un programme non signé qu'il ne connaît pas, sans proposer « Exécuter quand même ».

Ce réglage ne se désactive que globalement, pour tout le PC, et pas pour un seul programme. Avania ~ Manager ne vous demande pas de le désactiver : c'est votre choix, en connaissance de cause.

## Pourquoi l'installeur n'est pas signé numériquement

Une signature numérique Windows (Authenticode) demande un certificat de signature de code acheté chaque année auprès d'une autorité de certification. Avania ~ Manager est un projet gratuit et bénévole, et ce certificat n'a pas été acheté. C'est la raison de l'avertissement de SmartScreen.

Ce qui est en place :
- **Mises à jour signées.** Chaque mise à jour est signée avec la clé du projet. L'application vérifie cette signature avant d'installer une mise à jour, et refuse une mise à jour dont la signature ne correspond pas.
- **Empreinte publiée.** L'empreinte SHA-256 de l'installeur est publiée sur cette page et dans les notes de version : vous pouvez vérifier que le fichier reçu est bien celui publié.
- **Fichiers publiés.** Ce dépôt ne contient que les installeurs, leurs signatures de mise à jour et le manifeste de mise à jour. Aucune clé ni aucun code source privé n'y est publié.

## Confidentialité

Ce que l'application garde sur votre PC, ce qu'elle envoie, à qui, combien de temps et comment l'arrêter : [politique de confidentialité](CONFIDENTIALITE.md). Le même texte est dans l'application, dans Paramètres › À propos et assistance › « Confidentialité ».

## Signaler un problème ou poser une question

- Sur le [serveur Discord d'Avania](https://discord.gg/7Pcq8sybv).
- Sur GitHub, dans les [tickets de ce dépôt](https://github.com/F3niix/avania-manager-releases/issues).

Pour décrire un problème, Paramètres › À propos et assistance › « Préparer un rapport de problème » prépare un texte sur votre PC ; il n'est jamais envoyé de lui-même, et vous le relisez avant de le partager. N'y ajoutez ni mot de passe ni jeton.

## Crédits et licence

- Avania ~ Manager est créé par F3niix. Les visuels d'Avania sont des créations de F3niix.
- La liste complète des composants tiers et de leurs licences est dans l'application, dans Paramètres › À propos et assistance › « Licences et crédits », et dans le fichier [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
- Pays des serveurs : IP Geolocation by [DB-IP](https://db-ip.com), base « IP to Country Lite », sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Project Zomboid est un jeu de The Indie Stone. Steam est une marque de Valve.
- Licence d'Avania ~ Manager : voir le fichier [LICENSE](LICENSE).
