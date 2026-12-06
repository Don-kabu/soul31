# Réplication et synchronisation

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Fonctionnement local](fonctionnement-local.md), [Données et modèle de domaine](donnees-et-modele-de-domaine.md), [Modules et extensions](modules-et-extensions.md), [Sécurité](securite.md)

## Objectif

Définir comment les données et événements utiles circulent entre une installation locale SOUL31 et le cloud auto-hébergé par SOUL31, notamment pendant les coupures, les reprises et les incompatibilités de versions.

## Synchronisation applicative, pas réplication brute de base

SOUL31 transmet des changements au moyen de mécanismes applicatifs explicites. Le cloud n’est pas supposé partager directement les fichiers ou les journaux internes de PostgreSQL avec l’installation locale.

Cette approche permet de contrôler quelles données sont transmises, leur version, leur organisation, leur propriétaire et les règles de traitement. Les bases locale et cloud ne sont pas déclarées automatiquement comme deux maîtres symétriques.

## Modèle de direction proposé pour le MVP

Pour les **données métier**, le modèle initial proposé est :

- l’installation locale est le point d’écriture primaire ;
- les événements métier locaux sont envoyés de façon asynchrone vers le cloud SOUL31 ;
- le cloud reçoit et conserve une copie selon une politique à définir ;
- le cloud ne modifie pas les mêmes données métier pendant cette phase sans contrat explicite.

Ce modèle réduit les conflits d’écriture entre local et cloud et préserve le fonctionnement local pendant une coupure Internet. Il reste à confirmer avec les besoins d’accès distant, de rapports, de sauvegarde et d’administration.

Les données de contrôle — par exemple catalogue de versions de modules, commandes de mise à jour ou configuration cloud — peuvent circuler dans l’autre sens, mais suivent des contrats et des autorités distincts. Il faut définir séparément l’autorité et la direction de chaque catégorie de données.

## Transactional outbox

Lorsqu’une opération métier locale doit être transmise, SOUL31 écrit l’opération et l’événement outbox correspondant dans la même transaction. Ainsi, aucun changement validé ne dépend d’un envoi réseau immédiat pour être conservé localement.

Un processus de synchronisation lit les événements en attente et les envoie au cloud lorsque la connexion est disponible. Chaque événement conserve son état de traitement et son résultat.

## Contrat d’événement

Un événement synchronisable doit inclure, selon son type :

- identifiant d’événement stable et unique ;
- version de son schéma/contrat ;
- organisation et installation source ;
- domaine et type d’événement ;
- identifiant de l’objet concerné ;
- séquence ou version de l’objet lorsque nécessaire ;
- date de création locale et métadonnées de corrélation ;
- données strictement nécessaires à son traitement.

Les événements ne doivent pas contenir de secrets ni de données sensibles non requises. Le détail du format et des tailles maximales est à définir.

## Livraison, accusés de réception et idempotence

Le transport doit tolérer les interruptions et les nouvelles tentatives. Le modèle proposé accepte qu’un événement puisse être envoyé plusieurs fois ; le cloud doit donc le traiter de façon idempotente à partir de son identifiant stable.

Le système distingue au minimum : en attente, en cours, acquitté, réessayable, bloqué pour intervention et rejeté comme invalide. Un événement n’est acquitté qu’après traitement conforme par le destinataire.

Les nouvelles tentatives, leur cadence, les limites et la remise en file des événements bloqués restent à définir. Le système ne doit pas supprimer silencieusement un événement qui ne peut être traité.

## Ordre des événements

Un ordre global entre toutes les opérations n’est pas nécessairement garanti. Lorsque l’ordre est requis, il est préservé au niveau d’un objet ou d’un agrégat métier identifié. Un événement qui dépend d’un changement antérieur ne doit pas être appliqué avant celui-ci.

La résolution des séquences manquantes, événements tardifs ou versions divergentes est définie par contrat et par domaine métier.

## Conflits

Le modèle local→cloud unidirectionnel proposé évite que les deux côtés modifient simultanément les mêmes données métier au MVP. Il n’élimine pas les conflits dans l’installation locale, les rejeux, les doublons, les modifications manuelles ou les événements incompatibles ; ces cas doivent être traités explicitement.

Si SOUL31 autorise ultérieurement des modifications distantes, le domaine concerné doit définir avant activation : autorité d’écriture, versionnement, détection de conflit, priorité ou fusion, résolution manuelle éventuelle et traçabilité. Une règle générique « dernière écriture gagnante » ne doit pas être appliquée aux données ERP sans validation métier.

## Données supprimées et pièces jointes

Les suppressions doivent être représentées de façon à pouvoir être transmises et appliquées sans réapparition accidentelle lors d’un rejeu. Le mécanisme de tombstone ou équivalent et sa durée de conservation restent à définir.

Les fichiers volumineux peuvent nécessiter un flux de transfert séparé de l’événement métier. Le lien entre fichier et objet, sa vérification d’intégrité, sa progression, ses reprises et ses permissions doivent rester cohérents.

## Interruptions, reprise et restauration

Lors d’une coupure :

- les opérations locales éligibles continuent et créent des événements en attente ;
- la file outbox est conservée de manière durable ;
- l’interface distingue enregistrement local et synchronisation cloud ;
- après reconnexion, le service reprend sans perdre ni dupliquer les effets métier.

Après restauration d’une sauvegarde, l’installation doit conserver son identité et ses métadonnées de synchronisation, ou suivre une procédure de réconciliation documentée. La restauration d’un état ancien ne doit pas conduire à réutiliser les identifiants d’événements ou à supprimer silencieusement des changements déjà acquittés.

## Versions et compatibilité

Chaque échange identifie les versions de noyau, module et contrat pertinentes. Le destinataire vérifie qu’il comprend l’événement avant application.

Un événement incompatible reste conservé et visible comme bloqué ; il ne doit pas être écarté ou déclaré synchronisé. Les mises à jour du cloud et des installations locales respectent la matrice de compatibilité définie dans [Dépendances et compatibilité](dependances-et-compatibilite.md).

## Sécurité et confidentialité

Les échanges sont authentifiés et protégés en transit. Le cloud vérifie l’identité de l’installation, les autorisations et l’organisation de chaque événement. La gestion des certificats ou clés, le chiffrement au repos, la rotation et la révocation restent à préciser dans [Sécurité](securite.md).

Le cloud ne doit recevoir que les données nécessaires à la fonction décidée. Les règles de rétention, de sauvegarde, d’accès support et de suppression s’appliquent aussi aux copies synchronisées.

## Observabilité

Les administrateurs doivent pouvoir consulter :

- dernière tentative et dernier accusé de réception ;
- nombre ou ancienneté des événements en attente ;
- événements bloqués ou rejetés et cause compréhensible ;
- version de contrat ou module concernée ;
- action de reprise proposée et historique de traitement.

Les diagnostics ne révèlent ni secrets ni contenu métier au-delà des permissions de l’acteur.

## Critères d’acceptation à préciser

- [ ] Une transaction métier éligible crée son événement outbox de façon atomique.
- [ ] Une panne réseau ne perd pas les opérations locales validées.
- [ ] La répétition d’un événement ne duplique pas son effet métier.
- [ ] L’état en attente, acquitté ou bloqué est consultable par un rôle autorisé.
- [ ] Un événement incompatible ou invalide est conservé et signalé.
- [ ] Les données et fichiers synchronisés respectent l’organisation, le propriétaire et les permissions.
- [ ] La restauration d’une sauvegarde permet de reprendre la synchronisation sans duplication ou perte silencieuse.
- [ ] Les changements simultanés locaux/cloud sont interdits ou traités selon des règles explicites par domaine.

## Décisions ouvertes

- Valide-t-on une synchronisation métier locale→cloud à sens unique pour le MVP ?
- Quelles fonctions le cloud fournit-il à partir de la copie : sauvegarde, lecture distante, rapports, support ou autre ?
- Quelles catégories de données sont synchronisées, et lesquelles restent exclusivement locales ?
- Quelle garantie de livraison, de reprise et de conservation est requise ?
- Quel format/versionnement adopter pour les événements ?
- Quel ordre est requis par les premiers modules ?
- Comment traiter suppressions, corrections, fichiers volumineux et restaurations anciennes ?
- Quelle authentification mutuelle et quel chiffrement utiliser entre installations et cloud ?
- Quels seuils de retard, volume d’outbox et objectifs de convergence sont acceptables ?
