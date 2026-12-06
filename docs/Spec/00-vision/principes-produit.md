# Principes produit SOUL31

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Document lié :** [Vision produit](vision-produit.md)

Ces principes orientent les décisions produit, fonctionnelles et techniques. Lorsqu’un arbitrage important s’en écarte, la spécification concernée doit expliquer pourquoi et, si l’écart porte sur l’architecture, le consigner dans une décision d’architecture.

## 1. Partir d’un besoin utilisateur confirmé

SOUL31 doit résoudre un problème concret d’une entreprise cible avant d’étendre son périmètre. Les priorités sont établies à partir de parcours observés, de la fréquence du problème et de son impact opérationnel.

**Conséquence :** ne pas démarrer plusieurs modules métier majeurs avant d’avoir validé le premier flux complet avec des utilisateurs.

## 2. Préserver la cohérence des données métier

Les opérations ERP doivent rester traçables et cohérentes, y compris après une interruption réseau, un redémarrage ou une mise à jour. Les changements de données doivent être validés, attribuables et récupérables selon les règles métier.

**Conséquence :** définir les transactions, identifiants, événements, migrations, reprises et règles de conflit avant de prétendre qu’un parcours fonctionne hors ligne.

## 3. Garder les parcours essentiels disponibles localement

Une connexion Internet ne doit pas être un prérequis permanent pour utiliser les fonctions essentielles de l’installation locale. L’interface doit indiquer clairement ce qui est disponible, ce qui attend une synchronisation et ce qui nécessite une intervention.

**Conséquence :** chaque parcours concerné précise son comportement hors ligne, ses limites et sa reprise après reconnexion.

## 4. Maintenir le cloud sous le contrôle de SOUL31

L’hébergement central des composants et des données métier est opéré par SOUL31 sur son infrastructure auto-hébergée. L’architecture doit éviter de rendre le produit dépendant d’une plateforme cloud tierce ou d’un service managé pour ses fonctions centrales.

**Conséquence :** les coûts matériels, réseau, sauvegarde, sécurité, disponibilité et exploitation sont évalués comme des responsabilités du produit.

## 5. Étendre le produit sans fragiliser le noyau

Le noyau fournit les capacités partagées ; les modules portent les domaines métier. Un module déclare son identité, sa compatibilité, ses dépendances, ses permissions, ses migrations et les interfaces qu’il utilise.

**Conséquence :** ne pas permettre qu’un module modifie silencieusement les données ou les contrats internes d’un autre module. Les changements sont versionnés et contrôlés.

## 6. Favoriser la simplicité opérationnelle

Une entreprise doit pouvoir comprendre l’état de son installation, de ses modules, de ses sauvegardes et de sa synchronisation. Les installations, mises à jour et restaurations doivent être documentées et observables.

**Conséquence :** toute fonction d’exploitation ajoute des états et des messages compréhensibles, ainsi que des procédures de diagnostic adaptées au rôle de l’utilisateur.

## 7. Rendre l’interface cohérente et accessible

Les modules partagent des conventions communes de navigation, de formulaires, de listes, de retours d’action et d’états d’erreur. Les parcours sont conçus pour limiter les étapes inutiles et rester utilisables sur les appareils ciblés.

**Conséquence :** documenter les écrans des modules dans leur dossier `ui/` et réutiliser les principes UI/UX globaux.

## 8. Sécuriser par défaut

L’accès aux organisations et aux actions métier suit des permissions explicites. Les extensions, les mises à jour et les flux de synchronisation sont traités comme des frontières de confiance.

**Conséquence :** définir les permissions minimales, la vérification des paquets, la protection des secrets, l’audit et les responsabilités d’administration dans les spécifications correspondantes.

## 9. Évoluer par étapes vérifiables

Les fonctions sont livrées en flux complets et évaluables. Les objectifs de performance, disponibilité et qualité sont formulés avec des mesures adaptées au pilote, puis affinés à partir de l’usage.

**Conséquence :** éviter les garanties chiffrées qui ne sont ni définies ni mesurées et relier les critères d’acceptation aux besoins visés.

## Règle d’arbitrage

Lorsqu’une décision oppose plusieurs principes, l’équipe doit documenter :

1. le besoin utilisateur ou le risque qui motive l’arbitrage ;
2. les options considérées et leurs effets sur les données, l’usage local, l’exploitation et les coûts ;
3. la décision retenue, sa portée et les conditions de réévaluation.

Les décisions d’architecture structurantes utilisent le [modèle ADR](../02-architecture/decisions/modele-decision-architecture.md). Les autres choix doivent être consignés dans la spécification fonctionnelle concernée.
