# PAGE-[DOMAINE]-[NNN] — [Nom de la page]

- **Statut :** Brouillon | En revue | Validé | Implémenté | Retiré
- **Responsable :** À définir
- **Dernière mise à jour :** AAAA-MM-JJ
- **Domaine / module :** Noyau | [Nom du module]
- **Écran UI/UX lié :** [Chemin ou identifiant, si applicable]

> Copier ce modèle pour chaque page fonctionnelle. Remplacer les indications entre crochets et supprimer les sections non pertinentes en expliquant brièvement pourquoi.

## Objectif et résultat utilisateur

Quel besoin cette page résout-elle ? Que doit pouvoir accomplir l’utilisateur après l’avoir utilisée ?

## Utilisateurs et permissions

| Profil / rôle | Accès | Actions autorisées |
|---|---|---|
| [Profil] | Consulter / modifier / aucun | [Actions] |

Préciser l’organisation et les ressources auxquelles l’accès s’applique. Le serveur vérifie les permissions ; l’interface ne constitue pas une barrière de sécurité.

## Point d’entrée et navigation

- **Entrées possibles :** [navigation, recherche, lien, notification, autre]
- **Contexte requis :** [organisation, module, objet, paramètres]
- **Sorties et destinations :** [pages suivantes]
- **Modifications non sauvegardées :** [comportement lors d’un départ ou changement de contexte]

## Contenu fonctionnel

Décrire les informations et objets métier nécessaires à l’usage, sans spécifier ici l’apparence visuelle détaillée.

## Actions et résultats

| Action | Préconditions | Données concernées | Résultat attendu | Échec / reprise |
|---|---|---|---|---|
| [Action] | [État et permission requis] | [Données] | [Effet observable] | [Message et possibilité de reprise] |

## Règles métier et validations

Décrire les règles, valeurs obligatoires, limites, calculs, transitions d’état et validations. Référencer la source de vérité si la règle est définie ailleurs.

## Données et effets

- **Données consultées :**
- **Données créées ou modifiées :**
- **Événements, tâches ou notifications générés :**
- **Conséquence sur d’autres données ou modules :**
- **Audit requis :**

Préciser l’organisation propriétaire des données et les effets irréversibles éventuels.

## États et scénarios d’erreur

Décrire uniquement les états applicables à cette page :

- initialisation ou chargement ;
- aucun élément ou aucun résultat ;
- validation incorrecte ;
- erreur serveur ou conflit ;
- accès refusé, session expirée ou module indisponible ;
- sauvegarde en cours, réussie ou échouée.

Pour chaque erreur, préciser ce que l’utilisateur voit, si ses données sont conservées et comment il peut reprendre.

## Fonctionnement local et synchronisation

- **Disponible sans Internet :** Oui / Non / Partiellement — préciser les capacités.
- **Changements mis en attente :** [Cas concernés]
- **Confirmation donnée à l’utilisateur :** [Quand l’opération est considérée comme enregistrée]
- **Conflits ou reprise :** [Comportement attendu ou référence]

Ne pas assimiler l’enregistrement local à la confirmation de synchronisation cloud.

## Exigences UI/UX

Décrire les contraintes d’interaction propres à la page. Documenter la hiérarchie visuelle, la disposition et les comportements détaillés dans la fiche d’écran UI/UX liée.

## Critères d’acceptation

- [ ] Étant donné [contexte], lorsque [action], alors [résultat observable].
- [ ] Étant donné [cas d’erreur ou permission], lorsque [action], alors [comportement attendu].

## Dépendances et références

- Règles métier :
- Spécifications du noyau ou du module :
- Architecture, sécurité ou synchronisation :
- Écran UI/UX lié :

## Questions ouvertes

- [Question à trancher, responsable si connu]
