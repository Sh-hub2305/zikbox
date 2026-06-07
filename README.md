# ZikBox — Guide de démarrage

## Structure des fichiers
```
index.html    → l'appli complète
manifest.json → installation sur téléphone/PC
sw.js         → mode hors-ligne
icon-192.png  → icône appli
icon-512.png  → icône appli (grande)
README.md     → ce fichier
```

## Mise en ligne (GitHub Pages — gratuit)

1. Va sur github.com → crée un compte
2. Nouveau dépôt → nomme-le `zikbox` → Public
3. Upload tous les fichiers de ce dossier
4. Settings → Pages → Branch: main → Save
5. Ton appli est sur : `https://TONPSEUDO.github.io/zikbox`

## Connecter Google Drive

### Étape 1 — Créer une clé API
1. Va sur console.cloud.google.com
2. Crée un projet (bouton en haut, "Nouveau projet")
3. APIs et services → Bibliothèque → cherche "Google Drive API" → Activer
4. APIs et services → Identifiants → Créer des identifiants → Clé API
5. Copie la clé API

### Étape 2 — Créer un Client ID
1. Identifiants → Créer des identifiants → ID client OAuth
2. Type : Application Web
3. Origines autorisées : ajoute ton URL GitHub Pages
4. Copie le Client ID

### Étape 3 — Configurer ZikBox
1. Ouvre ZikBox dans le navigateur
2. Clique "Connecter Google Drive"
3. Colle ta clé API quand demandé
4. Colle ton Client ID quand demandé
5. Autorise l'accès → ta bibliothèque se charge !

## Organiser ta musique sur Drive

Crée un dossier nommé exactement **ZikBox** sur ton Drive.
Nomme tes fichiers : `Artiste - Titre.mp3`
Exemple : `Daft Punk - Get Lucky.mp3`

ZikBox lit automatiquement ce format pour afficher artiste et titre séparément.

## Installer sur téléphone

**Android :** ouvre l'URL dans Chrome → menu ⋮ → "Ajouter à l'écran d'accueil"
**iPhone :** ouvre dans Safari → partager → "Sur l'écran d'accueil"
**PC :** ouvre dans Chrome/Edge → icône d'installation dans la barre d'adresse
