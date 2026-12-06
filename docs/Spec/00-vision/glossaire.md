# Glossaire SOUL31

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03

Ce glossaire fixe le sens des termes communs utilisés dans les spécifications. Les termes métier propres à un domaine devront être définis dans la spécification de leur module.

| Terme | Définition dans SOUL31 |
|---|---|
| **Activation d’un module** | Action qui rend un module installé disponible pour une organisation, sous réserve de compatibilité, de dépendances et de permissions. |
| **Cloud SOUL31** | Infrastructure cloud auto-hébergée et exploitée sous le contrôle de SOUL31, destinée aux fonctions cloud et à la réception des données synchronisées. La propriété physique des serveurs et leur lieu d’hébergement restent à décider. |
| **Conflit de synchronisation** | Situation où des changements incompatibles portent sur une même donnée ou un même objet avant que les installations concernées aient convergé. Les règles de résolution doivent être définies par domaine métier. |
| **Dépendance de module** | Capacité ou version d’un autre module ou du noyau requise pour installer ou exécuter un module. |
| **Événement métier** | Fait significatif survenu dans le système et décrit de façon structurée, par exemple la validation d’une opération. Les événements nécessaires à la synchronisation et à l’audit sont définis par les spécifications concernées. |
| **Installation locale** | Déploiement de SOUL31 exécuté sur un serveur contrôlé par l’entreprise et accessible depuis son réseau local. Ses caractéristiques matérielles restent à préciser. |
| **Manifest de module** | Fichier déclaratif décrivant notamment l’identité, la version, la compatibilité, les dépendances, permissions et migrations d’un module. Le format exact reste à spécifier. |
| **Migration** | Changement versionné appliqué aux données ou à la configuration pour faire évoluer le schéma ou le comportement lors d’une mise à jour. |
| **Module** | Extension fonctionnelle de SOUL31 qui porte un domaine métier et respecte les contrats du noyau. Un module déclare ses dépendances, permissions, migrations et compatibilité. |
| **Monolithe modulaire** | Application déployée comme un ensemble cohérent, dont les domaines internes sont séparés par des frontières et contrats explicites. C’est l’approche serveur retenue pour la première version. |
| **Noyau** | Capacités communes de la plateforme utilisées par les modules, comme la gestion des organisations, des accès, de la configuration et des services transversaux. Le périmètre exact est spécifié dans la section Noyau. |
| **Organisation** | Entreprise ou entité cliente représentée dans SOUL31, à laquelle sont associés des utilisateurs, paramètres, modules activés et données. Les règles d’isolation restent à détailler. |
| **Outbox transactionnelle** | Mécanisme qui enregistre un changement à transmettre dans la même transaction que l’opération métier, afin que le changement puisse être envoyé de façon fiable après validation. |
| **Paquet de module** | Unité versionnée et vérifiable qui contient le code et les déclarations nécessaires à l’installation d’un module. Le format et le mécanisme de signature restent à spécifier. |
| **Permission** | Autorisation explicite d’effectuer une action ou de consulter une ressource, attribuée selon les rôles et les règles d’accès de l’organisation. |
| **Réplication** | Terme général désignant le transfert et la convergence des changements entre installations. Dans SOUL31, les règles précises sont portées par la synchronisation applicative ; une réplication native et directe des deux bases n’est pas présumée. |
| **Rôle** | Regroupement de permissions associé à un utilisateur dans le contexte d’une organisation. Les rôles initiaux et leur administration restent à définir. |
| **Synchronisation applicative** | Transmission contrôlée des changements métier entre l’installation locale et le cloud SOUL31 au moyen de mécanismes applicatifs, notamment l’outbox transactionnelle. Elle doit tolérer les interruptions réseau et rendre les erreurs visibles. |
| **Temps réel** | Mise à jour des interfaces connectées peu après un changement, par exemple au moyen de WebSocket. Cela ne signifie pas que les données distantes sont disponibles instantanément lorsque le réseau est interrompu. |
| **Utilisateur** | Personne qui s’authentifie dans SOUL31 et agit dans une ou plusieurs organisations selon ses permissions. |
| **Utilisateur hors ligne** | Utilisateur dont l’installation locale est temporairement sans accès au cloud. Les fonctions disponibles et les changements en attente dépendent du parcours concerné. |

## Règles terminologiques

- Employer **installation locale** pour le déploiement de l’entreprise et **cloud SOUL31** pour l’infrastructure cloud auto-hébergée.
- Employer **synchronisation applicative** lorsqu’il s’agit des changements métier transmis par SOUL31. Ne pas laisser entendre que les bases sont automatiquement des maîtres égaux.
- Employer **module installé** pour un module présent dans l’environnement et **module activé** pour un module disponible à une organisation.
- Lorsqu’un terme métier possède un sens précis dans un module, définir ce sens dans le glossaire du module et le relier à ce glossaire commun.
- Mettre à jour ce fichier lorsqu’une décision modifie le sens d’un terme utilisé dans plusieurs spécifications.
