# Compétences mises en œuvre dans le cadre du projet CookingAssistant

CookingAssistant est une application web de gestion de recettes personnelles. Le projet couvre la saisie des recettes, l’import de recettes manuscrites ou imprimées à partir d’une image et le calcul des valeurs nutritionnelles à partir du catalogue CIQUAL.

Les huit compétences ci-dessous sont celles que le référentiel d’évaluation associe à la présentation du projet. Les numéros et intitulés reprennent le référentiel d’emploi, d’activités et de compétences du titre CDA. Pour chaque compétence, les pièces disponibles et les réalisations à documenter reflètent l’avancement du projet.

[Référentiel d’évaluation CDA, p. 4–5](../references/ref_evaluation_cda.pdf) · [Référentiel d’emploi, d’activités et de compétences, p. 8](../references/ref_activites_competences_cda.pdf)

## Activité type 1 — Développer une application sécurisée

| Compétence | Mise en œuvre dans CookingAssistant | Éléments à présenter |
|---|---|---|
| **CP2 — Développer des interfaces utilisateur** | Développer en Angular la liste, le formulaire et la fiche des recettes. Afficher les validations de saisie et les états de l’import sur mobile et ordinateur. | Les maquettes sont disponibles dans Figma. Joindre ensuite les captures des écrans intégrés et des extraits de composants Angular. [Maquettes mobiles](https://www.figma.com/design/WlnvHXAiikTb6EhMyyRzDK/cooking-assistant?node-id=53-3) · [Maquettes PC](https://www.figma.com/design/WlnvHXAiikTb6EhMyyRzDK/cooking-assistant?node-id=56-2) |
| **CP3 — Développer des composants métier** | Implémenter les règles de validation d’une recette, rapprocher les ingrédients extraits du catalogue et calculer les valeurs nutritionnelles par recette et par portion. | Les règles sont spécifiées aux § 4.3, 4.5 et 4.6. Joindre ensuite un extrait du code métier et les résultats des tests associés. [Cahier des charges](../cahier-des-charges.md) |
| **CP4 — Contribuer à la gestion d’un projet informatique** | Prioriser les fonctionnalités avec MoSCoW, organiser le backlog Kanban, répartir les tâches par jalon et suivre la charge prévue et réalisée. | Le suivi figure au § 3 et dans Trello. La carte CON-01 illustre la réestimation de la conception après définition des livrables graphiques. [Tableau Trello](https://trello.com/b/1bQb6u0a/cooking-assistant-suivi-cda) · [Carte CON-01](https://trello.com/c/LUJKNYU2/3-con-con-01-concevoir-les-parcours) |

## Activité type 2 — Concevoir et développer une application sécurisée organisée en couches

| Compétence | Mise en œuvre dans CookingAssistant | Éléments à présenter |
|---|---|---|
| **CP5 — Analyser les besoins et maquetter une application** | Définir les besoins, le public, le périmètre et les parcours prioritaires. Maquetter la création, la consultation et l’import de recettes. | Le cahier des charges décrit le périmètre et l’arborescence. Les maquettes Figma montrent les parcours et les états d’import à partir d’un exemple de manuscrit. [Cahier des charges, § 1 à 5 et § 7](../cahier-des-charges.md) · [Maquettes](https://www.figma.com/design/WlnvHXAiikTb6EhMyyRzDK/cooking-assistant?node-id=53-3) |
| **CP6 — Définir l’architecture logicielle d’une application** | Définir les responsabilités de l’interface Angular, de l’API Django REST Framework, des traitements métier et des bases. Décrire les échanges lors de l’import d’une image et le traitement des refus. | L’architecture et les échanges sont décrits au § 6.2. Un brouillon du diagramme de classes est disponible sur la branche `docs/diagramme-de-classe`. [Cahier des charges](../cahier-des-charges.md) |
| **CP7 — Concevoir et mettre en place une base de données relationnelle** | Modéliser les comptes, les ingrédients, les recettes et leurs étapes. Définir les relations et les contraintes de cohérence, puis les traduire en modèles et migrations PostgreSQL. | Le modèle prévisionnel figure au § 6.3, les modèles conceptuel et logique sur la branche `docs/modele-de-donnees` et la configuration PostgreSQL dans Compose. Joindre ensuite les migrations métier et un exemple de création de la base de test. [Cahier des charges](../cahier-des-charges.md) · [Configuration Compose](../../compose.yaml) |
| **CP8 — Développer des composants d’accès aux données SQL et NoSQL** | Utiliser PostgreSQL pour enregistrer les recettes validées et MongoDB pour conserver le journal des tentatives de transcription. Relier la recette à sa tentative par un identifiant. | Les échanges et les données attendues sont définis aux § 6.2 et 6.3. Joindre ensuite un extrait d’accès à chaque base et un résultat de test montrant le comportement en cas d’échec de l’import. [Cahier des charges](../cahier-des-charges.md) |

## Activité type 3 — Préparer le déploiement d’une application sécurisée

| Compétence | Mise en œuvre dans CookingAssistant | Éléments à présenter |
|---|---|---|
| **CP9 — Préparer et exécuter les plans de tests d’une application** | Préparer les scénarios d’import CIQUAL et de numérisation des recettes. Comparer les ingrédients, les quantités, les unités et l’ordre des étapes avec la fiche attendue. | Les jeux d’essai sont décrits au § 11.3. Compléter le plan de tests, puis consigner pour chaque scénario les entrées, le résultat attendu, le résultat observé et les écarts. [Cahier des charges](../cahier-des-charges.md) |

## Autres compétences du titre en lien avec le projet

| Compétence | Application au projet |
|---|---|
| **CP1 — Installer et configurer son environnement de travail en fonction du projet** | Le socle Django, les dépendances Python et la configuration locale de PostgreSQL avec Docker Compose sont présents dans le dépôt. [Dépendances Python](../../backend/requirements.txt) · [Configuration Compose](../../compose.yaml) · [Exemple de configuration](../../.env.example) |
| **CP10 — Préparer et documenter le déploiement d’une application** | Le choix du serveur et les exigences de sécurité sont documentés aux § 8.1 à 8.3. La procédure de déploiement et ses scripts pourront illustrer cette compétence une fois réalisés. [Cahier des charges](../cahier-des-charges.md) |
| **CP11 — Contribuer à la mise en production dans une démarche DevOps** | Le projet prévoit un pipeline d’intégration continue et des contrôles avant livraison. Les fichiers de configuration et un rapport d’exécution serviront à présenter le fonctionnement du pipeline. [Cahier des charges, § 3.5 et § 8.4](../cahier-des-charges.md) |
