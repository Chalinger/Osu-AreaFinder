# Specs — OsuAreaFinder

Ce dossier décrit **ce que** l'application doit faire, domaine par domaine. Il ne décide pas du design visuel (futur `design.md`) ni du découpage en tickets (étape suivante).

Source : la description vivante « OsuAreaFinder — Description (FR) » (Claude Doc). En cas d'écart, la décision la plus récente de Victor l'emporte et la spec est mise à jour.

## Index

| Fichier | Domaine |
|---|---|
| [00-vision-perimetre.md](00-vision-perimetre.md) | Vision, périmètre, hors périmètre, principes techniques |
| [01-replay-osr.md](01-replay-osr.md) | Lecture des replays `.osr` |
| [02-beatmap-osu.md](02-beatmap-osu.md) | Lecture des beatmaps `.osu` et positions réelles des objets |
| [03-dossier-osu-et-recherche-beatmap.md](03-dossier-osu-et-recherche-beatmap.md) | Dossier osu!, détection stable/lazer, recherche de la beatmap d'un replay |
| [04-mods.md](04-mods.md) | Mods : effet sur le calcul, acceptation ou rejet |
| [05-echantillonnage-curseur.md](05-echantillonnage-curseur.md) | Position du curseur évaluée pour chaque objet, sélection d'une section |
| [06-solveur-tablette.md](06-solveur-tablette.md) | Calcul de la zone de tablette optimale |
| [07-solveur-souris.md](07-solveur-souris.md) | Calcul de la sensibilité souris optimale |
| [08-profil-et-unites.md](08-profil-et-unites.md) | Profil joueur, matériel, unités et formats de zone |
| [09-interface-et-parcours.md](09-interface-et-parcours.md) | Écrans, parcours utilisateur, résultats, historique |
| [10-application-driver.md](10-application-driver.md) | Application automatique de la zone dans le driver |
| [11-compte-site-web.md](11-compte-site-web.md) | Compte de l'app, connexion osu!, serveur, site web |
| [QUESTIONS.md](QUESTIONS.md) | **Questions ouvertes, chacune avec une réponse proposée par défaut** |

## Conventions

- **Exigences** numérotées par domaine (`REP-1`, `SOL-T-3`…) pour pouvoir les citer dans les tickets.
- **Critères d'acceptation** en fin de fichier : ce qui sera vérifié pour dire qu'une fonctionnalité est faite.
- Les points encore ouverts sont signalés `→ Q-xx` et détaillés dans [QUESTIONS.md](QUESTIONS.md). Tant qu'une question n'est pas tranchée, **la réponse par défaut s'applique**.
- Les faits techniques marqués **(à vérifier sur échantillon)** seront confirmés avec de vrais fichiers `.osr`/`.osu` avant d'écrire le code concerné.

## Glossaire

| Terme | Sens |
|---|---|
| Playfield | Espace de jeu d'osu! standard : 512 × 384 unités osu! (« osu!px »). |
| Objet | Hit object de la beatmap : cercle, slider, spinner. |
| Point de mesure | Couple (position du curseur, position de la cible) à un instant donné ; un cercle donne 1 point, un slider en donne 2 (tête, fin). |
| Erreur | Vecteur cible → curseur d'un point de mesure, en osu!px. |
| Zone (area) | Rectangle de la surface de la tablette mappé sur l'écran. |
| Zone actuelle / recommandée | Zone saisie par le joueur / zone calculée par le solveur. |
| Analyse | Un calcul complet sur un replay (ou une section) avec son résultat. |
| Stable / lazer | Les deux clients osu! (l'ancien et le nouveau). |
