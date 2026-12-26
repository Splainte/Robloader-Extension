# Robloader Extension — guide de travail

Guide pour toute IA qui travaille sur le projet (Claude, Codex, Gemini…). Le mainteneur n'est pas
développeur : lui répondre en français, simplement, sans jargon.

Panneau Adobe Premiere Pro (**CEP**) : on colle une URL, la vidéo est téléchargée, convertie si besoin, puis
importée dans le projet ouvert. Variante simplifiée de l'app
[Robloader](https://github.com/Splainte/Robloader). Comportement détaillé (destination, règles de
conversion, encodeurs) : [README.md](README.md).

## État (2026-12-26)
v1.2.2 publiée le 17/08/2026. Premiere Pro 2020 (14.0) et suivants, Windows et macOS.

## Architecture
- `CSXS/manifest.xml` : déclaration du panneau, Node.js activé, **source du numéro de version**.
- `index.html`, `css/style.css` : interface.
- `js/main.js` : tout le reste. Recherche des binaires, cookies, téléchargement, conversion, file
  d'attente (2 en parallèle), mise à jour.
- `jsx/robloader.jsx` : pont ExtendScript, limité au chemin du projet et à l'import dans le chutier.
- `bin/` : yt-dlp, ffmpeg, ffprobe et deno, **non versionnés** ([bin/README.md](bin/README.md)).
- `installer/robloader.iss` : installeur Windows. `install/` : installation macOS et installation de
  développement sous Windows.

CEP plutôt qu'UXP : le panneau doit lancer des programmes externes, ce que Node permet directement.

## Commandes
```bash
bash bin/fetch-binaries.sh            # binaires macOS
bash install/install-macos.sh         # installe la dernière version sur macOS
node --check js/main.js               # vérifie la syntaxe
```
Windows : `bin/fetch-binaries.ps1`, puis `install\install-windows.bat`. Il n'y a pas de tests
automatisés : le vrai test se fait dans Premiere, à redémarrer après l'installation.

## Publier une version
1. Changer le numéro aux **deux endroits** de `CSXS/manifest.xml` (`ExtensionBundleVersion` et `Version` de
   l'extension), puis PR vers `main`.
2. Après fusion, pousser un tag `vX.Y.Z` : `.github/workflows/release.yml` vérifie le numéro, compile
   l'installeur et **publie** la release, aussitôt proposée par le bouton de mise à jour.
3. Ne pas créer la release à la main : le workflow échouerait en voulant la créer à son tour.

## Pièges connus (ne pas réintroduire)
- **Conversion forcée par défaut** : Premiere affiche parfois des blocs corrompus sur le H.264 de YouTube
  alors que le fichier est sain. Le ré-encodage en H.265 évite ce défaut.
- **Annulation** : tuer tout l'arbre de processus (`killTree`), car yt-dlp lance ffmpeg. La promesse se
  règle sur `exit`, pas seulement sur `close`, sinon la file reste bloquée. Ignorer les lignes reçues après
  l'annulation, sinon le texte « Annulé » est écrasé.
- **Extrait** : toujours ré-encoder, une copie déborde sur l'image clé voisine.
- **Encodeurs** : être listé par ffmpeg ne prouve pas qu'un encodeur marche. On les essaie sur le vrai
  fichier, puis on retient celui qui réussit (`h265Candidates`, `rememberEncoder`).
- **yt-dlp** : garder `--force-ipv4` et les clients `default,android_vr,web_embedded`. Il se met à jour
  à l'ouverture du panneau, et la file attend la fin (`ytdlpReady`).
- **Cookies** : un `cookies.txt` à la racine de l'extension passe avant ceux du navigateur.
- **Syntaxe** : le panneau tourne sur de vieux Chromium (CEP 9). Pas de `?.` ni de `??` : le fichier ne se
  charge plus, sans message. Le code s'en tient à `var` et aux fonctions classiques.
- **ExtendScript** est en ES3 : pas de `JSON`, `let` ni fonctions fléchées.
- Ne jamais mémoriser un chemin absolu : tout se recalcule depuis le `.prproj` ouvert.

## Règles de travail
- Une branche par sujet, PR vers `main`, jamais de commit direct. Fusion seulement sur accord du mainteneur.
- Dépôt **public** : aucun secret, donnée personnelle ni information interne dans le code, les commits ou les PR.
