# 09 — Interface et parcours utilisateur

Ce fichier décrit les écrans et leur comportement. Le rendu visuel suivra `design.md`, tiré des maquettes Figma de Victor (étape suivante).

## Premier lancement

- UI-1 — Assistant court : (1) dossier osu! ([03](03-dossier-osu-et-recherche-beatmap.md)), (2) mode d'entrée et matériel ([08](08-profil-et-unites.md)), (3) connexion facultative ([11](11-compte-site-web.md)). Chaque étape peut être faite plus tard depuis les paramètres ou le profil, sauf le dossier osu! et le profil matériel, nécessaires pour analyser.

## Analyse

- UI-2 — **Dépôt du replay** : zone de glisser-déposer + bouton « Parcourir ». Fichiers acceptés : `.osr`. Un mauvais fichier affiche l'erreur sans quitter l'écran.
- UI-3 — **Résumé du replay** : beatmap (titre, difficulté, créateur), joueur, date, mods, précision. Message clair si la beatmap est introuvable ou si un mod est rejeté.
- UI-4 — **Choix de la section** : frise du replay avec densité d'objets, deux poignées début/fin, nombre de points retenus affiché en direct.
- UI-5 — **Lancer le calcul** : bouton désactivé si le profil est incomplet ou s'il y a trop peu de points (avec la raison).
- UI-6 — Une analyse = un replay (pas de multi-replay, Q-60).

## Résultats

- UI-7 — **Nuage de points** : erreurs curseur − cible ramenées au centre (une croix par point, couleurs différentes pour cercles, têtes et fins de slider, aberrants grisés), avec le cercle du rayon pour échelle. → Q-61
- UI-8 — **Zone avant/après** (tablette) : dessin de la surface de la tablette avec la zone actuelle et la zone recommandée superposées, et valeurs chiffrées dans le format du profil.
- UI-9 — **Sensibilité avant/après** (souris) : valeurs et pourcentage de changement.
- UI-10 — **Chiffres clés** : erreur moyenne actuelle et prédite, nombre de points, avertissements (zone contrainte, gain faible, accélération Windows).
- UI-11 — **Actions** : « Appliquer dans le driver » ([10](10-application-driver.md)), « Copier les valeurs », « Enregistrer comme zone actuelle ».

## Historique

- UI-12 — Chaque analyse terminée est enregistrée automatiquement dans le profil.
- UI-13 — Liste de **cartes, triées par date** (plus récente en premier) : beatmap, date, mods, zone ou sensibilité avant → après, gain prédit.
- UI-14 — Ouvrir une carte réaffiche le résultat complet, sans relancer le calcul.
- UI-15 — Supprimer une carte est possible. Les doublons sont acceptés : chaque analyse crée sa propre carte, même pour un replay déjà analysé (Q-62).

## Paramètres

- UI-16 — Mode d'entrée (tablette ou souris), dossier(s) osu! et version, langue, unité par défaut, compte (connexion, déconnexion, option « Profil public »), options avancées du solveur (ratio libre, poids des fins de slider, seuil des aberrants).

## Critères d'acceptation

- Le parcours complet dépôt → résultat se fait en moins de 5 clics une fois le profil rempli.
- Toutes les erreurs listées dans les specs 01 à 08 ont un message lisible dans l'interface.
