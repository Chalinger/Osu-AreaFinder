# 00 — Vision et périmètre

## Vision

Application de bureau pour joueurs d'osu! (mode standard) jouant à la **tablette** ou à la **souris**. À partir d'un replay que le joueur juge précis en aim, elle recommande :

- en mode tablette : une **zone de tablette** (taille + position) ;
- en mode souris : un **multiplicateur de sensibilité** osu!.

La recommandation est calculée **directement à partir des réglages actuels** : on mesure l'écart entre le curseur et chaque objet, puis on cherche les réglages qui auraient réduit cet écart en moyenne. Il n'y a pas de comparaison automatique entre deux replays.

C'est **l'aim** qui est évalué, pas la performance : les clics sont ignorés (voir [05](05-echantillonnage-curseur.md)).

## Périmètre (v1)

- VIS-1 — Analyse d'un replay `.osr` osu! standard, issu de stable ou de lazer.
- VIS-2 — Beatmap retrouvée automatiquement dans le dossier osu! du joueur.
- VIS-3 — Choix d'une section du replay à analyser.
- VIS-4 — Recommandation de zone (tablette) ou de sensibilité (souris), avec visualisation avant/après.
- VIS-5 — Profil joueur : matériel, réglages actuels, historique des analyses.
- VIS-6 — Application automatique de la zone dans le driver (OpenTabletDriver, Wacom).
- VIS-7 — Compte de l'app (connexion osu! possible), synchronisé avec un site web public listant les joueurs et leurs réglages.

## Hors périmètre

- Modes taiko, catch et mania.
- Analyse en direct pendant la partie : uniquement sur replays.
- Évaluation de la précision rythmique (timing des clics).
- Comparaison automatique de deux replays (avant/après un changement de zone).
- Analyse combinant plusieurs replays (Q-60).

## Principes techniques

- PRN-1 — **Rust partout**, sauf là où Rust est mal adapté (l'interface). Stack retenue (Q-01) : **Tauri 2** + interface **TypeScript/React** pour l'app ; serveur **Axum + PostgreSQL** ; site web en TypeScript/React avec un design propre au site.
- PRN-2 — Toute la logique de calcul (parsing, échantillonnage, solveurs, conversions d'unités) vit dans une **bibliothèque Rust indépendante de l'interface**, testable seule avec de vrais fichiers `.osr`/`.osu`.
- PRN-3 — L'app fonctionne **hors ligne et sans compte** pour l'analyse ; le compte et le site ne servent qu'à la synchronisation et au partage.
- PRN-4 — Plateforme cible : Windows en v1, macOS et Linux ensuite (Q-02).
- PRN-5 — Langue de l'interface : anglais et français en v1, textes externalisés pour ajouter d'autres langues facilement (Q-03).

## Critères d'acceptation globaux

- Un joueur sans compte peut installer l'app, configurer son dossier osu!, déposer un replay et obtenir une recommandation.
- Le même replay et les mêmes réglages donnent toujours le même résultat (calcul déterministe).
