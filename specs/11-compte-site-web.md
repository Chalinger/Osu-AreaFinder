# 11 — Compte de l'app, serveur et site web

## Principe

L'app a **son propre compte**, distinct du compte osu!. Un **site web**, développé en parallèle, répertorie les joueurs et leurs réglages. Le compte sert à synchroniser le profil et l'historique, et à apparaître sur le site. L'analyse reste possible sans compte.

## Création de compte et connexion

- CPT-1 — Connexion avec le compte osu! via **OAuth de l'API osu! v2** (scope `identify`). L'API ne donne pas l'email : le compte est rattaché à **l'identifiant osu!**, lu par le serveur avec `/me` après la connexion. L'identifiant n'est jamais saisi par l'utilisateur.
- CPT-2 — Déroulé : l'app ouvre le navigateur sur la page d'autorisation d'osu! ; osu! renvoie un code au **serveur de l'app** (le secret client reste sur le serveur) ; le serveur crée ou retrouve le compte, puis transmet une **session** à l'app (lien profond ou attente côté app). → Q-80
- CPT-3 — Session longue durée : jeton enregistré de façon sécurisée sur l'ordinateur (coffre du système : Gestionnaire d'identification Windows, Trousseau macOS…). Pas de reconnexion à chaque ouverture. Durée et renouvellement : → Q-81
- CPT-4 — Compte « maison » (email + mot de passe) en plus de la connexion osu! : → Q-82 (par défaut, pas en v1).
- CPT-5 — Déconnexion depuis l'app ; suppression du compte et de ses données depuis le site ou l'app.

## Synchronisation

- CPT-6 — Données synchronisées : profil matériel, zone ou sensibilité actuelle, historique des analyses (résultats chiffrés, pas les fichiers replay). → Q-83
- CPT-7 — En cas de conflit (deux ordinateurs), la modification la plus récente l'emporte.
- CPT-8 — Hors ligne, l'app fonctionne et synchronise au retour du réseau.

## Site web

- CPT-9 — Page liste : joueurs (pseudo et avatar osu!, pays), mode d'entrée, modèle de tablette, zone actuelle (ou sensibilité). Recherche par pseudo, tri et filtres (modèle, pays). → Q-84
- CPT-10 — Page joueur : réglages actuels et évolution (historique des zones).
- CPT-11 — Visibilité : par défaut, un joueur connecté **apparaît** sur le site ; un réglage permet de se rendre invisible. → Q-85
- CPT-12 — Connexion au site avec le même compte (OAuth osu!) pour gérer son profil public.

## Serveur

- CPT-13 — API HTTPS en Rust ; base de données relationnelle. Stack exacte : → Q-01
- CPT-14 — Le calcul ne se fait jamais sur le serveur : il ne reçoit que des résultats.
- CPT-15 — Hébergement : → Q-86

## Critères d'acceptation

- Un joueur se connecte via osu! depuis l'app, ferme l'app, la rouvre : il est toujours connecté.
- Connaître l'identifiant osu! d'un autre joueur ne permet ni de se connecter à son compte ni de modifier son profil.
- Un joueur rendu invisible n'apparaît plus sur le site.
