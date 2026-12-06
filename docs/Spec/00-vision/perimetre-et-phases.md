# Périmètre et phases de SOUL31

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Document lié :** [Vision produit](vision-produit.md)

## Objectif

Définir une progression réaliste pour SOUL31 : valider un besoin d’entreprise, construire un socle local/cloud fiable, livrer un premier périmètre métier, puis étendre le produit avec des modules indépendants.

Le secteur cible, le premier client type et le premier module ne sont pas encore décidés. Les phases ci-dessous structurent le travail sans présumer de ces choix.

## Périmètre envisagé pour la première version

La première version devra permettre à une entreprise pilote de réaliser un ensemble restreint de tâches métier de bout en bout, avec :

- un noyau commun pour l’organisation, les utilisateurs, les rôles et les permissions nécessaires au périmètre choisi ;
- un seul module métier prioritaire, sélectionné après validation du besoin utilisateur ;
- une interface cohérente avec les principes UI/UX de SOUL31 ;
- un déploiement sur le réseau local de l’entreprise ;
- la continuité des parcours essentiels en cas de coupure Internet ;
- la synchronisation vers le cloud auto-hébergé par SOUL31, avec visibilité sur l’état et les erreurs ;
- des sauvegardes et une procédure de restauration adaptées au pilote ;
- une méthode contrôlée d’installation, d’activation et de mise à jour du module.

Les fonctions précises du noyau et du module dépendront des parcours retenus. Ce document ne valide pas encore un domaine métier particulier.

## Hors périmètre de la première version

Sauf décision ultérieure motivée par le pilote, la première version ne vise pas à :

- couvrir l’ensemble des métiers d’un ERP complet ;
- livrer plusieurs modules métier majeurs en même temps ;
- proposer une place de marché publique de modules ;
- charger du code arbitraire à chaud en production ;
- autoriser des écritures simultanées et indépendantes sur les mêmes données locales et cloud sans stratégie de conflits définie ;
- garantir une disponibilité, une capacité ou des objectifs de performance chiffrés avant leur mesure et leur validation ;
- automatiser des obligations comptables, fiscales ou réglementaires d’un pays avant d’avoir choisi le marché concerné.

## Phases proposées

| Phase | Objectif | Livrables principaux | Critère de passage |
|---|---|---|---|
| 0. Découverte et cadrage | Comprendre le client cible et identifier un problème prioritaire | Profil d’entreprise cible, entretiens, parcours prioritaire, premier module candidat, hypothèses et risques | Un problème fréquent et suffisamment important est confirmé par des utilisateurs cibles ; un pilote potentiel est identifié |
| 1. Spécification du MVP | Transformer le besoin confirmé en comportement vérifiable | Périmètre fonctionnel, règles métier, rôles, parcours UI/UX, critères d’acceptation, limites du MVP | Le périmètre peut être livré et évalué avec un scénario utilisateur complet |
| 2. Socle technique | Construire les fondations locales, modulaires et auto-hébergées | Noyau minimal, installation locale, base PostgreSQL, authentification et permissions minimales, journalisation, mécanisme de sauvegarde et première synchronisation | Installation et restauration démontrées ; comportement lors d’une coupure et d’une reconnexion documenté et vérifié |
| 3. Premier module et pilote | Livrer le premier flux métier à une entreprise pilote | Module métier choisi, écrans, permissions, validations, synchronisation liée au flux, documentation opérateur | Les utilisateurs pilotes accomplissent le parcours convenu et les incidents sont mesurés et traités |
| 4. Stabilisation | Corriger les problèmes observés avant d’élargir le déploiement | Corrections, supervision, procédures de mise à jour, objectifs de service initiaux et retour pilote | Les critères de qualité et d’exploitation définis pour le pilote sont atteints |
| 5. Extension progressive | Ajouter d’autres modules selon la demande confirmée | Modules supplémentaires, dépendances et migrations documentées | Chaque module apporte une valeur confirmée et respecte les contrats du noyau |

## Principes de priorisation

1. Choisir les fonctionnalités selon leur valeur pour le premier utilisateur cible et leur fréquence d’usage.
2. Livrer un parcours métier complet plutôt qu’une collection d’écrans incomplets.
3. Traiter tôt les risques qui menacent les données : coupure réseau, reprise, sauvegarde, mise à jour et migration.
4. N’ajouter au noyau que les capacités communes nécessaires à plusieurs parcours ou indispensables à la sécurité et à l’exploitation.
5. Reporter les modules non nécessaires au pilote, même s’ils sont prévus à long terme.

## Décisions nécessaires pour fermer le cadrage

- Pays ou région de lancement.
- Type, taille et secteur de l’entreprise cible.
- Profil de la personne qui utilisera SOUL31 chaque jour et profil de l’administrateur.
- Problème métier initial et flux complet à couvrir.
- Module candidat prioritaire et fonctions explicitement exclues de ce module.
- Modèle de déploiement local visé : serveur dédié, ordinateur existant ou autre dispositif.
- Fonctions cloud requises dès le pilote et règles d’accès à distance.
- Entreprise pilote, données de démonstration ou conditions d’un essai réel.
- Critères mesurables de réussite, notamment sur la continuité locale, la synchronisation et la facilité d’usage.

## Suivi des décisions

Une décision de périmètre qui change les utilisateurs, le premier module, les données synchronisées ou le niveau de service doit être reportée dans ce document et dans les spécifications concernées. Les choix d’architecture structurants sont consignés dans `02-architecture/decisions/`.
