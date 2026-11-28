## Table des matières

- [1. Présentation générale du projet](#1-présentation-générale-du-projet)
  - [1.1. Contexte](#11-contexte)
  - [1.2. Objectifs](#12-objectifs)
- [2. Public cible et utilisateurs](#2-public-cible-et-utilisateurs)
- [3. Périmètre fonctionnel](#3-périmètre-fonctionnel)
  - [3.1. Méthode de gestion du projet](#31-méthode-de-gestion-du-projet)
  - [3.2. Responsabilités](#32-responsabilités)
  - [3.3. Backlog et états des tâches](#33-backlog-et-états-des-tâches)
  - [3.4. Jalons de livraison](#34-jalons-de-livraison)
  - [3.5. Estimations et suivi prévu/réalisé](#35-estimations-et-suivi-prévuréalisé)
    - [3.5.1. Hypothèses du chiffrage](#351-hypothèses-du-chiffrage)
    - [3.5.2. Répartition par lot et par carte](#352-répartition-par-lot-et-par-carte)
    - [3.5.3. Répartition par jalon](#353-répartition-par-jalon)
    - [3.5.4. Réserve de capacité et calendrier](#354-réserve-de-capacité-et-calendrier)
    - [3.5.5. Suivi prévu/réalisé](#355-suivi-prévuréalisé)
  - [3.6. Définition d’une tâche terminée](#36-définition-dune-tâche-terminée)
- [4. Spécifications fonctionnelles détaillées](#4-spécifications-fonctionnelles-détaillées)
  - [4.1. Authentification et comptes utilisateurs](#41-authentification-et-comptes-utilisateurs)
    - [4.1.1. Inscription, connexion et profil](#411-inscription-connexion-et-profil)
    - [4.1.2. Réinitialisation du mot de passe](#412-réinitialisation-du-mot-de-passe)
    - [4.1.3. Suppression du compte](#413-suppression-du-compte)
  - [4.2. Catalogue des ingrédients](#42-catalogue-des-ingrédients)
    - [4.2.1. Format du fichier d'import](#421-format-du-fichier-dimport)
    - [4.2.2. Validation, lignes invalides et doublons](#422-validation-lignes-invalides-et-doublons)
    - [4.2.3. Mise à jour et ingrédients absents](#423-mise-à-jour-et-ingrédients-absents)
  - [4.3. Calcul nutritionnel](#43-calcul-nutritionnel)
    - [4.3.1. Unités autorisées au lot 1](#431-unités-autorisées-au-lot-1)
    - [4.3.2. Calcul et arrondis](#432-calcul-et-arrondis)
    - [4.3.3. Valeurs CIQUAL manquantes](#433-valeurs-ciqual-manquantes)
  - [4.4. Recherche et consultation des recettes](#44-recherche-et-consultation-des-recettes)
    - [4.4.1. Critères disponibles au lot 1](#441-critères-disponibles-au-lot-1)
    - [4.4.2. Combinaison des critères](#442-combinaison-des-critères)
    - [4.4.3. Tri et présentation des résultats](#443-tri-et-présentation-des-résultats)
  - [4.5. Gestion des recettes](#45-gestion-des-recettes)
    - [4.5.1. Propriétés d'une recette](#451-propriétés-dune-recette)
    - [4.5.2. Actions dans « Mes recettes »](#452-actions-dans--mes-recettes-)
    - [4.5.3. Règles de gestion](#453-règles-de-gestion)
    - [4.5.4. Affichage de la fiche recette](#454-affichage-de-la-fiche-recette)
    - [4.5.5. Effets d'un changement de visibilité ou d'une suppression](#455-effets-dun-changement-de-visibilité-ou-dune-suppression)
    - [4.5.6. Adaptation des portions au lot 2](#456-adaptation-des-portions-au-lot-2)
  - [4.6. Garde-manger personnel](#46-garde-manger-personnel)
    - [4.6.1. Gestion du stock](#461-gestion-du-stock)
    - [4.6.2. Comparaison avec les recettes](#462-comparaison-avec-les-recettes)
    - [4.6.3. Affichage des suggestions et des manques](#463-affichage-des-suggestions-et-des-manques)
  - [4.7. Administration](#47-administration)
  - [4.8. Gestion des favoris](#48-gestion-des-favoris)
    - [4.8.1. Ajouter ou retirer un favori](#481-ajouter-ou-retirer-un-favori)
    - [4.8.2. Affichage dans « Mes favoris »](#482-affichage-dans--mes-favoris-)
  - [4.9. Listes de courses personnelles](#49-listes-de-courses-personnelles)
    - [4.9.1. Fonctionnalités et parcours](#491-fonctionnalités-et-parcours)
    - [4.9.2. Règles de gestion](#492-règles-de-gestion)
    - [4.9.3. Conflits, indisponibilité et suppression du compte](#493-conflits-indisponibilité-et-suppression-du-compte)
- [5. Arborescence du site](#5-arborescence-du-site)
- [6. Architecture technique](#6-architecture-technique)
  - [6.1. Technologies retenues](#61-technologies-retenues)
  - [6.2. Architecture applicative](#62-architecture-applicative)
  - [6.3. Modèle de données prévisionnel](#63-modèle-de-données-prévisionnel)
    - [6.3.1. Documents MongoDB des listes de courses](#631-documents-mongodb-des-listes-de-courses)
- [7. Identité graphique et ergonomie](#7-identité-graphique-et-ergonomie)
- [8. Hébergement et déploiement](#8-hébergement-et-déploiement)
  - [8.1. Stratégie d'hébergement](#81-stratégie-dhébergement)
  - [8.2. Environnement technique](#82-environnement-technique)
  - [8.3. Sécurité](#83-sécurité)
  - [8.4. Déploiement et maintenance](#84-déploiement-et-maintenance)
    - [8.4.1. Périmètre livré et déclenchement](#841-périmètre-livré-et-déclenchement)
    - [8.4.2. Contrôles obligatoires du pipeline](#842-contrôles-obligatoires-du-pipeline)
    - [8.4.3. Construction et publication des images](#843-construction-et-publication-des-images)
    - [8.4.4. Rapports et traçabilité](#844-rapports-et-traçabilité)
    - [8.4.5. Blocage et déploiement contrôlé](#845-blocage-et-déploiement-contrôlé)
  - [8.5. Sauvegarde et restauration](#85-sauvegarde-et-restauration)
  - [8.6. Évolutivité et migration vers AWS](#86-évolutivité-et-migration-vers-aws)
  - [8.7. Supervision et disponibilité](#87-supervision-et-disponibilité)
- [9. Exigences non fonctionnelles](#9-exigences-non-fonctionnelles)
  - [9.1. Performance](#91-performance)
  - [9.2. Accessibilité](#92-accessibilité)
  - [9.3. Compatibilité mobile et tailles d'écran](#93-compatibilité-mobile-et-tailles-décran)
  - [9.4. Autres exigences](#94-autres-exigences)
- [10. Sécurité et conformité](#10-sécurité-et-conformité)
  - [10.1. Matrice des droits](#101-matrice-des-droits)
  - [10.2. Refus et validation des entrées](#102-refus-et-validation-des-entrées)
  - [10.3. Tests négatifs de sécurité](#103-tests-négatifs-de-sécurité)
- [11. Tests et recette fonctionnelle](#11-tests-et-recette-fonctionnelle)
  - [11.1. Traçabilité des exigences et des tests](#111-traçabilité-des-exigences-et-des-tests)
  - [11.2. Niveaux de tests et fréquence](#112-niveaux-de-tests-et-fréquence)
  - [11.3. Jeux de données](#113-jeux-de-données)
  - [11.4. Environnement et reproductibilité](#114-environnement-et-reproductibilité)
  - [11.5. Conditions de validation](#115-conditions-de-validation)
  - [11.6. Suivi des anomalies](#116-suivi-des-anomalies)
  - [11.7. Scénarios de recette](#117-scénarios-de-recette)
- [12. Livrables attendus](#12-livrables-attendus)
- [13. Risques et contraintes](#13-risques-et-contraintes)
- [14. Critères d'acceptation du projet](#14-critères-dacceptation-du-projet)

## **1. Présentation générale du projet**

### **1.1. Contexte**

La cuisine et la nutrition sont des sujets auxquels je porte un intérêt tout particulier. Afin de faciliter le quotidien de mon entourage et le mien, j'ai décidé de réaliser cet assistant à la cuisine.

Il existe pléthore d'applications et de sites dédiés à la cuisine et à la nutrition. On peut citer FatSecret et MyFitnessPal pour la nutrition, Cuisine AZ et Marmiton pour les recettes, ainsi que TookAndCook et Cookie pour l'importation et numérisation de recettes.

De plus, un nombre important de personnes utilisent désormais l'IA générative pour gérer [leur plan nutritionnel](https://www.jandonline.org/article/S2212-2672(23)01308-4/fulltext), [leurs courses](https://www.budget-box.com/ia-courses-alimentaires-enseignes-consommateurs-habitudes/) ou bien leurs recettes.

L'une des raisons pour lesquelles je réalise cette application est d'aider les personnes à importer des recettes manuscrites et à les transformer en recettes numériques structurées.

Cette application s'adresse avant tout aux personnes passionnées de cuisine qui ont, comme moi, hérité de multiples recettes manuscrites de leurs parents, de leur famille ou de leurs amis, mais aussi aux gens qui souhaitent bénéficier d'une aide à la gestion de leur alimentation.

### **1.2. Problématique**

Les recettes manuscrites peuvent s'avérer peu pratiques au quotidien : on peut les perdre, les tacher ou les détruire par inadvertance. On ne peut pas les afficher sur des tablettes ou sur un téléphone. Dès que l'on veut adapter les quantités au nombre de convives, il faut recalculer manuellement les proportions. De plus, si l'on suit un régime alimentaire, il est difficile d'évaluer leur valeur énergétique ainsi que leur teneur en macronutriments, de nouvelles problématiques se présentent comme la conversion des unités de mesure, la distinction entre poids cru et poids cuit, l'imprécision de certaines quantités, par exemple une poignée de farine ou une cuillère d'huile. 

L'une des difficultés majeures que l'on rencontre lorsque l'on veut transcrire manuellement un grand nombre de recettes est le temps que cela peut prendre. De surcroît, on obtient un résultat qui est rarement exploitable.

Leur numérisation, transcription et structuration permettrait de les conserver potentiellement de manière pérenne ainsi que de les rendre exploitables numériquement.

On peut se demander alors comment permettre à des passionnés de cuisine de conserver des recettes personnelles et de les exploiter informatiquement, tout en proposant un outil simple et accessible. 

### 1.3. Objectifs

**1.3.1. Objectif général**

Cette application a pour objectif de conserver et de gérer des recettes collectées et héritées au fil des années, afin de permettre leur exploitation aussi bien pour la cuisine que pour la nutrition.

**1.3.2. Objectifs spécifiques**

- Conserver les recettes en ligne, et pouvoir les rapatrier si besoin
- Réduire le temps de saisie par rapport à une saisie manuelle
- Structurer les données pour mieux les exploiter
- Faciliter la consultation sur tous supports
- Faciliter la conversion d'unités
- Adapter les parts selon le nombre de convives 
- Maîtriser ses apports énergétiques et de nutriments 

## 1.4. **Public cible et utilisateurs**

Cette application est destinée à un large public, mais elle s'adresse plus particulièrement aux personnes soucieuses de leur santé et aimant cuisiner qui ont accumulé des recettes qu'ils souhaitent conserver. Aussi à une population éloignée de l'outil numérique et de l'IA générative. 

Cette application se veut focalisée sur la facilité d'utilisation et l'accessibilité, pour permettre à une population éloignée du numérique de profiter des avantages d'une base de données culinaire et nutritionelle sur tous supports.  

## **3. Périmètre fonctionnel**

Il s'agit de créer une application web qui permet d'extraire et structurer des recettes dans un premier temps à partir de notes manuscrites puis d'une photographie, d'une page de magazine, de notes manuscrites, d'un fichier PDF ou d'une URL.

Les recettes sont alors stockées sous une forme structurée afin de pouvoir les exploiter et obtenir des étapes de préparation, la liste de leurs ingrédients et de leurs quantités ainsi que l'estimation de leurs valeurs nutritionnelles.

**3.1 Fonctionnalités incluses**

L'application permet :
- Une gestion de comptes : inscription, authentification, gestion du profil.
- Une gestion des ingrédients : Création, modification, suppression, consultation. 
- Numérisation : Importation et transcription de recettes manuscrites
- Nutrition : Calcul des valeurs nutritionnelles.
- Recherche : Recherche multicritère et filtrage d'une recette
- Proposer des recettes basées sur les ingrédients que l'on a chez soit
- Gestion d'un garde-manger

**3.2 Fonctionnalités exclues**

L'application ne permet pas de : 
- Gérer ses courses
- Planifier ses repas
- Prendre en photo un plat et obtenir la recette
- L'intégration à des objets connectés tels le cookeo
- Générer des photos gràce à des modeles de diffusion 
- Générer des vidéos d'instructions gràce à des modèles videos

**3.3 Priorisation des Fonctionnalités**
1.6.3.1. Méthode de priorisation
  
Développer seul une application  dans un temps limité demande de faire des choix. Afin de m'aider dans cette démarche et respecter les délais j'ai voulu utiliser la méthode MoSCoW, qui est plus simple à appréhender que des niveaux de priorisation comme haut, moyen, et bas. 

1.6.3.2. Niveaux de priorité
| Priorité | Signification | Description |
|---|---|---|
| Must have (M) | Indispensable | Fonctionnalité nécessaire à la livraison d'une application viable. |
| Should have (S) | Importante | Fonctionnalité apportant une valeur importante, mais non indispensable. |
| Could have (C) | Souhaitable | Fonctionnalité pouvant être réalisée si le temps disponible le permet. |
| Won't have (W) | Non retenue | Fonctionnalité exclue de cette version du projet. |


1.6.3.3. Tableau de priorisation


1.6.3.4. Stratégie d'arbitrage

### **3.1. Méthode de gestion du projet**

Le projet est piloté avec une méthode Kanban adaptée à une réalisation individuelle et à des livraisons progressives. Le travail est découpé en tâches vérifiables, ordonnées par priorité et dépendances. Le lot 1 est livré et validé avant la livraison du lot 2. La conception, les tests et la documentation sont complétés au fil des fonctionnalités.

Une revue hebdomadaire permet de comparer l’avancement au planning, examiner les blocages et sélectionner les prochaines tâches selon le temps disponible. Le tableau est actualisé à la fin de chaque séance de travail. Une seule tâche est normalement en cours de réalisation ; une tâche bloquée peut être suspendue pour avancer sur une autre, sans dépasser deux tâches commencées et non validées. La validation des travaux déjà réalisés est prioritaire sur le démarrage d’une nouvelle tâche.

Toute modification du périmètre fait l’objet d’une décision datée précisant le besoin, les conséquences sur la charge et les jalons, puis les documents et cartes concernés. Une évolution non retenue pour les deux lots reste hors du planning de livraison.

### **3.2. Responsabilités**

L’organisation retenue repose sur Rémi comme porteur et réalisateur du projet. Les interventions extérieures éventuelles sont identifiées avant de leur affecter une validation.

| Rôle | Responsable | Responsabilités |
| --- | --- | --- |
| Pilotage et arbitrage fonctionnel | Rémi | Maintenir le cahier des charges et le backlog, prioriser, estimer, fixer les dates cibles et décider des reports. |
| Conception et développement | Rémi | Réaliser les maquettes, modèles, composants Angular et Django, migrations et documentation technique. |
| Qualité et recette | Rémi, avec des utilisateurs testeurs lorsqu’ils sont disponibles | Préparer et exécuter les tests, consigner les résultats et anomalies, vérifier les critères d’acceptation. Rémi reste responsable du suivi des corrections. |
| Livraison et exploitation | Rémi | Préparer le déploiement, les sauvegardes, les vérifications de restauration et la documentation d’exploitation. |
| Relecture pédagogique | Référent CDA, s’il est désigné | Donner un avis sur les choix et les preuves de compétences ; consigner les retours dans les cartes concernées. |

Chaque tâche comporte un responsable de réalisation et le nom de la personne qui valide le résultat. En l’absence de relecteur disponible, Rémi réalise une auto-vérification distincte du développement et la signale comme telle. Elle ne vaut pas validation pédagogique par un tiers.

### **3.3. Backlog et états des tâches**

Le suivi opérationnel est centralisé dans le tableau privé [Cooking Assistant — Suivi CDA](https://trello.com/b/1bQb6u0a/cooking-assistant-suivi-cda). La carte [CAD-02 — Organiser le projet](https://trello.com/c/0kZi44sF) référence les décisions de pilotage, les jalons datés et les comptes rendus hebdomadaires. Le cahier des charges définit le périmètre ; Trello porte l’état des travaux et les prévisions actualisées.

Chaque carte conserve un identifiant stable, un objectif, le lot ou caractère transversal, les sections du cahier des charges concernées, les critères d’acceptation, les dépendances, le responsable, l’estimation initiale, le temps passé, le reste à faire, les dates prévues et réelles ainsi que les liens vers les preuves. Les informations sont renseignées dans la description et les checklists ; aucun module payant n’est requis.

Les priorités sont : **P0**, prérequis de cadrage et de réalisation ; **P1**, travaux indispensables au socle et aux livrables CDA retenus ; **P2**, fonctionnalités du lot 2 ; **P3**, évolutions non engagées. Une dépendance peut imposer de traiter une tâche avant une autre de priorité supérieure.

| Colonne Trello | Signification et condition de passage |
| --- | --- |
| À faire | Besoin recensé et priorisé, encore à préciser ou à planifier. |
| Prêt | Tâche conforme au périmètre retenu, objectif et critères vérifiables définis, dépendances levées, ressources disponibles, responsable, estimation et créneau prévisionnel renseignés. Le travail peut commencer. |
| En cours | Réalisation commencée ; date de début réelle et temps passé renseignés. |
| Bloqué | Avancement impossible. La carte précise la cause, la date du blocage, la prochaine action et la personne chargée de le lever. Après résolution, elle revient dans « Prêt », « En cours » ou « À valider » selon le travail restant. |
| À valider | Résultat disponible, auto-vérifications effectuées et preuves jointes ; contrôle des critères d’acceptation restant à conclure. Un échec renvoie la carte dans « En cours » ou « Bloqué ». |
| Terminé | Toutes les conditions de la section 3.6 sont remplies et la validation est datée. |

**Mise en cohérence du backlog existant.** Les anciennes cartes NOS-01 et EVO-01 liées à l’import de recettes sont hors du périmètre actuel. Elles doivent être identifiées comme abandonnées puis archivées avec le motif, et non comptabilisées comme terminées. Les références de sections et les dépendances devenues obsolètes, notamment dans DAT-01 et EVO-02, sont à corriger avant passage dans « Prêt ». La présence d’une ancienne carte ne réintroduit pas une fonctionnalité supprimée du cahier des charges.

### **3.4. Jalons de livraison**

Les jalons suivants organisent la progression. Les dates cibles sont fixées dans CAD-02 après estimation des tâches et définition de la disponibilité hebdomadaire ; aucune date de livraison n’est engagée à ce stade.

| Jalon | Travaux concernés | Condition de validation | Dépendance |
| --- | --- | --- | --- |
| J1 — Cadrage établi | CAD-01, CAD-02 | Périmètre retenu, responsabilités, backlog cohérent, premières estimations et dates cibles consignés. | Aucune |
| J2 — Conception et environnement prêts | CON-01, CON-02, DAT-01, ENV-01, CI initiale QUA-01 et préparation TST-01 | Parcours et architecture documentés, modèles cohérents avec le périmètre, environnement reproductible et premiers contrôles automatisés exécutables. | J1 |
| J3 — Socle fonctionnel intégré | CPT-01/02, ING-01/02, REC-01/02/03, NUT-01, ADM-01 et suivi CAD-02 | Parcours du lot 1 utilisables de bout en bout avec leurs vérifications associées. | J2 |
| J4 — Lot 1 livré et accepté | Finalisation QUA-01, SEC-01, TST-01, OPS-01, DOC-01 et revue CAD-02 pour le lot 1 | Critères de la section 14 satisfaits, rapport de recette conservé, version identifiée déployée en démonstration et documentation de livraison disponible. | J3 |
| J5 — Lot 2 livré et accepté | FAV-01, POR-01, GAR-01, UNI-01, GAR-02, [CRS-01](https://trello.com/c/W4TfYFHa) et compléments transversaux ventilés en section 3.5.3 | Scénarios du lot 2 validés, accès MongoDB et restauration vérifiés, contrôles de non-régression du lot 1 réussis et version mise à jour en démonstration. | J4 |

Les vérifications de sécurité, la préparation des tests et la documentation commencent dès J2. Leur rattachement à J4 et J5 désigne leur validation pour la livraison, et non leur démarrage. La charge de chaque jalon correspond aux tâches qui lui sont affectées, sans compter deux fois les travaux transversaux.

### **3.5. Estimations et suivi prévu/réalisé**

Les charges sont estimées en **heures de travail effectif**, en incluant réalisation, tests, corrections prévisibles et documentation. Pour préparer une tâche, les repères sont 1 h, 2 h, 4 h ou 8 h ; une tâche dépassant 8 h est décomposée en éléments vérifiables. Une incertitude importante donne lieu à une courte tâche d’exploration avant engagement. Les cartes générales du backlog peuvent regrouper plusieurs tâches ainsi estimées.

#### **3.5.1. Hypothèses du chiffrage**

La base estimative du **22 novembre 2026**, renseignée sur les 29 cartes actives du tableau Trello et synthétisée dans [CAD-02 — Organiser le projet](https://trello.com/c/0kZi44sF), suppose une réalisation individuelle dans le cadre du CDA, avec des bases en Django et Angular et une prise en main ponctuelle de MongoDB et de la CI. Elle couvre la réalisation, les tests, les corrections courantes et la documentation ; elle exclut une formation complète aux technologies et les délais d’attente externes.

Il s’agit de la **charge du périmètre complet**, et non du seul travail restant. Des documents ont déjà été produits, mais leur existence et le statut des cartes ne permettent pas de déduire le temps passé. Le reste à faire doit être réévalué séparément. Ces estimations sont provisoires, à confronter aux premières tâches mesurées ; elles ne constituent pas des engagements de date.

Pour éviter de compter plusieurs fois les mêmes travaux :

- Les cartes fonctionnelles portent l’implémentation, les tests unitaires et d’intégration métier, les corrections locales et les notes techniques.
- SEC-01 porte les tests négatifs dédiés et les preuves de sécurité ; TST-01 porte la matrice, les jeux communs, les tests de bout en bout, les audits et les campagnes de recette. Les tests déjà produits sont réutilisés.
- DAT-01 porte les modèles et contraintes ; ENV-01, l’environnement et les commandes de chargement ; QUA-01, les contrôles et l’exécution CI ; OPS-01, le déploiement et la restauration ; DOC-01, la synthèse des guides et des preuves.
- Pour MongoDB, CRS-01 porte le CRUD, l’interface et le service de purge ; CPT-02 porte l’orchestration de suppression et de reprise ; ADM-01 porte son raccordement administratif.

Le détail en éléments vérifiables de 8 h maximum figure sur chaque carte. CAD-02 comprend 4 h d’organisation initiale et une enveloppe de 20 h de suivi et de revues, à adapter à la durée réelle du projet.

#### **3.5.2. Répartition par lot et par carte**

| Périmètre retenu | Charge estimée |
| --- | ---: |
| Lot 1 — Socle, cadrage, fondations et travaux transversaux associés | 400 h |
| Lot 2 — Assistance culinaire, listes de courses et compléments transversaux | 208 h |
| **Total des deux lots** | **608 h** |

Les cartes transversales sont ventilées entre les deux lots : leur charge totale ne doit pas être imputée en entier à chacun. Les zéros ci-dessous indiquent une absence de charge dans le lot concerné, pas une tâche non estimée.

| Carte | Lot 1 (h) | Lot 2 (h) | Total carte (h) |
| --- | ---: | ---: | ---: |
| [CAD-01](https://trello.com/c/uO8fnAwc) — Fixer le périmètre CDA | 8 | 0 | 8 |
| [CAD-02](https://trello.com/c/0kZi44sF) — Organiser le projet | 16 | 8 | 24 |
| [CON-01](https://trello.com/c/LUJKNYU2) — Concevoir les parcours | 24 | 8 | 32 |
| [CON-02](https://trello.com/c/M9SluKj2) — Définir l’architecture | 16 | 4 | 20 |
| [DAT-01](https://trello.com/c/3758px3U) — Concevoir les données | 16 | 8 | 24 |
| [ENV-01](https://trello.com/c/EDMEVlHg) — Préparer l’environnement | 16 | 8 | 24 |
| [QUA-01](https://trello.com/c/BmMUo4BV) — Mettre en place la CI et les contrôles qualité | 24 | 8 | 32 |
| [CPT-01](https://trello.com/c/FqakU9KD) — Inscription et authentification | 28 | 0 | 28 |
| [CPT-02](https://trello.com/c/aC1iinxy) — Gestion du compte | 24 | 16 | 40 |
| [ING-01](https://trello.com/c/jR0Q6EKr) — Import CIQUAL | 24 | 0 | 24 |
| [ING-02](https://trello.com/c/OeFnp2ih) — Consultation des ingrédients | 12 | 0 | 12 |
| [REC-01](https://trello.com/c/EzTIEg2K) — Gestion des recettes | 32 | 0 | 32 |
| [REC-02](https://trello.com/c/dMNRlfpy) — Visibilité et photographies | 24 | 0 | 24 |
| [NUT-01](https://trello.com/c/rQstbIyr) — Calcul nutritionnel | 16 | 0 | 16 |
| [REC-03](https://trello.com/c/4LzoaJgh) — Recherche publique | 24 | 0 | 24 |
| [ADM-01](https://trello.com/c/aN6DmLnl) — Administration | 12 | 4 | 16 |
| [SEC-01](https://trello.com/c/y48OxvjZ) — Vérifications de sécurité et de concurrence | 16 | 8 | 24 |
| [TST-01](https://trello.com/c/vwsuG8IO) — Plan de tests et recette | 28 | 12 | 40 |
| [OPS-01](https://trello.com/c/2O1xh65T) — Livraison et exploitation | 24 | 8 | 32 |
| [DOC-01](https://trello.com/c/kdeK3Bqa) — Documentation et preuves CDA | 16 | 8 | 24 |
| [FAV-01](https://trello.com/c/bYmopSYx) — Favoris | 0 | 12 | 12 |
| [POR-01](https://trello.com/c/vr4VKdFs) — Adaptation des portions | 0 | 8 | 8 |
| [GAR-01](https://trello.com/c/5ORraztf) — Garde-manger | 0 | 16 | 16 |
| [UNI-01](https://trello.com/c/GP6T5JHM) — Conversions complémentaires | 0 | 12 | 12 |
| [GAR-02](https://trello.com/c/j3db4AM3) — Suggestions de recettes | 0 | 20 | 20 |
| [CRS-01](https://trello.com/c/W4TfYFHa) — Listes de courses personnelles avec MongoDB | 0 | 40 | 40 |
| **Total** | **400** | **208** | **608** |

Les trois évolutions P3 restent **hors planning et hors des 608 h**. Leur chiffrage indicatif doit être confirmé après cadrage du besoin, avant toute décision d’engagement.

| Évolution non engagée | Charge indicative (h) |
| --- | ---: |
| [EVO-02](https://trello.com/c/bRxMoMxF) — Exécuter les imports CIQUAL en arrière-plan | 24 |
| [EVO-03](https://trello.com/c/tBvjjZxa) — Tableau de bord administratif personnalisé | 32 |
| [EVO-04](https://trello.com/c/5Jprwin3) — Migrer vers AWS | 40 |
| **Total P3, hors lots** | **96** |

EVO-02 suppose un besoin mesuré de traitement CIQUAL en arrière-plan ; EVO-03 suppose un écran d’indicateurs en lecture seule ; EVO-04 suppose une démonstration sur EC2/RDS/S3 sans haute disponibilité. Les anciennes cartes NOS-01 et EVO-01, abandonnées et archivées, sont exclues de ces totaux.

#### **3.5.3. Répartition par jalon**

| Jalon de rattachement | Lot | Ventilation des charges | Charge (h) |
| --- | --- | --- | ---: |
| J1 — Cadrage | Lot 1 | CAD-01 : 8 h ; CAD-02 : 4 h | 12 |
| J2 — Conception et environnement | Lot 1 | CON-01 : 24 h ; CON-02 : 16 h ; DAT-01 : 16 h ; ENV-01 : 16 h ; QUA-01 : 8 h ; TST-01 : 8 h | 88 |
| J3 — Socle fonctionnel intégré | Lot 1 | CAD-02 : 8 h ; CPT-01 : 28 h ; CPT-02 : 24 h ; ING-01 : 24 h ; ING-02 : 12 h ; REC-01 : 32 h ; REC-02 : 24 h ; NUT-01 : 16 h ; REC-03 : 24 h ; ADM-01 : 12 h | 204 |
| J4 — Livraison du lot 1 | Lot 1 | CAD-02 : 4 h ; QUA-01 : 16 h ; SEC-01 : 16 h ; TST-01 : 20 h ; OPS-01 : 24 h ; DOC-01 : 16 h | 96 |
| J5 — Livraison du lot 2 | Lot 2 | CAD-02 : 8 h ; CON-01 : 8 h ; CON-02 : 4 h ; DAT-01 : 8 h ; ENV-01 : 8 h ; QUA-01 : 8 h ; CPT-02 : 16 h ; ADM-01 : 4 h ; SEC-01 : 8 h ; TST-01 : 12 h ; OPS-01 : 8 h ; DOC-01 : 8 h ; FAV-01 : 12 h ; POR-01 : 8 h ; GAR-01 : 16 h ; UNI-01 : 12 h ; GAR-02 : 20 h ; CRS-01 : 40 h | 208 |
| **Total** | **Lots 1 et 2** | **Même périmètre que la section 3.5.2** | **608** |

Les charges de J1 à J4 totalisent **400 h** pour le lot 1 ; J5 représente **208 h** pour le lot 2. Ce tableau répartit les mêmes heures que le tableau par carte : les deux tableaux ne s’additionnent pas. Le rattachement indique le jalon auquel le résultat est attendu, pas une période de travail exclusive. Les tests, le suivi et la documentation progressent avant la validation finale ; les compléments du lot 2 aux cartes de conception et d’environnement sont rattachés à J5.

#### **3.5.4. Réserve de capacité et calendrier**

Conformément à la méthode retenue, **20 % de la capacité disponible est réservée aux aléas** : les tâches n’occupent que les 80 % restants. Pour couvrir les 608 h estimées, le calcul est donc **608 / 0,80 = 760 h de capacité**, dont 152 h de réserve.

| Périmètre | Charge des tâches | Réserve de capacité | Capacité à prévoir |
| --- | ---: | ---: | ---: |
| Lot 1 | 400 h | 100 h | 500 h |
| Lot 2 | 208 h | 52 h | 260 h |
| **Total** | **608 h** | **152 h** | **760 h** |

La réserve n’est ni du temps consommé ni une charge à ajouter une seconde fois aux cartes. Elle ne garantit pas l’absorption de tous les écarts. Les principaux risques portent sur les sessions et le CSRF entre Angular et Django, les règles CIQUAL, les audits d’accessibilité, la CI avec les images, la suppression entre bases et la restauration.

La conversion en calendrier dépend de la disponibilité réelle : **nombre de semaines = reste à faire réévalué / (0,80 × heures disponibles par semaine)**. La disponibilité hebdomadaire et le reste à faire n’étant pas encore renseignés, aucune date de livraison n’est fixée. Les dépendances, les disponibilités des testeurs et les éventuels délais externes sont pris en compte lors de la planification.

#### **3.5.5. Suivi prévu/réalisé**

L’estimation initiale est conservée une fois la tâche engagée. Le temps réellement passé et le reste à faire sont mis à jour séparément ; le reste à faire est réévalué, sans être automatiquement déduit de l’estimation initiale. Une charge non encore estimée est indiquée « à estimer », jamais assimilée à zéro.

- **Charge prévisionnelle à terminaison** = temps passé + reste à faire.
- **Écart de charge prévu** = charge prévisionnelle à terminaison − estimation initiale.
- **Écart final** = temps total réellement passé − estimation initiale.

Les dates tiennent compte des dépendances et des heures réellement disponibles chaque semaine. Une réserve de 20 % de cette capacité est prévue pour les aléas ; les tâches planifiées occupent au plus les 80 % restants. Ce choix de planification est réexaminé lors des revues selon les écarts observés. Les dates initiales sont conservées dans la description ; l’échéance Trello représente la prévision actualisée.

Le compte rendu hebdomadaire reprend le tableau suivant, avec une ligne par tâche suivie et un total des charges par jalon :

| Carte / jalon | Responsable | Estimation initiale (h) | Temps passé (h) | Reste à faire (h) | Écart prévu (h) | Fin initiale / révisée / réelle | État, blocage et décision |
| --- | --- | --- | --- | --- | --- | --- | --- |
| À renseigner à chaque revue | — | — | — | — | — | — | — |

Tout risque de dépassement d’une date de jalon, tout blocage de plus d’une journée ouvrée ou tout dépassement prévu supérieur à 20 % de la charge initiale est signalé lors du suivi. Rémi consigne la cause et l’action décidée : aide, redécoupage, réorganisation ou report explicite. Les personnes concernées sont informées dès qu’une date ou un engagement est menacé. Le compte rendu conserve les décisions, leur responsable et leur échéance ; les anciennes prévisions ne sont pas effacées.

### **3.6. Définition d’une tâche terminée**

Une tâche passe dans « Terminé » lorsque toutes les conditions applicables sont remplies :

1. Le résultat satisfait les critères d’acceptation de la carte et les exigences concernées du cahier des charges.
2. Les vérifications adaptées à la tâche sont réussies et leurs résultats conservés : tests métier, intégration, droits d’accès, interface ou contrôle documentaire selon le changement. Les contrôles automatisés applicables sont réussis ; aucun défaut empêchant l’acceptation de la tâche ne reste ouvert.
3. Le code ou les documents sont relus, versionnés et intégrés à la branche de référence du projet lorsqu’ils relèvent du dépôt. Une tâche de maquettage ou de documentation dispose d’une version identifiable et vérifiée.
4. La documentation, les modèles, le contrat API ou les procédures affectés sont actualisés. Une absence d’impact est explicitée si nécessaire.
5. La carte contient les preuves utiles : lien vers commit ou pull request, maquette, rapport de tests, compte rendu ou démonstration. Le validateur, la date et le résultat de la validation sont renseignés.
6. Le temps passé et la date de fin réelle sont saisis, et le reste à faire est nul. Les suites distinctes du résultat accepté sont décrites dans des cartes liées et priorisées.

Une tâche terminée n’implique pas que le lot est livré : la livraison exige aussi la validation du jalon correspondant et des critères de la section 14. Une tâche abandonnée est tracée puis archivée avec son motif ; elle ne compte pas comme une réalisation terminée.

## **4. Spécifications fonctionnelles détaillées**

### **4.1. Authentification et comptes utilisateurs**

#### **4.1.1. Inscription, connexion et profil**

- Le formulaire d'inscription demande un nom d'affichage, une adresse e-mail, un mot de passe et sa confirmation. L'adresse e-mail sert d'identifiant de connexion et doit être unique, sans distinction de casse. Le serveur valide les champs et applique les mêmes règles de mot de passe à l'inscription et à la réinitialisation.
- Le compte est activé lorsque l'utilisateur ouvre le lien de confirmation envoyé par e-mail. Le lien est à usage unique et expire après 24 heures. Un nouvel envoi est possible depuis l'écran de connexion et invalide le lien précédent.
- Après activation, l'utilisateur peut se connecter et se déconnecter. Depuis « Compte utilisateur », il peut consulter son profil et modifier son nom d'affichage. Un changement d'adresse exige la saisie du mot de passe actuel et la confirmation de la nouvelle adresse. L'adresse précédente reste active jusqu'à cette confirmation.
- Le compte permet de gérer ses préférences et donne accès à « Mes recettes » et, au lot 2, à « Mes favoris », au garde-manger personnel et à « Mes listes de courses ».

#### **4.1.2. Réinitialisation du mot de passe**

- Depuis la connexion, « Mot de passe oublié » permet de saisir une adresse e-mail. L'application affiche le même message, que l'adresse corresponde ou non à un compte actif. Seule l'adresse confirmée d'un compte actif reçoit un lien de réinitialisation.
- Le lien expire après une heure et devient inutilisable après un changement de mot de passe. Un lien expiré ou déjà utilisé invite l'utilisateur à faire une nouvelle demande.
- L'utilisateur saisit et confirme le nouveau mot de passe. Après validation, les sessions ouvertes sont invalidées et l'utilisateur est invité à se reconnecter avec son nouveau mot de passe.
- Les parcours de confirmation et de réinitialisation nécessitent un service d'envoi d'e-mails configuré dans l'environnement de déploiement.

#### **4.1.3. Suppression du compte**

- Depuis « Compte utilisateur », l'utilisateur peut demander la suppression de son compte. L'écran de confirmation annonce la suppression définitive de ses recettes publiques et privées, de ses favoris et de son garde-manger. L'utilisateur doit ressaisir son mot de passe et confirmer l'action. L'annulation laisse ses données intactes.
- Après confirmation, le compte est supprimé et ses sessions et liens de réinitialisation sont invalidés. Toutes les recettes dont il était propriétaire sont supprimées selon la section 4.5.5. Leurs fiches et leurs photos deviennent inaccessibles, les photos téléversées sont supprimées du stockage et les favoris associés sont retirés des comptes qui les avaient enregistrées.
- Les favoris personnels et les entrées du garde-manger du compte supprimé sont effacés. Les recettes appartenant aux autres comptes et les ingrédients partagés du catalogue CIQUAL sont conservés.
- Au lot 2, les listes de courses et leurs articles sont également effacés dans MongoDB. La confirmation annonce cette conséquence. La suppression coordonnée des données SQL et MongoDB suit la procédure de la section 4.9.3, y compris en cas de panne ; elle s’applique aussi à une suppression administrative du compte.

### **4.2. Catalogue des ingrédients**

Le catalogue s'appuie sur les données nutritionnelles importées depuis CIQUAL.

Chaque ingrédient se compose de :

- Identifiant unique de l'ingrédient
- Identifiant d'origine pour les aliments importés
- Désignation française de l'aliment
- Catégorie (Groupe alimentaire)
- Calories (Énergie en kcal pour 100 g)
- Protéines (Quantité en g pour 100 g)
- Glucides  (Quantité en g pour 100 g)
- Lipides (Quantité en g pour 100 g)
- Image (Illustration facultative de l'ingrédient)

Fonctionnalités

- Rechercher un ingrédient par son nom.
- Filtrer par catégorie.
- Consulter une fiche nutritionnelle.
- Sélectionner un ingrédient dans un formulaire de recette.
- Administrer les données.
- Importer et mettre à jour le catalogue CIQUAL depuis l'administration.

#### **4.2.1. Format du fichier d'import**

- Le lot 1 accepte un classeur Excel `.xls` préparé à partir des données CIQUAL. Le format d'entrée de l'application comporte une feuille `Ingredients`, une ligne d'en-têtes et une ligne par ingrédient. L'administrateur renseigne la version ou la date de publication des données source lors de l'import.
- Les colonnes requises sont `code_ciqual`, `designation_fr`, `groupe_alimentaire`, `energie_kcal_100g`, `proteines_g_100g`, `glucides_g_100g` et `lipides_g_100g`. L'ordre des colonnes est libre. Le code CIQUAL est traité comme un texte afin de conserver ses éventuels zéros initiaux.
- Le code, la désignation et le groupe doivent être renseignés. Les colonnes nutritionnelles doivent être présentes et peuvent contenir une valeur inconnue selon la section 4.3.3. L'énergie est exprimée en kcal et les macronutriments en grammes, dans les deux cas pour 100 g d'aliment.

#### **4.2.2. Validation, lignes invalides et doublons**

- Le serveur valide tout le classeur avant d'écrire dans le catalogue. Un fichier illisible, une feuille ou une colonne requise manquante, un en-tête requis dupliqué ou l'absence de lignes de données bloque l'import. Les lignes entièrement vides sont ignorées.
- Une ligne est invalide si un champ d'identification requis est vide, si une valeur nutritionnelle est négative ou si elle contient un texte que l'application ne reconnaît ni comme une valeur numérique ni comme une valeur inconnue. Le rapport indique le numéro de ligne Excel, le champ concerné et le motif de l'erreur.
- Les doublons sont identifiés par code CIQUAL après suppression des espaces en début et en fin de champ. Si les données normalisées sont identiques, une seule ligne est retenue et le doublon est signalé dans le rapport. Si les données diffèrent, l'import est bloqué et les lignes en conflit sont signalées.
- Toute erreur bloquante laisse le catalogue intact. Après validation, les changements sont appliqués dans une seule transaction. Le rapport indique la version de la source, le résultat et le nombre d'ingrédients créés, mis à jour, réactivés ou désactivés, ainsi que les doublons identiques ignorés.

#### **4.2.3. Mise à jour et ingrédients absents**

- Un code CIQUAL inconnu crée un ingrédient. Un code existant met à jour l'ingrédient associé en conservant son identifiant interne, sa photo et ses liens avec les recettes. Réimporter le même fichier dans le même mode ne crée aucun doublon et ne modifie pas les données déjà à jour.
- Par défaut, l'import est partiel. Les ingrédients absents du fichier conservent leur état et leurs données. L'administrateur peut choisir explicitement une mise à jour complète lorsqu'il dispose de l'intégralité du catalogue CIQUAL. Le rapport de validation indique combien d'ingrédients seront désactivés avant confirmation.
- Lors d'une mise à jour complète, les ingrédients CIQUAL absents sont désactivés et conservés en base avec leurs dernières valeurs nutritionnelles. Ils restent visibles dans les recettes qui les utilisent et ces recettes peuvent être modifiées en conservant leurs lignes existantes. Les ingrédients désactivés disparaissent du catalogue public et de la liste de sélection pour les nouvelles lignes. Si leur code réapparaît lors d'un import validé, ils sont mis à jour et réactivés.

### **4.3. Calcul nutritionnel**

#### **4.3.1. Unités autorisées au lot 1**

- Chaque ligne d'ingrédient accepte une quantité décimale strictement positive en grammes (g) ou en kilogrammes (kg). Le serveur convertit les kilogrammes en grammes sur la base de `1 kg = 1 000 g`.
- Les unités de volume, comme le millilitre ou la cuillère, et les quantités à la pièce sont refusées au lot 1. Leur conversion dépend de l'ingrédient et relève du lot 2.

#### **4.3.2. Calcul et arrondis**

- Le serveur calcule séparément l'énergie (kcal), les protéines, les glucides et les lipides (g). Pour chaque ligne et pour chaque valeur, la contribution est égale à `masse en g × valeur CIQUAL pour 100 g ÷ 100`.
- Le total de la recette est la somme des contributions de ses ingrédients. La valeur par portion est obtenue en divisant ce total par le nombre de portions saisi dans la recette.
- Le calcul utilise une arithmétique décimale. Les contributions et les totaux intermédiaires sont conservés sans arrondi d'affichage. Le total de la recette et la valeur par portion sont arrondis séparément à l'affichage, à l'unité pour les kcal et au dixième de gramme pour les macronutriments. À mi-chemin, on arrondit vers la valeur supérieure, par exemple `12,5 kcal → 13 kcal` et `1,25 g → 1,3 g`.
- Après la validation d'une mise à jour des valeurs CIQUAL, les calculs des recettes concernées utilisent les nouvelles valeurs.

#### **4.3.3. Valeurs CIQUAL manquantes**

- Une valeur absente ou sans quantité exacte exploitable, par exemple une cellule vide, une mention « traces » ou une valeur indiquée sous un seuil, est traitée comme inconnue. Une valeur numérique égale à zéro est conservée comme telle.
- Si une valeur est inconnue pour au moins un ingrédient, la valeur nutritionnelle correspondante est affichée comme « Non disponible » pour la recette entière et par portion. Les autres valeurs restent calculées si leurs données sont complètes. L'enregistrement de la recette reste possible.
- Lorsqu'un filtre nutritionnel est actif, une recette dont la valeur filtrée est indisponible est exclue des résultats.

### **4.4. Recherche et consultation des recettes**

Le catalogue public et sa recherche sont accessibles sans compte. Seules les recettes publiques y figurent, y compris lorsque l'utilisateur est connecté. Le propriétaire retrouve ses recettes privées dans « Mes recettes ».

#### **4.4.1. Critères disponibles au lot 1**

- **Titre.** La recherche textuelle accepte un titre complet ou partiel, sans distinction de casse ni d'accents.
- **Catégorie.** L'utilisateur peut sélectionner une catégorie dans la liste proposée par l'application.
- **Ingrédients présents.** L'utilisateur peut sélectionner un ou plusieurs ingrédients dans le catalogue CIQUAL. La recherche utilise leurs identifiants et vérifie leur présence dans la recette.
- **Temps de préparation.** L'utilisateur peut fixer une durée maximale en minutes. Le temps de cuisson est traité séparément sur la fiche et n'entre pas dans ce filtre.
- **Valeurs nutritionnelles par portion.** L'utilisateur peut renseigner une borne minimale, maximale ou les deux pour l'énergie en kcal et pour les protéines, glucides et lipides en grammes.

Le filtre « Mes favoris » est prévu au lot 2 pour les utilisateurs connectés. Il limite la recherche publique aux recettes publiques qu'ils ont ajoutées à leurs favoris. L'espace « Mes favoris » est décrit à la section 4.8.

#### **4.4.2. Combinaison des critères**

- Une recette doit satisfaire tous les critères renseignés. Si plusieurs ingrédients sont sélectionnés, elle doit les contenir tous. Les critères laissés vides sont ignorés.
- Les bornes de durée et de nutrition sont inclusives. Les filtres nutritionnels utilisent les valeurs avant arrondi d'affichage. Une recette dont la valeur filtrée est indisponible est exclue des résultats, conformément à la section 4.3.3.
- Sans critère actif, la recherche affiche le catalogue des recettes publiques. Si aucun résultat ne correspond, un message l'indique et l'utilisateur peut réinitialiser les critères.

#### **4.4.3. Tri et présentation des résultats**

- Le tri par défaut est alphabétique sur le titre, de A à Z, sans distinction de casse ni d'accents. L'utilisateur peut choisir un tri par temps de préparation croissant ou par calories par portion croissantes. Pour le tri calorique, les valeurs avant arrondi sont utilisées et les recettes dont l'énergie est indisponible apparaissent à la fin.
- Les égalités sur la durée ou les calories sont départagées par le titre, puis par l'identifiant de la recette dans l'ordre croissant. Pour le tri alphabétique, les titres équivalents sont également départagés par l'identifiant. La pagination conserve les critères et le tri sélectionnés.
- Les résultats sont présentés sous forme de cartes avec une image, le titre, le temps de préparation et les informations nutritionnelles par portion.

### **4.5. Gestion des recettes**

Un utilisateur connecté peut créer une recette et retrouver ses propres recettes dans l'espace « Mes recettes ».

#### **4.5.1. Propriétés d'une recette**

- **Titre** (obligatoire). Nom affiché sur la fiche et dans la recherche.
- **Description** (facultative). Court texte de présentation de la recette.
- **Catégorie** (obligatoire). Catégorie choisie dans la liste proposée par l'application, par exemple entrée, plat ou dessert.
- **Temps de préparation** (obligatoire). Durée en minutes, exprimée par un entier positif ou nul.
- **Temps de cuisson** (facultatif). Durée en minutes, exprimée par un entier positif ou nul. Le champ peut rester vide si la recette ne nécessite pas de cuisson.
- **Nombre de portions** (obligatoire). Entier strictement positif indiquant le nombre de portions obtenu avec les quantités saisies.
- **Ingrédients** (obligatoires). Au moins une ligne. Chaque ligne contient un ingrédient du catalogue CIQUAL, une quantité strictement positive et une unité autorisée au lot concerné (g ou kg au lot 1, voir section 4.3.1). Les quantités saisies correspondent à l'ensemble de la recette.
- **Étapes de préparation** (obligatoires). Au moins une étape. Chaque étape comporte une instruction et une position dans la liste.
- **Photo** (facultative). Image ajoutée par l'utilisateur pour illustrer la recette.
- **Visibilité** (obligatoire). Le formulaire présélectionne « Privée » à la création. L'utilisateur peut choisir « Publique » avant l'enregistrement ou changer la visibilité par la suite.
- **Identifiant et propriétaire** (attribués par le système). L'identifiant est unique et le compte qui crée la recette en devient le propriétaire.
- **Valeurs nutritionnelles** (calculées par le système). Énergie en kcal et quantités de protéines, glucides et lipides en grammes, pour la recette entière et par portion. Les valeurs par portion sont obtenues en divisant les totaux par le nombre de portions.
- **Pays d'origine** (facultatif). L'utilisateur peut sélectionner un seul pays dans une liste de noms en français ou laisser le champ vide.

#### **4.5.2. Actions dans « Mes recettes »**

- **Ajouter une recette.** Le formulaire permet de renseigner les propriétés, d'ajouter les lignes d'ingrédients et de saisir les étapes dans l'ordre. Après l'enregistrement, l'utilisateur accède à la fiche de la recette.
- **Modifier une recette.** Le formulaire reprend les données enregistrées. L'utilisateur peut les corriger, ajouter ou retirer des ingrédients, ainsi qu'ajouter, modifier, retirer ou réordonner les étapes. Les valeurs nutritionnelles sont recalculées côté serveur lorsque les ingrédients, les quantités, les unités ou le nombre de portions changent.
- **Gérer la visibilité.** Passer une recette de privée à publique ou de publique à privée depuis « Mes recettes ».
- **Supprimer une recette.** L'application demande une confirmation avant de supprimer la recette. Après confirmation, la recette est retirée de « Mes recettes » et, si elle était publique, du catalogue public.

#### **4.5.3. Règles de gestion**

- Seuls le propriétaire de la recette et les administrateurs autorisés peuvent la modifier, changer sa visibilité ou la supprimer.
- Seuls le propriétaire et les administrateurs autorisés peuvent consulter une recette privée, y compris par accès direct à sa fiche.
- Le serveur applique les règles de saisie décrites dans la liste des propriétés. En cas d'erreur, le formulaire indique les champs à corriger et conserve les données saisies. Pour une recette existante, la version précédemment enregistrée reste disponible jusqu'à la validation de la modification.

#### **4.5.4. Affichage de la fiche recette**

- La fiche affiche le titre, la catégorie, le temps de préparation, le nombre de portions, les ingrédients avec leurs quantités et unités, les étapes dans l'ordre et les valeurs nutritionnelles pour la recette entière et par portion.
- La description, le temps de cuisson et le pays d'origine s'affichent lorsqu'ils sont renseignés.
- Si aucune photo n'est fournie, une illustration par défaut s'affiche sur la fiche et sur les cartes de recettes.
- Le propriétaire voit la visibilité actuelle de sa recette et peut accéder aux actions de modification et de suppression depuis la fiche.
- Au lot 2, la fiche permet de choisir un nombre de portions et d'afficher les quantités correspondantes selon la section 4.5.6.

#### **4.5.5. Effets d'un changement de visibilité ou d'une suppression**

- **Passage en privé.** La recette est retirée du catalogue et de la recherche publics. Sa photo est conservée et soumise aux mêmes droits d'accès que la fiche, y compris par son URL directe. Les favoris existants sont conservés, mais la recette est masquée dans les listes des utilisateurs qui n'y ont plus accès.
- **Passage en public.** La recette et sa photo deviennent accessibles publiquement. La recette redevient visible dans les listes de favoris des utilisateurs qui l'avaient enregistrée.
- **Suppression confirmée.** La fiche devient inaccessible. Les associations de favoris et la photo téléversée sont supprimées. L'illustration par défaut reste disponible pour les autres recettes.

#### **4.5.6. Adaptation des portions au lot 2**

- À l'ouverture de la fiche, le sélecteur reprend le nombre de portions enregistré. L'utilisateur peut choisir un entier strictement positif et revenir au nombre de portions d'origine. Une valeur invalide déclenche un message et les résultats restent affichés pour le dernier nombre valide.
- Chaque quantité est recalculée à partir de la recette enregistrée selon la formule `quantité adaptée = quantité d'origine × portions choisies ÷ portions d'origine`. Par exemple, 300 g pour 4 portions donnent 450 g pour 6 portions ou 150 g pour 2 portions. L'affichage conserve l'unité d'origine et peut montrer des fractions, y compris pour un ingrédient à la pièce.
- Les quantités affichées peuvent être arrondies. Le recalcul et la comparaison avec le stock utilisent les quantités avant arrondi d'affichage. Chaque changement repart des quantités enregistrées.
- Le total nutritionnel affiché est ajusté dans la même proportion. Les valeurs par portion et les mentions « Non disponible » sont conservées. Les règles d'arrondi de la section 4.3.2 s'appliquent à l'affichage. Les étapes et les durées restent celles de la recette enregistrée.
- Le choix est temporaire et accessible aux visiteurs pour les recettes publiques. Il ne modifie ni la recette enregistrée ni le stock. Pour un utilisateur connecté, le bilan du garde-manger sur la fiche est recalculé avec les quantités adaptées.

### **4.6. Garde-manger personnel**

Le garde-manger et la fonction « Que puis-je cuisiner ? » sont disponibles au lot 2. Chaque utilisateur connecté accède uniquement à son propre stock.

#### **4.6.1. Gestion du stock**

- L'utilisateur ajoute un ingrédient en le sélectionnant dans le catalogue CIQUAL et en renseignant une quantité décimale strictement positive et une unité autorisée. Le garde-manger affiche le nom de chaque ingrédient, sa quantité et son unité.
- Le garde-manger contient une seule entrée par ingrédient CIQUAL. Si l'ingrédient est déjà présent, l'application ouvre la modification de son stock. La quantité enregistrée représente le stock total disponible.
- L'utilisateur peut modifier une quantité ou retirer l'ingrédient de son garde-manger lorsqu'il n'en a plus. Un ingrédient désactivé dans le catalogue peut rester dans le stock existant et être pris en compte dans les comparaisons.

#### **4.6.2. Comparaison avec les recettes**

- La fonction examine les recettes publiques et les recettes privées de l'utilisateur. Par défaut, elle utilise le nombre de portions enregistré pour chaque recette. Si l'utilisateur saisit un nombre de portions dans « Que puis-je cuisiner ? », ce nombre s'applique à toutes les recettes évaluées et est repris à l'ouverture d'une fiche depuis les résultats. Effacer ce choix rétablit le nombre de portions d'origine de chaque recette.
- Le garde-manger est comparé aux besoins ajustés selon la section 4.5.6. Les suggestions et les quantités manquantes sont recalculées à chaque changement valide du nombre de portions, à partir du stock disponible. La recherche laisse les quantités du garde-manger intactes.
- Les ingrédients sont rapprochés par leur identifiant CIQUAL. Si un ingrédient figure sur plusieurs lignes d'une recette, les quantités requises sont additionnées après conversion dans une unité commune.
- Les masses sont comparées en grammes. Une unité de volume ou une quantité à la pièce peut être convertie si une équivalence est définie pour l'ingrédient concerné. Si une quantité disponible ou requise ne peut pas être convertie dans une unité commune, l'ingrédient est signalé comme « Quantité à vérifier » et la recette ne peut pas être classée comme entièrement réalisable.
- Un ingrédient absent du garde-manger a un stock nul. Quand les quantités sont comparables, la quantité manquante est la différence entre le besoin et le stock disponible si le besoin est supérieur. Un stock égal à la quantité requise suffit.

#### **4.6.3. Affichage des suggestions et des manques**

- Les recettes entièrement réalisables sont affichées en premier. Elles disposent de quantités suffisantes pour chaque ingrédient. Les recettes nécessitant un complément ou une vérification apparaissent ensuite si elles partagent au moins un ingrédient avec le garde-manger.
- Pour chaque ingrédient manquant, le résultat affiche son nom, la quantité requise, la quantité disponible et le complément nécessaire dans une unité commune. Par exemple, si une recette demande 500 g de farine et que le stock en contient 200 g, le résultat indique « 300 g manquants ». Si la farine est absente, le résultat indique « 500 g manquants ».
- Pour un ingrédient dont les quantités ne sont pas comparables, le résultat affiche les quantités avec leurs unités d'origine et la mention « Quantité à vérifier ».
- Si le garde-manger est vide, l'application invite l'utilisateur à ajouter des ingrédients. Si aucune recette ne contient un ingrédient du stock, elle indique qu'aucune suggestion ne correspond.


### **4.7. Administration**

**Lot 1.** Django Admin permet aux administrateurs autorisés de gérer les utilisateurs et leurs droits, les ingrédients et leurs données nutritionnelles, ainsi que les recettes et leur visibilité. Il permet de lancer un import CIQUAL en mode partiel ou complet et de consulter le rapport de validation et le résultat de l'import selon la section 4.2.

Un tableau de bord administratif personnalisé pourra être envisagé lors d'une évolution ultérieure.

### **4.8. Gestion des favoris**

Les favoris sont disponibles au lot 2. Ils sont associés au compte et accessibles après connexion. Chaque utilisateur peut consulter et gérer sa propre liste.

#### **4.8.1. Ajouter ou retirer un favori**

- Depuis la fiche d'une recette publique ou de l'une de ses propres recettes privées, l'utilisateur connecté peut choisir « Ajouter aux favoris ». Pour un visiteur, l'action ouvre la page de connexion.
- Une recette apparaît au plus une fois dans les favoris d'un même compte, même si l'ajout est demandé plusieurs fois. Après l'ajout, la fiche affiche l'action « Retirer des favoris ».
- L'utilisateur peut retirer la recette depuis sa fiche ou directement depuis « Mes favoris ». Après le retrait, la recette disparaît de la liste et l'action « Ajouter aux favoris » est à nouveau disponible sur la fiche.

#### **4.8.2. Affichage dans « Mes favoris »**

- L'espace « Mes favoris » affiche les recettes publiques enregistrées et les recettes privées enregistrées dont l'utilisateur est propriétaire. Chaque carte affiche le titre, la photo ou l'illustration par défaut et le temps de préparation. Elle donne accès à la fiche et à l'action de retrait.
- Les favoris sont affichés du plus récemment ajouté au plus ancien. Si aucune recette n'est visible, la page affiche « Aucun favori à afficher » et propose un lien vers le catalogue public.
- Quand la recette d'un autre utilisateur devient privée, elle est masquée dans « Mes favoris ». Elle réapparaît si elle redevient publique. Quand une recette est supprimée, les favoris associés sont supprimés conformément à la section 4.5.5.

### **4.9. Listes de courses personnelles**

Les listes de courses sont disponibles au **lot 2** après connexion. Elles sont saisies manuellement et réservées à leur propriétaire. La génération depuis les ingrédients manquants d’une recette ou du garde-manger, le partage et la collaboration sont des évolutions hors de cette première version.

#### **4.9.1. Fonctionnalités et parcours**

- Depuis « Mes listes de courses », l’utilisateur crée une liste en saisissant son nom, consulte ses listes, ouvre une liste et la renomme. Une nouvelle liste peut être vide. L’écran vide propose « Créer une liste ».
- Les listes sont présentées par date de modification décroissante, puis par identifiant pour départager les égalités, avec une pagination de 20 listes. Chaque entrée indique le nom, la date de modification et le nombre d’articles achetés sur le total.
- Dans une liste, l’utilisateur ajoute un article en saisissant un libellé, une quantité facultative et une unité facultative selon la section 4.9.2. Il peut modifier ces informations, supprimer l’article, le marquer « acheté » ou le remettre « à acheter ». Le libellé de la case à cocher reste accessible au clavier et aux lecteurs d’écran.
- Les articles restent dans leur ordre d’ajout, y compris lorsqu’ils sont cochés. Les articles achetés sont visuellement distingués sans être masqués ; leur état n’est pas indiqué uniquement par une couleur. Le compteur est recalculé après chaque opération confirmée.
- Supprimer une liste nécessite une confirmation annonçant la suppression de tous ses articles. Annuler conserve la liste. Après suppression, elle disparaît de la liste des résultats et son accès direct devient introuvable.

#### **4.9.2. Règles de gestion**

- Le nom d’une liste et le libellé d’un article sont des textes obligatoires de 1 à 120 caractères après suppression des espaces aux extrémités. Des listes ou articles de même nom sont autorisés ; leurs identifiants permettent de les modifier indépendamment.
- La quantité peut être absente. Lorsqu’elle est renseignée, elle doit être un nombre décimal fini strictement positif, inférieur ou égal à 1 000 000 et comportant au plus trois décimales. L’unité est facultative avec une quantité ; elle est interdite sans quantité. Les unités proposées sont `g`, `kg`, `ml`, `l`, `pièce`, `paquet`, `boîte` et `bouteille`. Il s’agit d’indications de courses, sans conversion automatique ni calcul nutritionnel.
- Une liste contient au maximum **200 articles**, achetés ou non. Ajouter un 201e article est refusé sans modifier la liste. Une liste dont tous les articles sont supprimés reste disponible et vide.
- Chaque liste et chaque article possèdent un identifiant généré par le serveur. Le propriétaire est déterminé à partir de la session Django ; il ne peut pas être choisi ou modifié par une requête cliente. L’état `achete` est un booléen, initialement faux. Cocher ou décocher transmet l’état souhaité, et non une instruction d’inversion.
- Une opération ne peut viser qu’un article appartenant à la liste demandée et qu’une liste appartenant au compte authentifié. Un article ou une liste inaccessible ou inexistant produit un refus 404. L’absence de session produit 401 ; une saisie invalide produit 400 et conserve les données déjà enregistrées.
- Les listes sont privées, y compris vis-à-vis des autres administrateurs dans les parcours applicatifs. Les opérations d’écriture sont protégées par CSRF. Les textes sont affichés comme du texte brut selon la section 10.2.
- Les articles ne sont pas liés au catalogue CIQUAL : un article peut désigner du pain ou un produit non alimentaire. Ajouter, cocher, modifier ou supprimer un article ne modifie ni le garde-manger, ni les recettes, ni les ingrédients. Les noms et quantités ne sont pas fusionnés automatiquement.

#### **4.9.3. Conflits, indisponibilité et suppression du compte**

Chaque liste porte une révision. Une modification ou une suppression doit correspondre à la révision lue par le client ; une révision absente ou de type invalide produit 400. Une mise à jour acceptée incrémente cette révision et actualise la date de modification côté serveur, y compris pour une opération sur un article. Si deux onglets utilisent la même révision, la première écriture réussit et la seconde reçoit **409**, sans écraser le résultat enregistré. L’interface conserve la saisie locale, signale le conflit et propose de recharger les données avant de soumettre à nouveau.

Une indisponibilité de MongoDB produit **503** sur les opérations de courses ; l’interface annonce le problème et conserve les saisies non confirmées. Un délai d’attente après envoi peut laisser le résultat de l’écriture indéterminé : l’application ne présente pas la sauvegarde comme acquise et invite à recharger avant de réessayer. Les fonctionnalités SQL indépendantes restent accessibles. Les données ne sont pas recopiées dans SQLite comme solution de repli.

La suppression d’un compte n’est pas une transaction commune aux deux bases. Au lot 2, une demande confirmée est d’abord enregistrée durablement côté SQL et le compte passe en suppression en cours : ses sessions sont invalidées, sa connexion et les nouvelles écritures sont interdites, et ses contenus privés comme publics deviennent inaccessibles. Les opérations déjà engagées sont coordonnées avec cette transition pour qu’aucune nouvelle liste ne puisse apparaître après la purge. Le service supprime ensuite toutes ses listes MongoDB, puis finalise les suppressions SQL et médias prévues en section 4.1.3.

En cas d’échec d’une étape, la demande reste enregistrée et une commande de reprise documentée permet de poursuivre les étapes restantes de manière idempotente. Le message utilisateur indique que la suppression est en cours ; aucun succès définitif n’est annoncé avant la fin des opérations. L’exploitation suit les demandes en échec sans exposer le contenu des listes. La suppression d’un compte ne supprime jamais les listes d’un autre compte.

## **5. Arborescence du site**

- **Accueil**
    
- **Recettes**
    
    Catalogue et recherche
    
    Détail d'une recette
    
    Créer / modifier une recette
    
    Mes recettes

    Mes favoris
    
- **Ingrédients**
    
    Catalogue CIQUAL
    
    Fiche nutritionnelle
    
- **Garde-manger**
    
    Mes ingrédients
    
    Que puis-je cuisiner ?
    
- **Compte utilisateur**

- **Listes de courses** — lot 2

    Mes listes de courses

    Créer / renommer une liste

    Articles, quantités et état acheté
    
- **Administration**

## **6. Architecture technique**

### **6.1. Technologies retenues**

| Composant                | Technologie                          |
| ------------------------ | ------------------------------------ |
| Langage backend          | Python 3.12 ou supérieur             |
| Framework                | Django 6                             |
| Interface utilisateur    | Angular, TypeScript, HTML et CSS |
| Framework CSS            | Bootstrap 5 intégré au projet Angular |
| Navigation               | Angular Router |
| API                      | API REST JSON sous Django. Django REST Framework pourra être retenu pour standardiser la validation, les permissions et la pagination. |
| Base de données initiale | SQLite                               |
| Base documentaire — lot 2 | MongoDB pour les listes de courses ; accès côté serveur Django via PyMongo. Versions compatibles fixées dans le projet. |
| Authentification         | Sessions Django par cookie et protection CSRF |
| Administration           | Django Admin |
| Construction du front    | Angular CLI, Node.js et npm. Les versions compatibles sont fixées dans le projet et les dépendances sont verrouillées. |
| Conteneurisation         | Docker et Docker Compose             |
| Import Excel             | pandas et xlrd                       |
| Gestion des versions     | Git                                  |
| Intégration et livraison continues | GitHub Actions, avec contrôles obligatoires, publication des images dans GitHub Container Registry et déploiement de démonstration déclenché manuellement selon la section 8.4. |
| Tests                    | Django TestCase pour le backend et l'API, tests de composants Angular et tests de bout en bout sur les parcours critiques |
| Maquettes                | Figma                                |

Pour une mise en production à plus grande échelle, une migration vers PostgreSQL pourra être étudiée.

### **6.2. Architecture applicative**

L'interface utilisateur du lot 1 est une application Angular à page unique, rendue dans le navigateur. Angular gère la navigation, les formulaires et l'affichage des résultats et des erreurs. Il communique avec l'API Django sous `/api/`, sur la même origine que l'interface.

Django valide les données côté serveur, applique les droits d'accès, exécute les règles métier et accède à la base de données. Le calcul nutritionnel, le filtrage et la pagination des résultats ainsi que l'import CIQUAL sont traités côté serveur. Django Admin est accessible sous `/admin/`.

Le contrat de l'API décrit les routes, les formats des requêtes et des réponses, les erreurs de validation, les droits d'accès et la pagination. Le schéma des couches distingue Angular, l'API Django, les services métier, la base de données et le stockage des photos.

Au lot 2, Angular accède aux listes de courses exclusivement par l’API Django. Un composant d’accès aux données dédié utilise PyMongo pour les créations, lectures, modifications d’articles imbriqués et suppressions dans MongoDB. Les comptes, sessions, recettes, ingrédients, favoris et stocks restent relationnels. Django Admin ne devient pas une interface de consultation des listes personnelles. MongoDB n’est jamais accessible directement depuis le navigateur. [Pilote Python PyMongo](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/)

**Base de données**

SQLite / PostgreSQL

MongoDB au lot 2, uniquement pour les documents de listes de courses.

**Stockage média**

Photos et fichiers

**CIQUAL**

Importation XLS

**Services externes**

Service d'envoi des e-mails de confirmation et de réinitialisation au lot 1.

Les imports CIQUAL volumineux pourront être exécutés en arrière-plan à l'aide d'une file de tâches, par exemple Celery et Redis.

### **6.3. Modèle de données prévisionnel**

Les principales entités sont :

|Entité|Rôle|
|---|---|
|User|Compte utilisateur|
|Ingredient|Référentiel des aliments|
|Recipe|Informations générales d'une recette|
|RecipeIngredient|Association entre recette et ingrédient, avec quantité et unité|
|RecipeStep|Étapes ordonnées de préparation|
|Favorite|Association entre utilisateur et recette favorite|
|PantryItem|Ingrédient disponible dans le garde-manger|

Les entités du socle seront implémentées en priorité. Les autres seront introduites progressivement, selon les lots retenus.

#### **6.3.1. Documents MongoDB des listes de courses**

Une collection `listes_courses` contient un document par liste ; ses articles sont des sous-documents imbriqués. Le tableau borné à 200 articles permet de conserver ensemble les informations consultées et modifiées dans ce parcours.

| Champ | Contenu et contrainte |
| --- | --- |
| `_id` | Identifiant unique de la liste, généré côté serveur. |
| `utilisateur_id` | Identifiant du compte SQL propriétaire, de type fixé et validé ; ce lien applicatif n’est pas une clé étrangère entre bases. |
| `nom` | Texte conforme à la section 4.9.2. |
| `cree_le`, `modifie_le` | Dates UTC définies par le serveur. La date de création est conservée. |
| `revision` | Entier positif, initialement 1, incrémenté lors de chaque modification acceptée. |
| `articles` | Tableau de 0 à 200 objets, dans l’ordre d’ajout. |
| `articles[].id` | Identifiant serveur unique dans la liste. |
| `articles[].libelle` | Texte conforme à la section 4.9.2. |
| `articles[].quantite`, `articles[].unite` | Facultatifs ; quantité stockée en décimal exact lorsqu’elle existe, unité contrôlée. La représentation décimale dans le JSON de l’API est documentée dans son contrat. |
| `articles[].achete` | Booléen obligatoire, faux à l’ajout. |

La validation Django contrôle les champs, types, bornes et règles croisées. Une validation de collection MongoDB impose également la structure et les types autorisés, avec rejet des documents invalides. Les scripts versionnés installent cette validation et un index composé sur `utilisateur_id`, `modifie_le` décroissant et `_id` pour la consultation paginée. [Validation de schéma MongoDB](https://www.mongodb.com/docs/manual/core/schema-validation/)

Les filtres de lecture et d’écriture incluent toujours le propriétaire issu de la session. Pour une mutation, ils incluent aussi la liste et sa révision attendue ; les opérations sur les articles et l’incrément de révision sont exécutés dans la même écriture atomique du document. L’application distingue le conflit sur une liste autorisée (409) de l’accès interdit ou inexistant (404). Les requêtes MongoDB sont construites par le serveur, jamais à partir d’un filtre ou d’opérateurs reçus du client. [Atomicité et contrôle des mises à jour concurrentes](https://www.mongodb.com/docs/manual/core/write-operations-atomicity/)

## **7. Identité graphique et ergonomie**

L'identité visuelle doit évoquer une cuisine naturelle, accessible et contemporaine, inspirée des légumes frais et des couleurs méditerranéennes.

Vert botanique  \#476B2D

Vert feuille \#88A83F

Rouge tomate \#D74732

Orange carotte \#E78B35

Jaune doré \#E9BE43

Aubergine \#493446

Crème \#F7F1DE

Olive foncé \#283324

La typographie envisagée associe **Fraunces** pour les titres et **DM Sans** pour les textes d'interface.

Les principes ergonomiques sont les suivants : 
- interface responsive
- navigation claire
- photographies culinaires mises en valeur
- formulaires accessibles,
- hiérarchie visuelle cohérente 
- Respect des critères d'accessibilité détaillés en section 9.2.

Les maquettes seront réalisées sous Figma, et déclinaisons desktop/mobile.

## 8. Hébergement et déploiement

### 8.1. Stratégie d'hébergement

Dans un premier temps, l'application Cooking Assistant sera hébergée sur un **serveur privé**, afin de disposer d'un environnement de déploiement maîtrisé et de limiter les coûts d'exploitation.

À moyen ou long terme, une migration vers une infrastructure cloud, notamment **Amazon Web Services (AWS)** avec une instance **EC2**, pourra être envisagée afin d'améliorer les capacités d'hébergement, la disponibilité et l'évolutivité de l'application.

Cette migration dépendra notamment de l'augmentation du nombre d'utilisateurs, du volume de données et des besoins en ressources matérielles.


### 8.2. Environnement technique

L'application sera déployée  sur un serveur Linux Ubuntu Server.

L'environnement d'hébergement comprendra :

- **Docker et Docker Compose** pour la conteneurisation et l'orchestration des services.    
- **Gunicorn** comme serveur d'application WSGI pour Django.    
- **Caddy** pour servir les fichiers compilés d'Angular et acheminer les requêtes vers Django sous `/api/` et `/admin/`, sur la même origine. Pour une route de l'interface ouverte directement ou rechargée, Caddy sert `index.html`. Les routes API et d'administration, les fichiers statiques et les médias sont exclus de ce mécanisme. Les demandes de photos privées passent par le contrôle d'accès Django.
- **SQLite** pour la phase initiale, avec une migration possible vers PostgreSQL pour un usage multiutilisateur plus important.    
- Au lot 2, **MongoDB** avec volume persistant, authentification et version d’image fixée, sur le réseau interne Docker. Le compte applicatif est limité aux opérations nécessaires sur les listes ; aucun port MongoDB n’est exposé publiquement. Les secrets de connexion sont fournis à Django par l’environnement.
- Un espace de stockage persistant pour les fichiers médias, notamment les photographies des recettes et des ingrédients.    

La configuration des différents services devra permettre leur mise à jour et leur redémarrage indépendamment lorsque cela est possible.

### 8.3. Sécurité

L'hébergement devra respecter les bonnes pratiques de sécurité :

- Mise en place d'un certificat TLS pour sécuriser les communications HTTPS.    
- Configuration du pare-feu afin de limiter les ports accessibles.    
- Accès administratif au serveur par SSH avec authentification par clé.    
- Stockage des informations sensibles (clés d'API, mots de passe, secrets Django) dans des variables d'environnement ou un gestionnaire de secrets.    
- Désactivation du mode DEBUG de Django en production.    
- Mise à jour régulière du système d'exploitation et des dépendances.    
- Restriction des accès à la base de données et aux services internes.    
- Sauvegardes régulières de la base de données et des fichiers médias.
### 8.4. Déploiement et maintenance

Le code source sera versionné avec Git.

Le déploiement de l'application reposera sur des conteneurs Docker afin de garantir la reproductibilité de l'environnement entre le développement et la production.

Une procédure de déploiement documentée devra permettre :

1. La récupération de la version souhaitée du code source.    
2. La construction de la version de production Angular et son intégration aux fichiers servis par Caddy lors de la construction des images Docker, ou la récupération des images déjà construites.
3. La configuration des variables d'environnement.    
4. L'exécution des migrations de la base de données.    
5. La collecte des fichiers statiques de Django Admin avec `collectstatic`.
6. Le démarrage ou la mise à jour des services.    
7. La vérification du fonctionnement de l'interface Angular, de l'API et de Django Admin, y compris l'ouverture directe d'une route Angular.

#### **8.4.1. Périmètre livré et déclenchement**

La chaîne d’intégration et de livraison continues repose sur **GitHub Actions** et fait partie des livrables obligatoires du lot 1. Les workflows, configurations de contrôle et scripts sont versionnés dans le dépôt. QUA-01 met en place les premiers contrôles au jalon J2 ; ils sont enrichis avec les fonctionnalités. TST-01 et OPS-01 vérifient la chaîne complète avant l’acceptation du lot 1 au jalon J4. Les tests du lot 2 sont ajoutés pour J5.

- Chaque ouverture, réouverture ou mise à jour d’une pull request vers la branche de référence déclenche les contrôles de la section 8.4.2. Le nom effectif de cette branche est documenté lors de la configuration du dépôt.
- Chaque modification intégrée à cette branche déclenche à nouveau la chaîne sur le commit intégré. Seule une exécution réussie sur cette branche autorise la publication des images livrables.
- Une pull request exécute les contrôles et les constructions sans publier d’image livrable ni accéder aux secrets de déploiement.
- Le déploiement en démonstration est lancé manuellement par Rémi depuis GitHub Actions, en sélectionnant une version publiée et validée. Les étapes de mise à jour sont ensuite automatisées ; aucune mise en production n’est déclenchée à chaque commit.

Les versions de Python, Node.js et des outils sont fixées dans le projet. La CI installe les dépendances verrouillées, notamment avec `npm ci` pour Angular. Elle utilise une base SQLite et des médias temporaires, des données de test reproductibles et un service d’e-mails de test, sans données personnelles réelles ni accès à la base de démonstration ou de production.

Pour le lot 2, la CI démarre aussi un véritable service MongoDB isolé, avec la version retenue, la validation et les index installés par les scripts du projet. Elle exécute les tests d’intégration PyMongo, les tests négatifs NoSQL, les conflits de révision et les parcours E2E des listes. Ces suites deviennent obligatoires dans `ci-validation` pour J5 ; une simulation de collection ne suffit pas à valider l’intégration. Les deux images applicatives restent Django/Gunicorn et Caddy/Angular ; MongoDB utilise une image de service versionnée et fait partie de la configuration de déploiement du lot 2.

#### **8.4.2. Contrôles obligatoires du pipeline**

| Contrôle | Travail exécuté | Condition de réussite |
| --- | --- | --- |
| Qualité Python | Analyse statique et vérification du formatage avec Ruff ; contrôles de configuration Django et vérification de l’absence de modifications de modèles sans migration versionnée. | Aucune erreur des règles retenues ; formatage conforme ; aucune migration manquante. Les configurations des outils sont versionnées. |
| Qualité frontend | Analyse TypeScript et des templates Angular avec ESLint ; vérification du formatage avec Prettier. | Aucune erreur ni avertissement ESLint ; formatage conforme. Les commandes vérifient les fichiers sans les corriger automatiquement dans la CI. |
| Tests backend et API | Tests Django des calculs nutritionnels, arrondis, valeurs manquantes, imports CIQUAL, transactions, authentification, autorisations et opérations sur les recettes. Vérifier aussi les refus d’accès et la protection CSRF avec des tests adaptés. Exécuter les migrations sur une base vierge. | Tous les tests prévus pour le lot sont découverts, exécutés et réussis ; aucune migration en échec. Un rapport de résultats et de couverture du code applicatif Python est produit. |
| Tests frontend | Tests automatisés des composants et services Angular : formulaires, validations, erreurs de l’API, états de chargement, listes vides, navigation et affichage des données. Exécution non interactive, sans mode de surveillance. | Tous les tests prévus sont exécutés et réussis ; rapports de résultats et de couverture du code applicatif frontend produits. |
| Construction Angular | Compilation avec la configuration de production, vérification des types et templates, puis production des fichiers statiques optimisés. | Compilation réussie et sortie exploitable par Caddy. Le serveur de développement Angular n’est pas utilisé pour la livraison. |
| Construction Docker | Construction de l’image Django/Gunicorn et de l’image Caddy contenant les fichiers Angular compilés ; validation de la configuration Docker Compose de test. | Les deux images sont construites et les services démarrent ensemble avec les migrations et les fichiers statiques de Django Admin. |
| Tests de bout en bout | Exécution avec Playwright contre l’application servie par les images construites : inscription et confirmation via le service d’e-mails de test, connexion, création d’une recette, calcul nutritionnel, recherche publique, changement de visibilité et refus d’accès à une recette ou photo privée. Vérifier aussi l’ouverture directe et le rechargement d’une route Angular. | Tous les parcours critiques automatisés passent sur la pile intégrée Angular/API/Caddy. Les traces d’échec permettent de diagnostiquer le parcours concerné. |

Les rapports de couverture servent à identifier les parties non testées ; ils ne remplacent pas les scénarios d’acceptation. Une suite vide, un scénario critique désactivé ou un rapport obligatoire absent ne permet pas de valider la chaîne. La matrice exigences/tests précise ce qui est automatisé et ce qui relève de la recette manuelle. Les audits et contrôles manuels des sections 9.1 à 9.3 restent requis pour accepter le lot.

#### **8.4.3. Construction et publication des images**

Les images sont construites à partir du même commit et testées ensemble avant publication. L’image Caddy embarque la sortie de la construction Angular de production validée par le pipeline. L’image Django contient l’application et ses dépendances ; les données SQLite et les médias restent dans des volumes persistants, hors des images. Aucun secret d’exploitation n’est intégré aux images ni aux fichiers frontend.

Après réussite de tous les contrôles, les images de la branche de référence sont publiées dans **GitHub Container Registry**. Chaque version est identifiée par le SHA du commit et par les empreintes des deux images, appelées « digests ». Le manifeste de livraison conserve cette correspondance et le lien vers l’exécution GitHub Actions. Le déploiement utilise ces digests, sans reconstruire les images sur le serveur ni dépendre d’une étiquette mutable telle que `latest`.

La version actuellement déployée et la version précédente utilisable pour un retour arrière sont conservées dans le registre. Leur suppression est exclue du nettoyage courant des anciennes images.

#### **8.4.4. Rapports et traçabilité**

Chaque exécution conserve les résultats des contrôles qualité, les résultats des tests backend/frontend dans un format exploitable automatiquement, les rapports de couverture, le rapport Playwright et les journaux de construction. Les captures et traces Playwright sont conservées pour les scénarios en échec. Chaque ensemble est associé au commit, à l’identifiant d’exécution et aux versions des outils.

Les rapports sont déposés comme artefacts GitHub Actions et conservés pendant **30 jours**, avec une configuration du dépôt permettant cette durée. Le dépôt des diagnostics est tenté même lorsqu’un test ou une construction échoue ; cet échec reste visible dans le statut final. Un rapport non produit à cause d’une erreur est signalé comme absent, et non interprété comme un succès. L’absence d’un rapport obligatoire bloque la validation de la chaîne.

Pour chaque livraison acceptée, les rapports de recette et le manifeste des images sont également joints à la version de livraison et référencés dans les cartes Trello concernées. Ces preuves sont conservées au minimum jusqu’à la fin de l’évaluation CDA, indépendamment de l’expiration des artefacts temporaires. Les journaux et rapports ne doivent contenir ni secret ni donnée personnelle réelle.

Référence technique : [artefacts et durée de conservation dans GitHub Actions](https://docs.github.com/en/actions/tutorials/store-and-share-data).

#### **8.4.5. Blocage et déploiement contrôlé**

La branche de référence est protégée : les modifications passent par une pull request et un contrôle final obligatoire, nommé `ci-validation`, doit réussir sur la révision à intégrer. Les règles s’appliquent également au responsable du dépôt, sans contournement pour livrer une version en échec. Le contrôle final vérifie explicitement la réussite de tous les contrôles obligatoires et la présence des rapports attendus. Un contrôle obligatoire ignoré, annulé, expiré ou en échec ne vaut pas réussite. Les commandes obligatoires ne doivent pas masquer leur code d’erreur et ne sont pas configurées pour tolérer un échec.

Un échec bloque la fusion, la publication des images livrables et leur déploiement. Les étapes de collecte des diagnostics et de nettoyage de l’environnement de test restent exécutables. Après correction, une nouvelle exécution complète doit réussir ; le succès d’un ancien commit ne valide pas la nouvelle version. Les tests ne sont pas désactivés pour faire passer le pipeline.

Le workflow de déploiement vérifie que la version sélectionnée provient d’un commit de la branche de référence dont la CI a réussi, puis récupère les deux images par digest. Il sauvegarde les données avant les migrations, applique la procédure de la section 8.4 et vérifie l’accès à l’interface, à l’API et à Django Admin ainsi que le chargement direct d’une route Angular. Les déploiements sont sérialisés pour éviter deux mises à jour simultanées. Les secrets nécessaires sont réservés à l’environnement de déploiement.

Une erreur de migration ou de vérification après déploiement marque la livraison en échec et déclenche l’application de la procédure de retour arrière documentée. Celle-ci tient compte de la compatibilité des migrations : un simple retour à une ancienne image ne suffit pas si le schéma est devenu incompatible. Le résultat, la version réellement en service et, le cas échéant, la restauration réalisée sont consignés avant de considérer l’incident comme résolu.

Référence technique : [protection des branches et contrôles obligatoires](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).

### 8.5. Sauvegarde et restauration

Une stratégie de sauvegarde sera mise en place afin de prévenir les pertes de données.

Elle devra couvrir :

- La base de données.    
- Les images et fichiers téléversés.    
- Les fichiers de configuration nécessaires à la restauration, à l'exclusion des secrets non chiffrés.  

Les sauvegardes devront être conservées sur un support distinct du serveur principal.
Une procédure de restauration sera documentée et testée périodiquement.

Au lot 2, la sauvegarde couvre également les documents MongoDB, les index, les règles de validation et les demandes SQL de suppression de compte en cours. Pour obtenir un ensemble cohérent, une sauvegarde coordonnée met temporairement les écritures en maintenance et attend la fin des opérations engagées avant de sauvegarder les deux bases. Le jeu de sauvegarde identifie la version applicative et les sauvegardes SQL/MongoDB associées. La restauration est testée en environnement isolé, avec vérification des propriétaires, articles et états cochés. Avant toute réouverture, les suppressions de comptes intervenues depuis la sauvegarde sont réappliquées à partir du registre de suppression conservé séparément ; une restauration ne doit pas réexposer leurs listes.

### 8.6. Évolutivité et migration vers AWS

L'architecture devra faciliter une éventuelle migration vers AWS.

Cette évolution pourra comprendre :

- **Amazon EC2** pour l'hébergement de l'application Django conteneurisée.    
- **Amazon RDS** pour l'hébergement d'une base PostgreSQL managée.
- **Amazon S3** pour le stockage des images et fichiers médias.    
- **Amazon CloudWatch** pour la centralisation des journaux et la supervision.    

La migration devra être réalisable avec un minimum de modifications du code applicatif, notamment grâce à la conteneurisation et à la séparation entre configuration, données et logique métier.
### 8.7. Supervision et disponibilité

Des mécanismes de supervision comme le logiciel Grafana devront permettre de vérifier le bon fonctionnement de l'application.

Les principaux éléments surveillés seront :

- La disponibilité du site.    
- L'utilisation du processeur et de la mémoire.    
- L'espace disque disponible.    
- Les erreurs applicatives Django.    
- L'état des conteneurs Docker.    
- Le bon déroulement des sauvegardes.    

En cas d'incident, les journaux techniques devront permettre d'identifier la cause du dysfonctionnement et de faciliter sa résolution.


## **9. Exigences non fonctionnelles**

### **9.1. Performance**

- Mesurer l'accueil, les résultats d'une recherche avec filtres, la fiche d'une recette publique avec photo et le formulaire de modification d'une recette. Utiliser une instance de recette sous Docker avec la version de production d'Angular et l'API Django configurée pour la production, hors trafic de test concurrent, et un jeu de données fixe comprenant au moins 1 000 recettes, le catalogue CIQUAL importé et des photos représentatives.
- Exécuter cinq audits Lighthouse par page en mode navigation avec le profil mobile simulé, sur la même machine, avec les mêmes versions de Chrome et Lighthouse et sans extension. Vider le cache du navigateur avant chaque mesure et conserver la session nécessaire à l'accès au formulaire. Consigner les versions, les paramètres de simulation, les URL et le jeu de données utilisés.
- Sur chaque page, la médiane des cinq mesures doit satisfaire chacun des seuils suivants. Score de performance Lighthouse d'au moins 90 sur 100, LCP (affichage du plus grand élément visible) de 2,5 s maximum, CLS (décalages de mise en page) de 0,10 maximum et TBT (temps de blocage total) de 200 ms maximum. [Indicateurs et score Lighthouse](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring)

### **9.2. Accessibilité**

- Les pages et parcours utilisateur du lot 1 respectent les critères applicables de niveau A et AA des [WCAG 2.2](https://www.w3.org/TR/WCAG22/). La recette couvre l'inscription, la connexion, la réinitialisation du mot de passe, la recherche, la fiche recette ainsi que la création, la modification et la suppression d'une recette. Elle inclut les états d'erreur des formulaires et les confirmations.
- Vérifier un contraste d'au moins 4,5:1 pour le texte courant et 3:1 pour le grand texte, ainsi qu'un contraste d'au moins 3:1 pour les éléments visuels nécessaires à l'identification des commandes et de leurs états, lorsque ces critères s'appliquent. Les cibles interactives respectent le minimum de 24 × 24 pixels CSS ou les conditions d'espacement et exceptions prévues par les WCAG 2.2.
- Réaliser un audit automatisé avec axe-core sur chaque page testée, puis vérifier manuellement les parcours au clavier seul et avec NVDA sur Firefox et VoiceOver sur Safari iOS. Vérifier que le focus est visible, suit un ordre logique et ne reste pas bloqué, et que les libellés, erreurs et confirmations sont annoncés. Vérifier aussi qu'un agrandissement du texte à 200 % ne masque ni contenu ni commande.
- La recette est validée si aucun écart aux critères A et AA applicables n'est relevé lors des contrôles automatisés et manuels. Le rapport indique les pages, les états et les versions des outils testés.

### **9.3. Compatibilité mobile et tailles d'écran**

- Vérifier les mises en page à 320, 360, 390, 768, 1 440 et 3 840 pixels CSS de large, à l'aide d'une fenêtre redimensionnée ou de l'émulation. À chaque largeur, les pages doivent rester utilisables sans défilement horizontal de la page, texte tronqué ni chevauchement bloquant une action.
- Sur au moins un smartphone Android avec Chrome et un iPhone avec Safari, tester en portrait et en paysage avec les versions stables disponibles au moment de la recette. Consigner les modèles et les versions du système et du navigateur.
- Sur chaque appareil, vérifier au toucher la navigation, la connexion, l'application des filtres, la consultation d'une fiche et la création ou la modification d'une recette avec photo. Vérifier que les champs, erreurs et actions de validation restent accessibles lorsque le clavier virtuel est ouvert. Tous les parcours testés doivent pouvoir être terminés sur les deux appareils.

### **9.4. Autres exigences**

- Protection CSRF, validation serveur et contrôle des autorisations
- Transactions atomiques pour les imports CIQUAL
- Gestion des erreurs et messages explicites
- Séparation entre vues, modèles et services métier
- Tests automatisés des règles métier essentielles
- Protection des données personnelles et contrôle de visibilité

## **10. Sécurité et conformité**

L'application devra appliquer les principes suivants :

- Stockage sécurisé des mots de passe via Django.    
- Django contrôle les droits sur les ressources de l'API, y compris l'accès direct aux fiches et aux photos privées.
- L'authentification utilise une session Django par cookie. Django vérifie la protection CSRF pour les requêtes qui modifient des données, y compris la connexion. Django fournit le cookie CSRF et le client HTTP Angular transmet son jeton dans l'en-tête attendu par Django.
- Protection contre les injections.
- Validation systématique des données reçues.    
- Vérification des fichiers téléversés (taille, type, contenu) selon la section 10.2.
- Protection des secrets applicatifs et des identifiants du service d'envoi d'e-mails dans des variables d'environnement.
- Respect des droits d'utilisation des contenus publiés par les utilisateurs, notamment des photographies téléversées.
- Gestion des données personnelles conformément aux obligations applicables du RGPD.    
- Sauvegarde et restauration de la base de données.    

### **10.1. Matrice des droits**

Les droits sont vérifiés côté serveur pour chaque opération et chaque ressource, y compris lors d’un appel direct à l’API ou d’une demande de photo. Les contrôles de l’interface facilitent l’utilisation mais ne constituent pas une autorisation. Toute opération non autorisée explicitement est refusée.

Dans la matrice, la recette et les données personnelles considérées appartiennent au compte **A**. **B** est un autre utilisateur confirmé. Le **personnel sans permission** est un compte disposant de l’accès technique au site d’administration, mais sans permission sur la ressource testée. L’**administrateur autorisé** possède les permissions nécessaires à l’opération concernée ; un simple rôle affiché ou l’accès à `/admin/` ne donne pas tous les droits. Les comptes non confirmés ne disposent pas de session applicative active et conservent uniquement les accès publics jusqu’à confirmation.

| Opération | Visiteur | Propriétaire A | Autre compte B | Personnel sans permission sur la ressource | Administrateur autorisé |
| --- | --- | --- | --- | --- | --- |
| Consulter le catalogue actif et rechercher les recettes publiques | Oui | Oui | Oui | Oui | Oui |
| Consulter une recette publique de A et sa photo | Oui | Oui | Oui | Oui | Oui |
| Consulter une recette privée de A et sa photo | Non | Oui | Non | Non | Oui, avec permission de consultation |
| Créer une recette pour son propre compte | Non | Oui | Oui | Oui, comme utilisateur | Oui, comme utilisateur |
| Modifier ou supprimer une recette de A, changer sa visibilité ou sa photo | Non | Oui | Non | Non | Oui, avec permission correspondant à l’action |
| Choisir ou changer le propriétaire via le formulaire ou l’API utilisateur | Non | Non | Non | Non | Non ; propriété attribuée par le système à la création |
| Lire ou modifier le profil de A via son espace personnel | Non | Oui | Non | Non | Non ; gestion administrative distincte ci-dessous |
| Gérer les comptes et leurs droits dans Django Admin | Non | Non | Non | Non | Oui, avec permissions de gestion des utilisateurs et des droits |
| Modifier le catalogue d’ingrédients dans Django Admin | Non | Non | Non | Non | Oui, avec permission correspondant à l’action |
| Lancer un import CIQUAL partiel ou complet | Non | Non | Non | Non | Oui, avec permission d’import CIQUAL |
| Consulter les rapports d’import CIQUAL | Non | Non | Non | Non | Oui, avec permission de consultation des rapports |
| Lire ou gérer les favoris de A — lot 2 | Non | Oui | Non | Non | Non ; accès réservé au titulaire |
| Lire ou gérer le garde-manger de A — lot 2 | Non | Oui | Non | Non | Non ; accès réservé au titulaire |
| Lire, créer pour A, renommer ou supprimer une liste de courses de A et gérer ses articles — lot 2 | Non | Oui | Non | Non | Non ; accès réservé au titulaire |

Les droits de propriétaire et d’administration se cumulent lorsqu’un même compte remplit les deux conditions. Les permissions d’administration sont attribuées explicitement et testées séparément, notamment l’import et la consultation des rapports. Les parcours utilisateur ne permettent pas de modifier son rôle, ses permissions ou ses attributs d’administration. Les listes publiques ne contiennent jamais de recette privée, même lorsqu’un administrateur consulte le catalogue public ; la consultation administrative utilise son parcours dédié.

Référence de conception : [contrôle des autorisations OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

### **10.2. Refus et validation des entrées**

Le contrat de l’API distingue les erreurs suivantes :

- **401** lorsqu’une opération exige une session et que celle-ci est absente ou expirée. Pour les ressources privées, la règle de non-divulgation ci-dessous s’applique.
- **403** lorsqu’un compte authentifié tente une action interdite sur une ressource qu’il peut consulter, ou lorsqu’une vérification CSRF échoue.
- **404** lorsqu’une recette privée ou sa photo n’est pas accessible au demandeur, qu’elle existe ou non. Aucun titre, propriétaire, chemin de fichier ou contenu privé n’est renvoyé. Le même principe s’applique à l’accès aux favoris et au stock d’un autre compte.
- **400** pour une saisie ou un contenu de fichier invalide ; **413** pour un fichier dépassant la taille autorisée. Les réponses de l’API indiquent une erreur exploitable par Angular, sans trace technique ni secret.
- Au lot 2, les listes de courses appliquent 401 sans session, 404 pour une liste ou un article inaccessible, 400 pour un type, un champ ou une valeur invalide, 409 pour une révision dépassée et 503 en cas d’indisponibilité MongoDB. La protection CSRF reste obligatoire sur les écritures. Les opérateurs ou objets MongoDB fournis à la place de valeurs scalaires sont refusés ; les listes d’autrui restent invisibles aux administrateurs dans les parcours applicatifs.

Ces codes concernent l’API et les accès médias. Django Admin peut rediriger un visiteur ou un compte non admis vers sa connexion. Un compte admis dans l’administration mais dépourvu de la permission nécessaire reçoit un refus 403 sur la vue protégée. Dans tous les cas, une redirection vers une page de connexion ne doit pas être interprétée par les tests comme une opération réussie.

Les requêtes POST, PUT, PATCH et DELETE protégées utilisent une session, lorsque requise, et un jeton CSRF valide ; la connexion est également protégée. Un jeton absent ou invalide entraîne un refus avant toute modification métier. Pour tester une autre règle de sécurité, la requête possède un jeton valide afin que le test ne réussisse pas uniquement à cause d’un rejet CSRF.

Les textes des recettes, étapes, noms d’affichage et recherches sont traités comme du texte brut. Une séquence ressemblant à du HTML ou du JavaScript ne doit jamais être exécutée, y compris après enregistrement, lors d’une recherche ou dans l’administration. L’affichage l’échappe ; aucun contenu utilisateur n’est rendu comme du HTML de confiance. Les requêtes de données utilisent l’ORM ou des paramètres liés, sans concaténation des valeurs reçues dans du SQL. Les champs réservés au serveur, dont le propriétaire, le rôle et les permissions, sont exclus des champs modifiables ; leur transmission dans une requête utilisateur de création ou de modification est rejetée avec une erreur 400.

Pour les fichiers, les règles suivantes s’appliquent au formulaire, à l’API et à l’administration :

- **Photos** : JPEG, PNG ou WebP uniquement ; taille maximale de **5 Mio** par fichier, soit 5 242 880 octets. Le serveur vérifie le format réel et le décodage de l’image ; extension et type déclaré doivent correspondre au format accepté. Les fichiers SVG, HTML, exécutables, vides, corrompus ou déguisés sont refusés. Une image décodée est limitée à **25 millions de pixels** et réencodée dans un format autorisé avant stockage.
- **Import CIQUAL** : classeur `.xls` de **20 Mio** maximum, soit 20 971 520 octets, lisible par le traitement et conforme à la section 4.2. Les limites de taille s’ajoutent aux validations du classeur, de ses colonnes et de ses lignes. Aucun contenu actif du classeur n’est exécuté.
- Les noms de stockage sont générés par le serveur. Le nom fourni par l’utilisateur ne peut choisir un chemin ni écraser un fichier existant. Les contrôles de taille applicatifs sont complétés par une limite de requête au niveau de Caddy, compatible avec les fichiers autorisés et l’enveloppe du formulaire.
- Une photo privée est délivrée après autorisation Django ; aucun chemin public alternatif dans Caddy ne doit contourner ce contrôle. Un rejet de fichier laisse les données et l’ancienne photo inchangées et supprime les fichiers temporaires associés. Le rapport d’échec d’un import CIQUAL peut être conservé, mais le catalogue reste intact.

Références techniques : [protection CSRF Django](https://docs.djangoproject.com/en/6.0/ref/csrf/) et [validation des fichiers téléversés OWASP](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).

### **10.3. Tests négatifs de sécurité**

La carte SEC-01 porte ces vérifications et TST-01 les relie à la matrice de traçabilité. Elles s’exécutent avec JDD-CPT, JDD-REC et JDD-CIQ, puis JDD-LOT2 pour le lot 2. Chaque cas vérifie le code ou le comportement de refus, la réponse, l’état de la base et les fichiers avant/après. Les requêtes utilisent des données métier valides et une session autorisée lorsque le cas ne porte pas sur ces éléments. Un cas positif voisin prouve que l’opération fonctionne lorsque ses prérequis et droits sont satisfaits.

| Test / niveau | Action négative à exécuter | Résultat attendu et invariant | Traçabilité |
| --- | --- | --- | --- |
| SEC-REC-001 — INT et E2E | Comme visiteur puis comme B, demander la fiche privée de A, son endpoint API et sa photo par URL directe. | API et média : 404 sans donnée privée ; interface : fiche inaccessible. Pas de contournement par Caddy ni d’exposition dans les listes publiques. A et l’administrateur autorisé accèdent à la même ressource en contrôle positif. | REC-L1-038 ; REC-02 |
| SEC-REC-002 — INT et E2E | Comme B avec session et CSRF valides, modifier, supprimer ou changer la visibilité de la recette de A en remplaçant son identifiant dans la requête. Répéter sur une recette publique puis privée. | 403 pour la recette publique, 404 pour la privée. Recette, étapes, ingrédients, propriétaire et photo inchangés. A peut effectuer l’opération sur ses données en contrôle positif. | REC-L1-024 ; REC-01, REC-02 |
| SEC-REC-003 — INT | Comme B, fournir A comme propriétaire lors d’une création ou demander un changement de propriétaire lors d’une modification. | 400 ; aucun transfert de propriété ni création pour A. Sans champ réservé, la recette créée appartient au compte authentifié. | REC-01 ; section 4.5.1 |
| SEC-ADM-001 — INT et E2E | Ouvrir directement une vue de gestion des recettes ou ingrédients de Django Admin comme visiteur, B, puis personnel sans permission sur ce modèle. | Visiteur et B : accès refusé avec retour à la connexion administrative ; personnel admis sans permission : 403. Aucune donnée administrative accessible ou modifiée. | REC-L1-034 ; ADM-01 |
| SEC-ADM-002 — INT | Avec un compte admis dans l’administration mais sans permission d’import et un CSRF valide, envoyer directement un XLS valide à l’action d’import et demander un rapport sans permission de lecture. | 403 pour chaque opération ; aucun import lancé, aucun changement de catalogue ni contenu de rapport divulgué. Un administrateur doté des permissions requises réussit. | REC-L1-032, REC-L1-034 ; ING-01, ADM-01 |
| SEC-CSRF-001 — INT et E2E | Avec la session de A valide, envoyer une modification sans jeton CSRF, en conservant le cookie de session. Tester aussi une connexion sans jeton. | 403 ; aucune modification de recette ni nouvelle connexion réussie. Le même appel muni d’un jeton valide fonctionne. | CPT-01, REC-01 ; section 10.2 |
| SEC-CSRF-002 — INT | Envoyer un jeton invalide ou celui d’un autre contexte client lors d’un POST, PUT, PATCH ou DELETE pris en charge. Tester aussi l’action d’import CIQUAL. | 403 avant mutation ; recette, fichiers et catalogue inchangés. Chaque méthode et action testée est précisée dans le rapport. | CPT-01, REC-01, ING-01 |
| SEC-TXT-001 — INT et E2E | Saisir un marqueur HTML/JavaScript de test dans le titre, la description, une étape et le nom d’affichage, puis consulter les écrans qui les affichent. | Contenu traité comme du texte brut, sans exécution ni nœud actif créé à partir de la saisie. Le résultat est vérifié dans le navigateur, y compris après rechargement et dans Django Admin. | REC-01, CPT-02 ; section 10.2 |
| SEC-TXT-002 — INT | Envoyer un marqueur de tentative d’injection SQL dans une recherche textuelle et dans un identifiant de ressource. | La recherche traite la valeur comme du texte ; un identifiant mal formé est rejeté selon le contrat API (400 ou route introuvable 404). Aucune exécution SQL issue de la saisie, fuite, modification de données ni erreur 500. | REC-03, ING-02 ; section 10.2 |
| SEC-FIC-001 — INT et E2E | Téléverser un document HTML ou un autre contenu non image renommé `.jpg`, avec un type déclaré d’image. | 400 pour l’API ou erreur de formulaire dans l’administration ; aucun fichier publié ni contenu exécuté. Ancienne photo et recette inchangées. | REC-02 ; JDD-REC |
| SEC-FIC-002 — INT | Envoyer une image vide, corrompue, SVG ou dépassant 25 millions de pixels ; essayer un nom de fichier contenant un chemin relatif. | Les contenus interdits sont refusés ; aucun chemin utilisateur n’est utilisé pour stocker un fichier. Une image valide portant un nom à risque est stockée sous un nom généré sans écrasement extérieur. | REC-02 ; JDD-REC |
| SEC-FIC-003 — INT via Caddy | Envoyer une photo de plus de 5 Mio puis un XLS de plus de 20 Mio. Tester séparément les fichiers valides aux limites autorisées. | Dépassement : 413, sans mutation ni fichier persistant. Les limites inclusives sont acceptées si le contenu est valide ; la limite de requête ne rejette pas à tort l’enveloppe d’un fichier autorisé. | REC-02, ING-01 ; sections 4.2 et 10.2 |
| SEC-FIC-004 — INT | Importer, avec les droits et le CSRF requis, un fichier illisible renommé `.xls`, puis un classeur avec une ligne invalide. | Erreur de validation et rapport exploitable selon 4.2 ; aucun changement partiel du catalogue. Aucun contenu actif exécuté ; aucune erreur technique détaillée exposée. | REC-L1-025, REC-L1-026 ; ING-01 |
| SEC-CPT-001 — INT | Depuis le profil ou l’inscription, soumettre un rôle administrateur, des permissions ou des attributs d’administration réservés au serveur. | 400 ; aucun privilège ajouté. Une nouvelle inscription valide conserve les droits d’un utilisateur ordinaire. | CPT-01, CPT-02, ADM-01 |
| SEC-LOT2-001 — INT et E2E | Comme B, remplacer l’identifiant du propriétaire pour lire ou modifier les favoris ou le stock de A. Répéter avec un compte administrateur dans les parcours personnels. | 404 sans donnée de A ; aucun favori ni stock modifié. Chaque compte conserve l’accès à ses propres données. | FAV-01, GAR-01 ; lot 2 |
| SEC-LST-001 — INT et E2E | Comme B puis comme administrateur, utiliser l’identifiant d’une liste de A pour la lire, la modifier ou la supprimer, ou viser l’un de ses articles. | 404 sans divulgation ni mutation. A conserve l’accès. Une tentative de fournir un propriétaire à la création reçoit 400. | REC-L2-024 ; section 4.9 |
| SEC-LST-002 — INT et E2E | Avec la session de A, écrire sur sa liste sans jeton CSRF ou avec un jeton invalide. | 403 ; liste et articles inchangés. L’appel équivalent avec jeton valide fonctionne. | REC-L2-025 ; section 4.9 |
| SEC-LST-003 — INT | Fournir un objet comportant un opérateur MongoDB à la place d’un identifiant, d’un nom ou d’une quantité ; tenter de transmettre un filtre ou un propriétaire arbitraire. | 400 ; aucun opérateur client exécuté, aucune lecture élargie ni modification de document. Une requête scalaire valide reste utilisable. | REC-L2-026 ; sections 4.9 et 6.3.1 |

Les tests CSRF doivent activer explicitement les contrôles réels du client de test Django (`enforce_csrf_checks=True`) et ne pas se limiter à une simulation de vue qui contourne les middlewares. Les tests navigateur vérifient aussi la transmission normale du jeton par Angular. [Documentation du client de test Django](https://docs.djangoproject.com/en/6.0/topics/testing/tools/)

Les résultats indiquent la version testée, les routes et méthodes réellement appelées, le profil, le jeu de données, la réponse et les invariants vérifiés, sans conserver de jeton de session ou de secret. Tout échec ouvre une anomalie selon la section 11.6 et bloque la validation du lot concerné jusqu’à correction et non-régression réussies. Les tests du lot 1 sont requis pour J4 ; SEC-LOT2-001 et SEC-LST-001 à SEC-LST-003 s’ajoutent pour J5.

## **11. Tests et recette fonctionnelle**

La recette du socle couvre les scénarios marqués « Lot 1 » et les contrôles de performance, d'accessibilité et de compatibilité mobile des sections 9.1 à 9.3. Les scénarios marqués « Lot 2 » sont exécutés lors de la recette de ce lot. Le rapport indique, pour chaque scénario exécuté, le résultat observé et son statut.

La recette technique du lot 1 vérifie aussi les engagements CI/CD de la section 8.4. Elle conserve une exécution complète réussie, ainsi que des essais sur des pull requests de test introduisant volontairement une erreur de qualité, un test backend en échec, un test frontend en échec et une construction en échec. Dans chaque cas, le contrôle final échoue, la fusion est bloquée, aucune image livrable n’est publiée et les diagnostics disponibles sont conservés. Une correction permet de retrouver une chaîne réussie. Le déploiement d’une version non validée est refusé ; celui d’une version validée utilise les digests attendus et produit un compte rendu des vérifications après mise à jour.

### **11.1. Traçabilité des exigences et des tests**

La carte TST-01 pilote une matrice de traçabilité versionnée avec le projet. Chaque règle à vérifier est reliée à sa section du cahier des charges, au lot, à la carte de réalisation et aux tests nécessaires. La matrice précise pour chaque test son identifiant, son niveau, son caractère automatisé ou manuel, ses préconditions, son jeu de données, les actions à effectuer et le résultat attendu. Après exécution, elle référence le rapport, le commit testé, le résultat observé et les éventuelles anomalies.

Les scénarios de la section 11.7 portent des identifiants stables `REC-L1-nnn` ou `REC-L2-nnn`. Un identifiant n’est pas renuméroté lors d’un ajout ou d’un réordonnancement. Les tests techniques utilisent les préfixes `TU` (unitaire), `INT` (intégration), `E2E` (bout en bout) et `SEC` (sécurité), suivis du domaine et d’un numéro. Un test de sécurité précise aussi son niveau d’exécution : unitaire, intégration ou bout en bout. Ces identifiants désignent des vérifications à réaliser ; leur présence dans le plan ne signifie pas qu’elles ont déjà été exécutées.

La matrice de couverture initiale est la suivante. Elle est détaillée par règle lors de la préparation des tests ; les niveaux retenus doivent vérifier des risques différents, sans reproduire chaque scénario à tous les niveaux.

| Exigences / sections | Cartes de réalisation | Scénarios de recette associés | Vérifications à relier |
| --- | --- | --- | --- |
| Comptes, confirmation et sessions — 4.1 | CPT-01, CPT-02 | REC-L1-001 à 004, 036 et 037 ; REC-L2-001 | TU : validation et expiration ; INT : compte, jetons, sessions, e-mails et suppressions ; E2E : parcours du compte ; SEC : usage unique, expiration et absence de divulgation d’un compte inconnu. |
| Catalogue et import CIQUAL — 4.2, 4.7 | ING-01, ING-02, ADM-01 | REC-L1-011, 025 à 030, 032 à 034 | TU : lecture et normalisation ; INT : transaction, doublons, désactivation et réactivation ; E2E : consultation et import administratif ; SEC : refus d’import sans permission. |
| Gestion et visibilité des recettes — 4.5.1 à 4.5.5, 10 | REC-01, REC-02 | REC-L1-005 à 010, 024, 038 et 039 ; REC-L2-002 à 004 | TU : validations ; INT : relations, droits et fichiers ; E2E : création, modification et visibilité ; SEC : accès direct à l’API et aux photos, modification d’une recette d’autrui. |
| Nutrition — 4.3 | NUT-01 | REC-L1-015 à 023 | TU : décimaux, conversions, valeurs inconnues et arrondis ; INT : recalcul après modification CIQUAL ; E2E : valeurs affichées pour une recette et par portion. |
| Recherche et navigation — 4.4, 6.2, 8.2 | REC-03, CON-02, OPS-01 | REC-L1-012 à 014 et 035 | TU : validation des filtres ; INT : bornes, tris, pagination et visibilité ; E2E : combinaison de filtres et rechargement d’une route ; SEC : absence de recette privée dans les résultats publics. |
| Favoris — 4.8 | FAV-01 | REC-L2-005 à 007, avec 001 à 004 | INT : unicité et conservation des liens selon la visibilité ; E2E : ajout, retrait et consultation ; SEC : isolation entre comptes. |
| Portions, stock et conversions — 4.5.6, 4.6 | POR-01, GAR-01, UNI-01, GAR-02 | REC-L2-008 à 014 | TU : proportions, sommes et conversions ; INT : stock par utilisateur ; E2E : suggestions et manques ; SEC : absence d’accès au stock d’autrui et absence d’écriture lors d’une simple consultation. |
| Listes de courses MongoDB — 4.9, 6.3.1 | CRS-01 (référence à créer), CPT-02, SEC-01, OPS-01 | REC-L2-015 à 034 ; SEC-LST-001 à 003 | TU : champs, bornes et état acheté ; INT sur MongoDB réel : CRUD, articles imbriqués, validation, révisions et suppression de compte ; E2E : parcours de courses ; SEC : isolation, CSRF, texte inerte et absence d’injection NoSQL. |
| Performance, accessibilité et mobile — 9.1 à 9.3 | TST-01, CON-01 | REC-L1-031 et protocoles des sections 9.1 à 9.3 | Audits mesurés, contrôles automatisés, clavier, lecteurs d’écran et appareils réels ; rapports distincts du seul résultat E2E. |
| Livraison, sauvegarde et protections CI — 8.4, 8.5 | QUA-01, OPS-01 | Recette technique CI/CD décrite au début de la section 11 | INT : démarrage des images, migrations et restauration ; E2E : vérifications après déploiement ; essais d’échec et de refus de livraison, avec rapports. |

Par exemple, REC-L1-018 est relié à `TU-NUT-001`, qui vérifie les résultats attendus à partir des données décimales du jeu JDD-NUT, et à un contrôle d’affichage frontend. REC-L1-038 est relié à `SEC-REC-001`, exécuté en intégration contre l’API et le stockage média, puis au parcours navigateur de refus d’accès. Les résultats attendus sont établis à partir des règles métier ; ils ne sont pas calculés par la même fonction que celle testée.

Toute évolution d’une exigence entraîne une revue des tests associés avant clôture de la carte. Une exigence du lot livré sans test ni vérification manuelle définie constitue un écart de couverture à traiter.

### **11.2. Niveaux de tests et fréquence**

| Niveau | Périmètre et méthode | Exécution attendue |
| --- | --- | --- |
| Unitaire backend et frontend | Isoler les règles de calcul, validations, composants et services. Remplacer les dépendances externes lorsque cela aide à isoler le comportement ; vérifier les cas nominaux, limites et erreurs. | Pendant le développement, puis à chaque CI selon la section 8.4. |
| Intégration | Vérifier les échanges entre API, services métier, ORM, base, stockage et service d’e-mails de test. Utiliser la vraie base de test pour contrôler contraintes, migrations et transactions. | À chaque CI ; compléter les suites lorsque les composants sont intégrés. |
| Bout en bout | Piloter les parcours critiques avec Playwright sur Angular compilé, Caddy et Django. Les API internes et l’authentification ne sont pas simulées pour ces parcours. | À chaque CI sur les images construites, puis vérifications ciblées après déploiement. |
| Sécurité | Croiser visiteur, propriétaire, autre utilisateur et administrateur avec lecture, création, modification, suppression et import. Tester CSRF absent ou invalide, jetons expirés ou réutilisés, entrées malveillantes, fichiers invalides et accès directs interdits. Vérifier le refus et l’absence de modification ou de fuite de données. | Avec chaque fonctionnalité concernée et dans la CI ; revue complète avant livraison. |
| Recette et contrôles non fonctionnels | Exécuter les scénarios du lot et les protocoles de performance, accessibilité et mobile. Vérifier les comportements qui nécessitent une appréciation humaine. | Sur une version candidate identifiée avant J4, puis J5 ; reprendre les contrôles affectés après correction. |

Les contrôles de sécurité passent par les mécanismes réels de protection configurés dans l’application. Les essais de transactions et de concurrence utilisent un dispositif permettant de vérifier les validations et annulations effectives, avec des connexions distinctes si nécessaire. Les assertions portent aussi sur l’état final des données. Les essais s’exécutent exclusivement sur les environnements de test prévus.

La matrice des droits de la section 10.1 et les tests négatifs identifiés en section 10.3 complètent les scénarios fonctionnels de la section 11.7. Ils sont référencés dans la même matrice de traçabilité et exécutés dans les suites de sécurité prévues par la CI.

### **11.3. Jeux de données**

Les fixtures et scripts de génération sont versionnés, documentés et réinitialisables. Les jeux fonctionnels utilisent des données synthétiques, des adresses d’e-mail de test et des images autorisées. Aucun compte réel, secret d’exploitation ni copie de données personnelles de production n’est utilisé.

| Jeu | Contenu minimal et cas couverts |
| --- | --- |
| JDD-CPT — Comptes | Deux utilisateurs confirmés A et B, un compte non confirmé, un administrateur autorisé et un profil sans permission d’import. Prévoir adresses inconnues, différences de casse, jetons valides, expirés et consommés. Les tests de création de compte utilisent aussi une base sans ce compte. |
| JDD-CIQ — Catalogue et classeurs | Petit catalogue avec codes textuels, dont un code à zéro initial, catégories, ingrédients actifs et désactivés. Classeurs XLS valides partiels/complets, doublons identiques ou contradictoires, valeur négative, feuille ou colonne manquante, fichier illisible, données vides et valeurs nutritionnelles inconnues. Fixer la version source attendue et les compteurs de chaque import. |
| JDD-NUT — Calculs | Valeurs synthétiques connues pour vérifier 200 g et 0,2 kg, totaux de 0,50 kcal, arrondis par portion, zéro distinct d’une valeur inconnue et bornes de filtre à 500 et 500,4 kcal. Les résultats de référence sont consignés explicitement. |
| JDD-REC — Recettes et médias | Recettes publiques et privées de A et B, avec ou sans photo, plusieurs lignes du même ingrédient, étapes ordonnées, titres avec accents, égalités de tri et assez de recettes pour dépasser une page de résultats. Ajouter des images valides et des fichiers dont le contenu ne correspond pas au type déclaré ; tester les limites de taille définies par la configuration validée. |
| JDD-LOT2 — Assistance culinaire | Favoris de A et B ; stocks vides, insuffisants, exactement suffisants et supérieurs au besoin ; masses en g/kg ; équivalences de volume ou de pièce présentes et absentes ; ingrédients désactivés encore référencés. |
| JDD-CRS — Listes de courses | Documents appartenant à A et B : listes vides, listes de même nom, 21 listes pour la pagination, articles homonymes, quantités absentes et aux bornes, états achetés/non achetés, liste à 200 articles, révisions concurrentes, marqueurs de texte actif et valeurs de types interdits. Prévoir les données nécessaires aux pannes, reprises de suppression de compte et restaurations. |
| JDD-PERF — Mesures | Jeu fixe d’au moins 1 000 recettes, catalogue CIQUAL importé et photos représentatives conformément à la section 9.1. Documenter la version CIQUAL, le volume des médias, le générateur, sa graine et les paramètres utilisés. |

Chaque test remet ses données dans un état connu et ne dépend pas de l’ordre d’exécution. Les dates et heures sont contrôlées pour tester les expirations sans attendre leur durée réelle. Les identifiants de compte, médias et volumes temporaires sont isolés entre exécutions parallèles. Les jeux de performance sont séparés des petits jeux fonctionnels pour garder les tests courants rapides et reproductibles.

### **11.4. Environnement et reproductibilité**

L’environnement automatisé est défini par les configurations versionnées de la section 8.4 : dépendances verrouillées, SQLite de test, médias temporaires et réception locale des e-mails de test. Les tests unitaires frontend peuvent simuler les réponses HTTP ; les tests d’intégration et de bout en bout utilisent les composants réels concernés. Les e-mails de confirmation sont capturés dans le service de test afin de suivre les liens sans envoyer de message réel.

Au lot 2, JDD-CRS est chargé dans une base MongoDB de test propre à l’exécution, avec le schéma et les index du projet. Les tests PyMongo contrôlent les documents réellement persistés ; les tests de conflit emploient deux clients avec la même révision. Les scénarios de panne arrêtent ou rendent indisponible uniquement le service de test et vérifient la reprise ; la procédure de remise à zéro nettoie aussi cette base.

La recette manuelle utilise une instance Docker isolée avec les mêmes images identifiées par digest que la version candidate, Angular en configuration de production et Django avec DEBUG désactivé. Les différences nécessaires au test, notamment le service d’e-mails et les données synthétiques, sont documentées. La recette sécurité vérifie aussi le passage par Caddy et les contrôles d’accès aux médias.

Le guide d’exécution décrit les commandes d’initialisation, de chargement des jeux, de lancement des suites et de remise à zéro. Il indique les prérequis, les variables sans leurs secrets et l’emplacement des rapports. Chaque rapport mentionne le commit, les digests lorsque des images sont utilisées, le jeu de données, les versions des outils, le navigateur ou appareil, la date et l’exécutant. Les protocoles de mesure des sections 9.1 à 9.3 restent la référence pour comparer les résultats.

### **11.5. Conditions de validation**

Avant une campagne de recette, le périmètre et la matrice sont à jour, les critères attendus sont définis, les données sont chargées et l’environnement démarre correctement. Un prérequis manquant produit un résultat « bloqué », jamais « réussi ». Les suites automatisées déjà disponibles ont réussi sur la version candidate ; l’exécution de la recette et les anomalies restent traçables même si un défaut est ensuite découvert.

Chaque résultat prend l’un des statuts : **non exécuté**, **réussi**, **échoué**, **bloqué** ou **non applicable**, avec motif pour les trois derniers. « Non applicable » est réservé à une exigence hors du lot testé ou à une exception explicitement prévue par son protocole ; il ne permet pas d’écarter un critère obligatoire. La réussite exige un résultat observé conforme et une preuve consultable.

L’acceptation d’un lot exige :

- Tous ses scénarios et contrôles obligatoires exécutés avec succès, une matrice sans exigence non couverte et les seuils des sections 9.1 à 9.3 satisfaits pour le périmètre prévu.
- Une CI réussie sur le commit livré, les rapports obligatoires disponibles et les essais de blocage validés selon la section 8.4.
- Aucune anomalie ouverte critique, majeure ou compromettant un critère d’acceptation, quelle que soit sa gravité déclarée. Une amélioration ou un défaut mineur sans impact sur ces critères peut être reporté avec décision motivée, responsable et échéance de réexamen.
- Après correction, la réussite du test de reproduction et des tests de non-régression pertinents ; si le code change, une nouvelle CI complète. Pour J5, les scénarios du lot 1 sont rejoués en plus de ceux du lot 2.
- Un compte rendu de recette daté précisant la version, les résultats, les anomalies restantes et la décision de Rémi, avec les relecteurs ou testeurs ayant participé. Une auto-vérification est signalée conformément à la section 3.2.

Un test intermittent reste un écart à diagnostiquer. Une relance réussie isolée ne suffit pas à effacer l’échec précédent ; la cause, la correction ou la preuve d’un incident d’environnement sont conservées. Aucun scénario obligatoire n’est désactivé pour obtenir une validation.

### **11.6. Suivi des anomalies**

Les anomalies sont suivies dans le même tableau Trello que les tâches, avec un identifiant stable `ANO-nnn` et un lien vers la carte de réalisation. Rémi effectue leur qualification et leur priorisation ; la personne qui vérifie la correction est identifiée, y compris en cas d’auto-vérification.

Chaque carte d’anomalie contient : exigence et identifiants des tests concernés, version et environnement, jeu de données, préconditions, étapes de reproduction, résultat attendu et résultat observé, fréquence de reproduction, gravité, priorité, responsable, preuves et prochaine action. Les captures ou journaux joints sont dépourvus de secrets. Le commit de correction, le rapport de contre-vérification et la date de clôture sont ajoutés ensuite.

| Gravité | Définition | Traitement |
| --- | --- | --- |
| Critique | Accès non autorisé à des données privées, corruption ou perte de données, indisponibilité générale. | Bloque la livraison ; traitement prioritaire immédiat. |
| Majeure | Parcours obligatoire impossible, calcul nutritionnel erroné, import non conforme ou contrôle de sécurité requis défaillant sans impact critique constaté. | Bloque la livraison du lot concerné ; correction avant validation. |
| Mineure | Défaut limité ne compromettant ni un critère d’acceptation, ni la sécurité, ni l’intégrité des données. | Correction planifiée ou report motivé et tracé. |

La gravité exprime l’impact ; la priorité P0 à P3 exprime l’ordre de traitement. Une priorité basse ne rend pas acceptable un défaut bloquant. Les défauts d’accessibilité ou de présentation qui font échouer les critères de la section 9 restent bloquants, même si leur correction paraît simple.

Le cycle utilise les six colonnes existantes : **À faire** pour qualifier, **Prêt** lorsque la reproduction, l’attendu et la correction à entreprendre sont suffisamment définis, **En cours** pendant la correction, **Bloqué** si un obstacle empêche le travail, **À valider** pour rejouer les tests, puis **Terminé** après correction confirmée et preuves jointes. Une anomalie reproduite à nouveau est réouverte dans « À faire » ou « En cours » avec le nouvel échec. Un doublon ou un signalement invalidé est archivé avec le motif et le lien utile, sans être compté comme une correction réalisée.

La revue hebdomadaire CAD-02 suit les anomalies ouvertes par gravité, les blocages, les réouvertures et les dates cibles de correction. TST-01 conserve le bilan de chaque campagne : tests prévus, exécutés, réussis, échoués, bloqués et non applicables, ainsi que les anomalies et décisions associées. Les rapports suivent la conservation prévue en section 8.4.4.

### **11.7. Scénarios de recette**

Les identifiants ci-dessous servent de référence à la matrice, aux rapports d’exécution et aux cartes d’anomalies.

| Identifiant | Lot | Scénario | Résultat attendu |
| --- | --- | --- | --- |
| REC-L1-001 | Lot 1 | Un utilisateur s'inscrit puis confirme son adresse e-mail | Le compte est activé et l'utilisateur peut se connecter |
| REC-L1-002 | Lot 1 | Un utilisateur demande une réinitialisation pour une adresse inconnue | Le même message s'affiche que pour un compte actif, sans envoi d'e-mail |
| REC-L1-003 | Lot 1 | Un utilisateur change son mot de passe depuis le lien reçu | Le lien cesse de fonctionner, les sessions ouvertes sont invalidées et le nouveau mot de passe permet de se connecter |
| REC-L1-004 | Lot 1 | Un utilisateur confirme la suppression de son compte avec des recettes publiques et privées | Le compte et ses recettes sont supprimés. Les fiches et les photos deviennent inaccessibles. |
| REC-L1-005 | Lot 1 | Un utilisateur crée une recette | La recette et ses relations sont enregistrées |
| REC-L1-006 | Lot 1 | Le propriétaire modifie les ingrédients ou leurs quantités | Les modifications sont enregistrées et les valeurs nutritionnelles sont recalculées |
| REC-L1-007 | Lot 1 | Un utilisateur enregistre une recette sans photo et garde la visibilité présélectionnée | La recette est privée et sa fiche affiche l'illustration par défaut |
| REC-L1-008 | Lot 1 | Le propriétaire passe une recette publique en privé | La recette disparaît du catalogue et de la recherche publics. Un visiteur ou un autre utilisateur sans autorisation se voit refuser l'accès direct à la fiche et à la photo. |
| REC-L1-009 | Lot 1 | Le propriétaire rend à nouveau publique une recette privée | La recette réapparaît dans le catalogue et la recherche publics. Sa fiche et sa photo sont à nouveau accessibles sans compte. |
| REC-L1-010 | Lot 1 | Le propriétaire confirme la suppression d'une recette | La fiche et la photo deviennent inaccessibles. La recette disparaît de « Mes recettes » et, si elle était publique, du catalogue. La photo téléversée est supprimée. |
| REC-L1-011 | Lot 1 | Un utilisateur sélectionne un ingrédient CIQUAL | L'ingrédient existant est réutilisé |
| REC-L1-012 | Lot 1 | Un visiteur cherche « crepe », sélectionne la farine et les œufs, puis fixe un maximum de 20 minutes | Seules les recettes publiques dont le titre correspond, qui contiennent les deux ingrédients et qui demandent au plus 20 minutes de préparation sont affichées |
| REC-L1-013 | Lot 1 | Un visiteur filtre les recettes à 500 kcal maximum par portion | Une recette à exactement 500 kcal est incluse. Une recette à 500,4 kcal et une recette sans valeur énergétique sont exclues |
| REC-L1-014 | Lot 1 | Un visiteur trie les recettes par calories sans filtre nutritionnel | Les valeurs disponibles sont classées par ordre croissant, les égalités sont départagées par le titre puis l'identifiant, et les valeurs indisponibles figurent à la fin |
| REC-L1-015 | Lot 1 | Une recette contient 200 g d'un ingrédient à 100 kcal/100 g | La contribution calculée est de 200 kcal |
| REC-L1-016 | Lot 1 | Une recette contient 0,2 kg d'un ingrédient à 100 kcal/100 g | La contribution calculée est de 200 kcal |
| REC-L1-017 | Lot 1 | Un utilisateur saisit une quantité en millilitres au lot 1 | Le formulaire refuse cette unité |
| REC-L1-018 | Lot 1 | Deux ingrédients apportent chacun 0,25 kcal et la recette donne deux portions | L'affichage indique 1 kcal pour la recette et 0 kcal par portion, calculées à partir du total de 0,50 kcal |
| REC-L1-019 | Lot 1 | Une recette apporte 2,5 g de protéines pour deux portions | L'affichage indique 2,5 g pour la recette et 1,3 g par portion |
| REC-L1-020 | Lot 1 | La valeur CIQUAL des lipides manque pour un ingrédient et les autres valeurs sont complètes | La recette peut être enregistrée. Seuls les lipides sont affichés comme « Non disponible » et un filtre sur les lipides exclut la recette |
| REC-L1-021 | Lot 1 | Tous les ingrédients ont une valeur CIQUAL de 0 g de glucides pour 100 g | La recette et chaque portion affichent 0,0 g de glucides |
| REC-L1-022 | Lot 1 | Une mise à jour CIQUAL modifie une valeur utilisée dans une recette | Les valeurs nutritionnelles affichées reflètent la donnée mise à jour |
| REC-L1-023 | Lot 1 | Le propriétaire enregistre un nouveau nombre de portions sans modifier les quantités d'une recette | Le total nutritionnel reste identique et les valeurs par portion sont recalculées |
| REC-L1-024 | Lot 1 | Un autre utilisateur tente de modifier une recette privée | L'accès est refusé |
| REC-L1-025 | Lot 1 | Un fichier CIQUAL invalide est importé | L'import échoue sans perte de données |
| REC-L1-026 | Lot 1 | Une ligne contient une valeur nutritionnelle négative et les autres lignes sont valides | Le rapport localise l'erreur et le catalogue reste intact |
| REC-L1-027 | Lot 1 | Un code CIQUAL apparaît deux fois dans le même fichier | Un doublon identique est ignoré et signalé. Des lignes contradictoires bloquent l'import |
| REC-L1-028 | Lot 1 | Un fichier CIQUAL valide est importé deux fois dans le même mode | Le second import ne crée aucun doublon et ne modifie pas les données déjà à jour |
| REC-L1-029 | Lot 1 | Un ingrédient utilisé dans une recette est absent d'une mise à jour CIQUAL | En mode partiel, l'ingrédient reste inchangé. En mode complet, il est désactivé pour les nouvelles sélections et la recette conserve le lien et les dernières valeurs nutritionnelles |
| REC-L1-030 | Lot 1 | Un code CIQUAL désactivé réapparaît dans un fichier valide | L'ingrédient est réactivé avec le même identifiant et ses valeurs sont mises à jour |
| REC-L1-031 | Lot 1 | L'application est utilisée sur mobile. | Les vérifications du protocole de la section 9.3 sont validées. |
| REC-L1-032 | Lot 1 | Un administrateur autorisé importe un fichier CIQUAL valide depuis Django Admin. | Les ingrédients sont créés ou mis à jour. Le rapport présente la version source, le résultat et les compteurs prévus en section 4.2. |
| REC-L1-033 | Lot 1 | Un visiteur recherche un ingrédient actif importé, filtre le catalogue par catégorie et ouvre la fiche de l'ingrédient. | L'ingrédient apparaît dans les résultats attendus. La fiche affiche ses valeurs nutritionnelles disponibles pour 100 g. |
| REC-L1-034 | Lot 1 | Un utilisateur sans droits administratifs tente d'accéder à la gestion des données ou de lancer un import CIQUAL. | L'accès est refusé et les données restent intactes. |
| REC-L1-035 | Lot 1 | Un visiteur ouvre directement l'URL d'une recette publique puis recharge la page. | Angular affiche la fiche correspondant à l'URL dans les deux cas. |
| REC-L1-036 | Lot 1 | Un utilisateur ouvre depuis son e-mail un lien valide de confirmation d'adresse ou de réinitialisation du mot de passe. | Le parcours correspondant s'ouvre directement et peut être mené à terme. |
| REC-L1-037 | Lot 1 | La session du propriétaire expire pendant la modification d'une recette. | La modification est refusée, la recette enregistrée reste intacte et l'interface invite l'utilisateur à se reconnecter. |
| REC-L1-038 | Lot 1 | Un autre utilisateur ouvre directement une fiche privée, interroge l'API correspondante ou demande l'URL de la photo. | Les accès aux données et à la photo sont refusés. L'interface indique que la fiche est inaccessible. |
| REC-L1-039 | Lot 1 | Django rejette une modification de recette qui échoue à une validation côté serveur. | Le formulaire Angular affiche l'erreur correspondante et conserve les données saisies. La recette enregistrée reste intacte. |
| REC-L2-001 | Lot 2 | Un utilisateur confirme la suppression de son compte avec des recettes publiques et privées | Les favoris du compte, les favoris associés à ses recettes et les entrées de son garde-manger sont supprimés. |
| REC-L2-002 | Lot 2 | Le propriétaire passe une recette publique en privé | La recette est masquée dans les favoris des utilisateurs qui ont perdu l'accès. |
| REC-L2-003 | Lot 2 | Le propriétaire rend à nouveau publique une recette privée | La recette réapparaît dans les listes de favoris où elle était enregistrée. |
| REC-L2-004 | Lot 2 | Le propriétaire confirme la suppression d'une recette | Les favoris associés à la recette sont supprimés. |
| REC-L2-005 | Lot 2 | Un utilisateur connecté ajoute deux fois la même recette à ses favoris | Une seule carte apparaît dans « Mes favoris » et la fiche propose « Retirer des favoris » |
| REC-L2-006 | Lot 2 | Un utilisateur retire son dernier favori depuis « Mes favoris » | La carte disparaît, la page affiche « Aucun favori à afficher » et la fiche propose de nouveau l'ajout |
| REC-L2-007 | Lot 2 | Un utilisateur ajoute une de ses recettes privées à ses favoris | La recette apparaît dans son espace « Mes favoris » et reste absente du catalogue public, même avec le filtre « Mes favoris » |
| REC-L2-008 | Lot 2 | Une fiche indique 300 g pour 4 portions et le visiteur choisit 6 portions puis 2 | La fiche affiche successivement 450 g et 150 g. Le total nutritionnel s'adapte et la recette enregistrée reste inchangée |
| REC-L2-009 | Lot 2 | L'utilisateur a 400 g de farine en stock et la recette en demande 300 g pour 4 portions | La farine est couverte pour 4 portions. À 6 portions, le bilan indique 50 g manquants et le stock reste à 400 g |
| REC-L2-010 | Lot 2 | L'utilisateur saisit zéro ou un nombre fractionnaire dans le sélecteur de portions | Un message indique que le nombre doit être un entier strictement positif et le dernier résultat valide reste affiché |
| REC-L2-011 | Lot 2 | Le garde-manger contient 0,2 kg de farine et la recette en demande 500 g | La recette apparaît parmi celles nécessitant un complément et indique 300 g de farine manquants |
| REC-L2-012 | Lot 2 | Une recette contient deux lignes de 100 g et 150 g du même ingrédient et le garde-manger en contient 250 g | Les besoins sont additionnés et l'ingrédient est entièrement couvert |
| REC-L2-013 | Lot 2 | Une recette contient un ingrédient absent du garde-manger et un autre présent en quantité suffisante | Le résultat indique que la quantité totale du premier ingrédient manque |
| REC-L2-014 | Lot 2 | Une recette demande une quantité en grammes alors que le stock est indiqué en pièces sans équivalence | Le résultat affiche « Quantité à vérifier » et la recette ne figure pas parmi celles entièrement réalisables |
| REC-L2-015 | Lot 2 | A crée une liste nommée « Courses du week-end » puis recharge la page | La liste vide persiste dans MongoDB, appartient à A et affiche un compteur de 0 sur 0 |
| REC-L2-016 | Lot 2 | A renomme une liste ; il essaie ensuite un nom vide, composé d’espaces ou de plus de 120 caractères | Le nom valide persiste ; chaque valeur invalide reçoit 400 et conserve le nom précédent |
| REC-L2-017 | Lot 2 | A ajoute « Pain » sans quantité ni unité, puis « Tomates » avec 500 g | Les deux articles ont des identifiants distincts, restent dans l’ordre d’ajout et sont initialement non achetés |
| REC-L2-018 | Lot 2 | A saisit une quantité nulle, négative, non numérique, non finie, supérieure à 1 000 000 ou à plus de trois décimales ; une unité sans quantité ou hors liste | Chaque saisie invalide reçoit 400 ; aucune modification n’est persistée. Les valeurs positives aux bornes et une quantité sans unité sont acceptées |
| REC-L2-019 | Lot 2 | A coche puis décoche un article et recharge la page après chaque opération | L’état souhaité et le compteur persistent ; l’ordre des articles, les recettes et le stock restent inchangés |
| REC-L2-020 | Lot 2 | A ajoute deux articles « Pain », puis modifie le second par son identifiant | Les deux lignes restent distinctes ; seule la ligne ciblée change |
| REC-L2-021 | Lot 2 | A retire le dernier article de sa liste | La liste demeure vide et accessible ; le compteur affiche 0 sur 0 |
| REC-L2-022 | Lot 2 | A annule puis confirme la suppression d’une liste | L’annulation conserve les données ; la confirmation supprime le document et tous ses articles. L’accès direct reçoit ensuite 404 |
| REC-L2-023 | Lot 2 | Un visiteur appelle les opérations de courses sans session ; un compte non confirmé essaie de se connecter pour y accéder | L’API refuse par 401 sans donnée personnelle ; le compte non confirmé ne reçoit pas de session active |
| REC-L2-024 | Lot 2 | B puis un administrateur essaient de lire, modifier ou supprimer une liste ou un article de A ; B fournit A comme propriétaire à la création | Les accès aux données de A reçoivent 404 ; le propriétaire fourni reçoit 400. Aucune liste de A n’est divulguée ou modifiée |
| REC-L2-025 | Lot 2 | A écrit sur sa liste sans jeton CSRF puis avec un jeton invalide | Chaque requête reçoit 403 ; les documents sont inchangés. Le contrôle positif avec jeton valide réussit |
| REC-L2-026 | Lot 2 | Un objet contenant un opérateur MongoDB est fourni dans un champ scalaire ou comme filtre client | La requête reçoit 400 ; les documents, leur propriétaire et les résultats accessibles restent inchangés |
| REC-L2-027 | Lot 2 | A enregistre un marqueur HTML/JavaScript dans le nom d’une liste et le libellé d’un article | Le texte est affiché sans exécution, y compris après rechargement ; aucun élément actif n’est créé à partir de la saisie |
| REC-L2-028 | Lot 2 | Deux onglets modifient une liste à partir de la même révision | La première écriture réussit ; la seconde reçoit 409 sans écrasement. L’interface conserve la saisie et propose de recharger |
| REC-L2-029 | Lot 2 | MongoDB est indisponible lors d’une consultation ou d’une écriture | La fonction courses reçoit 503 et affiche un message ; aucune sauvegarde n’est annoncée. La consultation des recettes SQL reste utilisable |
| REC-L2-030 | Lot 2 | A confirme la suppression de son compte alors que MongoDB est indisponible, puis l’exploitation relance après rétablissement | Le compte est bloqué et ses contenus inaccessibles ; la demande reste durablement en attente. La reprise efface toutes les listes puis finalise la suppression sans toucher B ; la répéter n’a pas d’effet indésirable |
| REC-L2-031 | Lot 2 | Une sauvegarde SQL/MongoDB est restaurée en test, avec un compte supprimé après la sauvegarde | Les listes des comptes conservés retrouvent articles, propriétaires et états ; les suppressions postérieures sont réappliquées avant réouverture et les listes du compte supprimé ne sont pas exposées |
| REC-L2-032 | Lot 2 | A ajoute un article à une liste qui en contient 199, puis tente d’en ajouter un autre | Le 200e article est accepté ; le 201e est refusé par 400 sans écraser les articles existants |
| REC-L2-033 | Lot 2 | A consulte ses 21 listes, dont certaines ont le même nom ou la même date de modification | La pagination présente 20 puis 1 liste dans l’ordre défini ; aucune liste de B n’apparaît et les égalités sont départagées par identifiant |
| REC-L2-034 | Lot 2 | Un test d’intégration tente d’insérer directement un document de structure invalide dans la collection de test | La validation MongoDB rejette l’écriture ; les documents valides restent disponibles et les index attendus sont présents |

## **12. Livrables attendus**

À l'issue du projet, les livrables envisagés sont :

1. Cahier des charges fonctionnel et technique validé.    
2. Maquettes Figma et schéma d'enchaînement des écrans associant les parcours principaux à leurs routes Angular.
3. Modèle conceptuel et logique des données.    
4. Code source versionné sous Git.    
5. Interface Angular et API Django intégrées, avec Django Admin.
6. Scripts d'importation CIQUAL.    
7. Plan de tests et matrice de traçabilité exigences/tests, jeux de données reproductibles, tests automatisés, résultats de recette et registre des anomalies avec preuves de correction, selon la section 11.
8. Configuration Docker et Docker Compose.    
9. Documentation technique incluant le contrat de l'API, guide d'installation et procédure de construction et de déploiement de l'interface Angular.
10. Guide utilisateur et documentation d'administration.    
11. Application déployée dans un environnement de démonstration.
12. Suivi de projet : backlog Trello, planning des jalons, estimations et relevés prévu/réalisé, comptes rendus de revue et preuves de validation des tâches, selon la section 3.
13. Chaîne CI/CD du lot 1 : workflows GitHub Actions, configurations des contrôles qualité, tests automatisés backend/frontend et de bout en bout, construction Angular, images Docker publiées et identifiées, rapports conservés, protection de la branche et procédure automatisée de déploiement de démonstration avec retour arrière documenté, selon la section 8.4.
14. Au lot 2 : interface et API des listes de courses, composant PyMongo, modèle documentaire, scripts de validation/indexation, jeux JDD-CRS, tests NoSQL et E2E intégrés à la CI, configuration MongoDB et procédures de sauvegarde, restauration et reprise des suppressions de compte.

## **13. Risques et contraintes**

|Risque|Impact|Mesure envisagée|
|---|---|---|
|Hétérogénéité des données CIQUAL|Erreurs d'importation|Normalisation, validation et tests|
|Conversion des unités imprécise|Erreurs nutritionnelles|Conversions spécifiques aux ingrédients|
|Droits d'utilisation des contenus publiés|Risque juridique|Information des utilisateurs sur les droits nécessaires à la publication de leurs textes et photographies|
|Complexité du périmètre|Retard de livraison|Développement par lots et priorisation|
|Performances sur un grand catalogue|Recherche lente|Indexation et pagination|
|Indisponibilité du service d'envoi d'e-mails|Confirmation du compte ou réinitialisation retardée|Gestion des échecs d'envoi et possibilité de renouveler la demande|
|Indisponibilité MongoDB ou suppression de compte incomplète entre les bases|Listes momentanément indisponibles ou données à purger|Erreurs explicites, demandes de suppression durables, reprise idempotente, contrôle de restauration et tests de panne|
## **14. Critères d'acceptation du projet**

Le **lot 1** est accepté lorsque toutes les conditions suivantes sont remplies.

- Les parcours de gestion du compte de la section 4.1 sont validés, de l'inscription et de la confirmation de l'adresse e-mail jusqu'à la suppression du compte, y compris la connexion, la gestion du profil et la réinitialisation du mot de passe.
- Le catalogue CIQUAL est consultable et recherchable. Un administrateur autorisé peut importer et mettre à jour le catalogue en mode partiel ou complet et consulter le rapport. Un import invalide laisse le catalogue intact.
- Un visiteur peut consulter et rechercher les recettes publiques selon les critères, tris et règles de pagination de la section 4.4.
- Un utilisateur connecté peut créer, retrouver, modifier et supprimer ses recettes, ainsi que changer leur visibilité. Les quantités en g ou kg, les étapes dans l'ordre et le nombre de portions sont enregistrés conformément à la section 4.5. Les accès directs aux fiches et aux photos privées sont soumis aux droits prévus.
- L'énergie et les macronutriments sont calculés pour la recette entière et par portion selon les règles de la section 4.3, y compris les arrondis, les valeurs manquantes et la prise en compte des mises à jour CIQUAL.
- Les administrateurs autorisés peuvent réaliser les opérations du lot 1 prévues en section 4.7.
- Tous les scénarios du lot 1 de la section 11 sont exécutés avec succès et leurs résultats figurent dans le rapport de recette. Les seuils de performance et les contrôles d'accessibilité et de compatibilité mobile des sections 9.1 à 9.3 sont validés et documentés.
- L'interface Angular, l'API Django et Django Admin fonctionnent ensemble dans l'environnement Docker documenté. Les parcours du lot 1 sont validés de bout en bout.
- La chaîne CI/CD de la section 8.4 est opérationnelle : les contrôles obligatoires réussissent sur le commit livré, les rapports sont consultables, les images déployées correspondent aux digests validés et les essais de blocage en cas d’échec décrits en section 11 sont documentés.
- Les conditions de validation de la section 11.5 sont remplies : traçabilité complète des exigences du lot, résultats et preuves conservés, anomalies bloquantes corrigées et compte rendu de recette daté.
- Les droits de la section 10.1 et les tests négatifs du lot 1 de la section 10.3 sont vérifiés, avec preuve des refus attendus et de l’absence de modification ou de divulgation non autorisée.

Les scénarios du lot 2 sont validés lors de la livraison de ce lot.

Pour le lot 2, l’acceptation exige aussi le CRUD des listes et articles réellement persisté dans MongoDB, les tests REC-L2-015 à REC-L2-034 et SEC-LST-001 à SEC-LST-003 réussis, la CI du lot 2 validée avec MongoDB réel, une restauration vérifiée et la reprise de suppression de compte démontrée. Les parcours de courses sont utilisables au clavier et sur mobile selon les exigences applicables des sections 9.2 et 9.3. La non-régression du lot 1 reste obligatoire.
