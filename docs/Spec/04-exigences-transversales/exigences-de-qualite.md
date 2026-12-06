# Exigences de qualité SOUL31

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Vision produit](../00-vision/vision-produit.md), [Performance et temps réel](performance-et-temps-reel.md), [Sécurité](../02-architecture/securite.md), [Sauvegarde et restauration](../02-architecture/sauvegarde-restauration.md), [Supervision et diagnostics](../05-livraison-et-exploitation/supervision-et-diagnostics.md)

## Objectif

Définir comment les qualités attendues de SOUL31 sont spécifiées, mesurées et validées. Les exigences de qualité complètent les spécifications fonctionnelles : elles décrivent à quel niveau le système doit fonctionner, et pas seulement ce qu’il doit faire.

## Format d’une exigence de qualité

Toute exigence prioritaire doit préciser :

1. **Attribut** : fiabilité, sécurité, maintenabilité, compatibilité ou autre.
2. **Contexte** : installation, charge, réseau, version et rôle utilisateur concernés.
3. **Événement déclencheur** : panne, action, mise à jour ou volume d’usage.
4. **Réponse attendue** : comportement observable du système.
5. **Mesure** : indicateur, méthode de calcul et fenêtre d’observation.
6. **Cible** : seuil convenu, si mesurable et validé.
7. **Vérification** : examen, mesure, scénario ou exercice prévu.

Les objectifs chiffrés ne sont pas inventés avant que les clients cibles, le matériel et les parcours prioritaires soient connus.

## Fiabilité et continuité

- Les parcours essentiels définis pour l’installation locale continuent lorsque le cloud est indisponible, tant que le serveur local et ses dépendances restent opérationnels.
- Toute transaction métier confirmée localement suit les règles de cohérence du module et reste récupérable selon la politique de sauvegarde.
- Les erreurs de synchronisation et de mise à jour sont visibles, conservées et reprenables ; elles ne sont pas présentées comme des réussites.
- Les objectifs de disponibilité, fréquence d’incidents tolérée, RPO et RTO sont définis pour chaque environnement avant son exploitation en production.

## Sécurité et confidentialité

La sécurité est une exigence de qualité obligatoire et transversale : autorisations côté serveur, séparation des organisations, protection des communications et données, gestion des secrets, mises à jour et audit. Les exigences vérifiables sont maintenues dans [Sécurité](../02-architecture/securite.md).

Une fonction est considérée incomplète si elle n’identifie pas ses données protégées, ses acteurs autorisés et ses conséquences d’accès ou d’export.

## Maintenabilité et modularité

- Les responsabilités du noyau et des modules sont explicites et suivies dans leur documentation.
- Les changements de contrats, de schéma et de configuration disposent d’une version, d’une migration ou d’une transition documentée.
- Les composants partagés ont des propriétaires identifiés et des interfaces documentées.
- Les décisions d’architecture structurantes sont consignées dans le dossier des ADR.
- Les défauts qui bloquent les parcours prioritaires sont diagnostiquables sans accès non autorisé aux données métier.

Les indicateurs de maintenabilité (temps de mise à jour, effort de migration, délai de correction ou autre) seront choisis avec les premiers modules.

## Compatibilité et portabilité

- Une version de module déclare sa compatibilité avec le noyau et ses dépendances.
- Les installations locales et cloud utilisent des contrats et formats compatibles pour les données qu’elles échangent.
- Les exigences de navigateurs, systèmes et matériel sont publiées et vérifiées.
- Les composants centraux peuvent être déployés sur l’infrastructure Linux contrôlée par SOUL31 selon une procédure reproductible.

La liste des appareils, navigateurs, systèmes et versions pris en charge reste à décider.

## Exploitabilité et observabilité

Les opérateurs peuvent vérifier l’état des services, sauvegardes, modules et files de synchronisation, attribuer les erreurs à une phase et suivre une procédure de reprise. Les outils de monitoring utilisés pour les composants centraux sont auto-hébergés ou ne reçoivent aucune donnée métier sensible sans décision explicite.

Les objectifs de délai de détection, délai de diagnostic, exhaustivité des métriques et conservation des journaux restent à définir selon le modèle d’exploitation.

## Usabilité et accessibilité

Les parcours prioritaires sont évalués avec des utilisateurs représentatifs. Les exigences d’accessibilité suivent la cible qui sera décidée dans [Accessibilité et ergonomie](accessibilite-et-ergonomie.md). Les erreurs, délais, états hors ligne et risques de perte de données sont communiqués clairement.

Les indicateurs possibles incluent réussite sans aide, taux d’erreur, temps d’accomplissement et retours utilisateurs ; les métriques et seuils sont à choisir après définition des profils cibles.

## Interopérabilité et évolutivité

Les interfaces, imports/exports et événements nécessaires à l’intégration sont documentés par module. Les formats d’échange et leurs versions sont explicités. Les capacités supplémentaires ne doivent pas fragiliser les organisations existantes ou les installations qui restent temporairement hors ligne.

Le nombre de clients, la volumétrie et les objectifs de croissance visés sont à confirmer avant de fixer une architecture de capacité ou des seuils d’évolutivité.

## Critères d’acceptation à préciser

- [ ] Les qualités prioritaires du MVP sont décrites avec des scénarios et des critères mesurables.
- [ ] Chaque exigence chiffrée indique son environnement, sa méthode de mesure et sa cible approuvée.
- [ ] Les parcours locaux essentiels ont un comportement défini lors d’une panne cloud.
- [ ] Les exigences de qualité sont reliées aux spécifications fonctionnelles, sécurité, performance ou exploitation concernées.
- [ ] Les limites de compatibilité sont publiées pour chaque version supportée.
- [ ] Les incidents prioritaires disposent d’indicateurs et d’une procédure de reprise.
- [ ] Les seuils non encore validés sont explicitement marqués comme ouverts.

## Décisions ouvertes

- Quels attributs de qualité sont prioritaires pour le premier pilote ?
- Quels SLO de disponibilité, reprise, latence et synchronisation sont acceptables ?
- Quels navigateurs, appareils et systèmes sont officiellement supportés ?
- Quels indicateurs de facilité d’usage seront suivis avec les entreprises pilotes ?
- Quel processus définit, révise et approuve les objectifs de qualité ?
- Quel niveau de compatibilité ascendante et descendante faut-il maintenir pour les modules ?
- Quel volume d’utilisateurs, organisations, données et pièces jointes doit guider le dimensionnement initial ?
