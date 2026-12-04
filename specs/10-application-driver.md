# 10 — Application automatique de la zone dans le driver

## Objectif

Un bouton écrit la zone recommandée directement dans la configuration du driver de tablette.

## Exigences communes

- DRV-1 — Avant toute écriture : **sauvegarde** de la configuration actuelle du driver, avec un bouton « Restaurer la zone précédente ».
- DRV-2 — Confirmation affichant l'ancienne et la nouvelle zone avant d'écrire.
- DRV-3 — Après écriture, relire la configuration pour vérifier, puis mettre à jour la zone actuelle du profil.
- DRV-4 — Si le driver n'est pas détecté ou si l'écriture échoue : afficher les valeurs à recopier à la main, avec un guide court pour ce driver.

## OpenTabletDriver (v1)

- DRV-5 — Lire et écrire le fichier `settings.json` d'OpenTabletDriver (sur Windows : `%LOCALAPPDATA%\OpenTabletDriver\settings.json`), profil de la tablette en mode absolu : largeur, hauteur, X, Y (centre) en mm, rotation inchangée.
- DRV-6 — Faire recharger les réglages par le démon d'OpenTabletDriver (via son interface de commande ou en le redémarrant) **(à vérifier)**. → Q-70
- DRV-7 — Si la zone actuelle d'OpenTabletDriver a une rotation non nulle, refuser l'application automatique tant que la rotation n'est pas gérée. → Q-31

## Wacom

- DRV-8 — Le driver Wacom ne propose pas d'interface publique documentée pour écrire la zone ; ses préférences sont dans un format propriétaire. La faisabilité est **à étudier** avant de s'engager. → Q-71
- DRV-9 — En attendant : afficher les valeurs dans le format du panneau Wacom (Top / Bottom / Left / Right en unités de la tablette) avec un guide pas à pas.

## Autres

- DRV-10 — Plus tard si besoin : réglages de tablette intégrés à osu! lazer, autres drivers (Huion, XP-Pen…). → Q-72

## Critères d'acceptation

- Sur une machine avec OpenTabletDriver, cliquer sur « Appliquer » change la zone effective sans redémarrer osu!, et « Restaurer » remet l'ancienne.
- Aucune écriture n'a lieu sans confirmation, et la sauvegarde existe avant chaque écriture.
