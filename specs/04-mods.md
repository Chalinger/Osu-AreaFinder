# 04 — Mods

## Principe

Seuls les mods qui changent **la position des objets, leur taille, le temps, ou le contrôle du curseur** touchent le calcul. Les clics étant ignorés, les fenêtres de hit (OD) n'ont **aucun effet**.

Champ de bits stable : NF=1, EZ=2, TD=4, HD=8, HR=16, SD=32, DT=64, RX=128, HT=256, NC=512, FL=1024, Auto=2048, SO=4096, AP=8192, PF=16384, Cinema=4194304, TP=8388608, ScoreV2=536870912. Les mods lazer détaillés viennent du bloc supplémentaire des replays lazer **(à vérifier sur échantillon)**.

## Tableau de décision

| Mod | Effet pris en compte | Décision |
|---|---|---|
| HD, FL, NF, SD, PF, SO, TD, ScoreV2 | Aucun | Ignoré |
| Relax (RX) | Aucun : les clics sont déjà ignorés | Accepté |
| HR | Miroir vertical des objets : `y' = 384 − y` ; CS ×1,3 (plafonné à 10) | Accepté |
| EZ | CS ×0,5 | Accepté |
| DT / NC | Vitesse ×1,5 : aucun effet, les temps du replay sont en temps de beatmap (vérifié, Q-10) | Accepté |
| HT | Vitesse ×0,75, même remarque | Accepté |
| Autopilot (AP) | Le jeu déplace le curseur | **Rejeté** |
| Autoplay, Cinema | Pas de joueur humain | **Rejeté** |
| Target Practice | Objets générés, positions différentes | **Rejeté** |
| Lazer : Mirror | Miroir horizontal, vertical ou les deux (selon réglage) | Accepté |
| Lazer : Difficulty Adjust | CS modifié (seul CS compte) | Accepté |
| Lazer : Wind Up/Down, Adaptive Speed | Vitesse variable : même traitement que DT/HT | Accepté → Q-10 |
| Lazer : Classic, Muted, No Scope, etc. | Aucun effet sur positions | Ignoré |
| Lazer : Random, Magnetised, Repel, Transform, Wiggle, Grow/Deflate, Approach Different, Depth, Bubbles, Freeze Frame… | Positions modifiées, aléatoires ou dépendantes du curseur | **Rejeté** → Q-15 |
| Mod lazer inconnu | — | **Rejeté** avec son nom dans le message |

## Exigences

- MOD-1 — Appliquer les transformations dans cet ordre : CS (taille) → empilement → miroirs (HR / Mirror). L'ordre exact empilement/miroir est **à vérifier sur échantillon** (direction des piles avec HR).
- MOD-2 — Un replay rejeté affiche la liste des mods responsables.
- MOD-3 — Les mods du replay sont affichés dans le résultat et l'historique.

## Critères d'acceptation

- Un replay HR réel donne une erreur moyenne du même ordre de grandeur que le même joueur sans HR (preuve que le miroir est bien appliqué).
- Un replay Autopilot, Autoplay ou avec un mod de la liste rejetée est refusé avec le bon message.
