# Tableaux de bord SOUL31

- **Statut :** Proposition validée à détailler avec les premiers parcours
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Vision produit](../00-vision/vision-produit.md), [Principes UX](principes-ux.md), [Navigation et espace de travail](navigation-et-espace-de-travail.md), [Utilisateurs, rôles et permissions](../01-noyau/utilisateurs-roles-permissions.md), [Modèle UI des modules](../03-modules/modele-module/ui/README.md)

## Objectif

Définir la structure des tableaux de bord SOUL31 afin que chaque personne retrouve rapidement les informations et actions pertinentes, sans mélanger les entreprises ni les domaines métier.

## Structure générale

SOUL31 conserve un cadre d’application commun :

- **Barre supérieure** : entreprise active, recherche globale, notifications et compte.
- **Navigation latérale ou adaptée à l’appareil** : accueil, modules accessibles, favoris et préférences.
- **Zone de contenu** : titre, contexte, indicateurs et widgets autorisés.
- **État système** : disponibilité locale et état de synchronisation visibles séparément.

La disposition exacte selon la taille de l’écran est décrite dans [Navigation et espace de travail](navigation-et-espace-de-travail.md).

## Types de tableaux de bord

### Accueil personnel

Présente à l’utilisateur ses tâches, notifications, favoris et widgets qu’il a choisi d’afficher. Les données visibles restent limitées aux organisations et modules auxquels il a accès.

### Vue d’ensemble d’une entreprise

Affiche une synthèse des activités d’une entreprise à partir des modules activés et des permissions de l’utilisateur. Les indicateurs transversaux ne sont disponibles que si leurs règles de calcul, leur source et leur fraîcheur sont définies.

### Espace professionnel multi-entreprises

Un comptable ou un auditeur peut accéder à une liste des entreprises qui lui ont explicitement accordé un accès. Cette vue sert à choisir une entreprise et à reprendre les tâches autorisées pour celle-ci.

Par défaut, cette vue ne fusionne pas les données financières ou opérationnelles de plusieurs entreprises. Les données de la liste des clients se limitent à celles nécessaires pour distinguer l’entreprise, connaître l’état de l’accès et ouvrir le contexte autorisé.

Après sélection d’une entreprise :

- l’entreprise active reste visible ;
- les données et actions sont limitées à cette entreprise et aux permissions accordées ;
- le retour à l’espace professionnel est explicite ;
- les écrans ne conservent pas des données d’une entreprise précédente comme si elles appartenaient à la nouvelle.

L’accès à plusieurs entreprises est accordé et révocable séparément par chacune, conformément aux règles détaillées dans [Utilisateurs, rôles et permissions](../01-noyau/utilisateurs-roles-permissions.md).

### Tableau de bord d’un module

Chaque module peut proposer une vue d’accueil métier avec ses indicateurs, listes de travail, alertes et actions fréquentes. Le module documente cette expérience dans son dossier `ui/` et référence les règles globales définies ici.

Les exemples possibles pour le commerce incluent état des ventes, disponibilité du stock, commandes à suivre, documents à traiter ou contrôles en attente. Ce sont des pistes, pas des indicateurs fonctionnels validés.

## Adaptation au rôle

La composition peut varier selon le rôle et les permissions :

- **Dirigeant ou responsable** : synthèse de l’activité et tâches de supervision.
- **Vente ou caisse** : accès rapide aux actions quotidiennes autorisées.
- **Stock et achats** : articles, approvisionnements et tâches de suivi.
- **Comptable** : périodes, opérations à vérifier, documents et exports autorisés.
- **Auditeur** : éléments demandés, pièces disponibles et avancement des travaux autorisés.

Ces exemples ne définissent ni les rôles définitifs ni les règles comptables ou d’audit. Les modules spécifieront les indicateurs, leurs formules et les permissions nécessaires.

## Widgets et personnalisation

L’utilisateur peut personnaliser la présentation de son tableau de bord dans les limites des fonctions disponibles :

- ajouter, retirer, déplacer ou redimensionner les widgets autorisés ;
- choisir des modèles correspondant à son rôle ou à son activité ;
- modifier thème, couleurs et taille de police selon les options offertes ;
- ajuster les menus, raccourcis et favoris ;
- rétablir les paramètres par défaut.

La portée de chaque préférence (personnelle, modèle d’organisation ou disposition administrée) doit être définie. Une organisation peut éventuellement fournir des modèles de départ ; chaque utilisateur peut ensuite disposer de préférences personnelles si cette capacité est validée.

La personnalisation ne modifie jamais les permissions. Masquer un widget ou un menu ne révoque pas un droit, et rendre un widget visible ne permet pas d’accéder à des données interdites. Les éléments indispensables à la sécurité, à la sélection de l’entreprise active ou à l’état de synchronisation ne peuvent pas être masqués d’une façon qui induit l’utilisateur en erreur.

## États et fraîcheur des données

Chaque widget qui dépend de données dynamiques indique les états pertinents : chargement, aucun résultat, erreur, données périmées, hors ligne ou synchronisation en attente.

Un tableau de bord précise :

- la période et le périmètre couverts ;
- l’entreprise ou le contexte actif ;
- l’heure ou la fraîcheur des données si nécessaire ;
- l’état local ou cloud de la source ;
- un lien vers le détail ou la règle de calcul lorsque disponible.

Une donnée locale enregistrée mais non synchronisée ne doit pas être présentée comme confirmée par le cloud. Les indicateurs financiers doivent provenir de règles documentées par leur module et respecter la période et les filtres sélectionnés.

## Accessibilité et adaptation aux appareils

Les widgets conservent une hiérarchie de titres cohérente, un ordre de lecture logique, des libellés accessibles et des contrastes suffisants. Les vues denses doivent s’adapter aux appareils sans masquer les actions essentielles. Les utilisateurs peuvent ajuster la taille du texte dans les limites du système de design.

Les exigences détaillées relèvent des [Principes UX](principes-ux.md) et d’[Accessibilité et ergonomie](../04-exigences-transversales/accessibilite-et-ergonomie.md).

## Critères d’acceptation à préciser

- [ ] L’entreprise active est clairement identifiable sur tout tableau de bord d’entreprise.
- [ ] Un comptable ou auditeur ne voit que les entreprises qui lui ont accordé un accès.
- [ ] Les vues multi-entreprises n’agrègent pas de données métier sensibles par défaut.
- [ ] Chaque widget respecte les permissions et le contexte d’organisation côté serveur.
- [ ] L’utilisateur peut personnaliser les éléments autorisés et revenir à une disposition par défaut.
- [ ] Une personnalisation de menu ou de widget ne modifie pas les droits d’accès.
- [ ] Les widgets distinguent données locales, données synchronisées, données périmées et erreurs lorsque pertinent.
- [ ] La définition, la période et la fraîcheur des indicateurs sont consultables.
- [ ] Les tableaux de bord restent accessibles au clavier et lisibles sur les appareils ciblés.

## Décisions ouvertes

- L’accueil initial est-il personnel, rattaché à l’entreprise ou les deux ?
- Quelle information minimale apparaît dans l’espace multi-entreprises des professionnels ?
- Quels rôles et tableaux de bord standards sont nécessaires au premier pilote ?
- Les modèles de tableau de bord sont-ils administrés par l’organisation ou seulement personnalisés par l’utilisateur ?
- Quelle liberté de redimensionnement et de composition est souhaitée ?
- Quels composants de l’apparence sont configurables et quelles limites protègent l’accessibilité ?
- Quels widgets du module commerce sont utiles dès le lancement ?
- Quels indicateurs nécessitent une fraîcheur temps réel et lesquels peuvent être recalculés périodiquement ?
