# 01 — Lecture des replays `.osr`

## Objectif

Extraire d'un fichier `.osr` les métadonnées utiles et la trajectoire du curseur `(x, y, t)` en coordonnées playfield.

## Entrée

Fichier déposé par glisser-déposer (ou sélectionné via un explorateur). Format « legacy » `.osr`, produit par stable et par l'export de lazer.

## Format (rappel)

Little-endian. Les chaînes sont encodées `0x00` (absente) ou `0x0b` + longueur ULEB128 + UTF-8.

| Champ | Type | Usage |
|---|---|---|
| Mode de jeu | byte | Doit valoir 0 (standard) |
| Version du jeu | int | Distingue stable / lazer, versions anciennes |
| MD5 de la beatmap | string | **Clé de recherche de la beatmap** ([03](03-dossier-osu-et-recherche-beatmap.md)) |
| Pseudo du joueur | string | Affichage, historique |
| MD5 du replay | string | Identifiant du replay (doublons dans l'historique) |
| Nombre de 300/100/50/geki/katu/miss | short ×6 | Affichage seulement |
| Score, combo max, perfect | int, short, byte | Affichage seulement |
| Mods | int (champ de bits) | Voir [04](04-mods.md) |
| Barre de vie | string | Ignorée |
| Date | long (ticks Windows) | Date de la partie (historique) |
| Données de replay | int longueur + octets LZMA | **Trajectoire du curseur** |
| ID du score en ligne | long | Affichage / lien éventuel |
| Données supplémentaires | variable | Lazer peut ajouter un bloc d'infos du score, dont ses mods détaillés **(à vérifier sur échantillon)** |

Données de replay décompressées : texte `w|x|y|z` séparé par des virgules. `w` = ms depuis l'image précédente, `x`/`y` = position du curseur (flottants, espace playfield), `z` = touches (ignorées).

## Exigences

- REP-1 — Lire tous les champs ci-dessus ; un fichier tronqué ou invalide donne une erreur explicite, jamais un plantage.
- REP-2 — Décompresser les données LZMA et reconstruire les temps **absolus** par somme cumulée des `w`.
- REP-3 — Ignorer les images spéciales : l'image finale de graine aléatoire (`w = -12345`) et les images de début. Constaté sur un replay stable réel : les premières images sont `(0, 256, -500)` puis `w = -1`, et la suivante a un temps négatif (le curseur avant le début de la musique). Les temps ne sont donc pas strictement croissants au début : trier ou écarter ces images avant l'interpolation.
- REP-4 — Exposer la trajectoire comme une liste triée par temps de `(t_ms, x, y)`. Les touches (`z`) ne sont pas utilisées par le calcul.
- REP-5 — Rejeter les replays qui ne sont pas en mode standard (message : « Seul le mode standard est pris en charge »).
- REP-6 — Rejeter les replays sans données de curseur (par exemple certains replays en ligne incomplets).
- REP-7 — Les temps du replay sont exprimés dans le temps de la beatmap, y compris avec DT : aucune conversion (vérifié, voir Q-10).

## Critères d'acceptation

- Sur des replays réels de stable et de lazer, les métadonnées lues correspondent à celles affichées par le jeu (pseudo, mods, compteurs).
- La trajectoire reconstruite, superposée à la beatmap, suit visiblement les objets (vérification visuelle sur 3 replays au moins).
- Un fichier corrompu, vide ou d'un autre mode produit le bon message d'erreur.
