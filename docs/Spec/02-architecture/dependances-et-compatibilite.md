# Dépendances et compatibilité

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Modules et extensions](modules-et-extensions.md), [Installation, activation et mise à jour](installation-activation-mise-a-jour.md), [Réplication et synchronisation](replication-et-synchronisation.md)

## Objectif

Définir comment SOUL31 déclare, vérifie et fait évoluer les dépendances entre le noyau et les modules afin d’éviter qu’une installation ou une mise à jour crée une combinaison incohérente.

## Déclarations de compatibilité

Chaque version de module déclare dans son manifeste :

- les versions du format de manifeste qu’elle comprend ;
- la plage de versions du noyau prise en charge ;
- les modules requis, leurs plages de versions et les dépendances optionnelles ;
- les contrats d’API ou d’événements dont elle dépend ;
- les versions de schéma de données attendues et les migrations fournies.

Le noyau vérifie ces déclarations lors de l’installation, de la mise à jour et de l’activation. Une plage déclarée n’est pas une preuve suffisante à elle seule : les combinaisons supportées doivent aussi être vérifiées et publiées par SOUL31.

## Versionnement proposé

Le versionnement sémantique (major.minor.patch) est proposé pour le noyau, les modules, les contrats et les paquets :

- **major** : changement incompatible nécessitant une migration ou une adaptation ;
- **minor** : ajout rétrocompatible ;
- **patch** : correction rétrocompatible.

Les règles exactes, notamment pour les versions préliminaires, les plages et les migrations, restent à valider avant de figer le manifeste.

Toute modification incompatible d’un contrat public doit être annoncée, documentée et accompagnée d’un chemin de migration ou d’une période de transition.

## Graphe de dépendances

Les dépendances entre modules sont explicites et résolues avant installation ou activation.

- Une dépendance obligatoire doit être installée et compatible avant l’activation du module qui en dépend.
- Une dépendance optionnelle peut être absente ; le module doit alors désactiver ou adapter clairement les fonctions qui s’y rapportent.
- Les dépendances circulaires sont refusées, sauf décision d’architecture documentée établissant une règle sûre.
- Une mise à jour ou désactivation ne doit pas casser silencieusement les modules dépendants.
- L’ordre d’installation et de migration respecte le graphe validé.

Les conflits de versions et les dépendances transitives doivent être présentés avant confirmation d’une opération d’administration.

## Matrice de versions supportées

SOUL31 maintient une matrice indiquant, pour chaque combinaison publiée :

- version du noyau ;
- version des modules concernés ;
- contrats d’API et formats d’événements ;
- version des schémas et migrations ;
- état supporté, obsolète ou bloqué ;
- chemin de mise à jour depuis les versions antérieures.

L’installateur ne doit pas considérer comme supportée une combinaison absente de la matrice ou déclarée incompatible.

## Mises à jour incompatibles

Lorsqu’une mise à jour contient un changement incompatible :

1. présenter les composants concernés et les prérequis ;
2. vérifier l’espace, la sauvegarde et les permissions nécessaires ;
3. sauvegarder ou rendre restaurables les données touchées ;
4. appliquer les migrations dans un ordre contrôlé ;
5. vérifier l’état des modules après mise à jour ;
6. signaler clairement les échecs et la marche à suivre.

Le retour à une ancienne version du code ne garantit pas que les données migrées peuvent être réutilisées. La compatibilité du schéma inverse doit être documentée ou une restauration doit être prévue.

## Versions locales et cloud

Les installations locales et le cloud SOUL31 peuvent temporairement exécuter des versions différentes. Les échanges de données doivent donc identifier les versions du noyau, des modules et des contrats nécessaires à l’interprétation des événements.

Si une version est incompatible, le système doit signaler le blocage et conserver les données non traitées de façon sûre. Il ne doit ni supprimer l’événement ni le marquer comme synchronisé sans l’avoir appliqué conformément au contrat.

La fenêtre de compatibilité pendant les mises à jour, l’ordre de mise à jour et les versions minimales acceptées par le cloud restent à définir.

## Dépréciation et retrait

Un contrat ou une fonctionnalité ne peut être supprimé sans identifier les modules et installations qui l’utilisent. La dépréciation doit préciser : annonce, alternative, période de transition, migration et date ou version de retrait.

Une version retirée du registre peut rester nécessaire à la restauration d’une installation. Les règles de disponibilité des anciens paquets et leur sécurité doivent être définies.

## Critères d’acceptation à préciser

- [ ] Une version de module déclare ses dépendances et compatibilités de façon vérifiable.
- [ ] Une combinaison incompatible est bloquée avant installation ou activation.
- [ ] L’ordre d’installation et de migration respecte le graphe des dépendances.
- [ ] Les dépendances et effets d’une désactivation sont présentés à l’administrateur.
- [ ] Une mise à jour incompatible fournit des prérequis et une stratégie de migration/restauration.
- [ ] Les échanges de synchronisation peuvent détecter les versions de contrat incompatibles.
- [ ] Une modification de contrat public a une période de transition documentée.

## Décisions ouvertes

- Valide-t-on SemVer pour le noyau, les modules et les contrats ?
- Quelles plages de versions du noyau restent supportées en production ?
- Combien de versions cloud/local en décalage la synchronisation doit-elle accepter ?
- Quel format représente les contraintes et dépendances dans le manifeste ?
- Les dépendances circulaires sont-elles interdites dans tous les cas ?
- Comment tester et publier une matrice de compatibilité ?
- Quelle durée conserver les paquets retirés pour permettre restauration et audit ?
- Comment traiter une vulnérabilité qui impose le retrait urgent d’une version ?
