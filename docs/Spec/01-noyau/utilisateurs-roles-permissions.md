# Utilisateurs, rôles et permissions

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Gestion des organisations](gestion-des-organisations.md), [Journalisation et audit](journalisation-et-audit.md)

## Objectif

Définir comment SOUL31 identifie les personnes, rattache leur accès aux organisations et contrôle les actions qu’elles peuvent effectuer dans le noyau et les modules.

## Concepts

- **Utilisateur** : identité d’une personne qui se connecte à SOUL31.
- **Membre d’organisation** : association entre un utilisateur et une organisation, avec un état et des rôles dans cette organisation.
- **Authentification** : vérification de l’identité de l’utilisateur.
- **Autorisation** : vérification que l’utilisateur a le droit d’effectuer une action sur une ressource dans un contexte donné.
- **Permission** : droit atomique associé à une action et à une ressource, par exemple consulter ou modifier les paramètres d’une organisation.
- **Rôle** : ensemble nommé de permissions accordé à un membre d’organisation.
- **Professionnel externe** : comptable, auditeur ou autre intervenant qui utilise son propre compte et reçoit un accès limité à une ou plusieurs organisations clientes.
- **Jeton d’invitation** : secret temporaire, limité dans le temps et à usage contrôlé, permettant à un professionnel d’accepter une invitation. Il ne représente pas à lui seul une autorisation permanente d’accès aux données.
- **Autorisation externe** : délégation explicite, accordée par une organisation à un professionnel, avec une portée, des permissions, une période de validité et un état révocable.

L’association utilisateur-organisation constitue la frontière de contrôle. Le modèle multi-organisation par installation est encore à décider ; voir la recommandation dans [Gestion des organisations](gestion-des-organisations.md).

## Principes d’accès

1. **Refus par défaut** : une action est interdite tant qu’une permission explicite ne l’autorise pas.
2. **Moindre privilège** : accorder uniquement les permissions nécessaires à la tâche.
3. **Contexte explicite** : toute action protégée est évaluée dans l’organisation et sur la ressource visées.
4. **Contrôle côté serveur** : masquer un bouton dans l’interface ne remplace jamais la vérification d’autorisation sur le serveur.
5. **Séparation des responsabilités** : les droits d’administration de la plateforme ne donnent pas automatiquement accès aux données métier d’une organisation.
6. **Traçabilité** : les changements de comptes, rôles et accès sensibles sont consignés selon la politique d’audit.

## Cycle de vie d’un utilisateur et de son accès

### Identité utilisateur

Un utilisateur possède un identifiant stable et les informations nécessaires à l’authentification et à la communication. Les champs obligatoires et leur politique de modification restent à définir.

### Accès à une organisation

Un utilisateur reçoit l’accès à une organisation par un processus autorisé à définir : invitation, création initiale ou administration. Son appartenance peut être active, en attente, suspendue ou révoquée ; les états définitifs et leurs transitions devront être validés.

La révocation ou suspension bloque les nouvelles actions protégées. Les sessions déjà ouvertes, appareils hors ligne et changements locaux en attente doivent respecter une politique d’expiration et de reprise à définir.

## Rôles et permissions

Les rôles sont accordés dans le contexte d’une organisation. Les modules peuvent déclarer les permissions métier dont ils ont besoin ; le noyau les rend administrables sans permettre à un module de contourner le contrôle serveur.

Exemples de capacités centrales à spécifier :

- consulter et modifier les paramètres de l’organisation ;
- inviter, suspendre et retirer un membre ;
- attribuer et retirer un rôle ;
- installer, activer ou désactiver un module ;
- consulter l’état de synchronisation et les journaux accessibles à l’organisation.

Ces exemples ne constituent pas encore un catalogue validé de permissions.

### Comptables et auditeurs externes

SOUL31 doit permettre à un comptable ou à un auditeur de se connecter avec son propre compte professionnel et de gérer des accès accordés par plusieurs entreprises clientes. L’accès à une entreprise n’est jamais hérité de l’accès à une autre : chaque organisation autorise séparément le professionnel et choisit la portée de la délégation.

Le parcours recommandé est le suivant :

1. Un administrateur autorisé de l’organisation crée une invitation destinée au professionnel, en précisant l’organisation, le rôle ou les permissions, les modules et données accessibles, ainsi que la date de début et la date d’expiration de l’autorisation.
2. SOUL31 produit un jeton d’invitation aléatoire, à durée limitée et à usage unique (ou invalidé dès son acceptation). Le jeton est transmis par un canal approprié et n’est pas enregistré en clair côté serveur.
3. Le professionnel accepte l’invitation, s’authentifie ou crée son compte, puis l’autorisation est rattachée à son identité vérifiée.
4. À chaque requête protégée, le serveur vérifie l’identité, l’organisation, la portée et les permissions accordées, ainsi que l’état et les dates de l’autorisation.
5. L’organisation peut suspendre ou révoquer l’autorisation avant son échéance. À l’expiration ou à la révocation, les nouvelles requêtes sont refusées et les sessions ou jetons de session associés sont invalidés selon la politique de sécurité.

Le jeton d’invitation et le jeton de session sont distincts. Un JWT peut être utilisé comme jeton de session de courte durée, mais il ne constitue pas la source durable des droits : ceux-ci restent définis par l’autorisation enregistrée côté serveur. Les sessions doivent être renouvelées et leur révocation doit prendre effet sans attendre l’expiration longue d’un JWT.

Les bornes de validité sont vérifiées côté serveur à chaque accès sensible. La politique doit définir le fuseau horaire de référence, le traitement de la date de fin et le comportement hors ligne. Une installation locale déconnectée ne doit pas prolonger silencieusement une délégation expirée : la durée maximale d’accès hors ligne d’un professionnel externe doit être courte, configurable et explicitement signalée. Les décisions sur cette durée restent ouvertes.

Les créations, acceptations, consultations sensibles, changements de portée, suspensions, révocations et expirations sont journalisés avec l’acteur, l’organisation concernée, l’horodatage et le résultat, sans enregistrer le jeton secret. Le professionnel doit pouvoir consulter les entreprises auxquelles il a accès, la portée de chaque accès et sa date d’expiration. Il ne peut ni transférer ni étendre lui-même une délégation.

Les autorisations externes ne donnent pas automatiquement accès aux données de toutes les entreprises d’un même compte professionnel. Les rapports consolidés multi-entreprises ne sont possibles que si chaque entreprise a explicitement autorisé les données et indicateurs concernés.

## Rôles d’administration

Il faut distinguer les responsabilités suivantes, même si leur attribution exacte reste à choisir :

- **Administrateur de plateforme** : exploite l’infrastructure et les fonctions globales de SOUL31.
- **Administrateur d’organisation** : gère les membres, paramètres et modules d’une organisation.
- **Utilisateur métier** : utilise les parcours autorisés des modules.

Un administrateur de plateforme ne devrait pas lire les données métier d’une organisation simplement du fait de son rôle d’exploitation. Tout accès exceptionnel de support ou d’urgence doit être limité, justifié et audité selon une politique à définir.

## Gestion des rôles

Le MVP devra déterminer si les rôles sont prédéfinis, personnalisables par organisation ou combinent des rôles système et des rôles personnalisés. Dans tous les cas :

- les rôles disposent d’un nom et d’une portée explicite ;
- les permissions effectives sont visibles par la personne qui administre les accès ;
- les changements de rôle s’appliquent aux actions suivantes selon une politique de session à définir ;
- les rôles nécessaires à l’administration ne peuvent pas être retirés au dernier administrateur sans mécanisme de récupération ;
- les permissions propres à un module sont documentées par ce module.

## Connexion locale et disponibilité hors ligne

L’authentification et la synchronisation sont des sujets distincts. Une installation locale peut être sans accès Internet ; les parcours déjà autorisés localement doivent suivre une politique hors ligne explicite.

Le produit doit définir comment il vérifie une identité hors ligne, combien de temps une session reste valide sans connexion, comment une révocation faite ailleurs est propagée et ce qu’il advient des actions enregistrées hors ligne après révocation.

Aucune méthode précise (mot de passe local, fournisseur d’identité, authentification multifacteur ou autre) n’est retenue par ce document.

## Sécurité des sessions et des accès

Les spécifications techniques devront définir :

- les mécanismes de connexion, récupération et expiration de session ;
- la protection des identifiants et secrets ;
- la prévention des accès entre organisations ;
- les règles de renouvellement et révocation des sessions ;
- les protections contre les tentatives répétées et les abus ;
- le traitement des changements d’accès pendant une période hors ligne.

Les identifiants transmis par l’interface, les tâches en arrière-plan et les messages de synchronisation doivent être revalidés côté serveur selon le contexte applicable.

Pour les invitations et délégations externes, les exigences détaillées sont :

- jeton d’invitation imprévisible, stocké sous forme protégée, à durée de vie courte et invalidé après acceptation, expiration ou révocation ;
- limitation des tentatives d’acceptation et possibilité de réémettre une invitation en invalidant l’ancienne ;
- autorisation liée au compte du professionnel après acceptation, jamais au seul porteur du jeton initial ;
- contrôle serveur de la portée et des dates à chaque opération protégée ;
- révocation qui bloque les nouvelles opérations et invalide les sessions concernées selon la politique définie ;
- journalisation des événements d’accès et d’administration sans exposer les secrets ;
- impossibilité d’utiliser une autorisation accordée par une organisation pour accéder à une autre organisation.

## Critères d’acceptation à préciser

- [ ] Un utilisateur non authentifié ne peut accéder à aucune fonction protégée.
- [ ] Chaque action sensible est autorisée côté serveur dans le contexte de la bonne organisation.
- [ ] Un membre ne peut consulter les organisations auxquelles il n’a pas accès.
- [ ] Les rôles affichent les permissions effectives qu’ils accordent.
- [ ] Les changements d’accès et les opérations d’administration sont traçables.
- [ ] La révocation, l’expiration de session et les actions hors ligne suivent une politique définie.
- [ ] Un professionnel externe ne peut accéder qu’aux organisations qui lui ont explicitement accordé une autorisation active.
- [ ] Un jeton d’invitation expiré, déjà utilisé ou révoqué ne peut pas être accepté.
- [ ] L’expiration ou la révocation d’une délégation bloque les nouvelles requêtes protégées, y compris celles présentées avec un jeton de session encore valide.
- [ ] La portée, la date d’expiration et l’état de chaque accès externe sont visibles par l’organisation qui l’a accordé et par le professionnel concerné.
- [ ] Les événements relatifs aux délégations externes sont auditables sans exposer les jetons secrets.
- [ ] Le dernier administrateur d’organisation ne peut pas être retiré sans procédure de récupération.

## Décisions ouvertes

- Un compte utilisateur est-il global à SOUL31 ou créé séparément pour chaque installation ?
- Un utilisateur peut-il appartenir à plusieurs organisations ?
- Quelle méthode d’authentification est adaptée au premier marché et à l’usage local ?
- Quelle durée et quelles limites appliquer aux sessions hors ligne ?
- Les rôles sont-ils standardisés, personnalisables, ou les deux ?
- Qui crée le premier compte administrateur et comment récupère-t-on l’accès perdu ?
- L’authentification multifacteur est-elle requise dès le MVP ou selon les rôles ?
- Quel mécanisme encadre un accès de support exceptionnel aux données ?
- Comment les révocations cloud sont-elles répercutées vers une installation temporairement déconnectée ?
- Quelle durée maximale autoriser pour une invitation et pour une session de professionnel externe ?
- Quelle durée maximale d’accès hors ligne appliquer aux comptables et auditeurs ?
- Les rôles externes seront-ils prédéfinis (par exemple comptable ou auditeur) et personnalisables par entreprise ?
- Quelle règle de fuseau horaire et d’inclusivité s’applique à la date d’expiration d’une délégation ?
- Quels canaux de transmission d’invitation et quelles protections supplémentaires seront exigés pour les rôles sensibles ?
