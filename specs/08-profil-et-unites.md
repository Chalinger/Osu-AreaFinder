# 08 — Profil joueur, matériel et unités

## Objectif

Stocker le matériel et les réglages actuels du joueur, dont le solveur a besoin, et l'historique de ses analyses.

## Contenu du profil

- PRO-1 — **Mode d'entrée** : tablette ou souris, choisi dans les **paramètres** ; le calcul utilise ce mode. Les réglages des deux modes sont conservés et changer de mode ne les efface pas (Q-50).
- PRO-2 — **Écran** : résolution de l'écran principal (pré-remplie par détection), utilisée pour le rapport d'aspect.
- PRO-3 — **Tablette** :
  - modèle, choisi dans la liste ci-dessous (pré-remplit taille et résolution) ou « Autre » en saisie libre (Q-51) ;
  - taille physique de la surface active (largeur × hauteur) ;
  - zone actuelle ;
  - driver utilisé (OpenTabletDriver, Wacom, autre) ;
  - résolution de la tablette (unités du driver par mm), nécessaire seulement si l'unité « unités du driver » est choisie.
- PRO-4 — **Souris** : DPI, multiplicateur de sensibilité osu!, raw input oui/non, sensibilité Windows si raw input désactivé.
- PRO-5 — **Historique des analyses** ([09](09-interface-et-parcours.md)).

## Unités et formats de zone

- PRO-6 — Unité choisie par le joueur : **mm** ou **unités du driver**. Valeur par défaut : mm.
- PRO-7 — Format de saisie : **Top / Bottom / Left / Right** (bords de la zone, comme dans la maquette Figma du profil). → Q-52 (proposer aussi largeur / hauteur / centre, format d'OpenTabletDriver)
- PRO-8 — En interne, la zone est toujours stockée en **mm, centre + taille**. Les conversions vers l'affichage sont faites par une seule fonction, testée dans les deux sens.
- PRO-9 — Repère : origine en haut à gauche de la surface active, X vers la droite, Y vers le bas.
- PRO-10 — Validation à la saisie : la zone tient dans la surface active, largeur et hauteur > 0, Left < Right, Top < Bottom.
- PRO-11 — Changer d'unité convertit les valeurs affichées sans modifier la zone.

## Stockage

- PRO-12 — Profil enregistré localement (fichier de config dans le dossier de données de l'app). Synchronisé avec le serveur si le joueur est connecté ([11](11-compte-site-web.md)).
- PRO-13 — Un profil unique par installation.

## Liste des modèles de tablette (Q-51)

Modèles les plus cités chez les joueurs osu! (wiki osu! « Tablet purchase », articles Wacom sur les tablettes des meilleurs joueurs). Les dimensions sont des valeurs courantes **à vérifier** contre les fichiers de configuration d'OpenTabletDriver, qui listent la surface et la résolution exactes de chaque modèle et serviront de source pour la liste.

| Modèle | Surface active (mm, approx.) | Résolution (lignes/mm, approx.) |
|---|---|---|
| Wacom One by Wacom S (CTL-472) | 152 × 95 | 100 |
| Wacom One by Wacom M (CTL-672) | 216 × 135 | 100 |
| Wacom Intuos Pen S (CTL-480) | 152 × 95 | 100 |
| Wacom Intuos S (CTL-4100) | 152 × 95 | 100 |
| Wacom Intuos M (CTL-6100) | 216 × 135 | 100 |
| Wacom Intuos Pen S (CTL-470 / 471) | 147 × 92 | 100 |
| Wacom Intuos Pro S (PTH-460) | 160 × 100 | 200 |
| XP-Pen Star G640 | 152 × 102 | 200 |
| Huion H430P | 122 × 76 | 200 |
| Huion H640P | 160 × 100 | 200 |
| Gaomon S620 | 165 × 102 | 200 |
| Veikk S640 | 152 × 102 | 200 |
| osu!tablet (Huion) | à compléter | à compléter |

La liste est une donnée (fichier), pas du code : on peut ajouter un modèle sans nouvelle version de la logique.

## Critères d'acceptation

- Saisir une zone en Top/Bottom/Left/Right en mm, passer en unités du driver puis revenir donne exactement les mêmes valeurs (à l'arrondi près).
- Une zone qui dépasse la tablette est refusée avec un message sur le champ concerné.
