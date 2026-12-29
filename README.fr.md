# SecretVideo

**Un lecteur dédié pour regarder les vidéos de nombreux sites — et les enregistrer quand vous en avez besoin.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · Français

> Ce document est une traduction. En cas de divergence, la [version coréenne](README.ko.md) fait foi.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/secretvideo?lang=fr)

![Capture d'écran de SecretVideo](images/secretvideo-en.webp)

## Présentation

SecretVideo est un lecteur de type navigateur conçu pour les sites de vidéos. Choisissez un site sur l'écran d'accueil et il s'ouvre aussitôt ; lorsque vous passez une vidéo en plein écran, elle se transforme en une petite **fenêtre PIP** pour continuer à regarder tout en faisant autre chose.

Lorsque la vidéo que vous regardez peut être enregistrée, un **bouton de téléchargement** apparaît à côté de la barre d'adresse. Un clic l'enregistre dans le format et la qualité choisis — original, MP4 ou MP3 — ou enregistre uniquement les sous-titres en SRT. Les sites nécessitant une connexion fonctionnent aussi : connectez-vous une fois dans SecretVideo et la session est conservée.

Le blocage des publicités est activé par défaut, `Ctrl+P` enregistre la page entière que vous consultez sous forme d'image, et `Ctrl+R` enregistre ce que vous regardez, avec le son, sous forme de vidéo.

## Fonctionnalités

- **Écran d'accueil des sites** — YouTube, Netflix, TVING, Wavve, Coupang Play, Disney+, Watcha, Laftel, Prime Video, Apple TV+, CHZZK, TikTok et bien d'autres réunis au même endroit. Ajoutez ou modifiez la liste à votre guise.
- **Plein écran → PIP automatique** — passer une vidéo en plein écran la transforme en une petite fenêtre toujours au premier plan. Déplacez-la où vous voulez, redimensionnez-la par les bords.
- **Un bouton de téléchargement qui n'apparaît que lorsqu'il peut fonctionner** — il glisse à l'écran dès qu'une vidéo enregistrable est prête.
- **Format et qualité au choix** — Original / MP4 / MP3 / SRT (sous-titres seuls), 720p / 1080p / Meilleure qualité. Les MP3 reçoivent la vignette de la vidéo comme pochette.
- **Sous-titres enregistrés avec la vidéo** — quand la page charge un fichier de sous-titres, il est enregistré sous le même nom que la vidéo.
- **Fenêtre de liste des téléchargements** — vignettes et progression en un coup d'œil. Jusqu'à 3 téléchargements se font en même temps, avec une notification Windows à la fin de chacun.
- **Large prise en charge des sites** — un moteur de téléchargement très répandu (yt-dlp) est intégré : vous pouvez enregistrer les vidéos d'un très grand nombre de sites vidéo, et sur les autres sites, la vidéo en cours de lecture peut aussi être enregistrée.
- **Rester connecté** — connectez-vous à un site dans SecretVideo et les vidéos réservées aux membres peuvent aussi être regardées et enregistrées.
- **Blocage des publicités** — uBlock Origin Lite est intégré et s'active ou se désactive depuis le menu. Il se met à jour tout seul vers la dernière version.
- **Capture de page entière** — `Ctrl+P` enregistre toute la page, y compris ce qui se trouve sous la ligne de flottaison, en PNG.
- **Enregistrement de l'écran** — le bouton Enregistrer ou `Ctrl+R` enregistre ce que vous regardez en MP4. Seul le son de SecretVideo est enregistré.
- **Fenêtre de paramètres** — options d'enregistrement, qualité, PIP, accélération matérielle, extensions et raccourcis dans une seule fenêtre. Les raccourcis peuvent être remplacés par la touche de votre choix.
- **Apparence sombre** — le programme lui-même utilise un thème sombre, et les sites web qui proposent un thème sombre s'affichent aussi en sombre.
- **Mémorise vos fenêtres** — position/taille/état agrandi de la fenêtre principale, position et taille de la fenêtre PIP, position de la liste des téléchargements.

## Téléchargement / Installation

| Paquet | Lien |
|---|---|
| Installateur | [Télécharger](https://down.kilho.net/secretvideo?lang=fr) |
| Portable (ZIP) | [Télécharger](https://down.kilho.net/secretvideo?lang=fr&nosetup) |

Sur téléphone, utilisez [SecretVideo pour Android](https://github.com/kilhonet/SecretVideo-Mobile/blob/main/README.fr.md). Il ajoute vos propres fichiers de sous-titres aux vidéos web et les lit dans une petite fenêtre pendant que vous utilisez d'autres applications.

SecretVideo peut s'utiliser en version portable : décompressez le ZIP où vous voulez et lancez `SecretVideo.exe`. Le programme d'installation vous laisse choisir de créer ou non un raccourci sur le bureau.

**Au premier lancement**, il télécharge les composants nécessaires à l'enregistrement des vidéos (moteur de téléchargement, convertisseur, bloqueur de publicités). Attendez la fin de la fenêtre de progression. Cela ne se produit qu'une fois ; ensuite, il ne retélécharge que si un composant a changé.

## Utilisation

### Premiers pas

1. Lancez SecretVideo. L'**écran d'accueil des sites** apparaît. Cliquez sur le site voulu.
2. Parcourez le site et lisez une vidéo comme dans n'importe quel navigateur.
3. Si la vidéo peut être enregistrée, un **bouton de téléchargement** (↓) apparaît à droite de la barre d'adresse. Cliquez dessus et l'enregistrement démarre immédiatement.
4. La fenêtre **Liste des téléchargements** s'ouvre automatiquement et affiche la progression. À la fin, une notification Windows apparaît ; cliquez dessus pour ouvrir le dossier de destination.

Le dossier de destination par défaut est le dossier **Téléchargements** de votre PC. Modifiez-le dans le menu (☰) → **Paramètres du dossier**, ou ouvrez-le avec **Ouvrir le dossier**.

### La fenêtre

| Commande | Rôle |
|---|---|
| ☰ | Menu |
| ◀ ▶ | Précédent / Suivant |
| Barre d'adresse | Affiche normalement le titre de la page consultée. Survolez-la ou cliquez dessus : elle s'élargit pour que vous saisissiez une adresse, ou des mots pour lancer une recherche |
| ⌂ | Retour à l'écran d'accueil des sites (dans la barre d'adresse) |
| ⟳ / ✕ | Recharger (Arrêter pendant le chargement d'une page ; dans la barre d'adresse) |
| ● / ■ | Enregistrer / Arrêter l'enregistrement (dans la barre d'adresse ; toujours visible pendant l'enregistrement) |
| ↓ | Bouton de téléchargement — n'apparaît que lorsqu'une vidéo enregistrable est prête |

La barre d'adresse se trouve dans la barre de titre, tout en haut, ce qui laisse plus de place à la page web. Faites glisser un espace libre entre les boutons pour déplacer la fenêtre. Quand un site ouvre une nouvelle fenêtre, SecretVideo l'ouvre dans la fenêtre actuelle ; les petites fenêtres, comme celles de connexion, s'ouvrent à part.

### Comment…

**Enregistrer une vidéo YouTube en MP3**
Menu → **Paramètres du format → MP3**, puis cliquez sur le bouton de téléchargement sur la page de la vidéo. Seul l'audio est téléchargé et converti en MP3, avec la vignette de la vidéo comme pochette, pour que la couverture s'affiche dans l'Explorateur de fichiers et dans les applis musicales du téléphone.

**Enregistrer aussi les sous-titres**
Lisez la vidéo avec les **sous-titres activés** dans le lecteur, puis cliquez sur le bouton de téléchargement. Le fichier de sous-titres chargé par la page (SMI, SRT, VTT, ASS ou SSA) est enregistré sous le même nom que la vidéo, par exemple `Titre.mp4` et `Titre.srt` ; les sous-titres s'affichent ainsi quand vous l'ouvrez dans un lecteur vidéo.

**Enregistrer uniquement les sous-titres, sans la vidéo**
Choisissez Menu → **Paramètres du format → SRT** et cliquez sur le bouton de téléchargement : seuls les sous-titres sont enregistrés, dans un fichier SRT. Quand il existe des sous-titres en plusieurs langues, comme sur YouTube, SecretVideo choisit d'abord la langue de son interface, puis la langue d'origine de la vidéo ; si aucun sous-titre n'a été mis en ligne, il prend les sous-titres automatiques dans la langue d'origine. Pour enregistrer à nouveau des vidéos, rétablissez le format précédent.

**Obtenir un fichier lisible sur un téléviseur ou d'autres appareils**
Choisissez **Paramètres du format → MP4**. À résolution égale, SecretVideo privilégie le format H.264, largement compatible, de sorte que le fichier a moins de chances de refuser de se lire sur un lecteur basique ou un téléviseur. **Original** enregistre tel quel ce que fournit le site (fusionné en MP4 si nécessaire).

**Économiser de l'espace, ou obtenir la meilleure qualité**
Sous **Qualité de téléchargement**, choisissez **720p**, **1080p** (par défaut) ou **Meilleure qualité**. 720p et 1080p signifient « jusqu'à cette résolution » : si elle n'est pas disponible, la résolution immédiatement inférieure est utilisée.

**En Wi-Fi ou en déplacement, quand la connexion est irrégulière**
Choisissez **Vitesse de téléchargement → Stable**. Il télécharge un fragment à la fois, si bien que le téléchargement avance régulièrement même quand la connexion est irrégulière. Si votre connexion est rapide, **Rapide** (plusieurs fragments à la fois) est bien plus véloce. La valeur par défaut est **Normale**.

**Vidéos réservées aux membres nécessitant une connexion**
Connectez-vous au site dans SecretVideo comme vous le feriez normalement. La connexion est conservée : dès lors, les vidéos réservées aux membres se lisent directement et le bouton de téléchargement apparaît chaque fois qu'une vidéo peut être enregistrée.

**Télécharger une playlist entière**
Sur une page de playlist YouTube, cliquez sur le bouton de téléchargement pour télécharger toute la liste, vidéo après vidéo.

**Sites où l'on passe d'une vidéo à l'autre en faisant défiler (TikTok et similaires)**
SecretVideo repère la vidéo en cours de lecture même si l'adresse de la page ne change pas ; faites simplement défiler jusqu'à celle qui vous plaît et cliquez sur le bouton de téléchargement.

**Sites de streaming comme CHZZK et Twitch**
Lancez une rediffusion (VOD) ou un clip : le bouton de téléchargement apparaît et vous pouvez l'enregistrer aussitôt.

**Anciens liens Naver TV et clips Naver**
Les vidéos de Naver TV ont été transférées vers les clips Naver, mais si vous ouvrez une ancienne adresse Naver TV ou un lien copié depuis la recherche Naver, vous pouvez toujours enregistrer la vidéo directement depuis le lecteur de clips. En faisant défiler jusqu'à la vidéo suivante, c'est celle que vous regardez qui est enregistrée.

**Continuer à regarder tout en travaillant (PIP)**
Passez une vidéo en **plein écran** et SecretVideo se transforme automatiquement en une petite fenêtre PIP toujours au premier plan.
- **Faites glisser** la fenêtre pour la déplacer.
- Saisissez un **bord** pour la redimensionner.
- Menu **clic droit** : Revenir à la fenêtre normale / Passer en plein écran / Toujours au premier plan activé ou non / Quitter.
- **Passer en plein écran** occupe tout l'écran. Appuyez sur `Échap` pour revenir à la fenêtre d'origine.
- Lorsque le site quitte le plein écran, la fenêtre retrouve sa taille et sa position précédentes.
- La position et la taille de la fenêtre PIP sont mémorisées pour la prochaine fois.
- Si vous ne voulez pas de ce comportement, désactivez Menu → **Activer le PIP en passant en plein écran**. Le plein écran occupera alors tout le moniteur, comme dans un navigateur classique.

**Conserver une page entière sous forme d'image**
Appuyez sur `Ctrl+P`. **La page entière** — pas seulement la partie visible, mais tout ce qui se trouve en dessous — est enregistrée dans le dossier de destination sous un nom comme `SecretVideo-001.png`, et une notification apparaît. Pratique pour conserver des publications, des commentaires ou des écrans sous-titrés.

**Garder ce que vous regardez sous forme de vidéo**
Survolez la barre d'adresse et cliquez sur le bouton **Enregistrer** (●) qui apparaît à son extrémité droite, ou appuyez sur `Ctrl+R`. L'enregistrement démarre et le bouton devient ■. Cliquez à nouveau pour arrêter ; la vidéo est enregistrée dans le dossier de destination sous un nom comme `SecretVideo-001.mp4`, et une notification apparaît.
- Seul le **son produit par SecretVideo** est enregistré. La musique d'autres programmes et les sons de notification de Windows sont exclus.
- Si vous déplacez la fenêtre pendant l'enregistrement, celui-ci la suit. La taille de l'enregistrement est celle de la fenêtre au démarrage : réglez-la d'abord.
- Si vous fermez le programme pendant l'enregistrement, la vidéo enregistrée jusque-là est finalisée et enregistrée.

**Les publicités gênent / un site se comporte mal à cause du blocage**
Le blocage des publicités (uBlock Origin Lite) est activé par défaut. Si un site précis ne fonctionne pas correctement, désactivez-le temporairement dans Menu → **Extensions** (ou **Paramètres → Extensions**). Quand une nouvelle version du bloqueur sort, elle est remplacée automatiquement au prochain lancement.

**Gérer les fichiers téléchargés (fenêtre Liste des téléchargements)**
Ouvrez-la à tout moment via Menu → **Liste des téléchargements**. Chaque ligne affiche une vignette, le titre, la source et l'état (Attente → Scan → Récep. → Conv → Fait.), et le fond de la ligne indique la progression.
- **Double-clic** : ouvrir le fichier téléchargé
- **Touche Suppr** : retirer de la liste
- **Clic droit** : Aller à la source / Ouvrir le dossier / Voir le log / Supprimer
- Si vous téléchargez plusieurs vidéos, jusqu'à 3 se font en même temps et les autres attendent leur tour.
- Fermer la fenêtre ou appuyer sur `Échap` ne fait que la masquer ; les téléchargements continuent.
- Cliquer sur le bouton de téléchargement d'une vidéo déjà téléchargée ou en cours ouvre cette fenêtre et affiche son état.
- Si vous fermez SecretVideo avant la fin de tous les téléchargements, il indique combien il en reste et demande s'il faut quitter.

**Télécharger deux fois la même vidéo**
Si un fichier du même nom existe déjà, il n'est pas écrasé ; un numéro tel que `(1)`, `(2)` est ajouté.

**Modifier l'écran d'accueil des sites**
Utilisez **Edit** sur l'écran d'accueil pour ajouter ou retirer des sites, et **Reset** pour rétablir la liste par défaut. Ne garder que les sites que vous utilisez vraiment rend le démarrage plus rapide.

**Reprendre à la page de la dernière fois**
Réglez Menu → **Paramètres → Général → Reprendre la dernière page au démarrage** sur **Activé** : au prochain lancement, SecretVideo ouvre la dernière page consultée au lieu de l'écran d'accueil des sites. Repasser sur **Désactivé** efface aussi l'adresse mémorisée.

**Changer les raccourcis**
Dans Menu → **Paramètres → Raccourcis**, changez **Capture d'écran** (par défaut `Ctrl+P`) et **Démarrer/arrêter l'enregistrement** (par défaut `Ctrl+R`). Cliquez sur un champ : « Appuyez sur une touche… » s'affiche ; appuyez sur la touche voulue et elle est attribuée aussitôt.
- `Retour arrière` : rétablir la touche par défaut de cette action uniquement
- `Échap` ou un nouveau clic sur le même champ : arrêter sans rien changer
- Une touche déjà utilisée par une autre action n'est pas acceptée ; le message **Déjà utilisé par « … ».** s'affiche.

**Dessiner l'écran sans la carte graphique**
Réglez Menu → **Paramètres → Général → Accélération matérielle** sur **Désactivé** : l'écran est dessiné et les vidéos sont lues par le processeur au lieu de la carte graphique. La modification prendra effet au redémarrage du programme.

### Avertissement sur les droits d'auteur

SecretVideo est un outil pour regarder et conserver (télécharger et enregistrer), à titre personnel, des vidéos que vous êtes en droit d'utiliser. Respectez les conditions d'utilisation et les droits d'auteur de chaque site.

## Configuration

Tout se modifie dans une seule fenêtre via Menu (☰) → **Paramètres** (Général, Extensions, Raccourcis). **À propos** affiche la version et les mentions open source. Les éléments les plus utilisés se modifient aussi directement depuis le menu. Les changements s'appliquent immédiatement et s'enregistrent automatiquement.

| Élément | Ce qu'il règle | Par défaut |
|---|---|---|
| Paramètres du dossier / Ouvrir le dossier | Où les fichiers sont enregistrés | Dossier Téléchargements |
| Paramètres du format | Original / MP4 / MP3 / SRT (sous-titres seuls) | Original |
| Vitesse de téléchargement | Stable / Normale / Rapide | Normale |
| Qualité de téléchargement | 720p / 1080p / Meilleure qualité | 1080p |
| Liste des téléchargements | Afficher ou masquer la fenêtre de liste | S'ouvre seule au démarrage d'un téléchargement |
| Reprendre la dernière page au démarrage | Activé / Désactivé | Désactivé |
| Activer le PIP en passant en plein écran | Transformer le plein écran en fenêtre PIP | Activé |
| Extensions | Blocage des publicités activé ou non | Activé |
| Accélération matérielle | Activé / Désactivé (au redémarrage) | Activé |
| Raccourci — Capture d'écran | Enregistrer la page entière comme image | `Ctrl+P` |
| Raccourci — Démarrer/arrêter l'enregistrement | Enregistrement de l'écran | `Ctrl+R` |

La langue de l'interface suit le format régional de Windows (coréen, anglais, japonais, chinois, russe, italien, français ou espagnol).

## Configuration requise

- Windows 10 ou Windows 11, **64 bits**
- Microsoft Edge WebView2 Runtime (déjà présent sur Windows 11 et les Windows 10 récents ; l'installateur l'ajoute s'il manque)
- Une connexion Internet (téléchargement des composants au premier lancement, visionnage et enregistrement des vidéos)
- Windows 10 version 2004 ou ultérieure pour enregistrer aussi le son

## Mises à jour

SecretVideo **ne** se met **pas** à jour tout seul. Les nouvelles versions sont publiées manuellement après vérification interne et annoncées sur la [page SecretVideo](https://kilho.net/secretvideo). Consultez l'[avis sur la politique de mise à jour](https://en.kilho.net/archives/notice/2940).

Seule exception : le bloqueur de publicités intégré (uBlock Origin Lite). Quand une nouvelle version sort, il est remplacé automatiquement par la plus récente au prochain lancement du programme.

## Licence

SecretVideo est un **logiciel gratuit (Freeware)**.

Vous pouvez l'utiliser partout — à la maison, au bureau, dans les écoles et les administrations — et le redistribuer librement sous sa forme non modifiée.

## Liens

- Site web : <https://kilho.net/secretvideo>
- SecretVideo pour mobile (Android) : <https://github.com/kilhonet/SecretVideo-Mobile>
- Forum : <https://kilho.top/forum/qna>
- X (Twitter) : <https://www.twitter.com/kilhonet>

© KILHO.NET
