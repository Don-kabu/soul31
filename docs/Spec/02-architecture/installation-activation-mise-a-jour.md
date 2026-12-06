# Installation, activation et mise à jour

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Modules et extensions](modules-et-extensions.md), [Dépendances et compatibilité](dependances-et-compatibilite.md), [Sauvegarde et restauration](sauvegarde-restauration.md), [Sécurité](securite.md)

## Objectif

Définir le cycle de vie contrôlé d’un module et de ses versions dans une installation SOUL31, depuis la découverte du paquet jusqu’à son activation, sa mise à jour, sa désactivation ou son retrait.

## Acteurs et responsabilités

- **Administrateur d’installation** : autorise les changements affectant les composants communs et l’installation locale ou cloud.
- **Administrateur d’organisation** : active ou désactive un module pour une organisation si le paquet est installé et si son rôle l’y autorise.
- **Service de mise à jour** : vérifie les paquets, compatibilités, dépendances, migrations et résultats des opérations.

Les rôles précis et la possibilité de déléguer ces actions restent à définir dans la gestion des accès.

## États du paquet et du module

Le paquet peut être : disponible, téléchargé, vérifié, rejeté ou retiré du registre.

Dans une installation, le module peut être : absent, installé, en migration, prêt, actif pour une organisation, désactivé, en échec ou retiré. Les données existantes peuvent subsister après désactivation ou retrait du code.

Les états exacts, transitions et termes visibles dans l’interface seront fixés lors de la conception du flux d’administration.

## Installation d’un module

L’installation doit suivre un processus contrôlé :

1. L’administrateur choisit un module et une version disponibles dans le registre contrôlé par SOUL31 ou fournit un paquet d’une provenance approuvée.
2. SOUL31 télécharge le paquet ou le lit depuis sa source, puis vérifie son intégrité, sa signature et sa provenance.
3. Le manifeste et le contenu sont validés ; les dépendances, versions du noyau, permissions demandées et migrations requises sont affichées.
4. L’installateur vérifie les préconditions, l’espace disponible, l’état de santé de l’installation et la possibilité de sauvegarder les données concernées.
5. L’administrateur confirme l’opération. Les changements nécessaires sont appliqués selon un ordre contrôlé.
6. Les migrations et contrôles de santé sont exécutés, puis le résultat est enregistré et audité.
7. Le module devient disponible pour l’activation par organisation après validation de son état.

Si une vérification échoue, le paquet n’est pas activé et la raison est affichée. Aucune migration partielle ne doit être déclarée réussie.

## Activation pour une organisation

Avant activation, SOUL31 vérifie :

- l’autorisation de la personne qui demande l’action ;
- l’état valide du paquet installé ;
- la compatibilité avec le noyau et les modules requis ;
- les paramètres et prérequis de données nécessaires ;
- les permissions que le module ajoutera et les éventuels effets sur l’organisation.

L’activation peut inclure une migration ou une initialisation spécifique à l’organisation. Si cette étape échoue, l’interface doit indiquer si le module reste désactivé et quelles données ou opérations ont été préservées.

## Mise à jour d’un module

Une mise à jour suit un flux similaire à l’installation, avec contrôle de la version source et cible, de la matrice de compatibilité, des dépendances, des changements de manifeste et des migrations.

Avant confirmation, l’administrateur reçoit un résumé des modules touchés, des organisations affectées, des permissions modifiées, des interruptions prévues si elles sont connues, des migrations et des moyens de reprise.

Le mécanisme d’application peut nécessiter un redémarrage contrôlé du service. L’objectif de réduire l’interruption est à étudier, mais le chargement à chaud du code n’est pas une garantie de la première version.

## Échec et reprise

En cas d’échec :

- l’opération est marquée en échec et reste diagnostiquable ;
- le système ne déclare pas le module à jour ou activé si les validations n’ont pas abouti ;
- les journaux identifient la phase et la cause sans exposer de secret ;
- les données restent dans un état documenté et récupérable ;
- l’installateur propose une reprise, une restauration ou une intervention selon la nature de l’échec.

Le retour arrière du code ne suffit pas à annuler une migration de données. Chaque mise à jour doit déclarer si elle est réversible et prévoir une sauvegarde/restauration ou une migration compensatoire si nécessaire.

## Désactivation

La désactivation empêche d’utiliser les fonctions du module pour l’organisation concernée. Elle doit contrôler les tâches en cours, automatisations, modules dépendants et données non finalisées.

La désactivation ne supprime pas les données du module. Elle ne peut se terminer silencieusement si une dépendance ou un traitement en cours rend l’action incohérente.

## Retrait et suppression des données

Le retrait du paquet et la suppression des données sont des actions différentes. Un module ne peut être retiré du runtime que si les dépendances, tâches actives, obligations de synchronisation et politiques de conservation le permettent.

La suppression définitive des données nécessite une action distincte, une permission spécifique, une confirmation explicite et le respect des obligations légales et des sauvegardes. La politique précise reste à définir selon le marché ciblé.

## Mises à jour cloud et installations locales

Les paquets et mises à jour sont distribués depuis l’infrastructure contrôlée par SOUL31. Une installation locale temporairement hors ligne doit continuer à utiliser les modules déjà installés selon leur compatibilité locale.

Une mise à jour du cloud ne doit pas rendre silencieusement incompatibles les événements produits par une installation locale. L’ordre de mise à jour et la fenêtre de compatibilité doivent être définis dans [Dépendances et compatibilité](dependances-et-compatibilite.md) et [Réplication et synchronisation](replication-et-synchronisation.md).

La politique de mise à jour (manuelle, notification, téléchargement préalable ou automatisée) peut différer entre le noyau et les modules ; aucune mise à jour destructive ne doit être appliquée sans garde-fous et stratégie de restauration.

## Traçabilité

Chaque opération d’installation, activation, désactivation, mise à jour ou retrait conserve au minimum : acteur, installation, organisation concernée, module, version source et cible, date, résultat, migrations exécutées et identifiant de corrélation.

Les traces ne contiennent pas de secret ou de contenu métier non nécessaire. Voir [Journalisation et audit](../01-noyau/journalisation-et-audit.md).

## Critères d’acceptation à préciser

- [ ] Un paquet invalide, non signé ou incompatible est rejeté avant exécution de son code ou migration.
- [ ] Les dépendances, permissions et effets des migrations sont visibles avant confirmation.
- [ ] Une activation par organisation est refusée si le rôle ou les prérequis sont insuffisants.
- [ ] Une opération échouée ne se présente pas comme réussie et fournit une voie de diagnostic/reprise.
- [ ] La désactivation conserve les données et vérifie les dépendances et tâches en cours.
- [ ] La suppression de données est distincte du retrait du module et nécessite une autorisation explicite.
- [ ] Les opérations de cycle de vie sont auditées.
- [ ] Une installation locale hors ligne conserve ses modules déjà installés jusqu’à une mise à jour contrôlée.

## Décisions ouvertes

- Une mise à jour peut-elle être déclenchée par l’administrateur seul, ou existe-t-il des notifications et mises à jour automatiques ?
- Quelles opérations peuvent être sans interruption et lesquelles nécessitent une fenêtre de maintenance ?
- Quel mécanisme garantit l’intégrité et la signature des paquets ?
- Quelle stratégie adopter pour sauvegardes, migrations longues et reprise après interruption ?
- Les mises à jour du noyau et des modules suivent-elles le même processus ?
- Comment gérer les installations locales hors ligne qui sont plusieurs versions derrière le cloud ?
- Combien de versions précédentes faut-il conserver pour le retour arrière ou la restauration ?
