# 07 — Solveur, mode souris

## Objectif

Recommander un **multiplicateur de sensibilité osu!** (une seule valeur, sans décalage) en comparant l'amplitude des mouvements du curseur à la distance réelle entre objets.

## Hypothèses

- La souris est une entrée **relative** : seul compte le mouvement entre deux objets.
- Changer le multiplicateur multiplie tous les déplacements du curseur par le même facteur (vrai si l'accélération est désactivée).

## Modèle

Pour chaque saut entre deux points de mesure consécutifs `i → i+1` :
`d_c = curseur_{i+1} − curseur_i` (mouvement réel), `d_t = cible_{i+1} − cible_i` (mouvement nécessaire).

On cherche le facteur `r` qui minimise `Σ poids · | r·d_c − d_t |²`, soit :

```
r = Σ poids · (d_c · d_t) / Σ poids · |d_c|²
multiplicateur recommandé = multiplicateur actuel × r
```

`r > 1` : le joueur manque systématiquement de distance, sensibilité trop basse ; `r < 1` : il dépasse, sensibilité trop haute.

## Exigences

- SOL-S-1 — Sauts retenus : les deux points sont valides (non aberrants, dans la section), `|d_t|` ≥ 2 rayons (exclut piles et streams serrés), et l'écart de temps ≤ 1 000 ms (exclut pauses et transitions). → Q-40
- SOL-S-2 — Poids d'un saut = produit des poids de ses deux points (fins de slider à 0,5).
- SOL-S-3 — Le multiplicateur recommandé est borné à la plage du jeu (stable et lazer, **à vérifier**) et arrondi à 0,01.
- SOL-S-4 — Si le raw input est désactivé et que l'option Windows « Améliorer la précision du pointeur » est active, afficher un avertissement : l'accélération fausse le calcul. → Q-41
- SOL-S-5 — Le DPI, la sensibilité Windows et la résolution servent seulement à **l'affichage** (par exemple « distance de souris pour traverser le playfield », équivalent en DPI), pas au calcul de `r`. → Q-42
- SOL-S-6 — Sorties : multiplicateur actuel et recommandé, `r` en pourcentage (« +8 % »), nombre de sauts utilisés, erreur moyenne de distance avant/après prédite.
- SOL-S-7 — Même règle de « gain faible » que la tablette ([06](06-solveur-tablette.md), SOL-T-7).

## Critères d'acceptation

- **Test synthétique** : à partir d'un replay Autoplay, multiplier tous les déplacements par 0,9 ; le solveur recommande ×1,11 (±1 %).
- Les sauts exclus (courts, longs dans le temps) sont comptés et affichés.
