# Données et modèle de domaine

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Gestion des organisations](../01-noyau/gestion-des-organisations.md), [Modules et extensions](modules-et-extensions.md), [Réplication et synchronisation](replication-et-synchronisation.md), [Sauvegarde et restauration](sauvegarde-restauration.md)

## Objectif

Établir les règles communes de propriété, identification, intégrité, évolution et synchronisation des données SOUL31. Les entités métier détaillées appartiennent aux spécifications de leurs modules.

## Couches de données

Les données logiques sont réparties selon leur responsabilité, même si certains éléments peuvent résider dans le même serveur PostgreSQL :

- **Noyau** : organisations, utilisateurs, accès, configuration commune et état des modules.
- **Modules métier** : objets et opérations propres à leur domaine.
- **Synchronisation** : outbox, curseurs, accusés de réception, états d’application et erreurs de traitement.
- **Audit et exploitation** : traces de sécurité, journaux applicatifs et métadonnées opérationnelles.
- **Fichiers** : documents et pièces jointes référencés par les données métier et stockés selon la stratégie de stockage objet auto-hébergée.

Le stockage physique, les schémas PostgreSQL et le partitionnement ne sont pas décidés par ce modèle logique.

## Propriété et frontière d’organisation

Chaque donnée métier doit avoir un propriétaire clairement défini : le noyau ou un module précis. Les données métier propres à une entreprise sont rattachées à une organisation.

Les requêtes, tâches, exports, événements et fichiers doivent préserver ce rattachement. Une organisation ne peut pas accéder aux données d’une autre organisation sans autorisation explicite définie par le produit.

Le nombre d’organisations par installation et la stratégie technique d’isolation restent ouverts, conformément à [Gestion des organisations](../01-noyau/gestion-des-organisations.md).

## Identifiants et références

- Les enregistrements échangés entre l’installation locale et le cloud possèdent un identifiant stable et unique dans le périmètre défini.
- Un identifiant métier lisible (par exemple numéro de facture ou code article) est distinct de l’identifiant technique, sauf choix explicite du module.
- Les références inter-modules passent par des contrats, API ou événements documentés et ne reposent pas sur l’accès direct à des tables privées.
- Les références externes conservent l’identité du système source et les règles de rapprochement nécessaires.
- Les identifiants ne sont pas réutilisés après suppression ou archivage.

Le format de l’identifiant technique et sa génération locale hors connexion restent à choisir. Il doit éviter les collisions entre installations qui créent des données simultanément.

## Intégrité et transactions

Les invariants d’un même acte métier doivent être validés de façon atomique dans une transaction adaptée. Les contraintes sont appliquées côté serveur et au niveau de persistance lorsque c’est possible, et ne reposent pas uniquement sur l’interface.

Une opération qui modifie plusieurs domaines respecte les contrats de chaque domaine et utilise les événements ou interfaces convenus. Elle ne contourne pas la propriété des données.

Les règles métier d’un module définissent la précision numérique, les unités, l’arrondi, les devises et les transitions d’état pertinentes. Les montants ne doivent pas dépendre de calculs flottants non maîtrisés.

## État et historique

Chaque module définit quelles données sont modifiables, historisées, annulables, archivables ou supprimables. Il doit distinguer les modifications métier de l’audit et de la synchronisation.

La suppression logique, l’historique complet, les dates d’effet, les politiques de conservation et les obligations de rectification dépendent du domaine et du marché. Ils ne sont pas imposés uniformément avant analyse.

## Temps et ordre

Les enregistrements dont le temps est utile distinguent, selon le besoin : date métier (par exemple date d’une opération), date de création, date de dernière modification et date de réception par le cloud.

Les dates sont conservées et affichées selon une règle de fuseau horaire explicite. Les horloges locales peuvent dériver ; un horodatage seul ne prouve pas l’ordre de deux changements concurrents. L’ordre de synchronisation doit utiliser des métadonnées adaptées et des règles propres au domaine.

## Synchronisation et outbox

Les opérations à transmettre au cloud enregistrent leur changement dans une transactional outbox au sein de la transaction métier. Les événements identifient au minimum l’organisation, l’installation source, le type et l’identifiant de l’objet, la version du contrat et l’identifiant de l’événement.

Le traitement doit être idempotent : recevoir plusieurs fois le même événement ne doit pas créer de doublon ou de double effet métier. L’état de traitement, l’accusé de réception et les erreurs sont suivis sans prétendre que les bases locale et cloud sont des maîtres égaux.

La synchronisation des données métier, des paramètres, fichiers, journaux et identités peut suivre des politiques différentes. Chaque catégorie indique sa source d’autorité, sa direction, ses règles de conflit et de rétention.

## Fichiers et pièces jointes

Les fichiers ne sont pas supposés être stockés directement comme contenu volumineux dans les lignes métier. Les objets métier conservent des références contrôlées vers leur fichier, son organisation, son type, sa taille, son empreinte et son état de synchronisation lorsque nécessaire.

Les accès aux fichiers suivent les permissions de l’objet parent. Les quotas, versions, formats autorisés, antivirus, chiffrement, stockage temporaire et suppression doivent être définis dans la spécification de sécurité et d’exploitation.

## Évolution du schéma

Chaque module est propriétaire des migrations de ses données ; le noyau ne modifie pas silencieusement un schéma métier. Les migrations sont versionnées, testables, ordonnées selon les dépendances et associées à une stratégie de sauvegarde et de reprise.

Une évolution de modèle doit préciser les versions compatibles, l’effet sur les installations hors ligne et la période durant laquelle les versions locales et cloud peuvent différer.

## Confidentialité et conservation

Les données sont classées selon leur sensibilité et leur besoin métier. Les spécifications déterminent les accès, exports, journaux, rétention, sauvegarde et suppression applicables. Les données personnelles et secrets ne doivent pas être copiés dans les événements ou journaux sans nécessité.

Le cloud SOUL31 est auto-hébergé, mais l’auto-hébergement ne remplace pas le chiffrement, la gestion des accès, les sauvegardes ni les obligations légales du marché ciblé.

## Critères d’acceptation à préciser

- [ ] Chaque entité métier possède un propriétaire et une organisation propriétaire lorsque nécessaire.
- [ ] Les accès inter-organisations sont contrôlés côté serveur.
- [ ] Les identifiants restent stables et uniques lors des créations locales et de la synchronisation.
- [ ] Les références entre modules utilisent des contrats documentés.
- [ ] Les événements sont idempotents et portent la version du contrat attendue.
- [ ] Les règles de transaction préservent les invariants métier définis par le module.
- [ ] Chaque migration précise son propriétaire, ses préconditions et sa stratégie de reprise.
- [ ] Les catégories de données précisent autorité, direction de synchronisation, rétention et accès.

## Décisions ouvertes

- Quel format d’identifiant stable convient aux créations hors ligne et à la synchronisation multi-installation ?
- Quelle stratégie PostgreSQL d’isolation et de schémas sera retenue ?
- Quel modèle d’événements et de versionnement utiliser pour la transactional outbox ?
- Comment résoudre les conflits pour chaque type de données métier ?
- Quelles catégories de données ont pour autorité l’installation locale, le cloud SOUL31 ou un autre système ?
- Quels horodatages, fuseaux et mécanismes d’ordre utiliser ?
- Quelles règles communes s’appliquent aux suppressions, archives, corrections et rétention ?
- Quel stockage objet auto-hébergé sera choisi et comment synchroniser les fichiers ?
- Quelles règles de chiffrement et de classification s’appliquent à chaque catégorie de données ?
