# Stack technologique SOUL31

- **Statut :** Stack de départ acceptée
- **Dernière mise à jour :** 2026-10-03
- **Portée :** première version ; les versions exactes des composants seront fixées au démarrage de l’implémentation.

## Objectifs techniques

SOUL31 doit offrir une interface réactive, fonctionner sur le réseau local sans dépendre d’Internet pour les parcours essentiels, synchroniser ses données vers une infrastructure cloud contrôlée par le propriétaire du produit et permettre l’ajout maîtrisé de modules.

## Stack retenue

| Domaine | Technologie / approche | Raison et statut |
|---|---|---|
| Interface | React, TypeScript, Vite, application web installable (PWA) | Interface web commune sur ordinateur et appareils du réseau local. Accepté. |
| Serveur applicatif | NestJS et TypeScript, organisé en monolithe modulaire | Partage du langage avec l’interface et frontières métier explicites, sans distribuer prématurément les services. Accepté. |
| Base locale | PostgreSQL | Base transactionnelle commune aux opérations locales et au serveur cloud. Accepté. |
| Base cloud | PostgreSQL auto-hébergé | Réplication des données sur une infrastructure opérée par SOUL31. Accepté. |
| Temps réel | WebSocket pour diffuser les événements applicatifs | Mise à jour rapide des écrans des utilisateurs connectés. Accepté. |
| Synchronisation | Transactional outbox et service de synchronisation applicatif | Publie les changements après validation transactionnelle et permet reprise, suivi et gestion des conflits. Accepté comme approche ; protocole détaillé à spécifier. |
| Modules | Paquets déclaratifs avec manifeste, dépendances et migrations | Installation contrôlée, activation par organisation et compatibilité explicite. Le chargement arbitraire de code à chaud est exclu de la première version. Accepté. |
| Conteneurs | Docker Compose pour les déploiements initiaux local et cloud | Déploiement reproductible sur serveurs Linux que SOUL31 contrôle. Accepté pour la première version. |
| Fichiers | Stockage objet avec API compatible S3, hébergé sur l’infrastructure SOUL31 | Stocke documents et pièces jointes sans utiliser un service de stockage cloud tiers. Le logiciel de stockage reste à choisir. |

## Cloud propre et auto-hébergé

Le cloud de SOUL31 est une infrastructure exploitée et administrée par le propriétaire du produit. L’hébergement principal, les bases de données, le stockage des fichiers et les services applicatifs ne doivent pas dépendre d’un cloud public ou d’un service managé appartenant à un tiers.

La première version vise un ou plusieurs serveurs Linux contrôlés par SOUL31, avec Docker Compose. Les données restent sous contrôle opérationnel de SOUL31. Les sauvegardes, les mises à jour de sécurité, la supervision, la capacité matérielle et le plan de reprise sont donc également à sa charge.

Le terme « cloud propre » ne fixe pas encore le lieu ni la propriété juridique du matériel. Il reste à décider si les serveurs seront physiquement détenus par SOUL31 ou installés dans un centre de données sous contrat. Un hébergement en centre de données peut réduire l’investissement matériel, mais implique des frais et dépendances d’infrastructure à comparer. Cette décision ne change pas l’exigence : SOUL31 garde le contrôle de son système et n’utilise pas une plateforme cloud tierce comme dépendance applicative.

Des fournisseurs externes peuvent éventuellement être utilisés pour des services périphériques tels que l’enregistrement du nom de domaine ou la connectivité réseau. Ils ne doivent pas héberger les données métier ou les composants centraux sans décision explicite.

## Topologie de données visée

- L’installation locale de l’entreprise enregistre les opérations métier dans sa base PostgreSQL locale.
- Un mécanisme outbox inscrit les changements à synchroniser dans la même transaction que l’opération métier.
- Un service de synchronisation transmet ces changements au cloud propre de SOUL31 et reprend après les interruptions réseau.
- La première version ne permet pas aux deux bases de modifier simultanément les mêmes enregistrements sans règles de conflit explicitement définies.
- La politique de lecture et d’écriture distante, la résolution des conflits, le chiffrement des flux et la rétention des données seront détaillés dans les spécifications de synchronisation et de sécurité.

## Structure modulaire

Le serveur démarre comme un seul déploiement applicatif avec des modules internes séparés par domaine. Chaque module expose ses capacités au moyen de contrats versionnés et déclare ses dépendances, permissions, événements et migrations.

L’installation d’un module devra vérifier sa signature, son intégrité et sa compatibilité avant activation. Les mises à jour seront appliquées de façon contrôlée, avec sauvegarde préalable, migrations traçables et stratégie de retour en arrière. Le dépôt et le mécanisme de distribution des modules seront opérés par SOUL31.

## Inspiration de Hermes

SOUL31 s’inspire de l’expérience d’application cohérente et de la séparation entre interface et services système observées dans Hermes IDE. Cette inspiration porte sur la clarté des responsabilités, l’interface réactive et l’extensibilité encadrée ; elle ne signifie pas reprendre sa stack de stockage ou son architecture de bureau mono-utilisateur. SOUL31 reste une application ERP multi-utilisateur avec serveur local et réplication cloud.

## Points à décider avant implémentation

- Versions exactes de React, TypeScript, NestJS, PostgreSQL et des images de conteneurs.
- Choix du logiciel de stockage objet auto-hébergé compatible S3.
- Matériel, lieu d’hébergement, connectivité et redondance du cloud propre.
- Stratégie d’identité, authentification et gestion des secrets.
- Contrat de module, format de paquet, signature, registre et politiques d’activation.
- Protocole détaillé de synchronisation, gestion des conflits et accès distant.
- Objectifs chiffrés de disponibilité, sauvegarde, restauration, latence et capacité.
