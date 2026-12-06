# Sécurité

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Utilisateurs, rôles et permissions](../01-noyau/utilisateurs-roles-permissions.md), [Modules et extensions](modules-et-extensions.md), [Installation et mises à jour](installation-activation-mise-a-jour.md), [Données et modèle de domaine](donnees-et-modele-de-domaine.md), [Journalisation et audit](../01-noyau/journalisation-et-audit.md)

## Objectif

Définir les exigences de sécurité applicables au noyau, aux modules, aux installations locales, au cloud auto-hébergé et à leurs échanges. Les exigences détaillées et leur vérification doivent évoluer avec le marché et les menaces identifiés.

## Actifs à protéger

- données métier et personnelles des organisations ;
- identifiants, sessions, clés, certificats et secrets ;
- intégrité des bases locales, cloud et sauvegardes ;
- paquets de modules, mises à jour et chaîne de publication ;
- traces d’audit et journaux ;
- disponibilité des installations locales et des services cloud ;
- isolation entre organisations et entre environnements d’exploitation.

## Menaces à considérer

Le modèle de menace doit au minimum prendre en compte :

- utilisateur authentifié tentant d’accéder à une autre organisation ou à des fonctions non autorisées ;
- appareil perdu, compte compromis ou session détournée ;
- interception ou modification de données sur le réseau local ou Internet ;
- paquet de module falsifié, compromis ou excessivement privilégié ;
- vulnérabilité dans une dépendance ou une mise à jour ;
- abus d’un compte d’administration ou d’un accès de support ;
- erreur d’exploitation, mauvaise configuration, panne ou restauration incorrecte ;
- tentative d’extraction de secrets depuis les journaux, fichiers ou sauvegardes.

Les scénarios propres aux pays, secteurs et obligations des premiers clients seront ajoutés après leur sélection.

## Frontières de confiance

SOUL31 traite comme frontières distinctes :

- navigateur/appareil utilisateur ;
- réseau local de l’entreprise ;
- serveur applicatif local ;
- base et stockage locaux ;
- registre de paquets et services cloud auto-hébergés de SOUL31 ;
- réseau entre entreprise et cloud ;
- opérateurs de la plateforme et administrateurs d’organisation ;
- code du noyau, code des modules et dépendances tierces.

La présence d’un service sur le réseau local ou dans l’infrastructure SOUL31 ne constitue pas à elle seule une preuve d’autorisation.

## Authentification et autorisation

- Toute action protégée requiert une identité authentifiée, sauf exception explicitement documentée.
- Toute autorisation est vérifiée côté serveur pour l’utilisateur, l’organisation, la ressource et l’action concernés.
- Le refus est le comportement par défaut en l’absence de permission explicite.
- Les privilèges d’exploitation du cloud sont séparés des droits d’accès aux données métier.
- Les sessions ont des règles explicites de création, expiration, révocation et réauthentification.
- Les politiques hors ligne documentent les limites liées aux révocations impossibles à propager immédiatement.

Les méthodes d’authentification, de récupération de compte, de MFA et de gestion de session restent à choisir dans la spécification des utilisateurs et des accès.

## Protection des communications et des données

- Les échanges entre navigateur, serveur local, cloud, registre et services doivent être authentifiés et protégés en transit.
- Les données stockées, sauvegardes et fichiers sont protégés contre les accès non autorisés selon leur sensibilité.
- Les secrets ne sont pas enregistrés dans le code, les manifestes de modules, journaux, messages d’erreur ou exports.
- Les clés et certificats ont un cycle de vie explicite : génération, distribution, stockage, rotation, révocation et sauvegarde contrôlée.
- Les données envoyées au cloud sont limitées aux catégories nécessaires et documentées.

Les protocoles, algorithmes, mécanismes de stockage des secrets et exigences de chiffrement exactes sont à décider avec les technologies retenues et les contraintes d’exploitation.

## Sécurité des modules et mises à jour

- Les paquets sont vérifiés avant installation et activation : provenance, intégrité, compatibilité et signature.
- Les permissions demandées par un module sont déclarées, minimisées et présentées à l’administrateur.
- Les mises à jour sont authentifiées, auditées et protégées contre le retour involontaire à une version vulnérable.
- Les modules ne peuvent pas contourner le contrôle d’accès du noyau ni lire directement les données privées d’autres modules.
- Tout code tiers nécessite un modèle de confiance, d’isolation, de revue et de mise à jour explicite avant distribution.

La signature des paquets est prévue comme exigence ; la gestion des clés, l’isolation d’exécution et le degré de confiance accordé aux extensions restent à concevoir.

## Sécurité du développement et des dépendances

Le processus de développement doit inclure la revue des changements sensibles, la gestion des dépendances, la correction des vulnérabilités, la protection des secrets et la publication contrôlée des versions.

Comme références de départ, SOUL31 propose :

- [OWASP Application Security Verification Standard (ASVS), version 5.0.0](https://owasp.org/www-project-application-security-verification-standard/) comme catalogue de contrôles vérifiables pour l’application web ; le niveau et les exigences applicables restent à sélectionner.
- [NIST Secure Software Development Framework (SSDF), SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) comme référence de pratiques de développement sécurisé. Le site NIST répertorie aussi une révision 1.2 en version préliminaire ; elle sera réévaluée lorsqu’elle sera finalisée.

Ces références guident la spécification et ne constituent pas une certification ou une déclaration de conformité.

## Journaux, audit et incidents

Les événements sensibles sont audités sans enregistrer de secrets ni de données non nécessaires. Les traces sont protégées contre la consultation, la modification et l’export non autorisés.

SOUL31 devra disposer d’un processus de signalement, triage, correction et communication des vulnérabilités et incidents. Les délais, responsabilités, niveaux de gravité, communication aux clients et procédures de confinement restent à définir.

## Sécurité d’exploitation

- Séparer les secrets, environnements et privilèges de production et de développement.
- Limiter les comptes système et accès aux serveurs au besoin opérationnel.
- Appliquer des mises à jour de sécurité aux hôtes, conteneurs, dépendances et modules.
- Réduire l’exposition réseau aux ports et services nécessaires.
- Surveiller l’état des sauvegardes, l’espace disque, les erreurs et les tentatives d’accès anormales.
- Tester les procédures de restauration et d’urgence ; les sauvegardes ne sont pas considérées fiables sans vérification.

La disponibilité cible, la redondance, le lieu physique des serveurs et le plan de continuité du cloud propre restent à spécifier.

## Critères d’acceptation à préciser

- [ ] Les actions protégées sont autorisées côté serveur dans le bon contexte d’organisation.
- [ ] Les communications sur réseau local et Internet sont authentifiées et protégées selon les exigences décidées.
- [ ] Les secrets ne sont pas présents dans le code, paquets, journaux ou messages d’erreur.
- [ ] Un paquet de module dont la provenance ou l’intégrité ne peut pas être vérifiée est refusé.
- [ ] Les opérations d’administration et accès de support sont limités et auditables.
- [ ] Les composants et dépendances ont un processus de mise à jour et de correction documenté.
- [ ] Une restauration peut être réalisée sans exposer les sauvegardes à des rôles non autorisés.
- [ ] Les scénarios de menace et contrôles pertinents sont reliés à des exigences vérifiables.

## Décisions ouvertes

- Quel niveau OWASP ASVS sera utilisé comme baseline et quels contrôles sont prioritaires pour le MVP ?
- Quel mécanisme d’identité et de session convient au fonctionnement hors ligne ?
- Quel modèle de chiffrement et de gestion des secrets s’applique sur les serveurs locaux et cloud ?
- Comment protéger et révoquer les clés qui signent les paquets de modules ?
- Les modules tiers seront-ils autorisés, et quel niveau d’isolation leur sera imposé ?
- Quelle politique de MFA et de réauthentification s’applique aux administrateurs et actions sensibles ?
- Quelles durées de conservation et obligations légales s’appliquent aux données, journaux et sauvegardes ?
- Qui reçoit et traite les signalements de vulnérabilité et incidents ?
- Quels objectifs de correction et de communication sont attendus ?
- Quel niveau de disponibilité et de reprise après sinistre SOUL31 peut garantir pour son cloud auto-hébergé ?
