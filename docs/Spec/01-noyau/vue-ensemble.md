# Vue d’ensemble du noyau SOUL31

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03

## Objectif

Le noyau fournit les services communs dont la plateforme et les modules métier ont besoin pour fonctionner de façon cohérente, sécurisée et exploitable. Il porte les fonctions transversales de SOUL31 sans incorporer les règles métier propres à chaque module.

## Place dans le produit

SOUL31 est envisagé comme un monolithe modulaire pour sa première version. Le noyau et les modules peuvent être livrés dans le même déploiement applicatif, tout en restant séparés par des contrats et responsabilités documentés.

Les fonctions métier s’ajoutent sous forme de modules. Un module utilise les capacités communes du noyau au moyen d’interfaces définies ; il ne doit pas modifier directement les données internes d’un autre module.

## Responsabilités du noyau

Le périmètre fonctionnel du noyau comprend les capacités communes suivantes :

- **Contexte d’organisation** : identifier l’organisation active et appliquer les règles d’accès et d’isolation qui seront spécifiées.
- **Identité et accès** : authentifier les utilisateurs, appliquer rôles et permissions et contrôler les actions autorisées.
- **Gestion des modules** : connaître les modules disponibles, leur compatibilité et leurs dépendances ; permettre leur installation et leur activation contrôlées.
- **Configuration** : gérer les paramètres globaux, d’organisation et les paramètres communs d’extension.
- **Interface commune** : fournir les repères partagés de navigation, de recherche et d’état d’application.
- **Services transversaux** : prendre en charge notifications, tâches en arrière-plan, journaux et audit selon les spécifications dédiées.
- **État local/cloud** : exposer de façon compréhensible la connexion et la synchronisation, sans remplacer le mécanisme de synchronisation décrit dans l’architecture.
- **Évolution contrôlée** : appliquer les contrats de compatibilité, migrations et mises à jour définis pour le noyau et les modules.

Les comportements détaillés sont décrits dans [Organisations](gestion-des-organisations.md), [Utilisateurs, rôles et permissions](utilisateurs-roles-permissions.md), [Configuration](configuration.md), [Notifications et tâches](notifications-et-taches.md), [Journalisation et audit](journalisation-et-audit.md), ainsi que dans les spécifications d’architecture.

## Limites du noyau

Le noyau ne porte pas les processus métier verticaux comme la vente, la gestion de stock, la comptabilité ou les ressources humaines. Ces domaines seront spécifiés dans leurs modules respectifs après sélection du premier périmètre métier.

Le noyau ne doit pas :

- dépendre des tables privées ou des détails internes d’un module métier ;
- permettre à un module de contourner les permissions, migrations ou contrôles d’intégrité ;
- charger et exécuter du code de module non vérifié ;
- supposer que le cloud est toujours joignable depuis une installation locale ;
- traiter les bases locale et cloud comme deux sources d’écriture interchangeables sans règle explicite.

## Interactions avec les modules

Un module peut demander au noyau des services communs selon les contrats documentés : contexte d’organisation, identité de l’utilisateur, permissions, configuration, journalisation, notifications, tâches ou publication d’événements.

Avant activation, un module doit déclarer au minimum son identité et sa version, la compatibilité avec le noyau, ses dépendances, permissions et migrations. Le format du manifeste et les contrats techniques détaillés sont spécifiés dans [Modules et extensions](../02-architecture/modules-et-extensions.md) et [Dépendances et compatibilité](../02-architecture/dependances-et-compatibilite.md).

## Frontières local/cloud

Chaque installation d’entreprise doit pouvoir utiliser les parcours essentiels du produit sur son réseau local lorsque la connexion Internet est indisponible. Le noyau doit exposer les états pertinents à l’interface et permettre aux modules de connaître les contraintes de synchronisation applicables à leurs opérations.

Le cloud est auto-hébergé et exploité sous le contrôle de SOUL31. Le protocole de transfert, les fonctions cloud disponibles, les règles d’accès à distance et la résolution des conflits sont spécifiés séparément dans [Fonctionnement local](../02-architecture/fonctionnement-local.md) et [Réplication et synchronisation](../02-architecture/replication-et-synchronisation.md).

## Périmètre minimal envisagé pour le MVP

Le noyau du premier pilote devrait inclure uniquement les capacités nécessaires au parcours du premier module :

1. initialiser et configurer une installation locale ;
2. créer ou charger le contexte d’une organisation ;
3. authentifier les utilisateurs et appliquer les permissions minimales ;
4. installer et activer de façon contrôlée le module pilote ;
5. journaliser les opérations nécessaires à la sécurité et au support ;
6. afficher les états de connexion et de synchronisation nécessaires au parcours ;
7. sauvegarder et restaurer les données selon la procédure définie.

Le détail de l’organisation, du modèle d’accès, de la sauvegarde et des exigences du module pilote reste à préciser dans les documents dédiés.

## Critères de qualité du noyau

Le noyau est prêt pour le pilote lorsque :

- ses responsabilités et frontières avec le module pilote sont documentées ;
- les appels du module aux capacités communes respectent des contrats explicites ;
- les utilisateurs ne peuvent agir que dans le contexte d’organisation et avec les permissions autorisées ;
- les parcours essentiels locaux restent utilisables selon les critères d’acceptation du MVP en cas de coupure Internet ;
- installation, activation, mise à jour, sauvegarde et restauration ont des procédures vérifiables ;
- les erreurs d’exploitation et de synchronisation sont visibles et diagnostiquables.

## Questions ouvertes

- Quelle forme de déploiement local sera prise en charge en premier ?
- Une installation hébergera-t-elle une seule organisation ou plusieurs ?
- Quelle isolation des données sera appliquée entre organisations ?
- Quels mécanismes d’authentification et de gestion des identités seront disponibles hors ligne ?
- Le cloud fournit-il dès le MVP un accès distant aux opérations ou seulement la réplication et les services de gestion ?
- Quelles tâches transversales appartiennent au noyau initial et lesquelles peuvent attendre ?

Ces choix doivent être tranchés dans les spécifications concernées avant l’implémentation des comportements dépendants.
