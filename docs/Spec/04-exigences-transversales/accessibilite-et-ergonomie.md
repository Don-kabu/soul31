# Accessibilité et ergonomie

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Principes UI/UX](../ui/principes-ux.md), [Navigation et interface](../01-noyau/navigation-et-interface.md), [Performance et temps réel](performance-et-temps-reel.md)

## Objectif

Faire en sorte que les fonctions essentielles de SOUL31 soient compréhensibles et utilisables par des personnes ayant des capacités, appareils, méthodes de saisie et conditions de travail variés.

## Référence proposée

Adopter **WCAG 2.2 niveau AA** comme référence de conception et de vérification pour l’interface web est proposé. WCAG 2.2 est une recommandation W3C qui couvre les contenus et applications web sur ordinateur et appareils mobiles ([norme WCAG 2.2](https://www.w3.org/TR/WCAG22/)).

Le niveau AA n’est pas encore une décision de conformité ni une certification. SOUL31 doit confirmer la cible, identifier les critères applicables à son application et vérifier les obligations légales des marchés choisis. Le [W3C Accessibility Standards Overview](https://www.w3.org/WAI/standards-guidelines/) présente également les ressources pour les contenus et logiciels non-web.

## Principes d’accessibilité

- Toutes les fonctions essentielles sont utilisables au clavier, avec un ordre de tabulation logique et un focus visible.
- Les contrôles ont un nom, un rôle et un état compréhensibles par les technologies d’assistance.
- Les champs ont un libellé persistant, une aide si nécessaire et une erreur associée au champ concerné.
- La couleur n’est jamais le seul moyen de communiquer un état ou une action.
- Le texte, les contrôles et les états visuels restent discernables avec des contrastes adaptés.
- Les tableaux et données denses gardent des en-têtes et relations de lecture compréhensibles.
- Les changements asynchrones (sauvegarde, synchro, erreur, notification) sont annoncés sans interrompre excessivement le travail.
- Les interactions tactiles et commandes ne reposent pas uniquement sur un geste complexe ou précis.
- Le zoom, l’agrandissement du texte et les mises en page étroites ne masquent pas les actions essentielles.
- Les animations et mouvements peuvent être réduits lorsque la plateforme le permet.

Les exigences précises et seuils sont rattachés aux critères WCAG retenus et vérifiés dans les parcours concernés.

## Ergonomie des tâches ERP

- Employer des intitulés cohérents avec les mots des utilisateurs et le glossaire du module.
- Montrer l’action principale et distinguer les actions destructives ou irréversibles.
- Préserver les données saisies après une erreur de validation ou une interruption récupérable.
- Demander confirmation avant une action destructive et expliquer ses conséquences.
- Présenter un état vide avec une explication et une prochaine action quand elle existe.
- Afficher les erreurs près de leur cause, avec une voie de correction ou de reprise.
- Limiter les informations à l’essentiel dans le flux courant et révéler les détails à la demande.
- Fournir des vues adaptées aux appareils ciblés ; les fonctions de gestion denses peuvent avoir une disposition différente sur téléphone.

## États locaux et mises à jour en temps réel

Les états de connexion, de synchronisation, de sauvegarde et de traitement doivent utiliser du texte et des repères visuels compréhensibles. Une annonce en direct ne doit pas répéter chaque changement si cela rend la lecture inaccessible ; la cadence et le niveau de détail sont adaptés au parcours.

Une action n’est pas présentée comme terminée avant le point de confirmation défini par sa spécification. Les erreurs ne disparaissent pas uniquement par couleur ou par notification fugace.

## Internationalisation

Le texte doit pouvoir être traduit sans dépendre d’une largeur fixe ou d’un ordre de mots particulier. Les dates, heures, nombres, unités, devises et sens de lecture dépendent des réglages régionaux définis par le produit et les modules.

La langue initiale, les traductions disponibles et la politique de contenu localisé restent à décider dans [Internationalisation](internationalisation.md).

## Contenu et documents

Les libellés doivent rester explicites et éviter les abréviations internes. Les icônes fonctionnelles ont un nom accessible. Les PDF, exports ou documents générés par SOUL31 nécessitent leurs propres règles d’accessibilité et de vérification lorsqu’ils sont inclus au périmètre.

## Vérification

La vérification combine :

- revue des critères applicables dans les spécifications de page et d’écran ;
- navigation clavier et contrôle du focus ;
- vérifications automatiques utiles sans les considérer suffisantes ;
- essais avec lecteur d’écran et zoom sur les parcours prioritaires ;
- revue de contrastes, formulaires, tableaux, messages d’état et erreurs ;
- retours d’utilisateurs, y compris de personnes ayant des besoins d’accessibilité, lorsque cela est possible.

Les critères d’acceptation sont reliés aux écrans et parcours dans leurs fiches fonctionnelles et UI/UX.

## Critères d’acceptation à préciser

- [ ] Les parcours prioritaires sont utilisables au clavier sans piège de focus.
- [ ] Les champs et messages d’erreur ont des associations accessibles.
- [ ] Les états importants ne sont pas transmis uniquement par la couleur.
- [ ] Les changements asynchrones utiles sont perceptibles sans annonces excessives.
- [ ] Le zoom et les formats d’écran ciblés ne masquent pas les actions essentielles.
- [ ] Les critères WCAG applicables à la cible choisie sont reliés aux tests des pages.
- [ ] Les résultats de vérification manuelle et automatique sont consignés.

## Décisions ouvertes

- Confirme-t-on WCAG 2.2 niveau AA comme cible de conception et vérification ?
- Quels marchés et cadres réglementaires s’appliqueront au lancement ?
- Quels navigateurs, tailles d’écran, lecteurs d’écran et technologies d’assistance sont prioritaires ?
- Quels parcours ERP sont les plus critiques pour un audit d’accessibilité initial ?
- Quelle approche utiliser pour tester les documents exportés et imprimables ?
- Quel processus garantit que les modules tiers respectent les mêmes exigences ?
