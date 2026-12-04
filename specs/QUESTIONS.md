# Questions et décisions

**Statut au 05/12/2026 : toutes les questions sont tranchées par Victor.** Sauf mention « Décision », la réponse par défaut a été retenue telle quelle. Les incohérences I-1 à I-6 sont validées et leurs corrections appliquées.

Nouvelle question : ajouter une entrée Q-xx avec une réponse proposée, et la signaler à Victor.

## Incohérences relevées dans la description

| # | Constat | Correction proposée |
|---|---|---|
| I-1 | « Concept principal » dit que les entrées sont les positions du curseur « à chaque clic/appui de touche », alors que la section sur la position du curseur dit que les clics sont ignorés. | Les specs suivent la règle la plus récente : position au temps de l'objet, clics ignorés. Corriger la phrase du concept principal. |
| I-2 | La zone actuelle est décrite en « décalage x/y, largeur, hauteur », le profil en « Top, Bottom, Left, Right ». | Saisie en Top/Bottom/Left/Right, stockage interne centre + taille en mm (voir Q-52). |
| I-3 | Le tableau des mods cite OD (fenêtres de hit) pour HR et EZ. | Sans effet, puisque les clics sont ignorés. Seul CS compte (empilement, erreur en rayons). |
| I-4 | Le calcul tablette suppose de connaître la projection zone → écran, que le profil ne demande pas. | Ajout au profil de la résolution de l'écran (pré-remplie) et de l'hypothèse « zone projetée sur tout l'écran » (Q-32). |
| I-5 | L'empilement (stacking) des objets n'est pas mentionné ; sans lui, les objets empilés sont comparés à une mauvaise position. | Ajouté dans [02](02-beatmap-osu.md) (Q-11). |
| I-6 | « Unités du driver » sans résolution de tablette : impossible de convertir en mm. | Résolution demandée dans le profil si cette unité est choisie. |

## Général

- **Q-01 — Runtime et frontend ?** Défaut : **Tauri 2** (app de bureau en Rust) avec une interface **web (TypeScript + React)**, l'interface étant le cas où Rust est mal adapté et les maquettes Figma se reproduisant plus fidèlement en web. Moteur de calcul en crate Rust séparée. Serveur en Rust (**Axum** + **PostgreSQL**), site web avec la même stack front que l'app. Alternative 100 % Rust : Leptos ou Dioxus à la place de React.
  **Décision** : défaut retenu. Le site web aura un **design réimaginé**, distinct de celui de l'app (il ne réutilise pas les écrans de l'app).
- **Q-02 — Plateformes ?** Défaut : Windows en v1 ; macOS et Linux ensuite (lazer et OpenTabletDriver y existent).
- **Q-03 — Langue de l'interface ?** Défaut : anglais et français dès la v1 (la communauté osu! est internationale), textes externalisés.
  **Décision** : défaut retenu (EN + FR en v1). D'autres langues seront ajoutées plus tard, autant que possible : prévoir l'ajout d'une langue sans toucher au code.

## Lecture des fichiers et beatmaps

- **Q-10 — Temps des replays avec DT/HT (et Wind Up/Down) ?** ✅ **Tranché (vérifié le 04/12/2026)** : les temps du replay sont en temps de beatmap, aucune conversion. Sur un replay DT réel (stable, Natsukoi Hanabi Insane), l'écart moyen curseur–cercle est de 13,8 osu!px sans conversion (environ 0,4 rayon), contre 170 à 196 osu!px avec un facteur 1,5, 1/1,5, 0,75 ou 1/0,75. Le meilleur facteur trouvé par balayage est exactement 1,0. Restent à confirmer de la même façon : HT, et un replay lazer.
- **Q-11 — Appliquer l'empilement d'osu! ?** Défaut : oui, comme le jeu l'affiche.
- **Q-12 — Plusieurs dossiers osu! (stable et lazer en même temps) ?** Défaut : oui, deux emplacements possibles ; la recherche essaie les deux.
- **Q-13 — Recherche des beatmaps dans lazer ?** Défaut : index maison (scan de `files/` + MD5, en cache) plutôt que lire `client.realm`, faute de bibliothèque Realm fiable en Rust.
- **Q-14 — Télécharger une beatmap manquante via l'API osu! ?** Défaut : oui si le joueur est connecté, sinon dépôt manuel du `.osu`.
- **Q-15 — Mods lazer qui déplacent les objets (Random, Magnetised, Transform…) ?** Défaut : rejetés en v1.

## Échantillonnage

- **Q-20 — Poids des fins de slider, et ticks/retours ?** Défaut : fins de slider poids 0,5 ; ticks et retours ignorés. Réglable dans les options avancées.
- **Q-21 — Seuil des points aberrants ?** Défaut : erreur > 3 rayons de cercle, exclus et affichés à part.
- **Q-22 — Que montre la frise de sélection de section ?** Défaut : densité d'objets par seconde. Option plus tard : erreur moyenne locale.
- **Q-23 — Nombre minimum de points ?** Défaut : 50 pour calculer, avertissement « résultat peu fiable » sous 200.

## Solveurs

- **Q-31 — Rotation de la zone ?** Défaut : non gérée en v1 (zone sans rotation ; application automatique refusée si le driver a une rotation).
- **Q-32 — Projection de la zone ?** Défaut : sur tout l'écran principal. Option avancée plus tard : zone de sortie personnalisée (multi-écran, mapping partiel).
- **Q-33 — Seuil de « gain faible » ?** Défaut : moins de 3 % d'erreur moyenne en moins.
- **Q-40 — Filtre des sauts en mode souris ?** Défaut : distance ≥ 2 rayons et écart ≤ 1 000 ms.
- **Q-41 — Accélération Windows ?** Défaut : avertissement seulement, le calcul reste fait.
- **Q-42 — À quoi servent DPI et sensibilité Windows ?** Défaut : à l'affichage (équivalent DPI, distance de souris pour traverser le playfield), pas au calcul. On garde la saisie car la description la demande.

## Profil

- **Q-50 — Un profil peut-il avoir tablette et souris ?** Défaut : un seul profil par installation, avec un mode actif ; les réglages des deux modes sont conservés.
  **Décision** : l'app demande le mode (tablette ou souris) dans les **paramètres**, et le calcul se base sur ce réglage. Les réglages des deux modes sont conservés. Le site peut afficher **les deux** (tablette et souris) sur un même profil.
- **Q-51 — Liste de modèles de tablette ?** Défaut : liste des modèles courants (Wacom, XP-Pen, Huion…) qui pré-remplit taille et résolution, plus « autre » en saisie libre.
  **Décision** : défaut retenu, avec les modèles les plus populaires chez les joueurs osu! (liste dans [08](08-profil-et-unites.md)).
- **Q-52 — Format de saisie de la zone ?** Défaut : Top/Bottom/Left/Right (maquette Figma), avec bascule vers largeur/hauteur/centre (format OpenTabletDriver).

## Interface

- **Q-60 — Plusieurs replays dans une même analyse ?** Défaut : non en v1 ; prévu ensuite pour fiabiliser le résultat.
  **Décision** : pas de multi-replay, ni en v1 ni prévu ensuite.
- **Q-61 — Visualisation du nuage de points ?** Défaut : erreurs ramenées au centre (vue « cible »). Option plus tard : points sur le playfield.
- **Q-62 — Doublons dans l'historique ?** Défaut : même replay + même section = remplace l'ancienne carte.
  **Décision** : doublons acceptés. Chaque analyse crée sa propre carte, même pour un replay et une section déjà analysés.

## Driver

- **Q-70 — Rechargement d'OpenTabletDriver ?** Défaut : passer par l'interface du démon si elle le permet, sinon le redémarrer. À vérifier sur une installation réelle.
- **Q-71 — Wacom en application automatique ?** Défaut : étude de faisabilité d'abord ; en attendant, guide pas à pas avec les valeurs au format Wacom.
- **Q-72 — Réglages de tablette intégrés à lazer ?** Défaut : plus tard.

## Compte et site

- **Q-80 — Retour de la connexion osu! vers l'app ?** Défaut : lien profond `osuareafinder://` ; à défaut, l'app interroge le serveur jusqu'à la fin de la connexion.
- **Q-81 — Durée de session ?** Défaut : 90 jours, renouvelée à chaque utilisation.
- **Q-82 — Compte email + mot de passe ?** Défaut : pas en v1 ; connexion osu! uniquement (pas de mots de passe ni d'emails à gérer). À ajouter si des joueurs le demandent.
- **Q-83 — Que synchronise-t-on ?** Défaut : profil et historique chiffré, jamais les fichiers replay.
  **Décision** : deux types d'analyses sur le serveur, chacune avec sa limite : **avec replay** (fichier `.osr` stocké, 20 à 200 Ko) : **500** max ; **sans replay** (résultats chiffrés seuls) : **1 500** max. L'option « Inclure les replays » (activée par défaut) décide du type des analyses envoyées **à partir de maintenant** ; changer d'option ne convertit pas les analyses déjà envoyées. Total maximum par joueur : **2 000** analyses, les deux types combinés.
- **Q-84 — Le site liste-t-il aussi les joueurs souris ?** Défaut : oui, avec leur sensibilité et DPI.
- **Q-85 — Visibilité sur le site ?** Défaut : visible par défaut une fois connecté, avec possibilité de se cacher. (Alternative plus prudente : invisible par défaut.)
  **Décision** : défaut retenu (visible une fois connecté), avec une option **« Profil public »** dans les paramètres de l'app pour choisir.
- **Q-86 — Hébergement du serveur et du site ?** Défaut : à décider au moment du ticket serveur ; une offre simple type VPS ou PaaS avec PostgreSQL managé.
- **Q-87 — Que se passe-t-il quand un type atteint sa limite (500 avec replay / 1 500 sans) ?** Défaut : la plus ancienne analyse de ce type est retirée du serveur et du site ; elle reste dans l'historique local de l'app.
  **Décision** : défaut retenu.
