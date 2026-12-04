# 05 — Position du curseur pour chaque objet, et section analysée

## Principe

C'est l'aim qui est évalué : **tout replay est traité comme en Relax** et les clics sont ignorés. Un cercle manqué faute de clic alors que le curseur était dessus compte normalement.

## Points de mesure

- ECH-1 — **Cercle** : position du curseur au temps du cercle, interpolée linéairement entre les deux images du replay qui l'encadrent, comparée au centre (position affichée, après empilement et mods).
- ECH-2 — **Slider, tête** : comme un cercle, au temps de début.
- ECH-3 — **Slider, fin** : position du curseur au temps de fin, comparée à la position de fin réelle (répétitions comprises). Ces points sont plus bruités (osu! est tolérant sur la fin) : poids par défaut **0,5** dans les solveurs. → Q-20
- ECH-4 — **Spinners** : exclus.
- ECH-5 — Les ticks et les retours (repeats) des sliders ne donnent pas de point de mesure. → Q-20
- ECH-6 — Chaque point garde : temps, type (cercle / tête / fin), position cible, position curseur, erreur (vecteur et norme, en osu!px et en rayons), poids.

## Points aberrants

- ECH-7 — Un point dont l'erreur dépasse un seuil (par défaut **3 rayons** de cercle) est considéré comme aberrant (joueur perdu, pause, objet raté volontairement). Il est exclu du solveur et affiché à part. → Q-21

## Limite connue

Un joueur qui vise un peu en avance ou en retard est déjà en mouvement à l'instant mesuré. Sur beaucoup d'objets, l'effet se compense en grande partie. Amélioration possible plus tard : point le plus proche dans une petite fenêtre autour de l'instant.

## Section analysée

- ECH-8 — Le joueur choisit un **début et une fin** (en temps) sur une frise du replay ; par défaut tout le replay.
- ECH-9 — La frise montre la **densité d'objets** dans le temps, pour repérer les passages intenses. → Q-22
- ECH-10 — Seuls les objets dont le temps est dans la section donnent des points.
- ECH-11 — Minimum de points pour lancer le calcul : par défaut **50** ; en dessous, le calcul est bloqué avec une explication. → Q-23

## Critères d'acceptation

- Sur un replay Autoplay (accepté uniquement par les tests du moteur, il reste rejeté dans l'app), l'erreur moyenne est proche de 0 (< 2 osu!px).
- Restreindre la section change le nombre de points et le résultat, et ne garde que les objets de l'intervalle.
