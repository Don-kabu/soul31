# Sauvegarde et restauration

- **Statut :** Brouillon de travail
- **Responsable :** À définir
- **Dernière mise à jour :** 2026-10-03
- **Documents liés :** [Fonctionnement local](fonctionnement-local.md), [Réplication et synchronisation](replication-et-synchronisation.md), [Données et modèle de domaine](donnees-et-modele-de-domaine.md), [Sécurité](securite.md)

## Objectif

Définir comment protéger les données et composants SOUL31 et comment restaurer un service local ou cloud après une panne, une erreur humaine, une corruption ou un incident de sécurité.

## Principe : une réplique n’est pas une sauvegarde

La synchronisation vers le cloud donne à SOUL31 une copie des changements, mais cette copie n’est pas automatiquement une sauvegarde. Une suppression, corruption ou modification malveillante peut aussi être synchronisée.

Les sauvegardes doivent être indépendantes du mécanisme de réplication et protégées contre les mêmes comptes et incidents que les environnements de production. CISA recommande des sauvegardes chiffrées hors ligne et des essais réguliers de leur disponibilité et de leur intégrité ([guide #StopRansomware](https://www.cisa.gov/stopransomware/ransomware-guide)).

## Périmètre à sauvegarder

Une sauvegarde cohérente peut devoir inclure :

- données PostgreSQL, avec les métadonnées de versions de schéma ;
- fichiers et pièces jointes associés aux enregistrements ;
- configuration nécessaire au redémarrage, en excluant ou protégeant les secrets ;
- identité de l’installation et métadonnées de synchronisation ;
- versions et manifestes des modules nécessaires à la restauration ;
- journaux requis par la politique de conservation et les besoins d’audit.

Les images système ou conteneurs ne remplacent pas la sauvegarde des données et de la configuration. Les sources, manifestes de déploiement et procédures nécessaires à la reconstruction doivent rester disponibles de manière protégée.

## Modèle de sauvegarde

Chaque déploiement local d’entreprise et le cloud auto-hébergé de SOUL31 doivent disposer d’une politique de sauvegarde définie séparément. La politique identifie :

- données et services couverts ;
- fréquence et type de sauvegarde ;
- période de conservation et capacité de retour à une date antérieure ;
- emplacement de la copie principale et copies secondaires ;
- clé et méthode de chiffrement ;
- rôles pouvant consulter, restaurer ou supprimer une sauvegarde ;
- procédure de vérification, alerte et restauration.

Une copie de sauvegarde conservée uniquement sur le même serveur ou le même stockage que les données de production ne protège pas contre la perte de cet équipement. Les copies critiques doivent être isolées dans un domaine de panne distinct ; la stratégie exacte dépendra du matériel et du budget d’exploitation SOUL31.

## Cohérence des données et fichiers

Les sauvegardes de la base et des fichiers doivent représenter un état cohérent ou disposer de métadonnées permettant de rapprocher les éléments restaurés. La procédure doit couvrir les fichiers téléchargés pendant la sauvegarde, les transactions en cours et les changements de synchronisation.

La sauvegarde inclut les identifiants d’installation, curseurs, événements en attente et accusés de réception nécessaires à une reprise maîtrisée. Restaurer uniquement la base métier sans la file de synchronisation peut entraîner pertes ou doublons.

## Sécurité des sauvegardes

- Chiffrer les sauvegardes pendant le transfert et le stockage selon les exigences qui seront fixées.
- Séparer les droits de production des droits de suppression ou de restauration des sauvegardes.
- Protéger les clés de chiffrement et documenter leur récupération ; une sauvegarde inaccessible faute de clé n’est pas restaurable.
- Conserver une copie protégée contre la modification ou suppression par un compte de production compromis.
- Ne pas exposer les fichiers de sauvegarde à des rôles ordinaires de l’application.
- Vérifier périodiquement l’intégrité et l’accès réel aux sauvegardes.

Les copies hors ligne, immuables ou avec verrouillage de rétention sont des options à évaluer selon les risques et les coûts d’un cloud auto-hébergé.

## Restauration

La procédure de restauration doit distinguer :

1. **Récupération d’un objet ou fichier** sans restaurer l’ensemble du système, si le mécanisme le permet.
2. **Restauration d’une organisation** ou d’un périmètre métier, uniquement si l’isolation de sauvegarde le permet sans compromettre les références partagées.
3. **Restauration complète d’une installation** sur le serveur existant ou un équipement de remplacement.
4. **Reprise du cloud SOUL31** après incident d’infrastructure ou de données.

Chaque procédure doit préciser les prérequis, les rôles, les interruptions prévues, le point de restauration, les vérifications après restauration et le plan de retour si la reprise échoue.

Une restauration vers un état antérieur peut contenir des identifiants ou des changements déjà synchronisés. Elle doit préserver l’identité de l’installation ou déclencher une procédure de réconciliation avant toute reprise de synchronisation.

## Objectifs de reprise

Chaque service et catégorie de données doit définir :

- **RPO** : perte maximale de données acceptable, mesurée dans le temps ;
- **RTO** : délai maximal visé pour rétablir le service ;
- priorité de restauration et dépendances nécessaires ;
- périmètre et fréquence des exercices.

Aucune valeur chiffrée de RPO ou RTO n’est encore validée. Les objectifs doivent être choisis en fonction du premier pilote, de la criticité métier, du matériel disponible et du coût d’exploitation.

## Tests et exercices

Une sauvegarde est considérée exploitable uniquement si elle peut être lue et restaurée dans une procédure contrôlée. SOUL31 doit prévoir des tests de restauration, une vérification de l’intégrité des données et fichiers, et la consignation des résultats et écarts.

La fréquence, la portée des exercices et les responsabilités sont à définir. Les tests ne doivent pas écraser des données de production.

## Responsabilités d’exploitation

Pour son cloud propre, SOUL31 est responsable de configurer les sauvegardes, surveiller leur réussite, protéger les copies et tester les restaurations. Pour une installation locale d’entreprise, le partage des responsabilités entre SOUL31 et l’entreprise doit être explicite, notamment concernant le matériel, l’accès physique, la connectivité et la conservation des copies secondaires.

## Critères d’acceptation à préciser

- [ ] Une panne ou suppression en production ne supprime pas automatiquement toutes les copies de sauvegarde.
- [ ] Les sauvegardes couvrent les données, fichiers et métadonnées nécessaires à une restauration cohérente.
- [ ] Une personne non autorisée ne peut ni lire ni supprimer une sauvegarde.
- [ ] La procédure de restauration protège les identifiants et l’état de synchronisation.
- [ ] Une restauration est testée et les résultats sont consignés.
- [ ] Chaque environnement possède un RPO, un RTO et une procédure documentés avant mise en production.
- [ ] Les échecs de sauvegarde produisent une alerte exploitable.

## Décisions ouvertes

- Quelle fréquence, rétention et profondeur historique sont requises par environnement ?
- Quelles données doivent être restaurables par organisation et lesquelles seulement par installation ?
- Quelle technologie de sauvegarde et quel stockage indépendant utiliser pour l’infrastructure auto-hébergée ?
- Quelle part des copies sera hors ligne, immuable ou protégée contre la suppression ?
- Où et comment conserver les clés de chiffrement et procédures d’accès d’urgence ?
- Quels RPO/RTO sont acceptables pour les données locales et le cloud SOUL31 ?
- Quelle responsabilité incombe à l’entreprise cliente pour les sauvegardes locales ?
- Quelle procédure de restauration/réconciliation s’applique à une sauvegarde ancienne après synchronisation ?
- À quelle fréquence les restaurations complètes et partielles seront-elles exercées ?
