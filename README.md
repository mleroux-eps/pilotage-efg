# Portail EFG : égalité filles-garçons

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
| Accès limité | seulement ce que prévoient ses profils : département, établissement, formation, inspection |

Une personne invitée dans le document mais absente de la liste ne voit aucune donnée. Les accès se gèrent dans l'onglet « Paramètres » ; chaque adresse doit aussi être invitée dans Grist.

## Formation

- **Offre de formation** : les co-pilotes créent les formations, avec une fourchette de dates et un nombre de formateur·rices. Chaque formation est visible par les co-pilotes seulement, puis par les formateurs, puis par tous.
- Les formateurs se placent sur les formations ouvertes. Une fois retenus par les co-pilotes, ils fixent le lieu et les dates, dans la fourchette.
- **Repérage** : les personnes proposées ou repérées, pas encore dans l'équipe.
- **Formateurs** : l'équipe, l'annuaire et la formation des formateurs.

## Portail

- Profils cumulables pour un accès limité : département, établissement, formateur·rice, inspecteur·rice.
- Accueil selon le profil et fiche établissement qui rassemble tout.
- Confirmation annuelle des référents, réservation de l'Expoquiz, candidature au label, repérage de formateurs, partage d'actions.
- Ressources en trois familles (comprendre, agir, se former), modifiables depuis le portail. Le code ne propose que des liens publics ; les liens de partage se saisissent dans Grist. Lien direct vers une rubrique : `?module=ressources&rubrique=cadre`.
- Une page Grist par module, avec sa propre adresse à placer sur le site académique (`?module=expo`, `?module=label`…).

Document installé avant le portail : la personne propriétaire l'ouvre une fois (les tables manquantes sont créées), puis, dans « Paramètres », clique sur « Poser les règles » et sur « Créer les pages manquantes ».

Ce sont les règles d'accès du document Grist qui protègent les données, et non l'affichage des menus. L'ancienne adresse `/portail/` renvoie vers l'adresse principale.
