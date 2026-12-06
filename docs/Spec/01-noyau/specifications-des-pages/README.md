# Spécifications des pages

Ce dossier explique la convention commune pour décrire le comportement d’une page de SOUL31. Le modèle à copier est [modele-specification-page.md](modele-specification-page.md).

## Quand créer une spécification

Créer une fiche lorsqu’une page permet à l’utilisateur de consulter ou modifier des données, d’effectuer une action métier ou d’administrer le noyau. Les écrans purement décoratifs ou les éléments partagés sans comportement autonome n’ont pas besoin d’une fiche séparée.

Chaque fiche décrit le comportement fonctionnel de la page : objectif, utilisateurs et permissions, contenu, actions, règles métier, états et critères d’acceptation.

## Où enregistrer les fiches

- Les pages propres au noyau sont documentées dans ce dossier, ou dans un sous-dossier nommé par domaine si leur nombre le justifie.
- Chaque module documente ses pages dans son propre dossier `pages/`.
- L’expérience visuelle et les interactions détaillées de chaque écran sont documentées séparément dans le dossier `ui/` correspondant, à l’aide du [modèle global de spécification d’écran](../../../ui/modele-specification-ecran.md).

Une fiche fonctionnelle de page et sa fiche UI/UX doivent se référencer mutuellement quand elles existent. Cela permet de distinguer les règles métier de leur présentation à l’écran.

## Convention de nommage et d’identification

- Utiliser un nom de fichier descriptif en minuscules, en français et sans accents, par exemple `parametres-organisation.md`.
- Attribuer un identifiant stable au format `PAGE-[DOMAINE]-[NNN]`, par exemple `PAGE-CORE-001` pour une page du noyau.
- Les identifiants ne sont jamais réutilisés après suppression d’une fiche.
- Le nom de fichier peut changer si nécessaire ; l’identifiant reste stable et doit être mis à jour dans les liens ou index concernés.

## Cycle de rédaction

1. Partir d’un besoin et d’un utilisateur identifié.
2. Décrire le comportement attendu, y compris les permissions, erreurs et limites hors ligne pertinentes.
3. Relier les règles à leurs documents de référence et aux écrans concernés.
4. Ajouter des critères d’acceptation observables et vérifiables.
5. Faire relire la fiche avant de la marquer validée.
6. Mettre à jour son statut lorsque la décision produit ou l’implémentation évolue.

Les états de synchronisation, d’absence de connexion et de reprise doivent être documentés lorsqu’ils affectent la page. Ne pas supposer qu’une opération a réussi avant que son résultat ne soit confirmé par le comportement défini.

## Qualité attendue

Une fiche est prête pour validation lorsque :

- l’objectif et les utilisateurs concernés sont explicites ;
- les actions, préconditions et résultats peuvent être compris sans interprétation implicite ;
- les états vide, chargement, erreur, accès refusé et hors ligne pertinents sont décrits ;
- les règles d’accès et les effets sur les données sont clairs ;
- les critères d’acceptation permettent de vérifier le comportement ;
- les questions ouvertes sont marquées comme telles au lieu d’être présentées comme des décisions.
