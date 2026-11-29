# Télécommande TV pour Freebox Player Revolution

Web-app (PWA) à installer sur l'écran d'accueil Android. Fichiers : `index.html`, `manifest.webmanifest`, `sw.js`, icônes.

## Comment ça marche
Le Player Revolution accepte des commandes réseau :
`http://hd1.freebox.fr/pub/remote_control?code=<code>&key=<touche>[&long=true]`

L'appli est servie en **https** (obligatoire pour l'installer). Chrome bloque normalement un appel http depuis une page https,
sauf vers le **réseau local** : l'appli annonce la cible comme « locale » (`targetAddressSpace: 'local'`) et Chrome
demande une fois l'autorisation « Accéder aux appareils du réseau local ». Testé dans Chromium 158 avec un faux Player.

## Mise en ligne (GitHub Pages, gratuit)
1. Crée un dépôt public sur GitHub (ex. `telecommande`) et dépose tous les fichiers de ce dossier à la racine.
2. Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. L'adresse sera https://gtrenet.github.io/Telecommande/.

## Installation sur le téléphone
1. Téléphone sur le **Wi-Fi de la Freebox**.
2. Ouvre l'adresse dans **Chrome** → menu ⋮ → **Ajouter à l'écran d'accueil** (ou « Installer l'application »).
3. Dans l'appli : **Réglages** → saisis le **code télécommande réseau** (Player : Réglages → Système → Informations Freebox Player et Server).
4. Touche **Tester** : accepte l'autorisation « réseau local ». Le bandeau Info doit apparaître sur la TV.
5. Si rien ne se passe (notamment avec la Protection avancée d'Android) : remplace `hd1.freebox.fr` par l'adresse IP du Player (Freebox OS → Périphériques réseau), du type 192.168.1.12.
6. Si Android affiche « Se connecter aux appareils à proximité ? » : Continuer → Autorisations → Appareils à proximité → Autoriser, puis recharger.
7. Conseil : fixe l'IP du Player dans Freebox OS (bail DHCP statique) pour qu'elle ne change pas.

## Fonctions
- Télécommande complète (appui long, répétition sur flèches/volume/chaînes, vibration).
- Chaînes favorites : appui = envoi du numéro. Ajout, couleurs, ordre.
- Applis favorites : suite de touches enregistrée en faisant le chemin une fois avec la télécommande.
  La touche directe « youtube » est tentée par défaut ; si elle ne fait rien, ré-enregistre le chemin.
- Export / import des réglages en JSON.
