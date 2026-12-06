# Fonctionnement local

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Vue d’architecture](vue-architecture.md), [Réplication et synchronisation](replication-et-synchronisation.md), [Sécurité](securite.md), [Environnements et déploiement](../05-livraison-et-exploitation/environnements-et-deploiement.md)

## Objectif

Permettre à une entreprise d’utiliser les parcours essentiels de SOUL31 sur son réseau local, sans dépendre d’une connexion permanente au cloud auto-hébergé de SOUL31.

## Topologie locale visée

Pour le MVP, la topologie de référence est proposée ainsi :

- un serveur applicatif local qui exécute l’API SOUL31 et les traitements locaux ;
- une base PostgreSQL locale utilisée comme point d’écriture primaire des opérations métier ;
- les postes et appareils de l’entreprise qui accèdent à l’interface web sur le réseau local ;
- un service de synchronisation qui transmet les changements au cloud SOUL31 lorsque la connexion est disponible.

La distribution logicielle, le matériel exact et les mécanismes de haute disponibilité locale restent à décider. Cette topologie ne présume pas qu’un navigateur client autonome possède une copie complète des données ou peut fonctionner sans joindre le serveur local.

## Scénarios de disponibilité

### Internet vers le cloud indisponible

Le serveur local et le réseau local fonctionnent. Les utilisateurs autorisés peuvent poursuivre les parcours métier définis comme disponibles localement. Les opérations sont enregistrées dans la base locale et les changements à transmettre restent en attente.

L’interface distingue la disponibilité du service local de l’état du cloud et affiche les opérations en attente ou en erreur de synchronisation.

### Réseau local indisponible pour un appareil

Un appareil qui ne peut pas joindre le serveur local ne peut pas accomplir les opérations serveur de SOUL31, sauf si un parcours hors ligne autonome a été explicitement spécifié et implémenté. Le fonctionnement PWA en cache ne vaut pas, à lui seul, garantie d’accès aux données métier hors ligne.

### Serveur local ou base locale indisponible

Les utilisateurs ne peuvent pas effectuer de nouvelles opérations sur ce serveur jusqu’au rétablissement du service. Le cloud ne devient pas automatiquement une base d’écriture de secours ; un mode distant ou une bascule nécessite une décision et des règles de cohérence spécifiques.

## Autorité sur les données

Dans le modèle de départ, l’installation locale est le point d’écriture primaire des opérations métier de l’entreprise. Le cloud SOUL31 reçoit une copie des changements à des fins et selon des fonctions qui restent à préciser.

Le rôle de lecture/écriture distante du cloud, les opérations réalisables simultanément aux deux endroits et la stratégie de bascule ne sont pas établis par cette spécification.

## Parcours locaux

Chaque fonction du noyau ou d’un module doit être classée comme :

- **Disponible localement** : utilisable sans accès au cloud tant que le serveur local est disponible ;
- **Disponible avec limites** : utilisable partiellement, avec limites explicites ;
- **Cloud requis** : nécessite l’accès au cloud, avec une explication claire à l’utilisateur.

Le classement est documenté page par page et dans chaque module. Il indique notamment ce qui arrive aux recherches, exports, notifications, fichiers et tâches en arrière-plan.

## Synchronisation différée

Lorsque le cloud est inaccessible :

- les opérations locales conformes au parcours sont validées dans la base locale ;
- les événements nécessaires à leur synchronisation sont conservés dans l’outbox transactionnelle ;
- l’interface indique l’état local de l’enregistrement et son état de synchronisation ;
- les erreurs sont conservées et peuvent être diagnostiquées ;
- les changements sont transmis et acquittés après rétablissement de la connexion, selon les règles de la [synchronisation](replication-et-synchronisation.md).

Une opération ne doit pas être présentée comme synchronisée parce qu’elle est enregistrée localement. Une opération qui nécessite une confirmation cloud doit être signalée distinctement.

## Identité et autorisations hors ligne

Le serveur local doit pouvoir appliquer une politique d’authentification et d’autorisation lorsque le cloud SOUL31 n’est pas accessible. La méthode, le renouvellement des sessions, l’expiration, les révocations et la gestion des identifiants restent à spécifier.

Une installation hors ligne ne peut pas connaître instantanément une révocation enregistrée uniquement dans le cloud. Le système doit définir comment limiter cette fenêtre de risque et comment traiter les opérations enregistrées avant la reprise de connexion.

## Sécurité locale

Le fait qu’un service soit accessible uniquement sur le réseau de l’entreprise ne suffit pas à le considérer comme sécurisé. L’installation locale doit appliquer les règles de sécurité d’authentification, de permissions, de chiffrement des communications, de sauvegarde et de mises à jour définies pour SOUL31.

L’accès distant au serveur local depuis Internet ne fait pas partie du comportement par défaut. Son besoin, son exposition et son contrôle doivent être décidés séparément.

## Installation, maintenance et mise à jour

Une installation doit pouvoir être initialisée, sauvegardée, restaurée et diagnostiquée par une procédure documentée. Les mises à jour locales doivent tenir compte des modules activés et des versions cloud avec lesquelles l’installation synchronise ses données.

Une installation temporairement hors ligne doit conserver un état de version connu et suivre une procédure sûre pour reprendre les mises à jour. Elle ne doit pas appliquer de paquet non vérifié au motif que le cloud est inaccessible.

## Critères d’acceptation à préciser

- [ ] Lorsque seul l’accès Internet est coupé, un utilisateur peut réaliser les parcours explicitement déclarés disponibles localement.
- [ ] Les opérations locales sont conservées même si elles ne peuvent pas encore être synchronisées.
- [ ] L’utilisateur distingue l’enregistrement local de la confirmation de synchronisation cloud.
- [ ] Les conflits ou échecs de synchronisation sont visibles et ne suppriment pas les données locales.
- [ ] La perte d’accès au serveur local est distinguée d’une simple perte d’accès Internet.
- [ ] Aucun accès distant au cloud ou à l’installation locale n’est accordé sans mécanisme défini et authentifié.
- [ ] La restauration d’une installation préserve l’identité de l’installation et le suivi de synchronisation selon une procédure documentée.

## Décisions ouvertes

- Quel matériel minimal et quel système d’exploitation sont pris en charge pour le serveur local ?
- Une organisation peut-elle fonctionner sur un poste serveur unique au MVP ou faut-il prévoir une redondance ?
- Quels parcours doivent être disponibles localement dès le premier pilote ?
- Quelles fonctions restent possibles si un appareil perd le réseau local mais conserve Internet ?
- Le navigateur doit-il prendre en charge un mode hors ligne autonome avec données locales ?
- Quel mécanisme d’authentification locale reste disponible sans cloud ?
- Le cloud offre-t-il un accès distant en lecture seule, en écriture, ou aucun accès métier initialement ?
- Comment gérer la bascule après une panne du serveur local sans créer deux autorités concurrentes ?
- Quelles limites de stockage, d’attente de synchronisation et de rétention s’appliquent ?
- Quelle procédure de mise à jour est exigée pour une installation longtemps déconnectée ?
