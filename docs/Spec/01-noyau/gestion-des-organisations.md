# Gestion des organisations

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Document lié :** [Vue d’ensemble du noyau](vue-ensemble.md)

## Objectif

Définir comment SOUL31 représente une entreprise cliente, rattache ses utilisateurs et ses modules, protège ses données et conserve son contexte lors des opérations locales et de la synchronisation cloud.

## Terminologie

Une **organisation** est l’espace d’entreprise dans SOUL31 auquel sont associés des utilisateurs, des paramètres, des modules activés et des données métier.

Les termes **société légale**, **établissement**, **site** et **filiale** peuvent avoir des sens métier ou juridiques différents. Leur représentation dépendra du pays et du premier module ; ils ne sont pas assimilés automatiquement à une organisation.

## Proposition de périmètre

Chaque organisation possède au minimum :

- un identifiant technique stable, non réutilisé ;
- un nom d’affichage ;
- un état de cycle de vie ;
- des paramètres régionaux nécessaires à l’expérience ;
- une liste d’utilisateurs et leurs autorisations ;
- les modules activés et leur configuration ;
- des données métier isolées selon une règle qui reste à définir.

Les champs légaux ou financiers (numéro d’immatriculation, adresse, devise fonctionnelle, exercice fiscal, etc.) ne deviennent obligatoires qu’après choix du pays et des premiers modules concernés.

## Cycle de vie envisagé

1. **Création** : un administrateur autorisé crée ou initialise une organisation.
2. **Configuration** : le nom, les paramètres régionaux et les informations exigées par les modules activés sont renseignés.
3. **Activation** : l’organisation devient utilisable après la vérification de sa configuration minimale.
4. **Modification** : les paramètres peuvent évoluer selon les permissions et les contraintes métier.
5. **Suspension** : l’accès opérationnel peut être bloqué temporairement, avec motif et historique. Les règles détaillées restent à définir.
6. **Archivage ou fermeture** : l’organisation cesse d’être active ; conservation, export et suppression des données suivent une politique à définir.

La suppression physique des données n’est pas décidée ici. Elle dépendra des obligations de conservation du marché ciblé et des capacités d’export et de restauration.

## Contexte d’organisation actif

Toute action métier doit s’exécuter dans un contexte d’organisation explicite. L’interface indique l’organisation active. Si l’utilisateur peut accéder à plusieurs organisations, le changement de contexte doit être visible et contrôlé.

Le serveur vérifie les autorisations de l’utilisateur pour l’organisation demandée. Il ne fait pas confiance à l’identifiant transmis par l’interface comme preuve d’accès.

## Accès et utilisateurs

- Un utilisateur peut être associé à une ou plusieurs organisations, sous réserve des règles du produit.
- Les rôles et permissions sont appliqués dans le contexte de l’organisation.
- Un administrateur système et un administrateur d’organisation sont des rôles différents à définir dans [Utilisateurs, rôles et permissions](utilisateurs-roles-permissions.md).
- La création d’une organisation ne donne pas automatiquement accès à des utilisateurs non autorisés.
- Les opérations de création, suspension, réactivation et transfert d’administration doivent être traçables.

Le modèle exact de comptes, invitations, authentification locale et accès hors ligne reste à spécifier.

## Isolation des données

Les données métier d’une organisation ne doivent pas être consultables ou modifiables par un utilisateur d’une autre organisation sans autorisation explicite prévue par le produit.

Cette règle s’applique aux accès effectués par :

- l’interface et les API ;
- les tâches en arrière-plan et notifications ;
- les exports et rapports ;
- les événements et la synchronisation ;
- les journaux et les outils d’administration.

La stratégie technique d’isolation — par identifiant d’organisation dans les données, schéma ou base distincte, ou combinaison — reste à décider. Quel que soit le choix, les vérifications d’accès doivent être effectuées côté serveur et couvertes par les critères de sécurité.

## Installation locale et synchronisation cloud

Chaque organisation doit conserver un identifiant stable lors de son initialisation locale et de son association au cloud SOUL31. Les opérations en attente doivent rester rattachées à la bonne organisation pendant les interruptions et les reprises.

Le comportement d’une organisation créée hors ligne, sa liaison ultérieure au cloud, les doublons possibles et les transferts entre installations restent à spécifier dans la synchronisation.

## Pages et parcours concernés

Les écrans et interactions sont documentés dans les spécifications de page et dans [UI/UX global](../ui/README.md). Les parcours attendus incluront selon le périmètre validé :

- initialiser ou créer une organisation ;
- consulter et modifier ses paramètres ;
- sélectionner l’organisation active si l’utilisateur en gère plusieurs ;
- gérer les membres et les accès ;
- consulter l’état de liaison et de synchronisation cloud ;
- suspendre ou fermer une organisation selon les permissions.

## Critères d’acceptation à préciser

- [ ] Un utilisateur ne peut accéder qu’aux organisations pour lesquelles il est autorisé.
- [ ] Les données, rapports, tâches et événements restent rattachés à une organisation.
- [ ] Le changement d’organisation active est explicite et ne mélange pas le contexte des écrans.
- [ ] Une organisation conserve un identifiant cohérent lors des synchronisations et reprises.
- [ ] Les opérations d’administration sont tracées conformément à la politique d’audit.
- [ ] Le comportement des états suspendu et archivé est défini avant leur implémentation.

## Recommandation à valider pour le MVP

Pour limiter les risques et simplifier l’exploitation du premier pilote, je recommande de commencer avec **une organisation principale par installation locale**, tout en gardant un modèle de données capable d’identifier l’organisation. Le support de plusieurs organisations sur une même installation pourrait être ajouté après validation du besoin.

Cette recommandation n’est pas encore une décision. Elle doit être confirmée avant de spécifier la création d’organisation, le sélecteur de contexte et la stratégie d’isolation.

## Décisions ouvertes

- Une installation locale héberge-t-elle une organisation ou plusieurs dès le MVP ?
- L’organisation correspond-elle à une entreprise légale, à un groupe ou à un espace de travail ?
- Les établissements ou filiales sont-ils des unités de l’organisation ou des organisations séparées ?
- Quelles informations sont obligatoires à la création dans le premier pays ciblé ?
- Qui peut créer une organisation et attribuer son premier administrateur ?
- Quel est le modèle d’isolation technique et quelles règles d’export/suppression s’appliquent ?
- Comment lier, transférer ou restaurer une organisation entre installations locales et cloud ?
