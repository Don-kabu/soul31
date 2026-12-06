# Vue d’architecture SOUL31

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Stack de référence :** [Technologies](../06-technologies/stack-recommandee.md)

## Objectif

Donner une vue d’ensemble des composants SOUL31, de leurs responsabilités et des flux de données entre une installation locale d’entreprise et le cloud auto-hébergé de SOUL31.

## Décisions d’architecture retenues pour le départ

- Interface web installable construite avec React, TypeScript et Vite.
- Serveur applicatif NestJS et TypeScript organisé comme un monolithe modulaire.
- PostgreSQL utilisé sur les installations locales et dans le cloud propre.
- Les parcours métier essentiels sont exécutés localement lorsque le serveur local fonctionne.
- Les changements locaux destinés au cloud sont enregistrés dans une transactional outbox.
- Les modules sont déclaratifs, versionnés et installés selon un processus contrôlé.
- Le cloud central et le dépôt de modules sont opérés sur une infrastructure contrôlée par SOUL31, sans service cloud managé tiers pour héberger les composants centraux ou les données métier.

Les versions exactes, le matériel et les détails d’exploitation restent à définir.

## Vue logique

```mermaid
flowchart LR
    subgraph Entreprise[Installation locale de l’entreprise]
        Clients[Navigateurs des utilisateurs]
        App[Application SOUL31\nReact / TypeScript]
        API[Serveur SOUL31\nNestJS / monolithe modulaire]
        Core[Noyau\nidentité · accès · organisations\nconfiguration · audit · tâches]
        Modules[Modules métier\ncontrats et données propriétaires]
        DB[(PostgreSQL local)]
        Outbox[(Transactional outbox)]
        LocalFiles[Stockage local des fichiers\nà préciser]
        Sync[Agent de synchronisation]
        Clients --> App
        App --> API
        API --> Core
        API --> Modules
        Core --> DB
        Modules --> DB
        API --> LocalFiles
        Modules --> Outbox
        Outbox --> Sync
    end

    subgraph Soul31Cloud[Cloud auto-hébergé SOUL31]
        Ingest[API d’ingestion et services cloud]
        CloudDB[(PostgreSQL cloud)]
        ObjectStore[(Stockage objet auto-hébergé\ncompatible S3 · produit à choisir)]
        Registry[Registre de modules et métadonnées]
        Ingest --> CloudDB
        Ingest --> ObjectStore
    end

    Sync -->|Événements locaux et fichiers autorisés| Ingest
    Ingest -->|Accusés, erreurs et état de réception| Sync
    Registry -->|Métadonnées et paquets vérifiés| Sync
```

Le schéma représente une séparation logique, pas encore les processus réseau définitifs. Les modules, l’outbox et le service de synchronisation peuvent être exécutés dans un même déploiement local initial, selon la conception détaillée.

## Responsabilités des composants

### Interface utilisateur

Affiche l’état de l’organisation et les modules accessibles. Elle transmet les actions au serveur local et ne constitue pas une autorité de sécurité. Les permissions sont revérifiées côté serveur.

### Serveur local

Exécute le noyau et les modules actifs, applique les règles métier, contrôle les accès, écrit les transactions dans PostgreSQL et publie les événements nécessaires à la synchronisation.

### Modules

Possèdent leurs domaines et contrats métier. Ils déclarent les permissions, événements, paramètres, tâches, écrans, dépendances et migrations. Ils n’accèdent pas directement aux tables privées d’autres modules.

### PostgreSQL local

Conserve les données opérationnelles de l’entreprise et l’état de synchronisation nécessaire à la reprise. Dans le modèle de départ, il est le point d’écriture primaire des opérations métier locales.

### Service de synchronisation

Envoie les événements en attente au cloud SOUL31, traite les accusés de réception et permet la reprise après interruption réseau. Il ne remplace pas la validation métier locale.

### Cloud SOUL31

Héberge les services centraux de SOUL31 et reçoit les données qui doivent être synchronisées. Son matériel, son emplacement et son niveau de redondance restent à définir. Le cloud peut également fournir registre de paquets, métadonnées de versions et services de gestion.

### Stockage de fichiers

Les fichiers et pièces jointes sont stockés via une API compatible S3 sur l’infrastructure contrôlée par SOUL31. Le logiciel retenu et l’emplacement de la copie locale restent à décider.

## Flux principaux

### Parcours métier local

1. L’utilisateur agit dans l’interface sur le réseau de l’entreprise.
2. Le serveur vérifie l’identité, l’organisation active, les permissions et les règles du module.
3. L’opération métier est enregistrée dans une transaction locale.
4. Si elle doit être répliquée, l’événement outbox est créé dans la même transaction.
5. L’interface confirme l’enregistrement local et distingue l’état de synchronisation cloud.

### Synchronisation vers le cloud

1. Le service local sélectionne des événements en attente.
2. Il s’authentifie auprès des services cloud et transmet les changements autorisés.
3. Le cloud vérifie provenance, organisation, version du contrat et idempotence.
4. Le cloud confirme la réception ou retourne une erreur exploitable.
5. Le service local met à jour l’état de l’événement ; un événement bloqué reste conservé.

La synchronisation métier locale→cloud est une **recommandation de modèle MVP**, pas encore une décision explicitement validée. Les fonctions d’écriture distante restent ouvertes.

### Distribution des modules

Le cloud SOUL31 publie ou héberge les métadonnées et paquets de modules. Une installation locale vérifie la provenance, l’intégrité, la signature, la compatibilité et les dépendances avant installation. L’activation est ensuite contrôlée par organisation.

Le mécanisme d’exécution du code (chargement à chaud, redémarrage contrôlé ou autre) n’est pas encore décidé.

## Frontières de confiance et de données

- Le navigateur est considéré comme un client non fiable ; le serveur contrôle les autorisations.
- Les données métier d’une organisation sont isolées selon les règles à finaliser.
- La connexion au réseau local ne remplace pas l’authentification.
- L’installation locale et le cloud s’authentifient mutuellement selon un mécanisme à choisir.
- Les modules sont du code potentiellement privilégié ; leur signature seule ne remplace pas un modèle de confiance et d’isolation.
- Le cloud ne reçoit que les catégories de données décidées et nécessaires.
- Les sauvegardes sont indépendantes de la synchronisation et protégées dans un domaine de panne distinct.

## Comportement en cas de panne

- **Internet/cloud indisponible** : le serveur local continue les parcours éligibles ; les événements restent dans l’outbox.
- **Réseau local ou serveur local indisponible** : les clients ne peuvent pas effectuer des opérations serveur, sauf parcours hors ligne autonome explicitement conçu.
- **Cloud indisponible** : les installations locales continuent selon leurs règles et reprennent l’envoi après reconnexion.
- **Version incompatible** : l’événement ou le module est bloqué et signalé ; les données ne sont pas supprimées ni interprétées silencieusement.
- **Échec de mise à jour** : l’installation conserve un état diagnostiquable et suit la procédure de reprise ou restauration.

## Déploiement initial visé

Docker Compose est retenu pour les premiers déploiements local et cloud. L’installation locale comprend les services nécessaires au parcours métier du pilote ; l’infrastructure cloud est exploitée sur des serveurs Linux contrôlés par SOUL31.

Cette approche est destinée au lancement. La capacité, la haute disponibilité, le nombre de clients, le déploiement multi-nœud et une éventuelle orchestration ultérieure seront décidés à partir des besoins et mesures réels.

## Questions d’architecture ouvertes

- Le cloud reçoit-il seulement une copie et fournit-il des fonctions de lecture, ou accepte-t-il des écritures métier ?
- Quelle granularité d’isolation PostgreSQL retenir entre organisations ?
- Quel format de contrats d’API et d’événements utiliser ?
- Quel mécanisme d’authentification mutuelle protège les installations locales et le cloud ?
- Quel composant exécute les tâches de fond et l’envoi d’événements ?
- Le code d’un module peut-il être chargé à chaud et sous quelle isolation ?
- Comment gérer les fichiers entre serveur local, cloud et sauvegardes ?
- Quels objectifs de disponibilité, capacité et reprise sont nécessaires pour le pilote ?

## Documents associés

- [Modules et extensions](modules-et-extensions.md)
- [Données et modèle de domaine](donnees-et-modele-de-domaine.md)
- [Fonctionnement local](fonctionnement-local.md)
- [Réplication et synchronisation](replication-et-synchronisation.md)
- [Sécurité](securite.md)
- [Sauvegarde et restauration](sauvegarde-restauration.md)
- [Environnements et déploiement](../05-livraison-et-exploitation/environnements-et-deploiement.md)
