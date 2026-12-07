# FIMAC Gestion : mises à jour

Ce dépôt contient **uniquement les installateurs** de FIMAC Gestion, publiés dans les pages **Releases**.
Le logiciel installé dans les écoles vient lire ici la dernière version et propose de l'installer.

Le code du logiciel n'est pas ici.

Chaque version porte dans sa description une ligne `sha256: …` : le logiciel n'installe le fichier téléchargé que si son empreinte est identique.

## Contenu

- `derniere-version.json` et l'installateur indiqué dedans : la version actuelle, proposée automatiquement aux logiciels.
- `anciennes-versions/` : **seulement la version d'avant**, pour revenir en arrière tout de suite si une mise à jour pose problème (l'installer à la main par-dessus ; les données ne sont pas touchées).

Toutes les versions restent dans l'historique du code (dépôt privé) et peuvent être reconstruites.
