# Politique de confidentialité d'Avania ~ Manager

Version du 23 décembre 2026, pour Avania ~ Manager à partir de la version 1.0.2, y compris la version 1.1.0, et pour les versions suivantes tant que ce texte n'a pas changé.

Avania ~ Manager est un projet communautaire indépendant de F3niix, non affilié à The Indie Stone ni à Valve. Ce texte décrit ce que l'application garde sur votre PC, ce qu'elle envoie, à qui et quand, combien de temps et comment l'arrêter. Il suit le fonctionnement réel de l'application : chaque service nommé ici est aussi listé dans Paramètres › Comptes et confidentialité › Services contactés.

## En bref

- Avania ~ Manager n'affiche aucune publicité, ne mesure pas votre utilisation et ne vend aucune donnée.
- Presque tout reste sur votre PC : vos paramètres, vos profils de mods, votre historique d'activité et vos copies de sauvegardes.
- Vos jetons, clés et mots de passe sont rangés dans le coffre de Windows (Gestionnaire d'identification), jamais dans un fichier lisible.
- Deux envois seulement peuvent partir d'eux-mêmes, et seulement si vous les activez : les rapports d'installation de modpacks (ni chemin, ni nom de fichier, ni liste de mods) et la liste de mods des serveurs que vous rejoignez (numéros d'éléments du Workshop uniquement). Par défaut, les premiers sont désactivés et la seconde n'est envoyée qu'après votre clic sur « Partager ».
- La connexion avec Steam passe par la page officielle de Steam, dans votre navigateur : Avania ~ Manager ne voit jamais votre mot de passe Steam.

## Qui est responsable

Le responsable est F3niix, éditeur d'Avania ~ Manager. Pour toute question ou demande sur vos données, écrivez par le serveur Discord d'Avania ou par la page GitHub du projet : les deux liens sont dans Paramètres › À propos et assistance.

## Ce qui reste sur votre PC

Rien de ce qui suit ne quitte votre PC.

- **Paramètres** : `%APPDATA%\Avania-Launcher\settings.json`, avec une copie de la dernière version lisible (`settings.json.last-good`).
- **Données de l'application** : `%LOCALAPPDATA%\Avania-Launcher\Data` par défaut (vous pouvez déplacer ce dossier dans Paramètres › Dossiers et stockage). On y trouve vos profils de mods, l'historique d'activité, les caches (liste des serveurs, pays des serveurs, aperçus) et, pour les serveurs rejoints depuis Avania ~ Manager, la liste des éléments du Workshop demandés à votre dernière connexion, lue dans le journal du jeu, les copies de vos sauvegardes de jeu et, si un fichier est trouvé endommagé, une copie datée de ce fichier (trois au plus par fichier).
- **Préférences de l'interface** : dans le profil du moteur d'affichage WebView2, `%APPDATA%\fr.avania.launcher.beta` et `%LOCALAPPDATA%\fr.avania.launcher.beta` (filtres, favoris, colonnes, dernier profil Steam affiché).
- **Coffre de Windows** (Gestionnaire d'identification, section « Informations d'identification Windows ») : le jeton de votre session Steam vérifiée, et seulement si vous les avez saisis, votre jeton GitHub, votre clé Steam Web API, les mots de passe d'administration, RCON et FTP de vos serveurs hébergés, vos webhooks et jetons de bot Discord. Si le coffre n'est pas disponible sur votre PC, ces valeurs vont dans un fichier `secrets.json` du dossier de données, lisible par votre seul compte Windows.
- **Dossier du jeu** : Avania ~ Manager écrit dans `Zomboid\Lua\pzmm` les fichiers qui servent à dialoguer avec le jeu, et dans vos listes de mods. Vos sauvegardes de jeu ne sont modifiées que par les actions que vous confirmez dans l'onglet Sauvegardes, après une copie automatique.

## Ce qui est envoyé, à qui et quand

Toute connexion à Internet laisse voir votre adresse IP au service contacté. Ce qui suit dit ce qui est envoyé en plus.

- **Steam** (`api.steampowered.com`, `steamcommunity.com`, `store.steampowered.com`) : les numéros des objets du Workshop à lire ou à mettre à jour, les demandes d'actualités du jeu et de liste des serveurs. Votre clé Steam Web API, si vous en avez saisi une, n'est envoyée qu'à Steam. Quand Steam est lancé et qu'aucune clé n'est saisie, la liste des serveurs est demandée au client Steam de votre PC.
- **Images** (serveurs d'images de Steam et de YouTube) : votre adresse IP, quand une image ou une miniature est affichée. Les images insérées dans la description d'un objet du Workshop, affichées seulement quand vous cliquez pour les voir, peuvent venir de n'importe quel site choisi par l'auteur de l'objet : ce site reçoit alors votre adresse IP.
- **Connexion Steam** (service Steam d'Avania, hébergé par Cloudflare) : vous vous connectez sur la page officielle de Steam (OpenID), dans votre navigateur. Le service reçoit de Steam votre identifiant SteamID64, votre pseudonyme et votre avatar publics, et renvoie à l'application un jeton de session, rangé dans le coffre de Windows. L'application vérifie cette session au démarrage. Pour limiter les abus, le service garde aussi une empreinte de votre adresse IP (sans sel) avec un compteur de demandes.
- **Service des modpacks Avania** (hébergé par Cloudflare) : les pages, le catalogue et les notifications communautaires que vous consultez. Votre adresse IP sert, en mémoire seulement, à limiter les abus (120 demandes par minute au plus) ; un téléchargement de modpack est compté une fois par adresse et par heure, et les visiteurs uniques sont comptés par une empreinte salée : aucune adresse IP n'y est enregistrée en clair. Connecté, ce que vous publiez (modpacks, pages, commentaires, notes, favoris, signalements, rapports de bug) est rattaché à votre compte Steam (SteamID64, pseudonyme, avatar) et visible selon vos choix de publication. Les journaux de jeu joints à un rapport de bug sont nettoyés avant l'envoi (noms d'utilisateur dans les chemins, adresses e-mail et IP, SteamID, mots de passe et jetons retirés), et le résultat vous est montré d'abord.
- **Rapports d'installation** (service des modpacks Avania) : désactivés par défaut sur une nouvelle installation ; si vous aviez déjà fait un choix, il est conservé, et une installation antérieure qui n'avait jamais changé ce réglage le garde activé, comme avant. Activés, après chaque installation d'un modpack, un rapport indique la version du modpack, la réussite ou l'échec, l'étape atteinte, une catégorie d'erreur, la build du jeu et un numéro de tentative tiré au hasard. Jamais de chemin, de nom de fichier, de liste de mods ni de message d'erreur. Le rapport est rattaché à votre compte si vous êtes connecté, sinon à une empreinte salée de votre adresse. Pour les activer ou les couper : Paramètres › Comptes et confidentialité › « Envoyer des rapports d'installation ».
- **Listes de mods des serveurs, votre partage** (service des modpacks Avania) : seulement avec votre accord. Un serveur ne publie qu'une partie de ses mods ; la liste complète n'est connue qu'en le rejoignant. Si vous cliquez sur « Partager », ou si vous avez choisi « Toujours partager », l'application envoie l'adresse du serveur, les numéros de ses éléments du Workshop, la date de votre connexion (sans l'heure), la version du jeu et le nombre de mods annoncé par le serveur. Jamais votre pseudonyme, votre identifiant Steam, un chemin, un nom d'utilisateur, ce qui est installé ou non chez vous, ni le contenu du coffre. Un serveur saisi à la main ou absent de la liste publique de Steam, une adresse privée et une connexion douteuse ne sont jamais partagés. L'envoi n'est rattaché à aucun compte. Pour qu'une même personne ne compte pas deux fois le même jour, le service garde une empreinte de votre adresse IP, salée chaque jour, jamais l'adresse elle-même. Comme cette empreinte change chaque jour, le service compte des envois concordants et non des personnes : une même personne peut en théorie envoyer plusieurs fois la même liste, à des jours différents. « D'après 4 envois concordants » ne veut donc pas dire 4 personnes. Pour arrêter : Paramètres › Comptes et confidentialité › « Partager la liste de mods des serveurs que je rejoins », puis « Jamais ».
- **Listes de mods des serveurs, lecture** (service des modpacks Avania) : dans l'onglet Serveurs du Multijoueur, l'adresse des serveurs publics affichés qui ne publient pas tous leurs mods est envoyée au service, pour savoir si une liste complète existe. « Signaler cette liste » n'envoie que l'adresse du serveur et le numéro de la liste, avec la même empreinte salée chaque jour.
- **Responsable de serveur** : pour retirer ou corriger la liste de votre serveur, écrivez-nous. Contact : le serveur Discord d'Avania (`discord.gg/7Pcq8sybv`) ou la page GitHub du projet (`github.com/F3niix/avania-manager-releases`). Indiquez l'adresse du serveur, sans mot de passe.
- **GitHub** (`api.github.com`, `github.com` et ses serveurs de fichiers) : la recherche d'une nouvelle version d'Avania ~ Manager (au démarrage si « Nouvelles versions d'Avania ~ Manager » est activé dans les Paramètres, et quand vous cliquez « Rechercher des mises à jour »), le téléchargement d'une mise à jour signée que vous avez confirmée, et l'archive des mods que vous installez depuis GitHub. Votre jeton GitHub, si vous en avez saisi un, n'est envoyé qu'à `api.github.com`.
- **SteamCMD** : la première fois qu'un objet du Workshop auquel vous n'êtes pas abonné doit être téléchargé, Avania ~ Manager télécharge SteamCMD, l'outil de Valve, depuis son adresse officielle en HTTPS (`https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip`). Toute autre adresse est refusée, y compris une redirection vers un hôte qui n'est pas celui de Valve. Valve ne publie pas d'empreinte de ce fichier, et Avania ~ Manager n'en invente pas. Avant chaque lancement, Windows vérifie sur votre ordinateur la signature numérique du programme (Authenticode), sans rien envoyer : il ne démarre que s'il est signé par Valve. Si la signature est absente ou invalide, il n'est pas lancé et un avertissement vous le dit, avec « Annuler » par défaut ; si vous choisissez « Lancer quand même », seule l'empreinte de ce programme précis est notée sur votre ordinateur. SteamCMD se connecte ensuite anonymement aux serveurs de contenu de Steam pour télécharger les objets demandés.
- **Pays des serveurs** : le pays de chaque serveur affiché est d'abord cherché dans la base DB-IP Lite intégrée à l'application, sans demande sur Internet. Seules les adresses publiques des serveurs affichés que cette base ne place pas sont envoyées à `api.country.is` ; jamais votre adresse, jamais une adresse privée. Les réponses sont gardées 30 jours. Pour couper : Paramètres › Comptes et confidentialité › « Afficher le pays des serveurs ».
- **Traduction MyMemory** (`api.mymemory.translated.net`) : seulement si vous activez « Traduire les actualités avec un service tiers » et que la traduction intégrée de Windows n'est pas disponible. Le texte des actualités y est envoyé, 5 000 caractères par jour au plus, sans aucune donnée personnelle.
- **Serveurs de jeu** : dans l'onglet Serveurs du Multijoueur, l'application demande à chaque serveur listé son nombre de joueurs, sa carte et ses mods ; chaque serveur voit alors votre adresse IP. Les réponses sont gardées 14 jours sur votre PC. Une adresse saisie dans « Connexion directe » n'est contactée que sur votre clic.
- **Discord et FTP** : seulement si vous avez réglé un webhook, un bot Discord ou un accès FTP pour un serveur que vous hébergez ; les messages vont alors à l'adresse que vous avez indiquée.
- **Microsoft** : le moteur d'affichage WebView2 de Windows se connecte à Microsoft au démarrage de la fenêtre, indépendamment d'Avania ~ Manager.
- **Liens externes** (BattleMetrics, Avania ~ Héberg, playit.gg, pages Steam ou GitHub) : ouverts dans votre navigateur, seulement sur votre clic. Avania ~ Manager ne les contacte pas lui-même.

## Ce qu'Avania ~ Manager ne fait pas

- Aucune mesure d'audience, aucun traceur, aucune publicité.
- Le diagnostic et le rapport de problème de Paramètres › À propos et assistance sont préparés sur votre PC et ne sont jamais envoyés d'eux-mêmes : vous choisissez de les copier et de les partager.
- Aucune donnée n'est vendue ni cédée.

## Combien de temps

- **Historique d'activité** : 90 jours et 5 000 événements par défaut (au choix : 30, 90 ou 365 jours ; 500, 1 000 ou 5 000 événements).
- **Réponses des serveurs de jeu** : 14 jours.
- **Pays des serveurs demandés à api.country.is** : 30 jours.
- **Copies de vos sauvegardes de jeu** : les 5 plus récentes de chaque partie par défaut (réglable dans Paramètres › Suppression et copies de secours).
- **Copies de fichiers endommagés** : les 3 plus récentes de chaque fichier.
- **Session Steam** : sur votre PC, jusqu'à son expiration (7 jours) ou jusqu'à « Se déconnecter », qui retire le jeton du coffre de Windows. Sur le service Steam d'Avania, la session (identifiant SteamID64, pseudonyme, avatar) est supprimée par « Se déconnecter » ou, sinon, par le nettoyage quotidien du service, au plus tard environ un jour après la fin de ses 7 jours. Ce nettoyage ne supprime jamais une session encore valide.
- **Autres données du service Steam d'Avania** : l'empreinte de votre adresse IP et son compteur de demandes valent une minute, une connexion commencée vaut 5 minutes ; elles sont supprimées par le nettoyage quotidien, au plus tard environ un jour après leur fin. Les codes à usage unique reçus de Steam, qui empêchent qu'une même réponse de Steam serve deux fois, sont gardés un jour, puis supprimés au nettoyage quotidien suivant.
- **Rapports d'installation, sur le service des modpacks Avania** : 365 jours, puis supprimés par le nettoyage quotidien du service. Les pourcentages de réussite affichés sont des totaux, qui ne changent pas.
- **Signalements** : gardés jusqu'à la décision prise à leur sujet, puis un an ; ils sont ensuite supprimés par le nettoyage quotidien. La trace de la décision (statut, action, note de modération, date) est gardée.
- **Empreintes de téléchargement unique** (empreinte salée par modpack, sans adresse IP en clair) : un an, puis supprimées. Celles enregistrées avant la mise en place de cette durée, le 20 décembre 2026, ne sont pas datées : elles sont supprimées à partir du 20 décembre 2027. Un nouveau téléchargement après cette suppression compte de nouveau comme unique.
- **Listes de mods des serveurs partagées** : 120 jours sans nouvelle mise à jour, puis supprimées par le nettoyage quotidien. Les envois qui servent à les confirmer (empreinte salée du jour, serveur, empreinte de la liste, date) sont supprimés après 90 jours, et les signalements d'une liste un an après la décision. Une liste donnée par l'hébergeur d'un serveur reste jusqu'à son retrait.
- **Ce que vous publiez sur le service des modpacks** : tant que vous ne le supprimez pas, ou jusqu'à la suppression de votre profil sur demande.

## Vos choix et vos droits

- **Couper un envoi** : les rapports d'installation, le partage des listes de mods des serveurs, la traduction par un service tiers, le pays des serveurs et la recherche de nouvelles versions au démarrage se règlent dans les Paramètres.
- **Effacer sur votre PC** : « Effacer l'historique » dans le Centre d'activité ; « Se déconnecter » dans le menu du compte ; le jeton GitHub et la clé Steam Web API se retirent du coffre dans Paramètres › Comptes et confidentialité ; le dossier de données peut être supprimé après la désinstallation.
- **Sur le service des modpacks** : vous pouvez modifier ou supprimer vos publications et vos commentaires vous-même. Pour obtenir une copie de vos données ou la suppression de votre profil, écrivez par le Discord d'Avania ou la page GitHub du projet.
- Vous disposez d'un droit d'accès, de rectification, d'effacement, de limitation et d'opposition sur vos données. Si vous estimez que vos droits ne sont pas respectés, vous pouvez adresser une réclamation à la CNIL (www.cnil.fr).

## Hébergeurs et services tiers

- **Cloudflare** héberge le service Steam d'Avania et le service des modpacks (Cloudflare Workers et sa base de données D1).
- **Valve** (Steam, SteamCMD), **GitHub**, **api.country.is**, **MyMemory**, **Discord**, **YouTube** et **Microsoft** appliquent leurs propres politiques de confidentialité quand l'application les contacte comme décrit plus haut.

## Changements

Si ce texte change, la nouvelle version est livrée avec l'application et sa date est mise à jour en tête de page.
