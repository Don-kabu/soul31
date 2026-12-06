# Notifications et tâches en arrière-plan

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Vue d’ensemble du noyau](vue-ensemble.md), [Journalisation et audit](journalisation-et-audit.md), [Réplication et synchronisation](../02-architecture/replication-et-synchronisation.md)

## Objectif

Définir les règles communes pour les traitements qui ne doivent pas bloquer une interaction utilisateur et pour les messages qui signalent un fait ou une action utile à une personne.

## Distinction des concepts

- **Tâche en arrière-plan** : travail exécuté de façon asynchrone par le système, par exemple produire un export ou traiter une opération planifiée.
- **Notification** : message présenté à un utilisateur au sujet d’un événement métier ou d’une tâche qui le concerne.
- **État de synchronisation** : état opérationnel indiquant les changements en attente, en cours ou en erreur. Il relève du fonctionnement local/cloud et ne doit pas être masqué dans une liste de notifications ordinaires.
- **Journal d’audit** : trace de sécurité ou d’administration conservée selon des règles spécifiques ; ce n’est pas une notification utilisateur.

## Tâches en arrière-plan

Chaque tâche asynchrone doit définir :

- son déclencheur et son objectif ;
- son propriétaire fonctionnel (noyau ou module) ;
- son contexte d’organisation, lorsqu’elle traite des données d’entreprise ;
- ses entrées et sorties attendues ;
- son état observable et sa politique de reprise ;
- les permissions qui s’appliquent à son déclenchement et à ses résultats.

Les états visibles envisagés sont : en attente, en cours, terminée, échouée et annulée. La machine d’état détaillée sera définie lors du choix des premières tâches.

Les tâches qui peuvent être relancées après incident doivent être idempotentes ou documenter comment éviter les doubles effets. Une nouvelle tentative ne doit pas créer deux fois une opération métier ou envoyer plusieurs notifications équivalentes sans justification.

Une tâche doit préserver le contexte de l’organisation et du module qui l’a déclenchée. Les erreurs destinées à l’utilisateur restent compréhensibles ; les détails techniques sont consignés dans les journaux protégés.

## Localisation des tâches

Une tâche doit être attribuée à une exécution locale ou cloud selon son besoin et son autorité sur les données. Les tâches métier requises pour le fonctionnement local ne doivent pas dépendre d’une disponibilité cloud permanente.

Les tâches locales en attente lors d’une panne, les tâches cloud, leurs priorités, leur reprise après redémarrage et le routage entre installations restent à spécifier. Aucun service de file ou fournisseur particulier n’est choisi ici.

## Notifications utilisateur

Une notification peut être créée lorsqu’un utilisateur doit connaître un résultat, une échéance ou une action requise. Elle doit préciser, selon le cas :

- le fait observé et sa date ;
- l’organisation concernée ;
- la source (noyau ou module) ;
- l’action ou la destination associée ;
- son niveau de priorité et son état de lecture.

Une notification ne doit pas divulguer de données à une personne qui n’a plus l’autorisation de consulter la ressource concernée. L’autorisation est revérifiée lors de l’ouverture de la destination.

Les notifications similaires peuvent être regroupées lorsque cela améliore la lisibilité, sans perdre l’accès au détail utile. La déduplication, l’expiration, l’archivage et la conservation restent à définir.

## Canaux et disponibilité

Le premier canal envisagé est le centre de notifications dans l’application. Les courriels, SMS, notifications système ou messageries externes ne sont pas inclus par défaut et nécessitent une décision distincte sur les coûts, consentements, secrets et dépendances réseau.

L’affichage peut être temps réel pour les utilisateurs connectés. Si l’utilisateur est hors ligne, la disponibilité de notifications métier dépendra des données locales et des règles de synchronisation. Les alertes purement locales doivent rester accessibles sans cloud.

## Préférences et contrôle utilisateur

Les utilisateurs peuvent éventuellement choisir les types de notifications non critiques et les canaux associés. Les alertes de sécurité et les actions indispensables au fonctionnement ne doivent pas pouvoir être désactivées sans politique explicite.

La préférence par utilisateur, la configuration par organisation, les notifications obligatoires et le traitement des notifications non lues restent à définir.

## Sécurité et confidentialité

- Contrôler les permissions avant de générer ou d’afficher une notification liée à une donnée protégée.
- Ne pas inclure de secret ni de donnée sensible dans un titre, un aperçu, un journal ou un canal externe.
- Vérifier de nouveau l’accès à la ressource lorsque l’utilisateur suit un lien depuis la notification.
- Limiter les accès aux détails des tâches selon le rôle de l’utilisateur.
- Tracer les actions administratives sur les tâches selon la politique d’audit.

## Critères d’acceptation à préciser

- [ ] Une tâche longue ne bloque pas la page qui l’a déclenchée.
- [ ] L’utilisateur peut connaître l’état et le résultat d’une tâche qui le concerne.
- [ ] Une reprise après incident n’entraîne pas de double effet métier.
- [ ] Une tâche conserve son contexte d’organisation et ses permissions.
- [ ] Une notification n’expose aucune donnée à un utilisateur non autorisé.
- [ ] Les états d’une tâche sont distingués de l’état de synchronisation.
- [ ] Le parcours local essentiel reste fonctionnel sans connexion cloud.

## Décisions ouvertes

- Quelles sont les premières tâches du noyau qui justifient un traitement asynchrone ?
- Quelles tâches sont exécutées localement et lesquelles dans le cloud auto-hébergé ?
- L’utilisateur peut-il consulter et annuler des tâches en cours ?
- Quels canaux de notification sont nécessaires au pilote ?
- Quelles notifications sont critiques et non désactivables ?
- Quelle politique appliquer au regroupement, à l’expiration et à la conservation ?
- Comment distribuer les notifications d’une organisation vers ses installations locales ?
- Quel mécanisme technique de file et de reprise convient au déploiement Docker Compose ?
