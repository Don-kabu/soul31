# Internationalisation

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Gestion des organisations](../01-noyau/gestion-des-organisations.md), [Configuration](../01-noyau/configuration.md), [Accessibilité et ergonomie](accessibilite-et-ergonomie.md), [Modèle de données](../02-architecture/donnees-et-modele-de-domaine.md)

## Objectif

Permettre à SOUL31 de prendre en charge plusieurs langues et conventions régionales sans mélanger la langue de l’interface avec les règles métier, les valeurs stockées ou la juridiction d’une organisation.

## Vocabulaire

- **Langue d’interface** : langue des libellés, aides et messages affichés à l’utilisateur.
- **Locale** : ensemble de conventions de présentation, notamment langue, région, nombres, dates, unités et tri.
- **Fuseau horaire** : règle régionale utilisée pour interpréter et présenter les instants.
- **Paramètre métier régional** : valeur nécessaire à un processus métier, comme une devise fonctionnelle, un calendrier ou une configuration fiscale ; elle n’est pas simplement une préférence d’affichage.

Une organisation peut avoir des paramètres métier différents de la langue ou de la locale choisie par un utilisateur.

## Langues d’interface

La langue initiale et les langues prises en charge au lancement restent à décider avec le pays et les utilisateurs cibles.

Les libellés affichés dans l’application sont externalisés dans des ressources de traduction. Les identifiants de messages restent stables et ne sont pas construits à partir du texte traduit. Les modules déclarent les ressources de langue qu’ils fournissent et leurs langues disponibles.

La sélection peut être personnelle ou héritée d’un réglage d’organisation selon une priorité à définir. Une traduction manquante utilise une langue de repli documentée ; elle ne doit pas faire disparaître une action ou afficher une clé technique sans explication.

Les traductions nécessaires au noyau et aux modules installés doivent être disponibles sur l’installation locale, afin que l’interface reste lisible quand Internet ou le cloud est indisponible.

## Dates, heures et fuseaux

Les instants techniques sont conservés de façon univoque et présentés dans le fuseau applicable à l’utilisateur ou à l’organisation selon le contexte. Les dates métier sans heure (par exemple une date d’échéance) restent distinctes d’un instant horodaté et ne doivent pas changer de jour par conversion de fuseau.

Les formulaires indiquent le format attendu et interprètent les valeurs selon la locale choisie. Les journaux et événements conservent suffisamment d’information pour distinguer heure métier, heure locale, fuseau et réception cloud lorsque cela est nécessaire.

Le fuseau par défaut de l’organisation, le droit pour l’utilisateur de le remplacer à l’affichage et les règles de changement d’heure sont à préciser.

## Nombres, unités et devises

- Les nombres sont affichés et saisis selon les conventions choisies, avec distinction claire entre séparateur décimal et séparateur de groupe.
- Les unités sont affichées avec leur libellé et leur précision selon le domaine métier.
- Les montants sont associés à un code de devise explicite ; un symbole monétaire seul n’identifie pas toujours la devise.
- Le stockage et les calculs monétaires suivent des règles métier décimales définies par module ; le format visuel ne modifie pas la valeur enregistrée.
- La devise de transaction, la devise fonctionnelle de l’organisation et la devise d’affichage peuvent être distinctes selon les besoins du module.

Le produit ne décide pas ici des devises supportées, du nombre de décimales, des règles d’arrondi, des taux de change ou des obligations comptables.

## Tri, recherche et texte

Les noms et textes saisis conservent les caractères Unicode et sont comparés selon des règles documentées de recherche et de tri. Les règles de casse, accents, translittération, saisie de noms et recherche multilingue sont à définir avec les langues cibles.

Les interfaces ne doivent pas supposer partout un sens d’écriture gauche-à-droite. Le support d’un affichage droite-à-gauche dépendra du choix des langues et sera évalué avant leur activation.

## Documents générés et contenus métier

Les exports, impressions, factures et rapports peuvent utiliser une langue et des formats différents de l’interface. Chaque document métier précise : langue, locale, fuseau, devise, unités, éléments légaux et comportement en cas de traduction manquante.

Les libellés saisis par une organisation ou un utilisateur ne sont pas traduits automatiquement par SOUL31. Les traductions des contenus métier, historiques et commentaires sont distinctes de la traduction de l’interface.

## Références techniques proposées

- Les identifiants de langue et locale suivent un format interopérable fondé sur BCP 47, sous réserve de validation de la stack.
- Les règles et données régionales s’appuient sur Unicode CLDR/LDML lorsque cela est pertinent pour la locale. UTS #35 couvre notamment langues, nombres, monnaies, dates, heures, fuseaux et tri ([Unicode LDML](https://unicode.org/reports/tr35/)).
- Pour la présentation côté interface TypeScript, les API ECMA-402 proposent la sélection de locale, la comparaison de chaînes et le formatage de nombres, devises, dates et heures ([ECMA-402](https://402.ecma-international.org/)).

Ces références sont des recommandations techniques, non un engagement sur une bibliothèque précise. Les données de locale évoluent ; leur version et leur mise à jour doivent être maîtrisées, en particulier pour l’affichage historique.

## Configuration et priorité

Les réglages possibles incluent : langue d’interface utilisateur, paramètres régionaux de l’organisation, fuseau horaire, unités, devise et paramètres métier exigés par un module.

Le système doit distinguer préférences de présentation et paramètres métier. Les règles de priorité, les champs modifiables et la synchronisation de chaque valeur sont documentés dans la spécification de configuration. Un navigateur ou l’adresse réseau ne doit pas changer silencieusement les paramètres métier de l’organisation.

## Critères d’acceptation à préciser

- [ ] Les textes de l’interface proviennent de ressources localisables et les clés restent stables.
- [ ] Une installation locale conserve les langues nécessaires sans dépendance au cloud.
- [ ] Les instants techniques, dates métier, locales et fuseaux sont distingués correctement.
- [ ] Les saisies et affichages de nombres, unités et devises suivent des règles explicites.
- [ ] Les calculs et valeurs stockées ne dépendent pas de leur format d’affichage.
- [ ] Une langue de repli est utilisée clairement lorsqu’une traduction manque.
- [ ] Le tri et la recherche sont vérifiés dans les langues prises en charge.
- [ ] Les documents générés peuvent spécifier leur langue et leurs paramètres régionaux propres.

## Décisions ouvertes

- Quelles langues et locales SOUL31 prend-il en charge au lancement ?
- Quelle langue de repli utiliser si une traduction est absente ?
- Les utilisateurs peuvent-ils choisir une langue différente de celle de leur organisation ?
- Quel fuseau horaire fait autorité pour les opérations et documents métier ?
- Quels pays, devises, unités, calendriers et variantes régionales sont nécessaires au premier module ?
- Quelles règles de tri et de recherche appliquer aux noms et contenus saisis ?
- Le support de langues droite-à-gauche est-il requis dès le MVP ?
- Comment versionner et mettre à jour les ressources CLDR/locale sur les installations locales hors ligne ?
- Quels documents doivent être traduisibles ou multilingues ?
