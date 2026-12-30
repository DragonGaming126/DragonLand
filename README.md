# Push-up Challenge Tracker — 2027

## Lancer sur PC

1. Décompresser l'archive.
2. Ouvrir le dossier `pushup-challenge-tracker`.
3. Double-cliquer sur `index.html`.

La navigation, le thème, le profil, le calendrier, les statistiques et les fonctions de saisie sont prévus pour fonctionner en ouverture locale (`file://`).

## Caméra

L'accès caméra est bloqué ou limité par certains navigateurs lorsque la page est ouverte directement depuis un fichier. Pour tester la caméra, lancer un serveur local depuis ce dossier :

```bash
python -m http.server 8000
```

Puis ouvrir `http://localhost:8000` dans Chrome ou Edge et autoriser la caméra. Une connexion Internet est nécessaire pour charger MediaPipe depuis son CDN.

## Publication GitHub Pages

Importer le contenu de ce dossier à la racine du dépôt GitHub, puis activer GitHub Pages dans Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

## Données

Les données sont stockées dans le navigateur sur l'appareil utilisé. Elles ne sont pas synchronisées entre appareils. Utiliser l'export JSON pour faire une sauvegarde.
