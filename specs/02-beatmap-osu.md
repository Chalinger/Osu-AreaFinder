# 02 — Lecture des beatmaps `.osu`

## Objectif

Obtenir, pour chaque objet, la **position réellement affichée** à l'écran et son **temps**, y compris la fin des sliders.

## Sections du fichier utilisées

| Section | Champs utilisés |
|---|---|
| `[General]` | `Mode` (doit valoir 0), `StackLeniency` |
| `[Metadata]` | Titre, artiste, difficulté, créateur, `BeatmapID` (affichage, historique) |
| `[Difficulty]` | `CircleSize`, `ApproachRate`, `SliderMultiplier`, `SliderTickRate` |
| `[TimingPoints]` | Durée de temps (BPM) et vélocité des sliders (points hérités) |
| `[HitObjects]` | Type, position, temps, chemin et longueur des sliders, répétitions |

La version du format (`osu file format vXX`) est lue : certaines règles en dépendent (empilement, notamment).

## Exigences

- MAP-1 — Lire les cercles, sliders et spinners avec leur position `(x, y)` et leur temps.
- MAP-2 — **Sliders** : calculer le chemin réel (types linéaire, bézier, cercle parfait, catmull) tronqué à la longueur déclarée, puis :
  - temps de fin = début + durée × nombre de passages, où la durée d'un passage = longueur / (`SliderMultiplier` × 100 × vélocité) × durée d'un temps ;
  - position de fin = fin du chemin si le nombre de passages est impair, début du chemin sinon.
- MAP-3 — **Empilement (stacking)** : appliquer l'algorithme d'empilement d'osu! (selon `StackLeniency`, AR et version du format) et décaler les objets empilés comme le jeu les affiche. Le décalage dépend de la taille des cercles (CS). Sans cela, les objets empilés seraient comparés à une mauvaise position. → Q-11
- MAP-4 — Les spinners sont lus mais exclus du calcul ([05](05-echantillonnage-curseur.md)).
- MAP-5 — Calculer le rayon des cercles : `r = 54,4 − 4,48 × CS` (osu!px), après application des mods ([04](04-mods.md)). Il sert à l'empilement et à exprimer l'erreur « en rayons ».
- MAP-6 — Les modifications de position dues aux mods (HR, Mirror…) sont appliquées **après** la lecture, par le module des mods.
- MAP-7 — Calculer le MD5 du fichier `.osu` (pour la recherche dans le dossier osu!).
- MAP-8 — Rejeter une beatmap qui n'est pas en mode standard, ou dont la conversion échoue, avec un message clair.

## Critères d'acceptation

- Pour un jeu de beatmaps de référence (avec sliders de chaque type, répétitions, empilements), positions et temps calculés concordent avec ceux d'osu! à ±1 osu!px et ±1 ms.
- Le contrôle peut se faire en comparant à la trajectoire d'un replay en mode Autoplay ou à une bibliothèque de référence.
