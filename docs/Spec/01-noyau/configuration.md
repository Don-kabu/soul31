# Configuration SOUL31

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Vue d’ensemble du noyau](vue-ensemble.md), [Gestion des organisations](gestion-des-organisations.md), [Utilisateurs, rôles et permissions](utilisateurs-roles-permissions.md)

## Objectif

Définir comment SOUL31 stocke, valide, présente et applique les paramètres nécessaires au fonctionnement de la plateforme, d’une organisation et de ses modules.

La configuration concerne le comportement du système. Elle ne remplace pas les données métier gérées par les modules.

## Portées de configuration

### Installation

Paramètres qui s’appliquent à un déploiement local ou au cloud SOUL31 : identité de l’installation, options d’exploitation et réglages de services communs. Les secrets techniques sont gérés par un mécanisme dédié et ne sont pas exposés comme des paramètres ordinaires.

### Organisation

Paramètres propres à une organisation : nom affiché, préférences régionales, options fonctionnelles ou paramètres demandés par les modules activés. Les champs obligatoires dépendent du pays et des domaines métier retenus.

### Module

Paramètres déclarés par un module et rattachés à une portée documentée : organisation, installation ou autre portée autorisée. Le module doit fournir les informations nécessaires à leur validation et à leur présentation.

### Préférences utilisateur

Les préférences personnelles, par exemple la langue d’affichage ou la densité d’une liste, pourraient relever d’une portée distincte. Cette portée n’est pas encore décidée et ne doit pas être confondue avec la configuration métier de l’organisation.

## Règles générales proposées

- Chaque paramètre a un nom stable, une description, un type, une portée et, si nécessaire, une valeur par défaut.
- Les valeurs sont validées côté serveur avant enregistrement et réévaluées lorsqu’un module ou une version change.
- Les erreurs de validation indiquent le paramètre concerné et la correction attendue sans exposer de secret.
- Les paramètres d’un module sont namespacés pour éviter les collisions avec le noyau ou d’autres modules.
- Un module ne peut lire ou modifier que les paramètres déclarés auxquels son contrat lui donne accès.
- Les changements de paramètres sensibles ou ayant un effet métier sont attribués à un acteur et journalisés selon la politique d’audit.
- Les paramètres appliqués à une opération sont cohérents pendant son exécution ; leur changement ne doit pas corrompre une opération déjà commencée.

## Valeur effective et priorité

Lorsqu’un même comportement peut être défini à plusieurs portées, SOUL31 doit expliquer quelle valeur s’applique. Une règle de priorité entre paramètres globaux, organisationnels et ceux du module doit être arrêtée avant que plusieurs portées puissent remplacer la même valeur.

La règle exacte de priorité n’est pas encore fixée. Les paramètres de sécurité et d’intégrité ne doivent pas être abaissés par un réglage de portée plus faible.

## Confidentialité et secrets

Les mots de passe, clés d’API, clés de chiffrement et autres secrets ne doivent pas être stockés ni affichés comme des valeurs de configuration ordinaires. Le stockage, le renouvellement, les droits de lecture et la rotation des secrets seront définis dans la spécification de sécurité.

Les interfaces doivent masquer les valeurs sensibles après saisie et ne pas les inclure dans les journaux, messages d’erreur, exports ou synchronisations non autorisées.

## Installation locale, cloud et synchronisation

Chaque paramètre doit avoir une politique explicite : local uniquement, cloud uniquement, partagé, ou calculé. La synchronisation d’un paramètre ne doit pas être déduite uniquement de l’endroit où il a été modifié.

Les paramètres d’exploitation d’une installation locale ne sont pas automatiquement copiés dans le cloud. Les paramètres d’organisation communs peuvent être synchronisés si leur rôle, leur autorité et leur gestion des conflits sont définis. Les changements de configuration doivent être versionnés ou identifiés de manière à diagnostiquer les divergences.

## Changements de schéma et modules

Un module déclare ses paramètres et leur évolution avec ses versions. Lorsqu’un paramètre est renommé, supprimé ou change de type, le module fournit une migration ou une stratégie de compatibilité. Les mises à jour ne doivent pas effacer silencieusement une configuration valide.

## Interface de configuration

Les écrans doivent indiquer clairement :

- la portée du paramètre et l’organisation ou le module concerné ;
- la valeur actuelle, la valeur par défaut et les éventuelles contraintes ;
- si le paramètre est local ou synchronisé ;
- qui peut le consulter ou le modifier ;
- le résultat de la sauvegarde et les erreurs de validation.

Les parcours et écrans précis sont documentés dans [UI/UX global](../ui/README.md) et dans les spécifications des pages concernées.

## Critères d’acceptation à préciser

- [ ] Un utilisateur non autorisé ne peut pas modifier un paramètre protégé.
- [ ] Une valeur invalide est refusée avec un message compréhensible.
- [ ] Les paramètres de chaque module sont isolés par namespace et portée déclarée.
- [ ] Les secrets ne sont pas exposés dans l’interface, les journaux ou les erreurs.
- [ ] La portée locale/cloud d’un paramètre est connue avant sa synchronisation.
- [ ] Une migration de module préserve ou transforme explicitement les valeurs existantes.
- [ ] Les changements de configuration requis sont auditables.

## Décisions ouvertes

- Une portée de préférences utilisateur est-elle nécessaire dès le MVP ?
- Quelle priorité appliquer entre valeurs par défaut, installation, organisation et module ?
- Où gérer les secrets sur les installations locales et dans le cloud auto-hébergé ?
- Quels paramètres d’organisation sont synchronisés, et quelle installation fait autorité ?
- Les administrateurs peuvent-ils ajouter des champs personnalisés ?
- Comment exporter, sauvegarder et restaurer la configuration ?
- Quels paramètres doivent être modifiables sans redémarrage et lesquels nécessitent une application contrôlée ?
