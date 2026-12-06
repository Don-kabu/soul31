# Performance et temps réel

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Vision produit](../00-vision/vision-produit.md), [Fonctionnement local](../02-architecture/fonctionnement-local.md), [Réplication et synchronisation](../02-architecture/replication-et-synchronisation.md), [Supervision et diagnostics](../05-livraison-et-exploitation/supervision-et-diagnostics.md)

## Objectif

Définir comment SOUL31 mesure et décrit la rapidité perçue, le traitement des opérations métier, les mises à jour visibles en direct et la synchronisation entre l’installation locale et le cloud.

## Trois notions à distinguer

1. **Réactivité locale** : délai entre une action utilisateur et son retour depuis l’installation locale.
2. **Mise à jour temps réel dans l’installation** : délai entre un changement enregistré et son affichage aux autres utilisateurs connectés au même serveur local.
3. **Synchronisation cloud** : délai entre l’enregistrement local et la réception confirmée par le cloud SOUL31.

Le terme « temps réel » désigne ici des mises à jour rapides pour les utilisateurs connectés, sans garantie de temps réel dur. La synchronisation cloud est asynchrone et dépend du réseau ; elle ne peut pas être considérée comme instantanée lorsque la connexion est absente.

## Expérience utilisateur attendue

- Les actions courantes reçoivent un retour visible immédiatement : en cours, enregistrée localement, en attente de synchronisation, confirmée ou en erreur.
- Le serveur local confirme les opérations métier après leur validation et leur enregistrement selon les règles transactionnelles du module.
- Les opérations longues (exports, importations, traitement de lots) sont exécutées en tâche de fond et présentent leur état sans bloquer l’interface.
- L’interface évite les doubles soumissions et indique lorsqu’une action peut être répétée sans risque.
- Les changements reçus d’un autre utilisateur local mettent à jour les vues concernées sans exiger une actualisation manuelle, selon les parcours retenus.
- La perte d’une connexion WebSocket ne rend pas l’état métier silencieusement périmé ; l’application détecte la déconnexion et récupère l’état à la reconnexion.

## Mesure de performance

Chaque parcours critique définit :

- point de départ et de fin de la mesure ;
- taille et forme des données utilisées ;
- conditions réseau et matériel ;
- temps de réponse côté interface, serveur et base ;
- taux de succès, erreurs et effets sur les autres utilisateurs ;
- percentile ou méthode statistique rapportée (par exemple médiane et p95) ;
- objectif de performance convenu pour le pilote.

Aucun seuil chiffré n’est validé à ce stade. Les mesures doivent inclure des conditions réalistes d’installation locale et de charge plutôt que de s’appuyer uniquement sur l’environnement de développement.

## Chargements de données

- Les listes longues utilisent pagination ou chargement progressif selon le parcours.
- Les filtres, tris et recherches indiquent clairement leur périmètre et leur état.
- Une opération de lecture coûteuse ne doit pas empêcher les autres utilisateurs d’effectuer les opérations prioritaires.
- Les mises à jour reçues en direct ne doivent pas faire perdre le contexte, le tri ou une modification non enregistrée.
- Les attentes fréquentes et volumes de données sont documentés dans les spécifications de modules.

Le comportement exact de recherche hors ligne et les mécanismes de cache ne sont pas encore décidés.

## Temps réel local

L’application utilise WebSocket dans la stack proposée pour diffuser les changements pertinents aux utilisateurs connectés. Les messages exposent uniquement le minimum nécessaire et sont limités au contexte d’organisation et aux permissions de l’utilisateur.

Si une mise à jour n’est pas reçue (déconnexion, reconnexion ou message manqué), le client doit pouvoir récupérer l’état de référence de façon sûre. Les événements ne remplacent pas une vérification d’accès lors de la lecture des données.

Le regroupement des événements, les garanties d’ordre, le comportement en présence d’un grand nombre de clients et la stratégie de récupération sont à définir.

## Synchronisation cloud

La synchronisation locale/cloud possède ses propres indicateurs et objectifs de fraîcheur. Les mesures distinguent l’âge du plus ancien événement en attente, le délai de confirmation et le volume de la file.

Un délai de synchronisation dégradé ne doit pas bloquer les parcours locaux déclarés disponibles. Les seuils d’alerte, la reprise de gros volumes après coupure et les objectifs de convergence seront définis selon les catégories de données et le pilote.

## Charge et dégradation contrôlée

La conception identifie les limites de capacité du serveur local et du cloud, les parcours prioritaires et les comportements lorsque les ressources sont saturées. Les services non essentiels, tâches de fond et exports peuvent être différés avant de dégrader les transactions métier prioritaires.

Les tests de charge doivent prendre en compte le nombre d’utilisateurs simultanés, la taille des organisations, les volumes de synchronisation et les pointes de reprise après panne. Les objectifs quantifiés seront choisis après estimation et mesure.

## Accessibilité et perception de rapidité

Les écrans affichent des états de chargement appropriés sans laisser croire qu’une action a réussi avant sa confirmation. Les retours sont perceptibles au clavier et aux technologies d’assistance. Les exigences détaillées sont décrites dans [Accessibilité et ergonomie](accessibilite-et-ergonomie.md).

## Critères d’acceptation à préciser

- [ ] Les parcours prioritaires ont un protocole de mesure documenté et des objectifs approuvés.
- [ ] L’interface distingue traitement en cours, enregistrement local, synchronisation et confirmation cloud.
- [ ] Une déconnexion/reconnexion du canal temps réel ne laisse pas les vues dans un état périmé silencieux.
- [ ] Les changements diffusés respectent organisation et permissions.
- [ ] Une tâche longue ne bloque pas les autres opérations essentielles.
- [ ] La dégradation réseau/cloud ne bloque pas les parcours locaux déclarés disponibles.
- [ ] Les mesures rapportent les conditions, percentiles et taux d’erreur, pas uniquement un temps moyen.
- [ ] Les retours d’état restent accessibles et compréhensibles.

## Décisions ouvertes

- Quels sont les parcours prioritaires et leurs cibles de latence locales ?
- Quel nombre d’utilisateurs simultanés et quel volume de données doit supporter le premier pilote ?
- Quel délai de propagation des changements entre utilisateurs locaux est acceptable ?
- Quels objectifs de fraîcheur et de reprise sont nécessaires pour la synchronisation cloud ?
- Quels messages doivent être transmis en WebSocket et comment le client récupère-t-il les événements manqués ?
- Quelles fonctions de cache et recherche hors ligne sont requises ?
- Comment protéger les transactions prioritaires sous charge ou après une longue coupure ?
- Quels appareils, navigateurs et qualités de réseau seront utilisés comme base de mesure ?
