# 03 — Dossier osu! et recherche de la beatmap

## Objectif

Retrouver automatiquement le fichier `.osu` qui correspond à un replay, à partir du MD5 de beatmap stocké dans le replay.

## Configuration du dossier

- DOS-1 — Dans les paramètres, le joueur indique le chemin de son dossier osu!. L'app propose les emplacements par défaut s'ils existent (stable : `%LOCALAPPDATA%\osu!` ; lazer : `%APPDATA%\osu`).
- DOS-2 — Détection de la version à la saisie :
  - **stable** si le dossier contient `osu!.exe` et `Songs/` ;
  - **lazer** s'il contient `client.realm` et `files/`.
  - Si aucune règle ne s'applique ou si les deux s'appliquent, la version est demandée.
- DOS-3 — Le joueur peut configurer **un dossier stable et un dossier lazer** en même temps. → Q-12
- DOS-4 — Le dossier est vérifié à chaque démarrage ; s'il n'existe plus, un bandeau invite à le corriger.

## Recherche de la beatmap

- DOS-5 — **Stable** : lire `osu!.db` (index MD5 → dossier + nom de fichier). Si la lecture échoue, parcourir `Songs/**/*.osu` et calculer les MD5.
- DOS-6 — **Lazer** : la base `client.realm` est difficile à lire hors de .NET. Par défaut, l'app construit son propre index en parcourant `files/` (les fichiers commençant par `osu file format`), en calculant leur MD5, et le garde en cache ; le cache est mis à jour de façon incrémentale. → Q-13
- DOS-7 — Si la beatmap est introuvable localement : proposer (a) de la télécharger via l'API osu! (recherche par checksum) si le joueur est connecté, (b) de déposer le `.osu` à la main. → Q-14
- DOS-8 — Vérifier que le MD5 du fichier trouvé est bien celui du replay ; sinon (beatmap mise à jour depuis la partie), le signaler et ne pas analyser.

## Critères d'acceptation

- Avec un dossier stable réel, un replay de la bibliothèque est associé à la bonne difficulté en moins de 2 s (hors premier indexage).
- Avec un dossier lazer réel, même résultat après l'indexage initial ; l'indexage initial affiche une progression.
- Un replay dont la beatmap manque mène au parcours de secours (téléchargement ou dépôt manuel).
