# Vision produit SOUL31

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03

## Vision

Construire SOUL31 comme une plateforme ERP modulaire capable de servir, à terme, des entreprises de formes et de secteurs variés. Les modules spécialisés doivent pouvoir s’appuyer sur un noyau partagé afin que les services d’une même entreprise travaillent dans une application cohérente et autour de données reliées.

SOUL31 commencera par répondre aux besoins des boutiques, commerces et supermarchés en République démocratique du Congo (RDC), puis visera un déploiement international. La couverture de nombreux secteurs est l’ambition à long terme ; elle ne signifie pas que tous les secteurs seront livrés dans la première version.

## Promesse du produit

SOUL31 vise à réduire la fragmentation des données et des outils dans les entreprises. Au lieu de gérer chaque service dans une application isolée, l’entreprise pourra réunir progressivement ses opérations dans une plateforme commune, avec des modules qui partagent les informations autorisées et respectent les règles de chaque domaine.

L’application doit aussi permettre à des professionnels externes — notamment comptables et auditeurs — de travailler à distance sur les données des entreprises qui leur accordent un accès. Un même professionnel peut intervenir pour plusieurs entreprises, avec des accès séparés et accordés par chacune.

La plateforme doit permettre à l’entreprise d’activer les fonctions dont elle a besoin, de travailler sur son installation locale même si l’accès à Internet est interrompu, puis de synchroniser ses données vers le cloud propre, auto-hébergé et exploité par SOUL31.

L’interface doit être largement personnalisable par l’utilisateur ou l’organisation : thèmes, couleurs, taille de police, menus et autres préférences à préciser. Cette personnalisation devra rester compatible avec l’accessibilité, les permissions et les repères communs de l’application. Hermes Agent sert d’inspiration pour la personnalisation d’apparence et une interface extensible ; son application propose notamment des thèmes et réglages de police dans son interface ([Hermes Desktop](https://hermes-agent.nousresearch.com/docs/user-guide/desktop), [Hermes Dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard)).

L’ajout de modules est encadré : chaque module déclare ses dépendances, permissions, migrations et compatibilité avec le noyau. La première version privilégiera une installation et une activation contrôlées plutôt que le chargement arbitraire de code à chaud.

## Marché de départ et ambition

- **Marché de lancement :** République démocratique du Congo (RDC).
- **Segment de départ :** boutiques, commerces et supermarchés.
- **Ambition à long terme :** rendre la plateforme extensible à d’autres formes d’entreprise et à de nombreux secteurs grâce à des modules spécialisés.
- **Portée géographique future :** internationale, avec les langues, formats régionaux, devises, règles métier et exigences réglementaires correspondants.
- **Professionnels externes ciblés :** comptables et auditeurs autorisés par une ou plusieurs entreprises clientes.

La taille d’entreprise prioritaire, les villes ou régions du premier pilote et le premier flux métier restent à préciser avec les utilisateurs.

## Utilisateurs visés

Les profils envisagés incluent :

- propriétaire ou dirigeant de la boutique ou du commerce ;
- responsable de magasin ou superviseur ;
- personnel de vente et de caisse ;
- personne chargée du stock et des approvisionnements ;
- administrateur de l’installation et des accès ;
- comptable externe ou interne ;
- auditeur autorisé par une ou plusieurs entreprises.

Cette liste oriente la découverte produit. Elle ne définit pas encore les rôles exacts, les missions d’audit, les permissions ou les fonctions comptables du premier module.

## Problèmes principaux à résoudre

### Données et outils fragmentés

Les entreprises peuvent répartir leurs données, leurs activités et leurs outils entre plusieurs services ou applications. Cette fragmentation rend plus difficile le suivi des opérations, crée des saisies répétées et empêche d’obtenir une vue commune de l’activité.

SOUL31 vise à réunir les services dans une application centrale où des modules connectés partagent les données nécessaires à leurs processus, sans perdre les règles d’accès ni la responsabilité de chaque domaine.

### Accès à distance des comptables et auditeurs

Les comptables et auditeurs doivent parfois se déplacer pour consulter des documents ou produire les états financiers d’une entreprise. SOUL31 vise à leur permettre de travailler à distance lorsque l’entreprise leur accorde l’accès, sans partager ses identifiants avec eux ni leur ouvrir automatiquement toutes ses données.

Un professionnel pourra être lié à plusieurs entreprises, chacune gérant son propre accord, ses permissions, sa durée d’accès et sa révocation. Les états financiers produits, les données accessibles et les responsabilités professionnelles restent à spécifier selon le périmètre comptable et les règles applicables.

### Commerce comme premier segment

Pour les boutiques et supermarchés, les domaines à explorer incluent ventes, caisse, stock et achats. Leur ordre de priorité et le premier parcours complet ne sont pas encore choisis.

## Modèle commercial envisagé

L’application SOUL31 est envisagée comme gratuite. Une clé d’activation annuelle serait utilisée pour autoriser l’hébergement et/ou l’utilisation de l’application.

La portée de la clé, son coût éventuel, son lien avec une entreprise ou une installation, son renouvellement et ses effets après expiration restent à définir. L’accès aux données existantes, les opérations locales et la synchronisation en cas de clé expirée devront faire l’objet d’une décision explicite avant commercialisation.

## Personnalisation de l’interface

La personnalisation visée porte notamment sur :

- thèmes et palettes de couleurs ;
- taille de police et préférences de lecture ;
- organisation ou visibilité des menus ;
- dispositions et préférences d’écran ;
- paramètres de navigation ou raccourcis.

La portée de chaque préférence — utilisateur, organisation ou installation — doit être définie. Les contrôles d’accès, les actions de sécurité et les repères nécessaires à la cohérence ne peuvent pas être masqués d’une manière qui ferait perdre à l’utilisateur une capacité essentielle.

## Différenciation recherchée

- **Plateforme extensible :** noyau commun et modules spécialisés pouvant couvrir progressivement plusieurs secteurs.
- **Données et services connectés :** réduire la fragmentation entre les fonctions d’une même entreprise grâce à des processus intégrés.
- **Accès professionnel à distance :** permettre à un comptable ou auditeur autorisé de travailler avec plusieurs entreprises selon des permissions séparées.
- **Usage local prioritaire :** les parcours essentiels ne dépendent pas en permanence d’Internet.
- **Cloud sous contrôle de SOUL31 :** l’hébergement central des composants et des données métier est auto-hébergé et exploité par SOUL31.
- **Expérience personnalisable et unifiée :** adapter l’apparence et la navigation tout en gardant des règles communes d’accessibilité et de sécurité.
- **Évolution progressive :** commencer par les commerces en RDC, valider la valeur avec un premier pilote, puis étendre modules et marchés selon les besoins confirmés.

## Principes de décision produit

1. Résoudre un problème concret du segment prioritaire avant d’ajouter un module.
2. Concevoir le noyau et les contrats pour permettre l’extension, sans créer prématurément des fonctions pour tous les secteurs.
3. Relier les processus d’entreprise sans donner à chaque module un accès illimité aux données des autres.
4. Accorder aux professionnels externes un accès nominatif, autorisé par chaque entreprise et révocable.
5. Préserver la cohérence et l’intégrité des données métier.
6. Rendre explicites les états hors ligne, les changements en attente et les erreurs de synchronisation.
7. Permettre la personnalisation de l’expérience sans permettre de contourner les permissions ou exigences d’accessibilité.
8. Garder l’installation, les mises à jour et les extensions compréhensibles pour les entreprises qui utilisent SOUL31.
9. Valider les parcours auprès des utilisateurs avant de figer les détails fonctionnels et d’interface.

## Hors périmètre de la première version

- couvrir dès le lancement l’ensemble des secteurs et processus d’un ERP complet ;
- lancer plusieurs modules métier majeurs avant d’avoir validé le premier parcours ;
- reproduire l’ensemble des fonctions d’Odoo, ERPNext ou SAP ;
- autoriser l’installation de code de module non vérifié ;
- permettre des écritures concurrentes illimitées entre la base locale et le cloud sans règles de conflit ;
- définir des règles comptables, fiscales ou réglementaires internationales sans avoir choisi les marchés correspondants ;
- donner aux comptables ou auditeurs un accès global à toutes les entreprises sans autorisation distincte de chacune.

## Indicateurs de réussite à définir

Les indicateurs devront être liés au premier parcours commercial et au pilote. Exemples à valider :

- réduction du nombre de saisies répétées entre services ;
- temps nécessaire pour retrouver une information ou accomplir un parcours de bout en bout ;
- nombre de processus auparavant séparés désormais gérés dans SOUL31 ;
- taux d’erreur ou d’écart entre données des services connectés ;
- temps et étapes nécessaires à un comptable autorisé pour produire un état financier ;
- part du travail comptable/audit pouvant être réalisée à distance ;
- taux de réussite des opérations locales pendant une coupure Internet ;
- taux de synchronisation réussie et délai de reprise après reconnexion ;
- adoption et fréquence d’usage par les utilisateurs visés.

Aucune cible chiffrée n’est validée à ce stade.

## Décisions prises

- Le marché de lancement visé est la RDC.
- Le segment de départ est le commerce, notamment les boutiques et supermarchés.
- Le produit vise à réduire la fragmentation des données et à réunir les services de l’entreprise dans une application commune et modulaire.
- L’ambition à terme est de rendre SOUL31 extensible à de nombreux secteurs et de pouvoir le déployer à l’international.
- Les comptables et auditeurs peuvent être des utilisateurs professionnels externes et intervenir pour plusieurs entreprises, si chacune leur accorde des droits.
- La personnalisation poussée de l’interface est un objectif produit.
- Le logiciel est envisagé comme gratuit avec un mécanisme de clé d’activation annuelle lié à l’hébergement et/ou à l’utilisation.

## Décisions encore ouvertes

- Quel profil de commerce et quelle taille d’entreprise choisir pour le premier pilote ?
- Quel parcours métier complet traiter en premier : vente/caisse, stock, achats ou un flux reliant plusieurs domaines ?
- Quel périmètre d’accès comptable et d’audit est nécessaire au lancement ?
- Comment une entreprise invite-t-elle, limite, expire et révoque l’accès d’un professionnel externe ?
- Quels états financiers seront produits et quelles règles comptables du marché RDC s’appliqueront ?
- Un utilisateur professionnel externe peut-il voir plusieurs entreprises dans un espace de travail, et comment éviter toute confusion entre leurs données ?
- Quelles langues, devises, formats régionaux et règles métier sont indispensables en RDC au lancement ?
- Quelle installation locale et quel niveau de connexion Internet sont réalistes pour les commerces visés ?
- Quel rôle le cloud jouera-t-il au lancement : réplication, accès distant, gestion des licences, mises à jour, sauvegardes ou combinaison de ces fonctions ?
- La clé annuelle est-elle payante ? Autorise-t-elle l’hébergement, l’utilisation, les mises à jour, le support, ou plusieurs de ces éléments ?
- Que devient l’accès aux données, aux fonctions locales et à la synchronisation à l’expiration de la clé ?
- Quelles personnalisations sont globales, propres à l’organisation ou personnelles ? Peut-on masquer des entrées de menu ?
- Quels résultats mesurables démontreront que la fragmentation des données a diminué ?
- Quels marchés internationaux seront prioritaires après le lancement en RDC ?
