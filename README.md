# Pilotage égalité filles-garçons (EFG)

Application de pilotage académique : établissements, référents, formateurs, sessions et labellisation. Elle s'affiche comme **widget personnalisé dans un document Grist**, avec l'accès complet au document.

- `index.html` : toute l'application. Elle ne contient **aucune donnée** : les personnes, les établissements et les observations restent dans le document Grist, protégés par ses règles d'accès.
- Ouverte directement dans un navigateur, la page indique seulement qu'elle s'utilise dans Grist.
- Publication : GitHub Pages (branche `main`, dossier racine).
- Les sauvegardes `.json` contiennent des données personnelles : ne pas les déposer ici.

## Installer dans Grist

1. Créer un document Grist neuf, réservé à l'application.
2. Ajouter une page : vue « Personnalisée », données source « Table1 ».
3. Choisir « URL personnalisée », coller l'adresse GitHub Pages de ce dépôt, puis régler l'accès sur « Accès complet au document ».
4. Dans l'application, cliquer sur « Installer » : les tables sont créées et les règles d'accès sont posées.
5. Charger une sauvegarde `.json`, ou commencer sans données.

## Accès

| Accès | Droits |
| --- | --- |
| Pilotage | tout consulter et modifier, importer, sauvegarder, gérer les accès |
| Édition | tout consulter et modifier |
| Lecture seule | tout consulter |

Une personne invitée dans le document mais absente de la liste ne voit aucune donnée. Les accès se gèrent dans l'onglet « Paramètres » ; chaque adresse doit aussi être invitée dans Grist.

## Version d'essai : Portail EFG

Le dossier `portail/` contient la nouvelle version, en essai à côté de l'application en service :
https://mleroux-eps.github.io/pilotage-efg/portail/

Elle ajoute au pilotage :

- des profils cumulables pour un accès limité : département, établissement, formateur·rice, inspecteur·rice ;
- un accueil selon le profil et une fiche établissement qui rassemble tout ;
- la confirmation annuelle des référents, la réservation de l'Expoquiz, la candidature au label, le repérage de formateurs et le partage d'actions ;
- une page Grist par module, avec sa propre adresse à placer sur le site académique (`?module=expo`, `?module=label`…).

Pour l'essayer : dupliquer le document Grist (avec ses données), remplacer dans la copie l'adresse du widget par celle ci-dessus, puis « Paramètres », « Poser les règles » et « Créer les pages manquantes ».

Ce sont les règles d'accès du document Grist qui protègent les données, et non l'affichage des menus. Ce dépôt ne doit contenir aucune donnée personnelle.
