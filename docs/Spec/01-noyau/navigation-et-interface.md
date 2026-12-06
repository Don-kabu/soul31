# Navigation et interface du noyau

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Principes UI/UX](../ui/principes-ux.md), [Navigation et espace de travail](../ui/navigation-et-espace-de-travail.md), [Tableaux de bord](../ui/tableaux-de-bord.md), [Gestion des organisations](gestion-des-organisations.md), [Utilisateurs, rôles et permissions](utilisateurs-roles-permissions.md)

## Objectif

Définir le cadre d’interface commun fourni par le noyau : structure de navigation, contexte d’organisation, accès aux modules et présentation des états transversaux. Les écrans métier restent décrits dans les spécifications des modules.

## Structure de l’application

Le cadre de base proposé comprend :

1. **Barre supérieure** : organisation active, recherche globale, accès aux notifications et à l’aide, menu du compte.
2. **Navigation principale** : tableau de bord, accès à l’espace professionnel multi-entreprises selon le profil, et modules activés auxquels l’utilisateur a accès.
3. **Zone de travail** : fil d’Ariane lorsque nécessaire, titre de page, action principale, puis contenu du noyau ou du module.
4. **Indicateur d’état** : état local/cloud et nombre ou présence d’éléments en attente de synchronisation, avec accès à un détail compréhensible.

La disposition précise et les variantes par appareil sont décrites dans la [proposition globale UI/UX](../ui/navigation-et-espace-de-travail.md). La structure des vues d’accueil est décrite dans la [spécification des tableaux de bord](../ui/tableaux-de-bord.md).

## Navigation des modules

- Le noyau présente les modules disponibles pour l’organisation active et l’utilisateur courant.
- Un module inactif ou inaccessible ne doit pas apparaître comme une destination utilisable.
- Les modules installés mais non activés sont visibles uniquement aux personnes autorisées à les administrer.
- Lors d’un changement d’organisation, les modules visibles et les droits sont recalculés pour le nouveau contexte.
- Les erreurs de chargement d’un module affichent une explication et une action de reprise appropriée, sans bloquer les autres fonctions accessibles.
- Les routes ou liens profonds vers un écran vérifient à nouveau l’organisation, l’activation du module et les permissions.

## Contexte d’organisation

L’organisation active reste clairement identifiable durant les parcours. Si l’utilisateur peut en sélectionner une autre, le changement est une action explicite.

Lorsqu’un changement de contexte est demandé :

- les accès et la navigation sont recalculés ;
- l’interface ne doit pas afficher temporairement les données de l’organisation précédente comme si elles appartenaient à la nouvelle ;
- les formulaires ou modifications non sauvegardées sont protégés contre une perte accidentelle ;
- les liens et recherches restent limités aux organisations autorisées.

Un comptable ou auditeur peut avoir un espace de sélection de ses entreprises clientes autorisées. La vue multi-entreprises et les limites de données sont spécifiées dans [Tableaux de bord](../ui/tableaux-de-bord.md).

## Recherche globale

La recherche globale est un point d’entrée commun pour retrouver les objets accessibles à l’utilisateur à travers les modules activés.

Son périmètre initial, les types d’objets indexés, la recherche hors ligne, l’ordre des résultats, les filtres et les règles de confidentialité sont à définir avec le premier module. Un résultat ne doit jamais révéler l’existence ou le contenu d’un objet interdit à l’utilisateur.

## Notifications et aide

Les points d’accès communs aux notifications et à l’aide peuvent être présents dans le cadre de l’application. Leur comportement détaillé, leurs préférences, leur disponibilité hors ligne et les canaux de diffusion sont définis dans [Notifications et tâches](notifications-et-taches.md).

## États globaux

Le cadre d’interface doit pouvoir distinguer les états suivants lorsqu’ils s’appliquent :

- application prête ou en cours d’initialisation ;
- installation locale connectée ou sans accès au cloud ;
- synchronisation à jour, en cours, en attente ou en erreur ;
- chargement, erreur ou indisponibilité d’un module ;
- session expirée ou action refusée.

L’indicateur d’état ne doit pas confondre la disponibilité locale avec l’état de la connexion cloud. Une perte d’Internet n’implique pas à elle seule que l’installation locale est inutilisable.

## Adaptation et accessibilité

Le cadre commun doit rester utilisable avec clavier et lecteur d’écran, conserver une hiérarchie visuelle compréhensible et s’adapter aux formats d’écran ciblés. Les exigences d’accessibilité et les tailles minimales d’interaction sont détaillées dans [Accessibilité et ergonomie](../04-exigences-transversales/accessibilite-et-ergonomie.md).

L’expérience mobile exacte, la navigation repliable et les adaptations des tableaux denses seront validées sur les premiers parcours.

## Limites

Cette spécification ne fixe pas les couleurs, typographies, composants graphiques, animations ou technologies de rendu. Ces éléments relèvent du système de design et des décisions UI/UX à valider par prototype.

Elle ne définit pas non plus les écrans détaillés d’un module, son vocabulaire métier ou ses règles d’autorisation propres.

## Critères d’acceptation à préciser

- [ ] L’organisation active est identifiable dans le cadre de l’application.
- [ ] Seuls les modules accessibles et activés sont proposés comme destinations.
- [ ] Les accès directs aux pages sont revalidés par le serveur.
- [ ] Le changement d’organisation ne mélange pas les données ni ne perd silencieusement des modifications.
- [ ] L’état local et l’état de synchronisation cloud sont présentés distinctement.
- [ ] Les résultats de recherche respectent les permissions et le contexte d’organisation.
- [ ] La navigation de base est utilisable au clavier et adaptée aux appareils ciblés.

## Décisions ouvertes

- Quelles destinations communes apparaissent dans la navigation initiale ?
- Le tableau de bord global est-il inclus dans le MVP ou fourni par le premier module ?
- La recherche globale est-elle nécessaire au MVP ? Quels objets inclure ?
- Comment la navigation se comporte-t-elle sur téléphone et tablette ?
- Quels états cloud/synchronisation doivent rester visibles en permanence ?
- Quel niveau de personnalisation des raccourcis et de la navigation est souhaité ?
