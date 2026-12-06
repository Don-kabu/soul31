# Journalisation et audit

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Utilisateurs, rôles et permissions](utilisateurs-roles-permissions.md), [Notifications et tâches](notifications-et-taches.md), [Réplication et synchronisation](../02-architecture/replication-et-synchronisation.md), [Sécurité](../02-architecture/securite.md)

## Objectif

Définir les traces nécessaires pour diagnostiquer le fonctionnement de SOUL31 et comprendre les opérations sensibles effectuées par les utilisateurs ou le système.

## Types de traces

### Journaux techniques

Aident à diagnostiquer l’application, ses dépendances, les tâches asynchrones et la synchronisation. Ils sont structurés et contiennent un niveau, une date, un composant, un message et, si disponible, un identifiant de corrélation.

### Traces d’audit

Enregistrent les opérations significatives sur les accès, la configuration, les modules et les données métier. Elles permettent de retrouver l’acteur, l’action, la cible, le contexte et le résultat.

### Événements métier

Décrivent les changements utiles aux règles métier ou à la synchronisation. Un événement métier peut être associé à une trace d’audit, mais les deux notions ne sont pas identiques : un journal d’audit n’est pas à lui seul un mécanisme de synchronisation.

## Opérations à auditer

Le périmètre initial doit couvrir au minimum les opérations sensibles suivantes :

- création, suspension, réactivation et fermeture d’une organisation ;
- authentifications réussies ou refusées selon la politique de sécurité ;
- invitations, révocations et changements de rôles ou permissions ;
- modifications de paramètres de sécurité ou de configuration importants ;
- installation, activation, désactivation et mise à jour d’un module ;
- accès de support ou d’administration exceptionnels ;
- échecs ou reprises ayant un effet sur l’intégrité des données ;
- opérations métier que chaque module déclare auditables.

La liste exacte des événements métier dépendra des modules et obligations du marché cible.

## Contenu d’une trace d’audit

Chaque événement d’audit doit enregistrer, lorsque l’information est disponible :

- identifiant d’événement stable ;
- date et heure avec représentation du fuseau ou de l’offset ;
- organisation et installation concernées ;
- acteur (utilisateur, service ou système) ;
- action effectuée et résultat (réussite, refus, échec) ;
- type et identifiant de la ressource cible ;
- origine ou composant responsable ;
- identifiant de corrélation permettant de relier les étapes d’une opération ;
- justification ou motif lorsque l’opération l’exige.

Les détails avant/après ne sont enregistrés que si cela est utile, autorisé et sûr. Les mots de passe, jetons, clés, secrets et données sensibles non nécessaires ne doivent jamais être écrits dans les journaux.

## Protection et consultation

Les journaux techniques sont accessibles aux personnes responsables du support ou de l’exploitation selon leurs permissions. Les traces d’audit accessibles à une organisation sont consultables par les rôles autorisés, dans les limites de l’organisation.

Les utilisateurs ne peuvent pas modifier ou supprimer directement les traces d’audit depuis l’application. Les capacités de correction, purge ou export seront contrôlées, justifiées et elles-mêmes auditables. Le niveau de protection contre une modification directe par un administrateur de serveur reste à décider.

Une trace d’audit ne doit pas accorder l’accès à la ressource référencée : les permissions sont vérifiées à chaque consultation du détail associé.

## Fonctionnement local et synchronisation

L’installation locale doit produire les traces nécessaires même quand le cloud est indisponible. Les événements destinés au cloud peuvent être transmis ultérieurement selon les règles de synchronisation ; l’enregistrement local ne doit pas dépendre d’un accusé de réception cloud.

La synchronisation des journaux doit conserver leur identifiant d’origine, leur contexte d’organisation et leur provenance afin d’éviter les doublons et de distinguer l’heure de l’événement de l’heure de réception cloud.

Les journaux techniques locaux et cloud peuvent avoir des durées de conservation distinctes. Le détail des files, reprises, horloges, rétention et sauvegardes est à spécifier avec l’exploitation.

## Recherche, export et alertes

La recherche doit permettre aux rôles autorisés de filtrer par période, acteur, type d’opération, ressource, résultat et identifiant de corrélation, dans le périmètre permis.

Les exports d’audit doivent limiter les données au besoin métier, appliquer les permissions et éviter d’inclure les secrets. Les alertes en temps réel sur des événements suspects relèvent de la politique de sécurité et ne sont pas encore définies.

## Critères d’acceptation à préciser

- [ ] Une opération sensible produit une trace attribuée à son acteur et à son organisation.
- [ ] Les échecs, refus et accès de support sont tracés selon la politique définie.
- [ ] Les secrets et données sensibles non nécessaires sont absents des journaux.
- [ ] Les utilisateurs ne peuvent pas accéder aux traces d’une autre organisation sans droit explicite.
- [ ] Les événements créés hors ligne conservent leur origine et ne sont pas dupliqués lors de la synchronisation.
- [ ] Les actions de consultation sensible, d’export ou de purge sont contrôlées et traçables.
- [ ] Une personne autorisée peut relier les étapes d’une opération à l’aide d’un identifiant de corrélation.

## Décisions ouvertes

- Quelles opérations métier doivent être auditées par le premier module ?
- Quelles durées de conservation s’appliquent aux journaux techniques et à l’audit ?
- Qui peut consulter ou exporter les traces d’une organisation ?
- Quel niveau d’immutabilité ou de détection d’altération est nécessaire ?
- Comment traiter la correction ou la suppression requise par une obligation légale ?
- Quelles données de diagnostic peuvent quitter l’installation locale vers le cloud SOUL31 ?
- Les événements de sécurité doivent-ils générer des alertes ou notifications particulières ?
- Quelle stratégie de synchronisation s’applique aux traces volumineuses ou retardées ?
