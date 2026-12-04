# 06 — Solveur, mode tablette

## Objectif

À partir de la zone actuelle et des points de mesure ([05](05-echantillonnage-curseur.md)), calculer la zone qui aurait fait atterrir le curseur au plus près des cibles en moyenne (moindres carrés pondérés).

## Hypothèses

- La tablette est une entrée **absolue** : la position de la main sur la tablette est supposée identique quelle que soit la zone. Changer la zone ne change que la façon dont cette position est projetée à l'écran.
- La zone est un rectangle **sans rotation**. → Q-31
- Par défaut le driver projette la zone sur **tout l'écran principal**. → Q-32
- osu! affiche le playfield centré, avec une hauteur égale à 80 % de la hauteur de l'écran (écran au moins aussi large que 4:3). Un éventuel décalage vertical du playfield est **à vérifier sur échantillon**.

## Modèle

Notations : zone actuelle de centre `(cx, cy)` et de taille `(w, h)` en unités de tablette ; écran de rapport `R = largeur / hauteur`.

Avec les hypothèses ci-dessus, un point de la main `p` donne la position playfield :

```
x = 256 + (480·R / w) · (p_x − cx)
y = 192 + (480   / h) · (p_y − cy)
```

Seul le **rapport d'aspect de l'écran** est nécessaire (pas la résolution exacte), car le facteur écran → playfield s'annule.

Avec une nouvelle zone `(cx', cy', w', h')`, chaque position du curseur `u = c − (256,192)` devient `s ⊙ u + b`, avec `s = (w/w', h/h')` et `b` un décalage en osu!px. On cherche `s` et `b` qui minimisent :

```
Σ poids_i · | s ⊙ u_i + b − v_i |²      (v_i = cible_i − (256,192))
```

## Exigences

- SOL-T-1 — **Ratio conservé (défaut)** : une seule échelle `s` pour X et Y. Solution exacte : avec `ũ`, `ṽ` centrés sur leurs moyennes pondérées, `s = Σ w·(ũ·ṽ) / Σ w·|ũ|²` et `b = v̄ − s·ū`.
- SOL-T-2 — **Ratio libre (option)** : une échelle par axe, même formule axe par axe. Le ratio obtenu est affiché à côté de celui de l'écran.
- SOL-T-3 — Conversion vers la zone : `w' = w / s_x`, `h' = h / s_y`, `cx' = cx − b_x · w' / (480·R)`, `cy' = cy − b_y · h' / 480`.
- SOL-T-4 — **Contrainte physique** : la zone recommandée ne dépasse jamais la surface active de la tablette. Si la taille dépasse, elle est réduite au maximum possible (ratio conservé si l'option est active), puis le décalage est recalculé à échelle fixée ; ensuite le centre est déplacé pour que la zone tienne entièrement sur la tablette. Un avertissement indique que la zone a été contrainte.
- SOL-T-5 — Les points aberrants et ceux hors section sont exclus ; les fins de slider ont le poids défini en [05](05-echantillonnage-curseur.md).
- SOL-T-6 — Sorties : zone recommandée (dans le format et l'unité du profil), échelle `s`, décalage, erreur moyenne actuelle et **erreur prédite** avec la nouvelle zone (en osu!px et en rayons), nombre de points utilisés et exclus.
- SOL-T-7 — Si le gain prédit est faible (par défaut < 3 % d'erreur moyenne), le résultat dit « votre zone actuelle est déjà adaptée » tout en affichant la proposition. → Q-33
- SOL-T-8 — Arrondi de la zone affichée : 0,1 mm, ou unité entière du driver.
- SOL-T-9 — Le calcul est déterministe et prend moins de 100 ms pour un replay de 10 minutes.

## Critères d'acceptation

- **Test synthétique** : à partir d'un replay Autoplay, simuler un joueur dont la zone « idéale » diffère de 10 % en taille et de 5 mm en position ; le solveur retrouve cette zone à 1 % et 0,5 mm près.
- Sur un replay réel, l'erreur prédite est toujours ≤ l'erreur actuelle (sauf si la contrainte physique s'applique).
- La contrainte physique est respectée sur tous les cas de test, y compris une zone actuelle déjà au maximum.
