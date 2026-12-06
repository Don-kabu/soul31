# Modules et extensions

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Vue d’architecture](vue-architecture.md), [Dépendances et compatibilité](dependances-et-compatibilite.md), [Installation, activation et mise à jour](installation-activation-mise-a-jour.md), [Stack technologique](../06-technologies/stack-recommandee.md), [Modèle de module](../03-modules/modele-specification-module.md)

## Objectif

Définir les règles d’architecture qui permettent d’étendre SOUL31 par des modules métier, sans faire dépendre le noyau des règles propres à chaque domaine et sans compromettre la sécurité ou la cohérence des données.

## Approche retenue

Pour la première version, SOUL31 est construit comme un monolithe modulaire. Le noyau et les modules peuvent être présents dans un même déploiement, mais chaque module possède un périmètre, des contrats et des données métier dont il est responsable.

Les modules sont décrits comme des paquets déclaratifs comportant un manifeste, des dépendances, des permissions et des migrations. L’installation et l’activation sont contrôlées. Un module peut être activé ou désactivé par organisation.

L’ajout de modules sans reconstruire tout le produit est un objectif de conception. Le mécanisme d’exécution exact — chargement à l’exécution, redémarrage contrôlé du service ou autre mécanisme — reste à décider. Le chargement arbitraire de code à chaud n’est pas validé pour la première version.

## Responsabilité et frontières d’un module

Chaque module :

- possède son domaine métier, ses règles et ses données ;
- documente les utilisateurs, permissions et organisations concernés ;
- consomme les capacités du noyau au moyen de contrats documentés ;
- expose ses fonctions aux autres modules uniquement par des interfaces supportées ;
- déclare ses pages, parcours, événements, tâches et paramètres ;
- fournit les migrations nécessaires à l’évolution de ses propres données ;
- déclare les compatibilités et dépendances requises.

Un module ne doit pas :

- lire ou modifier directement les tables privées d’un autre module ;
- contourner l’autorisation du noyau ;
- modifier le noyau ou ses contrats sans une version compatible ;
- exécuter du code non vérifié ou non autorisé ;
- s’installer silencieusement ou s’activer pour une organisation sans autorisation.

## Contrats d’extension

Les points d’extension possibles incluent les services métier, routes ou API, événements, tâches, pages de navigation, permissions, paramètres et migrations. Chaque extension doit utiliser une interface documentée et versionnée.

Les contrats doivent évoluer de façon additive autant que possible. Toute modification incompatible nécessite une version majeure ou une période de transition, la documentation des impacts et un chemin de migration.

Les détails du format d’API, du modèle d’événements, des points d’entrée d’interface et de l’isolation des processus restent à spécifier avant implémentation.

## Manifeste de module

Le manifeste est la déclaration vérifiable du module. Il devra préciser au minimum :

- identifiant et nom lisibles ;
- version du module et version de format du manifeste ;
- version minimale et maximale compatible du noyau, ou règle équivalente ;
- dépendances sur d’autres modules et leurs contraintes de version ;
- permissions requises et capacités utilisées ;
- migrations de données et paramètres déclarés ;
- contributions à l’interface, événements et tâches exposés ;
- empreinte et provenance du paquet ;
- éditeur, licence et notes de version lorsque ces champs sont applicables.

Le schéma exact du manifeste n’est pas encore choisi. Les champs doivent être validés avant que le paquet puisse être installé.

## Distribution et confiance

Les paquets sont distribués par un registre ou dépôt contrôlé par SOUL31. Une installation vérifie l’intégrité, la provenance et la signature du paquet avant de l’utiliser. La gestion des clés, la révocation des signatures, la politique de publication et les règles applicables aux modules tiers restent à concevoir.

L’activation d’un module accorde uniquement les capacités déclarées et autorisées. Si les modules exécutent du code tiers, le modèle d’isolation et les protections d’exécution doivent être spécifiés avant d’autoriser leur distribution. Un manifeste déclaratif ne suffit pas à rendre du code fiable.

## Installation et activation

Le cycle de vie attendu doit permettre de distinguer :

1. **Disponible** : le paquet est publié dans un registre de confiance.
2. **Téléchargé** : le paquet est présent dans l’installation.
3. **Vérifié** : intégrité, signature, compatibilité et dépendances ont été contrôlées.
4. **Installé** : le code et les déclarations sont présents dans l’environnement.
5. **Migré** : les changements de schéma requis ont été appliqués de façon contrôlée.
6. **Activé** : le module est disponible à une ou plusieurs organisations autorisées.
7. **Désactivé** : le module n’est plus proposé pour une organisation, mais ses données sont conservées selon une politique à définir.
8. **Retiré** : le paquet est supprimé lorsque ses dépendances, ses données et ses obligations de conservation le permettent.

Les étapes exactes, l’ordre des migrations, les redémarrages nécessaires et les droits d’administration sont détaillés dans [Installation, activation et mise à jour](installation-activation-mise-a-jour.md).

## Données et migrations

Les données restent attribuées à leur module propriétaire et, lorsqu’elles sont propres à une entreprise, à leur organisation. Les identifiants, schémas et événements doivent rester cohérents lors des synchronisations locale/cloud.

Une migration est versionnée, traçable et exécutée avec un contrôle préalable. Elle doit préciser les préconditions, effets, durée estimée si connue, risques, compatibilité et possibilité de reprise. Une désactivation ne supprime pas implicitement les données du module.

Le retour arrière du code et le retour arrière des données sont deux opérations distinctes. Une migration destructive ne peut être automatiquement annulée sans mécanisme conçu à cet effet ; une sauvegarde préalable et une procédure de restauration peuvent être nécessaires.

## Activation par organisation

Un paquet peut être installé dans une instance tout en restant désactivé pour certaines organisations. L’activation vérifie les permissions de l’administrateur, la compatibilité, les dépendances et la configuration minimale.

Un changement d’état du module ne doit pas laisser l’interface exposer des actions indisponibles. Les traitements déjà en cours, les données existantes, les notifications et les dépendances inverses doivent être pris en compte avant désactivation ou retrait.

## Fonctionnement local et cloud

Le mécanisme de distribution des modules et le fonctionnement des parcours métier sont distincts de la synchronisation des données. Une interruption Internet ne doit pas rendre inutilisable un module déjà installé localement pour ses parcours essentiels.

La synchronisation doit connaître les versions de noyau et de module nécessaires à la compréhension des événements. Les environnements local et cloud qui échangent des données doivent appliquer des règles de compatibilité explicites ; un paquet manquant ou incompatible ne doit pas conduire à interpréter silencieusement un événement inconnu.

## Critères d’acceptation à préciser

- [ ] Un module déclare et valide son identité, sa compatibilité, ses dépendances, permissions et migrations.
- [ ] Un module incompatible ou dont l’intégrité n’est pas vérifiée est refusé avant activation.
- [ ] Les données métier restent sous la responsabilité de leur module et de leur organisation.
- [ ] L’activation est explicite, autorisée et propre à l’organisation.
- [ ] Un module ne peut pas contourner les permissions ni lire les données privées d’un autre module.
- [ ] La désactivation conserve les données selon une politique définie et bloque correctement les fonctions du module.
- [ ] Les migrations sont traçables et s’accompagnent d’une stratégie de sauvegarde et de reprise.
- [ ] Un module installé localement peut respecter les parcours hors ligne définis pour son domaine.

## Décisions ouvertes

- Un module serveur peut-il être chargé à l’exécution sans redémarrer le service ?
- L’ajout d’un module peut-il éviter tout redéploiement du noyau dans le MVP, ou seulement éviter sa reconstruction ?
- Quel format et quelle version de schéma utiliser pour les manifestes ?
- Quels types de modules sont autorisés : internes uniquement au départ, ou tiers également ?
- Quel est le niveau de signature, revue, sandboxing et isolation requis ?
- Où héberger le registre de paquets auto-géré par SOUL31 et comment révoquer une version ?
- Comment traiter les dépendances circulaires, conflits de version et désactivation d’un module requis ?
- Quelles garanties de compatibilité doivent exister entre versions de noyau et de modules ?
- Quel plan de migration et de restauration est exigé pour les mises à jour sans interruption ?
