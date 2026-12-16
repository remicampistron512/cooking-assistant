## Table des matières

- [1. Présentation générale du projet](#1-présentation-générale-du-projet)
  - [1.1. Contexte](#11-contexte)
  - [1.2. Problématique](#12-problématique)
  - [1.3. Objectifs](#13-objectifs)
    - [1.3.1. Objectif général](#131-objectif-général)
    - [1.3.2. Objectifs spécifiques](#132-objectifs-spécifiques)
  - [1.4. Public cible et utilisateurs](#14-public-cible-et-utilisateurs)
- [2. Périmètre fonctionnel](#2-périmètre-fonctionnel)
  - [2.1. Fonctionnalités incluses](#21-fonctionnalités-incluses)
  - [2.2. Fonctionnalités exclues](#22-fonctionnalités-exclues)
  - [2.3. Priorisation des Fonctionnalités](#23-priorisation-des-fonctionnalités)
    - [2.3.1. Méthode de priorisation](#231-méthode-de-priorisation)
    - [2.3.2. Niveaux de priorité](#232-niveaux-de-priorité)
    - [2.3.3. Tableau de priorisation](#233-tableau-de-priorisation)
- [3. Gestion du projet](#3-gestion-du-projet)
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
  - [4.2. Catalogue des ingrédients — J1](#42-catalogue-des-ingrédients--j1)
    - [4.2.1. Format du fichier d'import](#421-format-du-fichier-dimport)
    - [4.2.2. Validation, lignes invalides et doublons](#422-validation-lignes-invalides-et-doublons)
    - [4.2.3. Mise à jour et ingrédients absents](#423-mise-à-jour-et-ingrédients-absents)
    - [4.2.4. Consultation et gestion des ingrédients](#424-consultation-et-gestion-des-ingrédients)
  - [4.3. Calcul nutritionnel — J3](#43-calcul-nutritionnel--j3)
    - [4.3.1. Unités autorisées dans la première version](#431-unités-autorisées-dans-la-première-version)
    - [4.3.2. Calcul et arrondis](#432-calcul-et-arrondis)
    - [4.3.3. Valeurs CIQUAL manquantes](#433-valeurs-ciqual-manquantes)
  - [4.4. Recherche et consultation des recettes](#44-recherche-et-consultation-des-recettes)
    - [4.4.1. Critères disponibles au jalon 4](#441-critères-disponibles-au-jalon-4)
    - [4.4.2. Combinaison des critères](#442-combinaison-des-critères)
    - [4.4.3. Tri et présentation des résultats](#443-tri-et-présentation-des-résultats)
  - [4.5. Gestion des recettes personnelles — J1](#45-gestion-des-recettes-personnelles--j1)
    - [4.5.1. Propriétés d'une recette](#451-propriétés-dune-recette)
    - [4.5.2. Actions dans « Mes recettes »](#452-actions-dans--mes-recettes-)
    - [4.5.3. Règles de gestion](#453-règles-de-gestion)
    - [4.5.4. Affichage de la fiche recette](#454-affichage-de-la-fiche-recette)
    - [4.5.5. Effets de la suppression d’une recette](#455-effets-de-la-suppression-dune-recette)
    - [4.5.6. Adaptation des portions — J4 facultatif](#456-adaptation-des-portions--j4-facultatif)
  - [4.6. Numérisation des recettes — J2](#46-numérisation-des-recettes--j2)
    - [4.6.1. Import d’une recette à partir d’une image](#461-import-dune-recette-à-partir-dune-image)
    - [4.6.2. Transcription de la recette](#462-transcription-de-la-recette)
    - [4.6.3. Structuration et enregistrement de la recette](#463-structuration-et-enregistrement-de-la-recette)
  - [4.7. Administration](#47-administration)
    - [4.7.1. Administration des recettes — J3](#471-administration-des-recettes--j3)
    - [4.7.2. Administration des utilisateurs et des catégories de recettes — J4 facultatif](#472-administration-des-utilisateurs-et-des-catégories-de-recettes--j4-facultatif)
  - [4.8. Suggestions de recettes — J4 facultatif](#48-suggestions-de-recettes--j4-facultatif)
    - [4.8.1. Saisie des ingrédients disponibles, sans garde-manger](#481-saisie-des-ingrédients-disponibles-sans-garde-manger)
    - [4.8.2. Comparaison avec les ingrédients des recettes](#482-comparaison-avec-les-ingrédients-des-recettes)
    - [4.8.3. Affichage des suggestions et des ingrédients manquants](#483-affichage-des-suggestions-et-des-ingrédients-manquants)
- [5. Arborescence du site](#5-arborescence-du-site)
- [6. Architecture technique](#6-architecture-technique)
  - [6.1. Technologies retenues](#61-technologies-retenues)
  - [6.2. Architecture applicative](#62-architecture-applicative)
  - [6.3. Modèle de données prévisionnel](#63-modèle-de-données-prévisionnel)
- [7. Identité graphique et ergonomie](#7-identité-graphique-et-ergonomie)
  - [7.1. Analyse comparative des interfaces](#71-analyse-comparative-des-interfaces)
  - [7.2. Direction visuelle](#72-direction-visuelle)
  - [7.3. Ergonomie, maquettes et prototype](#73-ergonomie-maquettes-et-prototype)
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
  - [8.6. Supervision et disponibilité](#86-supervision-et-disponibilité)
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
- [Annexe — Évolutions hors jalons](#annexe--évolutions-hors-jalons)
  - [Garde-manger personnel](#garde-manger-personnel)
  - [Visibilité et photos des recettes](#visibilité-et-photos-des-recettes)
  - [Favoris](#favoris)
  - [Conversions complémentaires](#conversions-complémentaires)
  - [Étude de la migration vers AWS](#étude-de-la-migration-vers-aws)

## 1. Présentation générale du projet

### 1.1. Contexte

La cuisine et la nutrition sont des sujets auxquels je porte un intérêt tout particulier. Afin de faciliter le quotidien de mon entourage et le mien, j'ai décidé de réaliser cet assistant à la cuisine.

Il existe pléthore d'applications et de sites dédiés à la cuisine et à la nutrition. On peut citer FatSecret et MyFitnessPal pour la nutrition, Cuisine AZ et Marmiton pour les recettes, ainsi que TookAndCook et Cookie pour l'importation et numérisation de recettes.

De plus, un nombre important de personnes utilisent désormais l'IA générative pour gérer [leur plan nutritionnel](https://www.jandonline.org/article/S2212-2672(23)01308-4/fulltext), [leurs courses](https://www.budget-box.com/ia-courses-alimentaires-enseignes-consommateurs-habitudes/) ou bien leurs recettes.

Je souhaite permettre à chacun de conserver ses recettes sur papier sans avoir à les recopier. À partir d’un scan ou d’une photo, l’application utilise l’IA pour transformer une note manuscrite, une page de livre ou une coupure de presse en fiche recette consultable et modifiable.

Cette application s’adresse aux passionnés de cuisine qui ont, comme moi, hérité de recettes manuscrites de leurs proches ou qui collectionnent des recettes imprimées. Elle s’adresse aussi aux personnes qui souhaitent mieux gérer leur alimentation.

### 1.2. Problématique

Les recettes sur papier peuvent s'avérer peu pratiques au quotidien : on peut les perdre, les tacher ou les détruire par inadvertance. On ne peut pas les afficher sur des tablettes ou sur un téléphone. Dès que l'on veut adapter les quantités au nombre de convives, il faut recalculer manuellement les proportions. De plus, si l'on suit un régime alimentaire, il est difficile d'évaluer leur valeur énergétique ainsi que leur teneur en macronutriments, de nouvelles problématiques se présentent comme la conversion des unités de mesure, la distinction entre poids cru et poids cuit, l'imprécision de certaines quantités, par exemple une poignée de farine ou une cuillère d'huile.

L'une des difficultés majeures que l'on rencontre lorsque l'on veut transcrire manuellement un grand nombre de recettes est le temps que cela peut prendre. De surcroît, on obtient un résultat qui est rarement exploitable.

Leur numérisation, transcription et structuration permettrait de les conserver potentiellement de manière pérenne ainsi que de les rendre exploitables numériquement.

On peut se demander alors comment permettre à des passionnés de cuisine de conserver des recettes personnelles et de les exploiter informatiquement, tout en proposant un outil simple et accessible.

### 1.3. Objectifs

#### 1.3.1. Objectif général

Cette application a pour objectif de conserver et de gérer des recettes collectées et héritées au fil des années, afin de permettre leur exploitation aussi bien pour la cuisine que pour la nutrition.

#### 1.3.2. Objectifs spécifiques

- Conserver les recettes en ligne
- Réduire le temps de saisie par rapport à une saisie manuelle
- Structurer les données pour mieux les exploiter
- Faciliter la consultation sur tous supports
- Faciliter la conversion d'unités
- Adapter les parts selon le nombre de convives
- Maîtriser ses apports énergétiques et de nutriments

### 1.4. Public cible et utilisateurs

Cette application est destinée à un large public, mais elle s'adresse plus particulièrement aux personnes soucieuses de leur santé et aimant cuisiner qui ont accumulé des recettes qu'ils souhaitent conserver. Aussi à une population éloignée de l'outil numérique et de l'IA générative.

Cette application se veut focalisée sur la facilité d'utilisation et l'accessibilité, pour permettre à une population éloignée du numérique de profiter des avantages d'une base de données culinaire et nutritionelle sur tous supports.

## 2. Périmètre fonctionnel

La première version de l’application web permet de saisir une recette à la main ou de l’importer à partir d’un scan ou d’une photo. La recette peut être manuscrite ou imprimée, par exemple dans un magazine, un livre ou un journal.

Chaque recette est enregistrée sous une forme structurée qui réunit les ingrédients, leurs quantités et les étapes de préparation. Les ingrédients et leurs quantités servent également à estimer les valeurs nutritionnelles de la recette.

### 2.1. Fonctionnalités incluses

**Première version — jalons 1 à 3**

- **Jalon 1 — Répertoire de recettes.** L’utilisateur peut créer un compte, se connecter, consulter le catalogue d’ingrédients et créer, consulter, modifier ou supprimer ses recettes personnelles. Les administrateurs habilités peuvent importer les données CIQUAL et gérer le catalogue de référence.
- **Jalon 2 — Numérisation des recettes.** L’utilisateur peut importer une recette manuscrite ou imprimée au format JPG ou PNG. L’application utilise l’API OpenAI pour transcrire le texte de la recette et en extraire les ingrédients, les quantités et les étapes. Elle enregistre la recette dans le répertoire si les données sont valides.
- **Jalon 3 — Nutrition et administration des recettes.** L’application calcule et affiche les valeurs nutritionnelles des recettes saisies ou numérisées. Les administrateurs habilités peuvent gérer les recettes enregistrées.

**Améliorations facultatives — jalon 4**

Une fois la première version validée, les améliorations suivantes peuvent être engagées selon le temps disponible.

- Consulter et modifier son profil.
- Rechercher et filtrer les recettes.
- Adapter une recette à un autre nombre de portions et recalculer les quantités.
- Obtenir des suggestions de recettes à partir des ingrédients indiqués par l’utilisateur.
- Ajouter des fonctions d’administration des utilisateurs et de gestion des catégories de recettes.

**Évolution hors jalons**

Le garde-manger personnel est une évolution possible, sans engagement de livraison. Les suggestions de recettes du jalon 4 ne dépendent pas de sa réalisation.

Voici une proposition pour le § 2.2, sans modifier le fichier.

### 2.2. Fonctionnalités exclues

Les fonctionnalités ci-dessous sont hors périmètre de la première version. Elles ne font pas non plus partie des améliorations prévues au jalon 4.

**Comptes utilisateurs**

- L’inscription ne demande pas d’adresse e-mail et ne comporte donc pas de confirmation par e-mail.
- La réinitialisation d’un mot de passe oublié n’est pas proposée.
- L’utilisateur ne peut pas supprimer son compte en libre-service. Cette opération reste réservée aux administrateurs habilités, depuis l’administration de Django.

**Import et numérisation des recettes**

- L’import direct depuis un fichier PDF ou une URL est exclu.
- L’application ne reconstitue pas de recette à partir de la photo d’un plat.
- Aucun écran de relecture ou de correction des données extraites n’est prévu avant leur enregistrement. L’utilisateur peut toutefois modifier la recette une fois enregistrée.

**Autres fonctionnalités**

- Créer ou gérer des listes de courses.
- Planifier des repas.
- Connecter l’application à des appareils de cuisine.
- Générer des images de recettes ou des vidéos d’instructions.

### 2.3. Priorisation des Fonctionnalités

#### 2.3.1. Méthode de priorisation

Développer seul une application  dans un temps limité demande de faire des choix. Afin de m'aider dans cette démarche et respecter les délais j'ai voulu utiliser la méthode MoSCoW, qui est plus simple à appréhender que des niveaux de priorisation comme haut, moyen, et bas.

#### 2.3.2. Niveaux de priorité

| Priorité        | Signification | Description                                                             |
| --------------- | ------------- | ----------------------------------------------------------------------- |
| Must have (M)   | Indispensable | Fonctionnalité nécessaire à la livraison d'une application viable.      |
| Should have (S) | Importante    | Fonctionnalité apportant une valeur importante, mais non indispensable. |
| Could have (C)  | Souhaitable   | Fonctionnalité pouvant être réalisée si le temps disponible le permet.  |
| Won't have (W)  | Non retenue   | Fonctionnalité exclue de cette version du projet.                       |

#### 2.3.3. Tableau de priorisation

| ID   | Domaine fonctionnel                    | Fonctionnalité                                                             | Priorité (MoSCoW)   | Justification                                                                                                                         |
| ---- | -------------------------------------- | -------------------------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| F01  | Administration                         | Gestion des utilisateurs                                                   | S                   | Facilite l'administration des comptes utilisateurs, mais son absence n'empêche pas le fonctionnement de l'application.                |
| F02  | Administration                         | Gestion des ingrédients de référence                                       | M                   | Indispensable pour disposer d'une base d'ingrédients fiable et exploitable lors de l'importation des recettes.                        |
| F03  | Administration                         | Gestion des recettes                                                       | M                   | Nécessaire pour administrer les recettes enregistrées et garantir la cohérence des données.                                           |
| F04  | Administration                         | Gestion des catégories de recettes                                         | S                   | Facilite l'organisation et le filtrage des recettes par catégorie, mais n'est pas indispensable à leur gestion.                       |
| F05  | Comptes utilisateurs                   | Inscription                                                                | M                   | Indispensable pour permettre aux utilisateurs de créer leur compte et de disposer d'un espace personnel.                              |
| F06  | Comptes utilisateurs                   | Authentification                                                           | M                   | Indispensable pour sécuriser l'accès aux espaces personnels des utilisateurs.                                                         |
| F07  | Comptes utilisateurs                   | Gestion du profil                                                          | S                   | Répond à un besoin de personnalisation, mais peut être reportée sans compromettre les fonctionnalités principales.                    |
| F08  | Ingrédients                            | Création d'un ingrédient                                                   | M                   | Indispensable pour intégrer des ingrédients absents de la base de données.                                                            |
| F09  | Ingrédients                            | Consultation d'un ingrédient                                               | M                   | Nécessaire pour accéder aux caractéristiques et aux informations nutritionnelles des ingrédients utilisés dans les recettes.          |
| F10  | Ingrédients                            | Modification d'un ingrédient                                               | M                   | Nécessaire pour corriger ou actualiser les informations relatives aux ingrédients et assurer la fiabilité des données.                |
| F11  | Ingrédients                            | Suppression d'un ingrédient                                                | M                   | Nécessaire pour supprimer les ingrédients erronés ou devenus inutiles, tout en préservant l'intégrité des recettes.                   |
| F12  | Numérisation                           | Importation d’une recette scannée ou photographiée                         | M                   | Répond directement à la problématique principale du projet.                                                                           |
| F13  | Numérisation/Intelligence artificielle | Transcription de recettes manuscrites ou imprimées                         | M                   | Indispensable pour réduire le temps consacré à la retranscription manuelle des recettes.                                              |
| F14  | Numérisation/Intelligence artificielle | Structuration des données extraites                                        | M                   | Indispensable pour permettre l'exploitation informatique des recettes importées.                                                      |
| F15  | Nutrition                              | Calcul des valeurs nutritionnelles                                         | M                   | Répond directement à l'objectif d'assistance nutritionnelle, qui constitue l'un des objectifs principaux du projet.                   |
| F16  | Recherche                              | Recherche multicritère des recettes                                        | S                   | Facilite la recherche et la consultation des recettes, mais peut être reportée sans compromettre les fonctionnalités principales.     |
| F17  | Recherche                              | Filtrage des recettes                                                      | S                   | Facilite la navigation au sein du répertoire de recettes, mais n'est pas indispensable à son fonctionnement.                          |
| F18  | Assistance culinaire                   | Suggestion de recettes à partir des ingrédients disponibles                | S                   | Répond à un besoin d'assistance culinaire, mais n'est pas indispensable à la conservation et à la gestion des recettes.               |
| F19  | Garde-manger                           | Gestion du garde-manger                                                    | C                   | Apporte une valeur ajoutée à l'assistance culinaire, mais peut être reportée à une version ultérieure.                                |
| F20  | Recettes                               | Création d'une recette                                                     | M                   | Indispensable pour permettre l'ajout manuel de recettes au répertoire personnel.                                                      |
| F21  | Recettes                               | Consultation d'une recette                                                 | M                   | Indispensable pour permettre aux utilisateurs de consulter et d'exploiter les recettes conservées.                                    |
| F22  | Recettes                               | Modification d'une recette                                                 | M                   | Indispensable pour corriger, compléter ou actualiser les recettes enregistrées, notamment après leur importation.                     |
| F23  | Recettes                               | Suppression d'une recette                                                  | M                   | Indispensable pour permettre aux utilisateurs de maîtriser le contenu de leur répertoire personnel.                                   |
| F24  | Recettes                               | Modification du nombre de portions                                         | S                   | Facilite l'adaptation des recettes au nombre de convives, mais peut être reportée.                                                    |
| F25  | Recettes                               | Recalcul automatique des quantités                                         | S                   | Évite les calculs manuels lors de la modification du nombre de portions, mais n'est pas indispensable à la consultation des recettes. |
| F26  | Organisation                           | Gestion des courses                                                        | W                   | Exclue afin de concentrer les efforts de développement sur la gestion et l'exploitation des recettes.                                 |
| F27  | Organisation                           | Planification des repas                                                    | W                   | Exclue afin de limiter le périmètre fonctionnel de la première version.                                                               |
| F28  | Intelligence artificielle              | Identification d'une recette à partir d'une photographie d'un plat         | W                   | Présente des difficultés techniques et des incertitudes quant à la fiabilité des résultats obtenus.                                   |
| F29  | Intégration                            | Intégration à des objets connectés                                         | W                   | Ne répond pas directement aux objectifs principaux du projet.                                                                         |
| F30  | Intelligence artificielle              | Génération d'images de recettes                                            | W                   | Apporte principalement une valeur illustrative qui n'est pas indispensable au projet.                                                 |
| F31  | Intelligence artificielle              | Génération de vidéos d'instructions culinaires                             | W                   | Présente une complexité technique importante au regard de sa contribution aux objectifs principaux du projet.                         |
| F32  | Numérisation                           | Vérification et correction des données extraites avant leur enregistrement | W                   | Permet de limiter les erreurs de transcription et d'améliorer la fiabilité des recettes et des calculs nutritionnels.                 |
| F33  | Numérisation/Intelligence artificielle | Lecture des recettes imprimées en colonnes ou en encadrés                  | M                   | Permet de respecter l’ordre des étapes et d’écarter les textes sans rapport avec la recette.                                          |
| F34  | Numérisation/Intelligence artificielle | Importation de recettes depuis un fichier PDF                              | W                   | Présente une complexité technique importante                                                                                          |
| F35  | Importation/Intelligence artificielle  | Importation de recettes depuis une URL                                     | W                   | Présente une complexité technique importante                                                                                          |
| F36  | Comptes utilisateurs                   | Réinitialisation d’un mot de passe oublié                                  | W                   | Aucun moyen de récupération ne permet de vérifier que la demande provient du titulaire du compte.                                   |
| F37  | Comptes utilisateurs                   | Suppression du compte en libre-service                                     | W                   | La suppression est réservée aux administrateurs habilités via l’administration Django.                                              |

## 3. Gestion du projet

### 3.1. Méthode de gestion du projet

Le projet est suivi en Kanban sur le [tableau Trello](https://trello.com/b/1bQb6u0a/cooking-assistant-suivi-cda). Chaque carte décrit une tâche, son résultat attendu et les critères qui permettent de la considérer comme terminée. Les sous-tâches peuvent figurer dans une liste de contrôle sur la même carte.

Les champs **Estimé (h)**, **Temps passé (h)** et **Reste à faire (h)** servent à suivre la charge selon les règles de la section 3.5.5. La revue hebdomadaire permet de faire le point sur les écarts et les blocages, puis d’ajuster l’ordre de traitement si nécessaire.

### 3.2. Responsabilités

Le porteur du projet réalise le travail, tient à jour le tableau Trello, vérifie les résultats et consigne les preuves de validation. Le référent est sollicité pour valider le périmètre du projet CDA. Lorsqu’une validation externe est prévue pour une tâche, le porteur du projet consigne son résultat sur la carte avant de la clôturer.

### 3.3. Backlog et états des tâches

Le backlog rassemble les tâches identifiées, qu’elles soient déjà rattachées à un jalon ou conservées pour plus tard. Il est mis à jour au fil du projet. L’ordre de traitement tient compte des priorités MoSCoW, des dépendances, du prochain jalon et du temps disponible. Les cartes hors jalons restent distinctes des travaux prévus pour la livraison.

| Colonne Trello | Signification |
|---|---|
| À faire | La tâche est identifiée, mais n’est pas encore prête à être commencée. |
| Prêt | Le résultat attendu est clair et les prérequis sont réunis. La tâche peut être commencée. |
| En cours | La réalisation de la tâche a commencé. |
| Bloqué | Un obstacle empêche d’avancer. La cause et la prochaine action de déblocage sont notées sur la carte. |
| À valider | La réalisation est achevée, mais le résultat doit encore être vérifié ou recevoir la validation prévue. Si une correction est nécessaire, la carte revient dans « En cours ». |
| Terminé | Le résultat a été vérifié et satisfait aux critères de la section 3.6. |

En cas de blocage, une autre tâche de la colonne « Prêt » peut être commencée en attendant sa résolution.


### 3.4. Jalons de livraison

La livraison du projet est organisée en trois jalons couvrant les fonctionnalités indispensables définies par la méthode MoSCoW. Un quatrième jalon peut être engagé en fonction du temps disponible après validation de la première version.

| Jalon | Périmètre | Critères de validation |
|---|---|---|
| **1. Répertoire de recettes utilisable** | Inscription et authentification (F05–F06), gestion du catalogue d’ingrédients (F02, F08–F11) et gestion des recettes personnelles (F20–F23). | Après inscription et connexion, une recette peut être créée avec des ingrédients du catalogue, puis consultée, modifiée et supprimée. Les opérations de gestion du catalogue sont vérifiées. |
| **2. Numérisation des recettes** | Importation, transcription et structuration des recettes manuscrites ou imprimées avec l’API OpenAI (F12–F14 et F33). | Pour chaque type de support, la fiche enregistrée reprend les ingrédients, les quantités, les unités et les étapes dans l’ordre de la recette d’origine. Les textes étrangers à la recette sont écartés. |
| **3. Première version livrable** | Calcul nutritionnel (F15), administration des recettes (F03) et validation des fonctionnalités indispensables. | Les valeurs nutritionnelles sont calculées et affichées pour les recettes saisies manuellement ou importées. Les opérations d’administration des recettes et les parcours des deux premiers jalons sont validés. |
| **4. Améliorations selon le temps disponible** | Recherche et filtrage (F16–F17), adaptation des portions (F24–F25), gestion du profil (F07), administration des utilisateurs et des catégories (F01, F04) et suggestions de recettes (F18). | Les fonctionnalités retenues sont validées selon leurs critères de recette. |

Un essai de transcription avec GPT-6.2 Sol sur des notes manuscrites et des pages de magazines, de livres et de journaux est prévu au premier jalon. Le parcours d’importation est intégré au jalon 2. Le garde-manger (F19), classé « Could have », peut faire l’objet d’une évolution ultérieure. Les fonctionnalités classées « Won’t have » restent hors du périmètre de cette version.

### 3.5. Estimations et suivi prévu/réalisé

#### 3.5.1. Hypothèses du chiffrage

Le projet est réalisé par une seule personne, dont la disponibilité varie de 5 à 10 heures par semaine. Cette disponibilité couvre la conception, le développement, les tests, les corrections et la rédaction du cahier des charges. La charge est exprimée en heures de travail. Le calendrier prévisionnel tient compte des variations de la disponibilité hebdomadaire.

La charge est estimée pour chaque carte du tableau Kanban dans Trello. Les estimations sont ensuite regroupées par lot et par jalon. L’estimation de chaque carte comprend la réalisation, les tests et les corrections.

Le chiffrage de la première version couvre les fonctionnalités « Must have » des trois premiers jalons. Les fonctionnalités « Should have » du quatrième jalon font l’objet d’une estimation distincte.

En cas d’incertitude, l’estimation de la charge peut être exprimée sous forme de fourchette, puis affinée.

#### 3.5.2. Répartition par lot et par carte

La charge prévisionnelle est établie à partir du champ **Estimé (h)** des cartes actives du [tableau Trello](https://trello.com/b/1bQb6u0a/cooking-assistant-suivi-cda). Les cartes sont regroupées par lot de travail. Chaque carte est comptabilisée une seule fois, y compris lorsqu’elle contribue à plusieurs jalons. Les sous-tâches sont comprises dans l’estimation de leur carte.

| Lot de travail | Première version (jalons 1 à 3) | Jalon 4 facultatif | Sous-total du lot |
|---|---|---|---:|
| Cadrage | `CAD-01` — Périmètre CDA (3 h) | — | **3 h** |
| Pilotage | `CAD-02` — Organisation du projet (5 h), `CAD-03` — Backlog initial (3 h) | — | **8 h** |
| Documentation | `DOC-02` — Rédaction du cahier des charges (8 h), `DOC-01` — Mise à jour de la documentation et preuves CDA (8 h) | — | **16 h** |
| Conception | `CON-01` — Parcours (16 h), `CON-02` — Architecture (4 h), `DAT-01` — Modèle de données (5 h) | — | **25 h** |
| Fondations | `ENV-01` — Environnement de développement et de test (6 h) | — | **6 h** |
| Qualité | `QUA-01` — Intégration continue et contrôles qualité (4 h) | — | **4 h** |
| Comptes utilisateurs | `CPT-01` — Inscription et authentification (16 h) | `CPT-02` — Gestion du profil (6 h) | **22 h** |
| Catalogue des ingrédients | `ING-01` — Import CIQUAL (12 h), `ING-02` — Consultation des ingrédients (5 h), `ING-03` — Création, modification et suppression des ingrédients (8 h) | — | **25 h** |
| Recettes | `REC-01` — Gestion des recettes personnelles (20 h) | `POR-01` — Adaptation des portions (8 h) | **28 h** |
| Numérisation | `NUM-01` — Importation (7 h), `NUM-02` — Transcription (13 h), `NUM-03` — Structuration et enregistrement (12 h) | — | **32 h** |
| Nutrition | `NUT-01` — Calcul nutritionnel (10 h) | — | **10 h** |
| Administration | `ADM-01` — Administration des recettes (4 h) | `ADM-02` — Administration des utilisateurs (4 h), `ADM-03` — Administration des catégories (4 h) | **12 h** |
| Validation | `SEC-01` — Vérifications de sécurité (6 h), `TST-01` — Tests et validation des jalons (8 h) | — | **14 h** |
| Déploiement | `OPS-01` — Livraison et exploitation (7 h) | — | **7 h** |
| Recherche | — | `REC-03` — Recherche multicritère et filtrage (8 h) | **8 h** |
| Assistance culinaire | — | `GAR-02` — Suggestions à partir des ingrédients disponibles (10 h) | **10 h** |
| **Total** | **190 h** | **40 h** | **230 h** |

L’estimation de `CON-01` est passée de 7 h à 16 h pour intégrer la conception graphique détaillée au chapitre 7.

Les cartes hors jalons sont chiffrées séparément. Leurs estimations sont provisoires et exclues de la charge de livraison.

| Lot de travail | Cartes hors jalons | Sous-total du lot |
|---|---|---:|
| Recettes | `REC-02` — Visibilité et photographies (24 h), `FAV-01` — Favoris (12 h) | **36 h** |
| Nutrition | `UNI-01` — Conversions complémentaires (12 h) | **12 h** |
| Assistance culinaire | `GAR-01` — Garde-manger (16 h) | **16 h** |
| Évolution technique | `EVO-04` — Étude de la migration vers AWS (40 h) | **40 h** |
| **Total hors jalons** | | **104 h** |

Les **190 h** de la première version et les **40 h** du jalon facultatif sont exprimées hors réserve. La répartition par jalon est détaillée en section 3.5.3 et la réserve de capacité en section 3.5.4.

#### 3.5.3. Répartition par jalon

La charge prévisionnelle de chaque jalon correspond à la somme des valeurs du champ **Estimé (h)** des cartes actives qui lui sont rattachées dans le [tableau Trello](https://trello.com/b/1bQb6u0a/cooking-assistant-suivi-cda). Les tâches qui s’étendent sur plusieurs jalons sont comptabilisées une seule fois, au jalon indiqué sur leur carte.

| Jalon | Travaux couverts | Nombre de cartes | Charge estimée |
|---|---|---:|---:|
| **1. Répertoire de recettes utilisable** | Cadrage, pilotage, documentation, conception, préparation de l’environnement, comptes utilisateurs, catalogue d’ingrédients et recettes personnelles. | 14 | **119 h** |
| **2. Numérisation des recettes** | Importation, transcription, structuration et enregistrement des recettes manuscrites ou imprimées. | 3 | **32 h** |
| **3. Première version livrable** | Calcul nutritionnel, administration des recettes, contrôles qualité, vérifications de sécurité, validation et livraison. | 6 | **39 h** |
| **Total de la première version** | **Jalons 1 à 3** | **23** | **190 h** |
| **4. Améliorations selon le temps disponible** | Profil, administration des utilisateurs et des catégories, recherche et filtrage, adaptation des portions et suggestions de recettes. | 6 | **40 h** |

La charge atteint **230 h** si le jalon 4 est réalisé dans son intégralité. Les cinq cartes classées **Hors jalons** représentent **104 h** et sont exclues de ce total. Les charges sont exprimées hors réserve de capacité, présentée en section 3.5.4.

#### 3.5.4. Réserve de capacité et calendrier

La livraison de la première version est prévue au **24 avril 2027**. Sur les vingt semaines environ qui précèdent cette échéance, une disponibilité variable de **5 à 10 heures par semaine** représente une capacité prévisionnelle de **100 à 200 h**. Cette capacité couvre l’ensemble des activités du projet, dont le développement, les tests, les corrections et la documentation.

La charge estimée des trois premiers jalons s’élève à **190 h**. Une réserve de **16 h** couvre les imprévus, notamment les difficultés de transcription et les corrections relevées pendant la validation. Le budget de la première version atteint ainsi **206 h**, soit **10 h 18 par semaine** en moyenne sur vingt semaines. Il dépasse de **6 h** la capacité haute estimée à **200 h**.

Le calendrier suit l’ordre des trois premiers jalons. L’essai du J1 permet de comparer les transcriptions aux images d’origine, en vérifiant en priorité les quantités, les unités, l’ordre de lecture et le signalement des passages illisibles. Les résultats servent à affiner l’estimation avant l’intégration au J2. Le jalon 4, facultatif, peut être engagé si la première version est validée et qu’une capacité suffisante reste disponible.

Le calendrier est révisé chaque semaine à partir du reste à faire indiqué sur les cartes Trello, des blocages et de la disponibilité des semaines suivantes. Si la charge restante dépasse la capacité disponible avant le 24 avril, le périmètre et le calendrier font l’objet d’un arbitrage, en donnant la priorité aux fonctionnalités indispensables.

#### 3.5.5. Suivi prévu/réalisé

Le suivi de la charge est effectué en heures à partir de trois champs renseignés sur chaque carte Trello.

| Champ | Utilisation |
|---|---|
| **Estimé (h)** | Charge prévue au moment de la planification. Elle sert de référence pour mesurer l’écart. |
| **Temps passé (h)** | Nombre d’heures effectivement consacrées à la carte depuis son démarrage. Le cumul est mis à jour après chaque séance de travail. |
| **Reste à faire (h)** | Estimation du travail encore nécessaire pour satisfaire les critères de validation de la carte. Elle est réévaluée selon l’avancement et les difficultés rencontrées. |

La charge prévisionnelle d’une carte correspond à la somme du **temps passé** et du **reste à faire**. L’écart prévisionnel est obtenu en retranchant l’**estimation initiale** de cette somme. Un écart positif indique un dépassement prévu. À la clôture de la carte, le reste à faire est ramené à zéro et l’écart définitif correspond à la différence entre le temps passé et la charge estimée.

Une revue hebdomadaire regroupe les charges et les écarts par jalon. Elle permet de comparer le travail restant à la capacité disponible jusqu’à l’échéance, d’identifier les tâches susceptibles de retarder la livraison et, si nécessaire, d’ajuster l’ordre de traitement des cartes. Les écarts qui affectent un jalon sont documentés avec leur cause et la décision prise.



### 3.6. Définition d’une tâche terminée

Une carte dont la réalisation est achevée reste dans « À valider » tant que le résultat doit être vérifié ou qu’une validation prévue est en attente. Si la vérification révèle une correction à faire, la carte revient dans « En cours ».

La carte passe dans « Terminé » lorsque toutes les conditions suivantes sont remplies.

- **Le résultat attendu est disponible.** Les sous-tâches nécessaires sont achevées. Le code ou le document est enregistré dans le dépôt lorsque la tâche le prévoit.
- **Les critères de validation de la carte sont satisfaits.** Les tests ou la relecture applicables ont été réalisés. Toute correction apportée à la suite d’une vérification est à son tour contrôlée.
- **Le résultat de la vérification est consigné sur la carte.** Selon la tâche, il peut s’agir d’une note de relecture, d’un résultat de test ou d’un lien vers le document ou la modification vérifiés.
- **Le suivi de la charge est renseigné dans Trello.** Le champ **Temps passé (h)** contient le total réellement consacré à la tâche et le champ **Reste à faire (h)** est renseigné à **0**, sans laisser le champ vide.

Dans le cadre du développement individuel, la vérification est réalisée par la personne chargée du projet. Lorsqu’une validation externe est prévue, la carte est clôturée après réception et consignation de cette validation.

## 4. Spécifications fonctionnelles détaillées

### 4.1. Authentification et comptes utilisateurs

#### 4.1.1. Inscription, connexion et profil

À l’ouverture de l’application, l’utilisateur peut s’inscrire ou se connecter. L’inscription, la connexion et la déconnexion relèvent du jalon 1. La gestion du profil relève du jalon 4.

**Inscription**

L’option « S’inscrire » ouvre un formulaire qui demande un nom d’utilisateur et un mot de passe.

Le nom d’utilisateur est obligatoire et limité à 30 caractères. Seuls les lettres non accentuées de `A` à `Z` et de `a` à `z`, ainsi que les chiffres de `0` à `9`, sont acceptés. Le nom d’utilisateur doit être unique, sans distinction entre majuscules et minuscules. Par exemple, si `Camille` est déjà utilisé, l’inscription avec `camille` est refusée.

Le mot de passe doit comporter au moins 15 caractères. Il peut contenir des majuscules, des minuscules, des chiffres et des symboles, sans qu’aucune de ces catégories soit obligatoire. Le mot de passe doit être saisi à l’identique dans les deux champs prévus à cet effet. Des indications s’affichent au fur et à mesure de la saisie pour signaler si la longueur minimale est respectée. Après validation du formulaire, l’utilisateur est redirigé vers la page d’accueil en mode connecté.

**Connexion**

L’option « Se connecter » ouvre un formulaire qui demande le nom d’utilisateur et le mot de passe. Le nom d’utilisateur est comparé sans distinction entre majuscules et minuscules. Ainsi, `Camille` et `camille` désignent le même compte. Si les identifiants sont incorrects, un message d’erreur invite l’utilisateur à réessayer. Si les identifiants sont corrects, l’utilisateur est redirigé vers la page d’accueil en mode connecté.

**Déconnexion**

L’option « Se déconnecter » met fin à la session en cours. L’utilisateur doit alors se reconnecter pour accéder à son espace personnel.

**Profil**

Une fois connecté, l’utilisateur a accès à l’ensemble de la partie publique du site. Le bouton « Profil » ouvre un formulaire dont tous les champs sont facultatifs.

- Une photo de profil.
- Le nom et le prénom, chacun dans un champ de texte.
- La ville, dans un champ avec autocomplétion qui propose des villes françaises.
- L’âge, dans un champ numérique libre.
- Le type de cuisine préféré, dans un champ de texte.

Chaque modification d’un champ déclenche un enregistrement automatique. Une fois l’enregistrement confirmé, le message « Modification enregistrée » s’affiche et la nouvelle valeur reste disponible après rechargement de la page.

En cas d’échec, un message indique que la modification n’a pas été enregistrée. La dernière valeur enregistrée est conservée et la saisie reste visible dans le formulaire pour permettre de la corriger ou de réessayer.

#### 4.1.2. Réinitialisation du mot de passe

La réinitialisation d’un mot de passe oublié est exclue du périmètre de la première version. L’inscription ne demande pas d’adresse e-mail et aucun autre moyen de récupération n’est associé au compte. Le nom d’utilisateur seul ne permet pas de vérifier que la demande provient du titulaire.

Cette fonctionnalité est reportée afin de prioriser les parcours indispensables à la première livraison. En cas d’oubli du mot de passe, la récupération du compte n’est donc pas disponible dans cette version.

#### 4.1.3. Suppression du compte

La suppression d’un compte en libre-service est hors périmètre. Aucun parcours n’est prévu dans l’interface Angular et aucune opération de suppression n’est exposée dans l’API destinée aux utilisateurs.

La suppression d’un compte reste réservée aux administrateurs habilités, depuis l’interface d’administration de Django.

### 4.2. Catalogue des ingrédients — J1

#### 4.2.1. Format du fichier d'import

Le catalogue d’ingrédients de référence est alimenté par un classeur Excel (`.xlsx`) préparé à partir de la [table CIQUAL de l’Anses](https://doi.org/10.57745/RDMHWY). Ce classeur se distingue du fichier source par ses en-têtes. Il contient une feuille nommée `Ingredients`, avec une ligne d’en-têtes suivie d’une ligne par ingrédient. L’ordre des colonnes est libre.

**Colonnes obligatoires**

Le tableau relie l’onglet « composition nutritionnelle » du classeur brut CIQUAL 2025 à la feuille d’import `Ingredients` et au MCD. Les lettres indiquent les positions dans le classeur brut, pas dans la feuille d’import.

| Colonne CIQUAL 2025 | En-tête dans `Ingredients` | Champ du MCD | Valeur par ingrédient |
|---|---|---|---|
| G — `alim_code` | `code_ciqual` | Ingrédient · Code CIQUAL | Obligatoire |
| H — `alim_nom_fr` | `designation_fr` | Ingrédient · Désignation française | Obligatoire |
| D — `alim_grp_nom_fr` | `groupe_alimentaire` | Groupe alimentaire · Libellé | Obligatoire |
| K — Énergie, règlement UE n° 1169/2011 (kcal/100 g) | `energie_kcal_100g` | Ingrédient · Énergie en kcal pour 100 g | Peut être inconnue |
| P — Protéines, N × 6,25 (g/100 g) | `proteines_g_100g` | Ingrédient · Protéines en g pour 100 g | Peut être inconnue |
| Q — Glucides (g/100 g) | `glucides_g_100g` | Ingrédient · Glucides en g pour 100 g | Peut être inconnue |
| R — Lipides (g/100 g) | `lipides_g_100g` | Ingrédient · Lipides en g pour 100 g | Peut être inconnue |

Le `code_ciqual` est conservé comme texte pour préserver les éventuels zéros initiaux. Les colonnes K et P sont retenues ensemble, car le calcul de l’énergie en K utilise la teneur en protéines calculée avec le facteur 6,25, donnée en P. [Documentation CIQUAL 2025, § 3.3.6](https://ciqual.anses.fr/cms/sites/default/files/inline-files/Table%20Ciqual%202025%20doc%20FR_2025_11_19.pdf#page=12)

Les quatre colonnes nutritionnelles doivent être présentes même lorsque certaines valeurs sont inconnues. Une valeur inconnue n’est pas assimilée à zéro (voir § 4.3.3).

**Colonnes facultatives**

Aucune autre colonne n’est lue au jalon 1. Les colonnes supplémentaires peuvent être conservées dans le classeur, mais leurs données ne sont pas importées.

**Déclenchement de l’import**

Au jalon 1, l’import manuel est prévu depuis l’interface d’administration de Django ([ING-01](https://trello.com/c/jR0Q6EKr)). Un administrateur habilité sélectionne le classeur et renseigne la version ou la date de publication des données CIQUAL avant de lancer l’import. Aucune commande d’import dédiée n’est prévue dans ce parcours.

#### 4.2.2. Validation, lignes invalides et doublons

- **Classeur.** L’import est refusé si le fichier est illisible, si la feuille `Ingredients` ou une colonne obligatoire manque, si un en-tête obligatoire est répété ou si le classeur ne contient aucune donnée. Les lignes vides sont ignorées.
- **Lignes invalides.** Une ligne est invalide si le code CIQUAL, le nom ou le groupe manque, ou si une valeur nutritionnelle est négative ou non reconnue (voir § 4.3.3). Le rapport indique la ligne Excel, la colonne et le motif de l’erreur.
- **Doublons.** Les lignes sont comparées par code CIQUAL, après retrait des espaces autour du code. Si leurs données sont identiques, une seule ligne est importée et le doublon est signalé. Si elles diffèrent, l’import est bloqué et les lignes en conflit sont signalées.
- **Enregistrement.** Le classeur est vérifié avant toute modification. Si une erreur bloque l’import, le catalogue reste intact. Sinon, toutes les modifications sont enregistrées ensemble et le rapport récapitule le résultat.


#### 4.2.3. Mise à jour et ingrédients absents

- **Code CIQUAL.** Un nouveau code crée un ingrédient. Un code existant met à jour l’ingrédient sans changer son identifiant, sa photo ni ses liens avec les recettes. Si l’ingrédient était désactivé, il est réactivé.
- **Import partiel, par défaut.** Les ingrédients absents du fichier restent inchangés.
- **Import complet, sur confirmation.** Ce mode est réservé à un fichier contenant l’intégralité du catalogue CIQUAL. Avant confirmation, l’application indique combien d’ingrédients CIQUAL absents du fichier seront désactivés.
- **Ingrédients désactivés.** Ils ne sont pas supprimés. Ils restent visibles dans les recettes qui les utilisent, avec leurs dernières valeurs nutritionnelles, mais ne peuvent plus être sélectionnés pour de nouvelles lignes.

#### 4.2.4. Consultation et gestion des ingrédients

### 4.3. Calcul nutritionnel — J3

#### 4.3.1. Unités autorisées dans la première version

- Chaque ingrédient est saisi avec une quantité décimale strictement positive, en grammes (`g`) ou en kilogrammes (`kg`). Le calcul utilise les grammes (`1 kg = 1 000 g`).
- Les mesures en volume (millilitres, cuillères) et les quantités à la pièce ne sont pas prises en charge dans la première version.

#### 4.3.2. Calcul et arrondis

- **Par ingrédient.** Calculer séparément l’énergie (kcal), les protéines, les glucides et les lipides (g). Pour chaque valeur, appliquer `masse en g × valeur CIQUAL pour 100 g ÷ 100`.
- **Par recette et par portion.** Additionner les contributions des ingrédients, puis diviser le total non arrondi par le nombre de portions.
- **À l’affichage.** Utiliser un calcul décimal sans arrondi intermédiaire. Arrondir séparément le total et la valeur par portion à la kcal entière et au dixième de gramme pour les macronutriments. À mi-chemin, arrondir vers le haut. Ainsi, `0,50 kcal` pour deux portions s’affiche comme `1 kcal` au total et `0 kcal` par portion.
- **Après un import CIQUAL validé.** Les calculs des recettes concernées utilisent les nouvelles valeurs.

#### 4.3.3. Valeurs CIQUAL manquantes

- Une cellule vide, la mention « traces » ou une valeur sous un seuil (par exemple `< 0,1`) est traitée comme inconnue. Un zéro explicite reste égal à zéro.
- Si une valeur manque pour au moins un ingrédient, afficher « Non disponible » pour cette valeur, au total et par portion. Les autres valeurs restent calculables si leurs données sont complètes. La recette peut être enregistrée.
- Si un filtre nutritionnel du jalon 4 est utilisé, les recettes dont la valeur filtrée est inconnue sont exclues des résultats.

### 4.4. Recherche et consultation des recettes

La consultation des recettes personnelles est disponible dès le jalon 1. La recherche multicritère et le filtrage sont des améliorations facultatives du jalon 4 ([REC-03](https://trello.com/c/4LzoaJgh)). La recherche porte sur les recettes personnelles de l’utilisateur connecté. Le catalogue public et les favoris ne font pas partie de ce périmètre.

<a name="441-critères-disponibles-au-lot-1"></a>

#### 4.4.1. Critères disponibles au jalon 4

- **Titre.** Rechercher un titre complet ou partiel, sans distinction de casse ni d’accents.
- **Catégorie et ingrédients.** Sélectionner une catégorie parmi celles disponibles et un ou plusieurs ingrédients du catalogue.
- **Temps de préparation.** Fixer une durée maximale en minutes, hors cuisson.
- **Nutrition par portion.** Fixer un minimum, un maximum ou les deux pour l’énergie (kcal), les protéines, les glucides ou les lipides (g).

#### 4.4.2. Combinaison des critères

- Le serveur ne renvoie que les recettes qui satisfont tous les critères renseignés et contiennent tous les ingrédients sélectionnés. Les champs laissés vides n’ajoutent aucun filtre.
- Les bornes de durée et de nutrition sont inclusives. Les filtres nutritionnels utilisent les valeurs avant arrondi et excluent les recettes dont la valeur filtrée est inconnue (§ 4.3.3).
- Sans filtre actif, la liste affiche les recettes personnelles. Si aucune recette ne correspond, un message l’indique et propose de réinitialiser les critères.

#### 4.4.3. Tri et présentation des résultats

- **Tri.** Afficher les titres de A à Z par défaut, sans distinction de casse ni d’accents. Proposer aussi un tri croissant par temps de préparation ou par énergie par portion. Pour le tri par énergie, utiliser les valeurs avant arrondi et placer les valeurs inconnues à la fin.
- **Égalités et pagination.** En cas d’égalité, départager les recettes par titre, puis par identifiant croissant. Conserver les critères et le tri lors d’un changement de page.
- **Résultats.** Présenter chaque recette avec son titre, son temps de préparation et ses valeurs nutritionnelles par portion. Chaque résultat donne accès à la fiche de la recette.

### 4.5. Gestion des recettes personnelles — J1

Au J1, l’utilisateur connecté peut créer, consulter, modifier et supprimer ses propres recettes ([REC-01](https://trello.com/c/EzTIEg2K)). Il enregistre le nombre de portions prévu par la recette. Le recalcul automatique des quantités pour un autre nombre de portions relève du J4 facultatif (§ 4.5.6).

#### 4.5.1. Propriétés d'une recette

- **Informations obligatoires.** Un titre, une catégorie parmi celles proposées, un temps de préparation en minutes entières (zéro accepté) et un nombre entier de portions strictement positif.
- **Ingrédients et étapes.** Au moins un ingrédient du catalogue, avec une quantité positive en `g` ou en `kg` pour l’ensemble de la recette, et au moins une étape contenant une instruction. Les étapes sont ordonnées.
- **Informations facultatives.** Une description, un temps de cuisson en minutes entières (zéro accepté) et un pays d’origine.
- **Données attribuées par le système.** Un identifiant unique et le compte propriétaire. Les valeurs nutritionnelles sont calculées au J3 selon le § 4.3.

#### 4.5.2. Actions dans « Mes recettes »

- **Créer et consulter.** L’utilisateur saisit une recette, l’enregistre et accède à sa fiche. Il retrouve ses recettes dans « Mes recettes ».
- **Modifier.** Le formulaire reprend les données enregistrées. L’utilisateur peut les corriger, ajouter ou retirer des ingrédients et réordonner les étapes.
- **Supprimer.** L’application demande une confirmation avant de retirer la recette.

#### 4.5.3. Règles de gestion

- Dans « Mes recettes », seul le propriétaire peut consulter, modifier ou supprimer sa recette, y compris par accès direct à la fiche. L’administration des recettes relève du § 4.7.1.
- Le serveur vérifie les données avant l’enregistrement. En cas d’erreur, le formulaire conserve la saisie et indique les champs à corriger. Une modification refusée laisse la recette enregistrée intacte.
- Un ingrédient désactivé peut rester sur une ligne existante, mais il ne peut pas être ajouté à une nouvelle ligne (§ 4.2.3).

#### 4.5.4. Affichage de la fiche recette

- Afficher le titre, la catégorie, le temps de préparation, le nombre de portions, les ingrédients avec leurs quantités et unités, puis les étapes dans l’ordre. Afficher les informations facultatives lorsqu’elles sont renseignées.
- Le propriétaire accède aux actions de modification et de suppression depuis la fiche. Au J3, la fiche affiche aussi les valeurs nutritionnelles pour la recette entière et par portion (§ 4.3).

#### 4.5.5. Effets de la suppression d’une recette

- Après confirmation, la recette disparaît de « Mes recettes » et sa fiche n’est plus accessible par son lien direct.
- La suppression n’affecte ni les ingrédients du catalogue ni les autres recettes qui les utilisent.

#### 4.5.6. Adaptation des portions — J4 facultatif

- **Sélecteur.** La fiche affiche d’abord le nombre de portions enregistré. L’utilisateur peut choisir un autre entier strictement positif ou revenir au nombre d’origine. Une saisie invalide affiche un message et conserve le dernier résultat valide.
- **Recalcul.** Repartir des quantités enregistrées à chaque changement et conserver leurs unités. Appliquer `quantité adaptée = quantité d’origine × portions choisies ÷ portions d’origine`. Par exemple, `300 g` pour `4` portions donnent `450 g` pour `6` portions.
- **Nutrition.** Adapter le total dans la même proportion, sans changer les valeurs par portion ni les mentions « Non disponible ». Appliquer les règles d’arrondi du § 4.3.2 à l’affichage.
- **Effet temporaire.** Le changement ne modifie ni la recette enregistrée, ni les étapes, ni les durées. Ce parcours ne dépend pas du garde-manger ([POR-01](https://trello.com/c/vr4VKdFs)).

### 4.6. Numérisation des recettes — J2

#### 4.6.1. Import d’une recette à partir d’une image

- L’utilisateur connecté téléverse un scan ou une photo au format **JPG ou PNG**. Il utilise le même formulaire pour une note manuscrite et pour une recette imprimée dans un magazine, un livre ou un journal.
- Avant de lancer l’import, il peut renseigner les informations obligatoires qui ne figurent pas sur l’image, par exemple la catégorie ou le nombre de portions.
- L’interface indique avant le lancement de l’import que l’image sera transmise à OpenAI pour la transcription et l’extraction des données de la recette.
- Si le fichier est refusé ou si le téléversement échoue, l’application indique le motif et permet de réessayer.

#### 4.6.2. Transcription de la recette

- Django transmet l’image à l’API Responses d’OpenAI. Le modèle GPT-6.2 Sol reçoit pour consigne de transcrire la recette manuscrite ou imprimée et de signaler les éléments illisibles sans inventer de mots ni de quantités.
- Sur une page imprimée, le modèle suit l’ordre de lecture des colonnes et tient compte des encadrés liés à la recette, par exemple une liste d’ingrédients en marge. Il ignore les publicités, les numéros de page et les articles sans rapport avec la recette.
- Si plusieurs recettes figurent sur l’image, l’application demande à l’utilisateur de recadrer l’image sur une seule recette et de la renvoyer. Aucune recette n’est enregistrée.
- Si un passage illisible empêche de poursuivre ou si l’API ne renvoie pas de résultat exploitable, l’import s’arrête sans enregistrer de recette. L’application indique le motif et permet à l’utilisateur de réessayer, de choisir une autre image ou de saisir la recette manuellement.

#### 4.6.3. Structuration et enregistrement de la recette

- L’API renvoie les ingrédients, les quantités, les unités et les étapes ordonnées dans un format JSON structuré. Django complète si nécessaire les données avec les informations fournies au lancement de l’import, associe les ingrédients au catalogue et applique les mêmes règles de validation que pour une recette saisie à la main (§ 4.5).
- Si une donnée obligatoire manque, si un ingrédient ne peut pas être associé au catalogue ou si une unité n’est pas acceptée, l’application indique le blocage et n’enregistre pas la recette.
- Si la recette est valide, l’application l’enregistre directement dans **« Mes recettes »** et ouvre sa fiche. Il n’y a pas d’écran de relecture avant l’enregistrement. La recette peut être modifiée ensuite.

### 4.7. Administration

Les opérations d’administration passent par Django Admin et sont réservées aux comptes habilités pour chaque opération (§ 10.1). Au J1, l’administration du catalogue et l’import CIQUAL sont traités au § 4.2.

#### 4.7.1. Administration des recettes — J3

- Un administrateur habilité peut consulter, modifier et supprimer les recettes enregistrées ([ADM-01](https://trello.com/c/aN6DmLnl)).
- Les modifications respectent les règles de saisie du § 4.5. Une suppression demande une confirmation. Un compte non habilité ne peut pas accéder à ces opérations.

#### 4.7.2. Administration des utilisateurs et des catégories de recettes — J4 facultatif

- **Utilisateurs.** Consulter les comptes et gérer leurs droits selon la matrice du § 10.1. La suppression d’un compte reste réservée aux administrateurs habilités, sans parcours en libre-service (§ 4.1.3). [ADM-02](https://trello.com/c/HfSxaUxP)
- **Catégories.** Ajouter ou renommer une catégorie et retirer celles qu’aucune recette n’utilise. Une catégorie encore utilisée ne peut pas être retirée. [ADM-03](https://trello.com/c/q3XwoxCl)

### 4.8. Suggestions de recettes — J4 facultatif

L’application propose à l’utilisateur connecté des recettes de son répertoire à partir des ingrédients qu’il indique. Ce parcours ne dépend ni du garde-manger ni de l’adaptation des portions. [GAR-02](https://trello.com/c/j3db4AM3)

#### 4.8.1. Saisie des ingrédients disponibles, sans garde-manger

- Sélectionner les ingrédients dans le catalogue. Si la quantité disponible est connue, la renseigner en `g` ou en `kg`.
- La sélection sert uniquement à la recherche en cours et ne crée pas de stock. Si aucun ingrédient n’est sélectionné, inviter l’utilisateur à en ajouter.

#### 4.8.2. Comparaison avec les ingrédients des recettes

- Comparer les ingrédients par leur identifiant. Si un ingrédient apparaît sur plusieurs lignes, additionner les quantités requises en grammes, pour le nombre de portions enregistré dans la recette.
- Un ingrédient non sélectionné est considéré comme manquant. Si la quantité disponible est inférieure au besoin, calculer la différence. Si la quantité est inconnue ou non comparable, la signaler comme « Quantité à vérifier ».

#### 4.8.3. Affichage des suggestions et des ingrédients manquants

- Afficher d’abord les recettes dont tous les besoins sont couverts. Afficher ensuite celles qui partagent au moins un ingrédient avec la sélection et demandent un complément ou une vérification.
- Indiquer les ingrédients manquants, la quantité à compléter lorsqu’elle peut être calculée et les quantités à vérifier. Chaque suggestion donne accès à la fiche de la recette.
- Si aucune recette ne correspond aux ingrédients indiqués, afficher un message et laisser l’utilisateur modifier sa sélection.

## 5. Arborescence du site

Le site distingue les pages accessibles sans compte, l’espace personnel après connexion et l’administration réservée aux comptes habilités.

```text
Site
├── Accès sans compte
│   ├── Accueil
│   ├── S’inscrire — J1
│   └── Se connecter — J1
│
├── Espace personnel — après connexion
│   ├── Mes recettes — J1
│   │   ├── Liste des recettes (recherche et filtres au J4 facultatif)
│   │   ├── Créer une recette
│   │   ├── Fiche recette (nutrition au J3, adaptation des portions au J4 facultatif)
│   │   ├── Modifier une recette
│   │   └── Importer une recette depuis une image — J2
│   ├── Catalogue des ingrédients — J1
│   │   ├── Liste des ingrédients
│   │   └── Fiche ingrédient
│   └── Suggestions de recettes — J4 facultatif
│
└── Administration Django — accès réservé
    ├── Catalogue de référence et import CIQUAL — J1
    ├── Administration des recettes — J3
    └── Gestion complémentaire des comptes et des catégories — J4 facultatif
```

- **Menu du compte.** L’action « Se déconnecter » est disponible dès le J1. Le lien « Profil » est ajouté si le J4 est engagé.
- **Fiche recette.** La suppression se fait depuis la fiche, après confirmation. Les valeurs nutritionnelles s’ajoutent à la fiche au J3, sans entrée distincte dans le menu.

## 6. Architecture technique

### 6.1. Technologies retenues

| Composant | Choix technique |
|---|---|
| Interface utilisateur | Angular et TypeScript, avec Angular Router pour la navigation. |
| Serveur applicatif et API | Python et Django 5.2. Django REST Framework (DRF) expose à Angular une API REST au format JSON. |
| Base de données relationnelle | PostgreSQL, accessible par Django via Psycopg 3. Il conserve les comptes, le catalogue des ingrédients et les recettes validées. La configuration de développement est préparée avec Docker Compose dans la branche `chore/configure-postgresql`. |
| Base de données documentaire — J2 | MongoDB, accessible depuis Django via PyMongo, pour conserver et consulter le journal des tentatives de transcription OpenAI. |
| Authentification | Sessions Django par cookie et protection CSRF des requêtes d’écriture. |
| Administration | Django Admin pour les opérations réservées aux comptes habilités, dont l’import du catalogue CIQUAL. |
| Import du catalogue CIQUAL — J1 | `openpyxl` pour lire le classeur `.xlsx`. Les données sont validées par Django avant leur enregistrement. |
| Numérisation des recettes — J2 | GPT-6.2 Sol (`gpt-6.2-sol`) via l’API Responses d’OpenAI. Le modèle analyse l’image JPG ou PNG et renvoie les données extraites selon un schéma JSON défini par l’application. [Documentation du modèle](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |

Django appelle l’API OpenAI depuis le serveur. La clé API est fournie par l’environnement du serveur. Elle n’est ni exposée au navigateur ni enregistrée dans le dépôt Git. Le modèle produit les données extraites. Django les rapproche du catalogue, applique les règles métier et n’enregistre dans PostgreSQL que les recettes validées (§ 4.6).

### 6.2. Architecture applicative

**Interface et API.** Angular gère la navigation, les formulaires et l’affichage des résultats et des erreurs. Il communique avec l’API Django REST Framework sous `/api/`, sur la même origine que l’interface. Django Admin est accessible sous `/admin/`. Le navigateur ne communique directement ni avec les bases de données ni avec OpenAI.

**Validation et droits d’accès.** Django valide les données et contrôle les droits côté serveur. Dans « Mes recettes », il limite les consultations et les modifications aux recettes de l’utilisateur connecté, y compris lors d’un accès direct à une fiche. Les opérations d’administration sont réservées aux comptes habilités (§ 10.1).

**J1 — Catalogue et recettes.** PostgreSQL conserve les comptes, le catalogue des ingrédients et les recettes. L’import CIQUAL est déclenché depuis Django Admin. Le serveur vérifie le classeur avant toute écriture et applique les mises à jour dans une seule transaction. Si l’import échoue, le catalogue reste inchangé.

**J2 — Numérisation et journal des tentatives.** Après avoir accepté une image JPG ou PNG, Django crée un document de tentative dans MongoDB. Un module Python côté serveur envoie l’image à GPT-6.2 Sol via l’API Responses d’OpenAI. Django met à jour le document avec la date, le compte à l’origine de l’import, le modèle, la version du schéma et l’identifiant de réponse OpenAI lorsqu’il est disponible. Le journal conserve les données extraites **avant toute transformation**, ainsi que le résultat de la validation ou le motif de l’échec.

Django rapproche ensuite les ingrédients du catalogue et applique les mêmes règles que pour une recette saisie à la main. Si la recette est valide, il l’enregistre dans **PostgreSQL** avec l’identifiant de la tentative, puis ouvre sa fiche. En cas de refus, la trace reste dans **MongoDB**, mais aucune recette partielle n’est créée. PostgreSQL reste la référence pour savoir si la recette a été enregistrée. Si le journal ne peut pas être écrit, l’import s’arrête et la saisie manuelle reste disponible.

Le journal est consultable uniquement par les comptes habilités. Il ne conserve ni l’image d’origine ni la réponse API complète. Sa durée de conservation et les modalités de purge lors de la suppression d’une recette ou d’un compte restent à préciser.

**J3 — Calcul nutritionnel.** Django calcule les valeurs pour la recette entière et par portion à partir des quantités enregistrées et des données CIQUAL courantes. Les résultats arrondis ne sont pas stockés. Une mise à jour du catalogue est ainsi prise en compte dès la consultation suivante (§ 4.3).

### 6.3. Modèle de données prévisionnel

PostgreSQL conserve les comptes, le catalogue des ingrédients et les recettes validées. MongoDB conserve le journal des tentatives de transcription, y compris celles qui n’aboutissent à aucune recette.

**Modèle relationnel — PostgreSQL**

| Entité | Données et relations principales |
|---|---|
| **Utilisateur** | Identifiant, nom d’utilisateur unique sans distinction de casse et mot de passe haché par Django. |
| **Groupe alimentaire** | Identifiant, libellé unique et description textuelle facultative (`grp_description`). Un groupe peut classer plusieurs ingrédients. |
| **Ingrédient** | Identifiant, groupe alimentaire, désignation française, code CIQUAL, état actif ou désactivé et référence de photo facultative. Les valeurs d’énergie, de protéines, de glucides et de lipides sont exprimées pour 100 g. Une valeur inconnue est distincte de zéro. |
| **Catégorie de recette** | Identifiant, libellé unique et description textuelle facultative (`cat_rec_description`). Une catégorie peut regrouper plusieurs recettes. |
| **Recette** | Identifiant, propriétaire, catégorie, titre, durée de préparation en minutes et nombre de portions strictement positif. Description, durée de cuisson et pays d’origine facultatifs. Au J2, identifiant de tentative renseigné uniquement pour les recettes importées. |
| **Ligne d’ingrédient** | Lien entre une recette et un ingrédient, avec une quantité décimale strictement positive en `g` ou `kg`. Un ingrédient peut figurer sur plusieurs lignes d’une même recette. |
| **Étape de préparation** | Instruction non vide et position unique dans la recette. |

Le code CIQUAL est stocké sous forme de texte pour préserver les zéros initiaux. Il est obligatoire lors d’un import CIQUAL et unique lorsqu’il est renseigné. Sa présence pour les ingrédients ajoutés hors CIQUAL reste à préciser (§ 4.2).

Django vérifie qu’une recette comporte au moins une ligne d’ingrédient et une étape, puis enregistre l’ensemble dans une seule transaction PostgreSQL. Supprimer une recette retire ses lignes et ses étapes, sans modifier le catalogue. Un ingrédient désactivé reste lié aux recettes existantes. Au J3, les totaux nutritionnels sont calculés à partir des données courantes et ne sont pas stockés.

**Journal des tentatives — MongoDB, à partir du J2**

La collection `tentatives_transcription` contient un document par tentative d’import, créé après acceptation de l’image et avant l’appel à OpenAI. Le document est identifié par un UUID (`_id`) généré par Django. Il conserve l’identifiant du compte initiateur, la date de début, la date de fin lorsqu’elle est connue, le modèle utilisé et la version du schéma d’extraction. Lorsqu’ils sont disponibles, Django ajoute l’identifiant de réponse OpenAI et les données extraites avant transformation. En cas d’échec ou de refus, il consigne le motif. Le journal ne conserve ni l’image d’origine ni la réponse API complète.

Le statut distingue une tentative en cours, un échec de transcription, un refus de validation et une validation réussie. La tentative reste dans le journal même si aucune recette n’est créée.

**Lien entre une tentative et une recette**

Une tentative peut produire zéro ou une recette. Dans PostgreSQL, le champ `tentative_transcription_id` contient l’UUID du document MongoDB. Il est vide pour une recette saisie à la main et unique lorsqu’il est renseigné. Django vérifie que le compte qui a lancé la tentative est bien le propriétaire de la recette. Il n’y a pas de clé étrangère ni de transaction commune entre les deux bases.

Une validation réussie dans MongoDB indique que les données ont passé les contrôles. Seule la présence de la recette dans PostgreSQL confirme son enregistrement. La purge du document MongoDB ne supprime pas la recette validée. La durée de conservation des tentatives et les règles de purge lors de la suppression d’une recette ou d’un compte restent à préciser.

## 7. Identité graphique et ergonomie

### 7.1. Analyse comparative des interfaces

Cette comparaison visuelle de cinq plateformes de cuisine et de nutrition aide à définir la présentation des recettes et des données nutritionnelles de CookingAssistant.

| Plateforme | Identité visuelle | Points forts | Limites |
|---|---|---|---|
| **[Allrecipes](https://www.allrecipes.com/)** | Orange et blanc, grandes photographies et grilles de recettes. | Cartes attractives, notes et temps de préparation visibles. | Densité des contenus et sollicitations promotionnelles. |
| **[Serious Eats](https://www.seriouseats.com/)** | Style magazine, grands visuels et hiérarchie typographique affirmée. | Photographies soignées et présentation pédagogique. | Pages longues, davantage orientées vers la lecture. |
| **[CuisineAZ](https://www.cuisineaz.com/)** | Tons corail, photographies culinaires et collections thématiques. | Ambiance chaleureuse et mise en valeur des recettes du quotidien. | Multiplication des rubriques et surcharge visuelle possible. |
| **[FatSecret](https://www.fatsecret.fr/)** | Vert, blanc, listes et tableaux nutritionnels. | Organisation structurée des repas et des valeurs nutritionnelles. | Présentation dense, moins tournée vers l’inspiration culinaire. |
| **[MyFitnessPal](https://www.myfitnesspal.com/)** | Bleu, blanc, cartes statistiques et indicateurs de progression. | Hiérarchie des chiffres et différenciation des données par la couleur. | Univers davantage associé au suivi alimentaire et au fitness. |

Cette analyse qualitative conduit à privilégier des cartes de recettes qui présentent les informations essentielles, une navigation centrée sur les rubriques principales et des valeurs nutritionnelles clairement libellées.

### 7.2. Direction visuelle

L’application s’inspire du terroir et des recettes de famille. Elle facilite leur transmission et aide à comprendre leur composition nutritionnelle. Son interface privilégie la simplicité et l’accessibilité, avec des messages au ton bienveillant.

- **Planche d’inspiration (moodboard).** Elle réunit des photographies de plats et de moments de cuisine en famille ou entre amis, ainsi que de courts textes sur la transmission des recettes. Les tons crème et terre cuite, associés à des nuances de vert, évoquent une ambiance méditerranéenne.
- **Charte graphique.** Elle décline ces teintes pour les fonds, les textes et les actions, puis précise la hiérarchie typographique et le style des images. Les messages d’état restent compréhensibles indépendamment de la couleur.

### 7.3. Ergonomie, maquettes et prototype

Sur téléphone, la fiche recette rend les ingrédients et les étapes faciles à repérer. Lors de l’import d’une recette depuis une image, l’interface signale que le traitement est en cours et indique le motif en cas d’échec.

- **Maquettes de basse fidélité (wireframes).** Réalisées en noir et blanc, elles montrent la structure des écrans, l’emplacement des actions principales et l’enchaînement des écrans. Elles permettent de vérifier les parcours avant de détailler l’interface.
- **Maquettes de haute fidélité.** Elles appliquent la charte graphique aux écrans prioritaires et illustrent les états de chargement, de succès et d’erreur.
- **Design system.** Il rassemble les composants réutilisables des maquettes, comme les boutons, les champs de formulaire et les messages d’état, avec leurs variantes et leurs règles d’usage.
- **Prototype interactif.** Il permet de tester la création et la consultation d’une recette (J1), puis l’import d’une recette manuscrite ou imprimée (J2). Le parcours d’import montre l’ouverture de la fiche en cas de succès et comment réessayer en cas d’échec.

## 8. Hébergement et déploiement

### 8.1. Stratégie d'hébergement

La première version de CookingAssistant sera hébergée sur le serveur dédié Dedibox Pro-4-S (`sd-119970`), sous Ubuntu Server. L’interface Angular, l’API Django et les bases PostgreSQL et MongoDB y seront déployées. L’étude d’une éventuelle migration vers AWS est prévue hors jalons.

### 8.2. Environnement technique

Sur le serveur Ubuntu, l’interface Angular et l’API Django REST Framework partagent la même origine. L’API est accessible sous `/api/` et Django Admin sous `/admin/`.

Django accède à PostgreSQL via Psycopg 3 et, à partir du J2, à MongoDB via PyMongo pour le journal des tentatives de transcription. Il appelle l’API OpenAI côté serveur avec une clé fournie par l’environnement d’exécution.

En développement, la configuration de PostgreSQL s’appuie sur Docker Compose (§ 6.1).

### 8.3. Sécurité

En production, le serveur Ubuntu et l’application devront respecter les exigences suivantes.

- **Accès au serveur.** Le pare-feu limitera les connexions entrantes aux services web et à l’administration SSH. Seuls les administrateurs habilités pourront se connecter en SSH, avec une clé individuelle.
- **Chiffrement des échanges.** Le serveur redirigera les requêtes HTTP vers HTTPS. Un certificat TLS valide couvrira l’interface Angular, l’API et Django Admin. Les cookies de session et de protection CSRF ne seront transmis qu’en HTTPS.
- **Accès aux bases de données.** PostgreSQL et, à partir du J2, MongoDB resteront inaccessibles depuis Internet. Django utilisera un compte distinct pour chaque base, avec les seuls droits nécessaires à son fonctionnement.
- **Configuration de Django.** Le mode débogage sera désactivé (`DEBUG = False`). La liste `ALLOWED_HOSTS` contiendra uniquement les noms d’hôte prévus pour la production.
- **Gestion des secrets.** L’environnement d’exécution fournira à Django une clé secrète propre à la production, les identifiants des bases de données et, dès le J2, la clé API OpenAI. Ces valeurs ne devront apparaître ni dans le dépôt Git, ni dans les images de déploiement, ni dans les journaux.

Avant la mise en service, l’équipe exécutera `python manage.py check --deploy` avec les paramètres de production, conformément à la [liste de contrôle de Django](https://docs.djangoproject.com/fr/5.2/howto/deployment/checklist/). Elle vérifiera aussi la redirection vers HTTPS et l’absence d’accès public aux bases de données.

### 8.4. Déploiement et maintenance

#### 8.4.1. Périmètre livré et déclenchement

#### 8.4.2. Contrôles obligatoires du pipeline

#### 8.4.3. Construction et publication des images

#### 8.4.4. Rapports et traçabilité

#### 8.4.5. Blocage et déploiement contrôlé

### 8.5. Sauvegarde et restauration

### 8.6. Supervision et disponibilité

## 9. Exigences non fonctionnelles

### 9.1. Performance

### 9.2. Accessibilité

### 9.3. Compatibilité mobile et tailles d'écran

### 9.4. Autres exigences

## 10. Sécurité et conformité

### 10.1. Matrice des droits

### 10.2. Refus et validation des entrées

### 10.3. Tests négatifs de sécurité

## 11. Tests et recette fonctionnelle

### 11.1. Traçabilité des exigences et des tests

### 11.2. Niveaux de tests et fréquence

### 11.3. Jeux de données

**Brouillon — Jeu d’essai pour l’import CIQUAL (J1)**

Prévoir un petit classeur `ciqual-valid.xlsx` avec une feuille `Ingredients` conforme au § 4.2.1. Les deux lignes ci-dessous utilisent des données fictives pour tester l’import sans dépendre du classeur complet de l’Anses. L’emplacement envisagé est `backend/tests/fixtures/ciqual-valid.xlsx`.

| `code_ciqual` | `designation_fr` | `groupe_alimentaire` | `energie_kcal_100g` | `proteines_g_100g` | `glucides_g_100g` | `lipides_g_100g` |
|---|---|---|---:|---:|---:|---:|
| `00001` | Farine de test | Céréales | 350 | 10 | 72 | 0 |
| `00002` | Huile de test | Matières grasses | 900 | | 0 | 100 |

Dans Excel, saisir les deux codes comme du texte et laisser la cellule des protéines de l’huile réellement vide. Après import dans un catalogue de test vide, vérifier que les deux ingrédients sont créés, que les codes conservent leurs zéros initiaux, que les zéros explicites sont conservés et que la cellule vide est enregistrée comme valeur inconnue.

**Jeu d’essai pour la numérisation des recettes (J2, F12–F14 et F33)**

Prévoir une photo de note manuscrite, un scan de page de livre, une page de magazine avec les ingrédients en encadré et une coupure de journal sur deux colonnes. Répartir les exemples entre JPG et PNG. Pour chaque image, préparer une fiche de référence conforme au § 4.5 et préciser les champs à fournir au lancement de l’import.

- Comparer chaque fiche enregistrée à sa référence. Vérifier en particulier l’association des quantités et des unités aux bons ingrédients, l’ordre des étapes et l’absence de texte publicitaire.
- Tester une page contenant deux recettes. Vérifier qu’aucune fiche n’est créée, puis relancer l’import avec l’image recadrée et vérifier que seule la recette choisie est enregistrée.

### 11.4. Environnement et reproductibilité

### 11.5. Conditions de validation

### 11.6. Suivi des anomalies

### 11.7. Scénarios de recette

## 12. Livrables attendus

## 13. Risques et contraintes

## 14. Critères d'acceptation du projet

## Annexe — Évolutions hors jalons

### Garde-manger personnel

### Visibilité et photos des recettes

### Favoris

### Conversions complémentaires

### Étude de la migration vers AWS
