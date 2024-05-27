# Table des matières

- [Table des matières](#table-des-matières)
- [Analyse préliminaire](#analyse-préliminaire)
  - [Introduction](#introduction)
  - [Objectifs](#objectifs)
  - [Planification initiale](#planification-initiale)
  - [Planification initiale détaillé](#planification-initiale-détaillé)
- [Analyse / Conception](#analyse--conception)
  - [Concept](#concept)
    - [MCD](#mcd)
    - [MLD](#mld)
    - [Maquette/Design Frontend](#maquettedesign-frontend)
      - [Acceuil](#acceuil)
      - [Création d'un nouveau board (pop-up)](#création-dun-nouveau-board-pop-up)
      - [Création d'une nouvelle tâche (pop-up)](#création-dune-nouvelle-tâche-pop-up)
      - [L'aperçu du board kanban](#laperçu-du-board-kanban)
      - [Backlog kanban](#backlog-kanban)
      - [Les details d'une tâche](#les-details-dune-tâche)
      - [Les réglage du board kanban](#les-réglage-du-board-kanban)
  - [Stratégie de test](#stratégie-de-test)
    - [Tests Unitaires (Backend)](#tests-unitaires-backend)
    - [Tests Manuels (Frontend)](#tests-manuels-frontend)
  - [Planification](#planification)
  - [Dossier de conception](#dossier-de-conception)
    - [Structure de l'application](#structure-de-lapplication)
      - [Backend](#backend)
      - [Frontend](#frontend)
      - [Contrôlleur Backend](#contrôlleur-backend)
      - [Exceptions Backend](#exceptions-backend)
- [Réalisation](#réalisation)
  - [Dossier de réalisation](#dossier-de-réalisation)
    - [Technologies utilisées](#technologies-utilisées)
    - [Arborescense de fichiers](#arborescense-de-fichiers)
  - [Description des tests effectués](#description-des-tests-effectués)
    - [Tests Unitaires (Backend)](#tests-unitaires-backend-1)
    - [Tests Manuels (Frontend)](#tests-manuels-frontend-1)
      - [Testeur Nathan](#testeur-nathan)
      - [Testeur Romain](#testeur-romain)
  - [Erreurs restantes](#erreurs-restantes)
  - [Liste des documents fournis](#liste-des-documents-fournis)
    - [Autres documents du projet](#autres-documents-du-projet)
- [Conclusions](#conclusions)
  - [Points positifs](#points-positifs)
  - [Points négatifs](#points-négatifs)
  - [Difficultés](#difficultés)
  - [Améliorations possibles](#améliorations-possibles)
- [Annexes](#annexes)
  - [Résumé du rapport du TPI](#résumé-du-rapport-du-tpi)
  - [Sources](#sources)
    - [Angular](#angular)
    - [Java](#java)
    - [Spring Boot](#spring-boot)
    - [HTML/CSS](#htmlcss)
    - [Documentation](#documentation)
    - [GitIgnore](#gitignore)
    - [Outils](#outils)
  - [Glossaire](#glossaire)
  - [Manuel de déploiement](#manuel-de-déploiement)
    - [Prérequis](#prérequis)
    - [Installation](#installation)
    - [Configuration](#configuration)
  - [Manuel d'Utilisation](#manuel-dutilisation)
    - [Page d'accueil](#page-daccueil)
    - [Création d'un nouveau board](#création-dun-nouveau-board)
    - [Edition d'un board](#edition-dun-board)
    - [Board Kanban](#board-kanban)
    - [Backlog kanban](#backlog-kanban-1)
    - [Création d'une nouvelle tâche](#création-dune-nouvelle-tâche)
    - [Les details d'une tâche](#les-details-dune-tâche-1)

# Analyse préliminaire
## Introduction

Ce rapport présente le projet de travail pratique individuel (TPI) réalisé dans le cadre de ma formation en 4ème année de CFC Informaticien. Ce projet présente le développement d'une application web Kanban visant à améliorer la gestion de projets en offrant des fonctionnalités de création, d'organisation et de suivi des tâches. Le projet utilise Spring Boot pour le backend et Angular pour le frontend, garantissant une application robuste et performante.

## Objectifs

Les objectifs de ce projet sont les suivants :
- Développer une application de gestion de projet kanban
  - Une page d'acceuil avec la liste des kanban
  - Une page pour ajouter des tâches sur le tableau kanban et les déplacer de a faire, en cours, finis, ect...
  - Le Kanban doit permettre à plusieurs personnes de travailler simultanément sur différentes tâches, ce qui nécessite une gestion efficace de la concurrence.
- Faire une applications avec le frameworks spring boot 
- Faire une applications avec le frameworks angular

## Planification initiale

![PlanificationInitial](img/PlanificationInitial.png) \
*Planiication initiale du projet réalisé le premier jour du projet avec GanttProject*

## Planification initiale détaillé

![PlanificationDetailler](img/PlanificationDetailler.png) \
*Planification détaillé du projet réalisé en debut de projet avec Excel*

# Analyse / Conception
## Concept
### MCD

![Modele Conceptuelle de données créer avec draw.IO](img/MCD.jpg) \
*Modele Conceptuelle de données créer avec draw.IO*

### MLD

![Modele logique de données générer avec DBeaver](img/MLD.png) \
*Modele logique de données générer avec DBeaver*

### Maquette/Design Frontend
#### Acceuil

![La maquette de la page d'acceuil du site](img/maquette/Home.png) \
*La maquette de la page d'acceuil du site*

#### Création d'un nouveau board (pop-up)

![La popup qui permet de créer un nouveau board kanban](img/maquette/popupCreationKanban.png) \
*La popup qui permet de créer un nouveau board kanban*

#### Création d'une nouvelle tâche (pop-up)

![La popup qui permet de créer une nouvelle tâche dans le board kanban](img/maquette/popupCreationTache.png) \
*La popup qui permet de créer une nouvelle tâche dans le board kanban *

#### L'aperçu du board kanban 

![le board kanban avec les tache que l'on peut déplacer](img/maquette/KanbanBoard.png) \
*Le board kanban avec les tache que l'on peut déplacer*

#### Backlog kanban 

![le backlog avec toutes les tâche en création](img/maquette/KanbanBacklog.png) \
*le backlog avec toutes les tâche en création*

#### Les details d'une tâche 

![la page des details d'une tâche](img/maquette/TacheDetails.png) \
*la page des details d'une tâche*

#### Les réglage du board kanban

![Les réglage du board kanban avec la possibilté de supprimé et modifier](img/maquette/boardSetting.png) \
*Les réglage du board kanban avec la possibilté de supprimé et modifier*

## Stratégie de test

La stratégie de test pour ce projet comprendra l'utilisation de tests unitaires pour le backend, ainsi que des tests manuels pour le frontend.

### Tests Unitaires (Backend)

Les tests unitaires seront mis en place pour évaluer le bon fonctionnement des différentes composantes du backend développé en Java Spring Boot. Ces tests visent à vérifier le comportement des méthodes et des fonctionnalités unitaires de manière automatisée. Ils seront écrits en utilisant des frameworks de test tels que JUnit et Mockito.

### Tests Manuels (Frontend)

Les tests manuels seront réalisés sur le frontend développé en Angular. Ils consisteront en des vérifications humaines interactives pour s'assurer que l'interface utilisateur fonctionne comme prévu et offre une expérience utilisateur optimale. Les tests manuels couvriront différents scénarios d'utilisation, en simulant les actions des utilisateurs finaux. Les résultats des tests seront consignés dans un tableau. À long terme, une solution de test automatique, telle que Selenium ou un autre framework, pourrait être une alternative bénéfique. Toutefois, en raison des contraintes de temps, les tests manuels suffiront pour assurer la qualité du projet. Je prévois de faire tester mon application par quelques personnes.

## Planification

La planification du projet a étais réalisé sur un projet kanban Github. La Réalisation du projet c'est fait en respectant la méthodologie agile kanban. Le board kanban avait les colonnes suivantes :
- **Backlog** : Tâches à réaliser
- **To Do** : Tâches en cours de réalisation
- **In Progress** : Tâches en cours de réalisation
- **Done** : Tâches réalisées

La colone **To Test** et **To Review** n'ont pas été utilisé car les tests étaient réalisé en même temps que le développement. La colone **To Review** n'a pas été utilisé car je suis seul executant sur le projet. 

## Dossier de conception
### Structure de l'application

L'application est structurée selon le modèle MVC, avec deux parties principales : le backend en Java Spring Boot (Modèle, Controlleur) et le frontend en Angular (Vue). Cette structure permet de séparer les préoccupations, facilitant ainsi la maintenance et l'évolutivité du projet.

#### Backend

Le backend est développé en Java Spring Boot, un framework Java populaire pour le développement d'applications web. Il suit une architecture RESTful pour la gestion des requêtes HTTP. Les principales composantes du backend sont les suivantes :
- **Modèle** : Les classes de modèle représentant les entités de l'application, telles que Kanban et Task.
- **Contrôleur** : Les contrôleurs REST pour gérer les requêtes HTTP et les réponses, tels que KanbanController et TaskController.
- **Service** : Les services pour la logique métier, tels que KanbanService et TaskService. 
- **Repository** : Les interfaces de repository pour l'accès aux données, tels que KanbanRepository et TaskRepository.
- **DTO** : Les Data Transfer Objects (DTO) pour les échanges de données, tels que CreateKanbanDTO et CreateTaskDTO.
- **Exception** : Les classes d'exception pour la gestion des erreurs, telles que KanbanException et TaskException.
- **Configuration** : Les classes de configuration pour Spring, telles que BeanConfiguration et WebConfig.

#### Frontend

Le frontend est développé en Angular, un framework de développement web populaire. Il suit une architecture modulaire pour organiser les composants, les services et les modules de l'application. J'ai structuré l'application frontend en plusieurs modules pour séparer les fonctionnalités et les composants. Les principaux modules et composants sont les suivants :
- **App** : Module racine de l'application avec le composant principal et le routage.
  - **@Core** : Module central avec des composants et services partagés.
    - **Component** : Composants centraux tels que board-backlog, create-a-board et create-a-task.
    - **Service** : Services centraux tels que kanban.service et task.service.
    - **Utils** : Services utilitaires tels que string-utils.service.
  - **Home** : Composant pour la page d'accueil.
  - **Kanban** : Module pour la fonctionnalité du tableau Kanban.
    - **Backlog** : Composant pour la vue du backlog.
    - **Board** : Composant pour la vue du tableau.
    - **Settings** : Composant pour la vue des paramètres du tableau kanban.
    - **Task-Details** : Composant pour afficher les détails d'une tâche.


#### Contrôlleur Backend

Lorsque le serveur est lancé l'url **/api/docs/ui** où **/api/docs/swagger-ui/index.html** permet d'accéder à la documentation swagger de l'API et l'url **/api/docs** contient un fichier JSON OpenAPI qui liste les requête possible. Les contrôleurs REST pour gérer les requêtes HTTP sont les suivants :

- **KanbanController** : Contrôleur pour les endpoints liés à Kanban.
  - GET **/api/kanban** : Retourne la liste des kanban.
  - POST **/api/kanban** : Crée un nouveau kanban.
  - GET **/api/kanban/{kanbanName}** : Retourne un kanban par son noms.
  - PATCH **/api/kanban/{kanbanName}** : Met à jour un kanban.
  - DELETE **/api/kanban/{kanbanName}** : Supprime un kanban.
- **TaskController** : Contrôleur pour les endpoints liés aux tâches.
  - GET **/api/kanban/{kanbanName}/task** : Retourne la liste des tâches d'un kanban.
  - POST **/api/kanban/{kanbanName}/task** : Crée une nouvelle tâche dans un kanban.
  - GET **/api/kanban/{kanbanName}/task/{taskName}** : Retourne une tâche par son nom.
  - PATCH **/api/kanban/{kanbanName}/task/{taskName}** : Met à jour une tâche.
  - DELETE **/api/kanban/{kanbanName}/task/{taskName}** : Supprime une tâche.

#### Exceptions Backend

- **KanbanApplicationExcpetion**: Exception générale pour l'application.
  - **KanbanException** : Exception générale pour Kanban.
    - 409 **KanbanAlreadyExistException** : Exception pour Kanban existant déjà.
    - 404 **KanbanNotFoundException** : Exception pour Kanban introuvable.
  - **TaskException** : Exception générale pour Task.
    - 409 **TaskAlreadyExistException** : Exception pour tâche existant déjà.
    - 404 **TaskNotFoundException** : Exception pour tâche introuvable.

# Réalisation
## Dossier de réalisation
### Technologies utilisées

- **Visual Studio Code** 1.89.0 (Universal)
- **Spring boot** 3.2.2
- **Apache Maven** 3.9.6
- **Java** 17.0.10 2024-01-16
  - **Maven** 3.9.6
- **Apache Derby** 10.14.2.0
- **Angular** 17.3.6
  - **NodeJS** 21.6.2
  - **NPM** 10.5.0
- **Git 2.39.3** (Apple Git-145)

### Arborescense de fichiers

```
.
├── README.md: Un fichier markdown fournissant une vue d'ensemble du projet, y compris les instructions d'installation, d'utilisation et d'autres informations pertinentes.
├── pom.xml: Le fichier Project Object Model pour Apache Maven, contenant les détails de configuration, les dépendances et les instructions de build pour le projet Java.
└── src: Le répertoire est divisé en deux parties principales : main et test.
    ├── main: Contient le code source principal de l'application. (java, angular et resources)
    │   ├── angular: Contient l'application front-end Angular.
    │   │   ├── angular.json: Fichier de configuration pour Angular CLI, définissant les paramètres du projet et les configurations de build.
    │   │   ├── package-lock.json: Fichier généré automatiquement qui enregistre les versions exactes des dépendances NPM installées.
    │   │   ├── package.json: Fichier de configuration pour le projet Angular, listant les dépendances, les scripts et les métadonnées.
    │   │   ├── proxy.conf.json: Fichier de configuration pour configurer un proxy afin de rediriger les appels API pendant le développement.
    │   │   ├── src: Contient le code source de l'application Angular.
    │   │   │   ├── app: Contient les composants, modules, services et utilitaires spécifiques à l'application.
    │   │   │   │   ├── @core: Module central avec des composants et services partagés.
    │   │   │   │   │   ├── component: Répertoire pour les composants centraux.
    │   │   │   │   │   │   ├── board-backlog: Composant pour afficher le backlog du tableau.
    │   │   │   │   │   │   │   ├── board-backlog.component.html: Template HTML pour le composant board-backlog.
    │   │   │   │   │   │   │   ├── board-backlog.component.scss: Feuille de style pour le composant board-backlog.
    │   │   │   │   │   │   │   ├── board-backlog.component.ts: Fichier TypeScript pour le composant board-backlog.
    │   │   │   │   │   │   │   └── board-backlog.module.ts: Fichier de définition du module pour le composant board-backlog.
    │   │   │   │   │   │   ├── create-a-board: Composant pour créer un nouveau tableau.
    │   │   │   │   │   │   │   ├── create-a-board.component.html: Template HTML pour le composant create-a-board.
    │   │   │   │   │   │   │   ├── create-a-board.component.scss: Feuille de style pour le composant create-a-board.
    │   │   │   │   │   │   │   └── create-a-board.component.ts: Fichier TypeScript pour le composant create-a-board.
    │   │   │   │   │   │   └── create-a-task: Composant pour créer une nouvelle tâche.
    │   │   │   │   │   │       ├── create-a-task.component.html: Template HTML pour le composant create-a-task.
    │   │   │   │   │   │       ├── create-a-task.component.scss: Feuille de style pour le composant create-a-task.
    │   │   │   │   │   │       └── create-a-task.component.ts: Fichier TypeScript pour le composant create-a-task.
    │   │   │   │   │   ├── core.module.ts: Fichier de définition du module central.
    │   │   │   │   │   ├── service: Répertoire pour les services centraux.
    │   │   │   │   │   │   ├── kanban.service.ts: Service pour gérer les opérations liées à Kanban.
    │   │   │   │   │   │   └── task.service.ts: Service pour gérer les opérations liées aux tâches.
    │   │   │   │   │   └── utils: Services utilitaires.
    │   │   │   │   │       └── string-utils.service.ts: Service pour les fonctions utilitaires de manipulation de chaînes de caractères.
    │   │   │   │   ├── app-routing.module.ts: Module de routage pour l'application Angular.
    │   │   │   │   ├── app.component.html: Template HTML pour le composant racine de l'application.
    │   │   │   │   ├── app.component.scss: Feuille de style pour le composant racine de l'application.
    │   │   │   │   ├── app.component.ts: Fichier TypeScript pour le composant racine de l'application.
    │   │   │   │   ├── app.module.ts: Fichier de définition du module racine.
    │   │   │   │   ├── home: Composant pour la page d'accueil.
    │   │   │   │   │   ├── home.component.html: Template HTML pour le composant home.
    │   │   │   │   │   ├── home.component.scss: Feuille de style pour le composant home.
    │   │   │   │   │   ├── home.component.ts: Fichier TypeScript pour le composant home.
    │   │   │   │   │   └── home.module.ts: Fichier de définition du module pour le composant home.
    │   │   │   │   └── kanban: Module et composants liés à la fonctionnalité du tableau Kanban.
    │   │   │   │       ├── backlog: Composant pour la vue du backlog.
    │   │   │   │       │   ├── backlog.component.html: Template HTML pour le composant backlog.
    │   │   │   │       │   ├── backlog.component.scss: Feuille de style pour le composant backlog.
    │   │   │   │       │   └── backlog.component.ts: Fichier TypeScript pour le composant backlog.
    │   │   │   │       ├── board: Composant pour la vue du tableau.
    │   │   │   │       │   ├── board.component.html: Template HTML pour le composant board.
    │   │   │   │       │   ├── board.component.scss: Feuille de style pour le composant board.
    │   │   │   │       │   └── board.component.ts: Fichier TypeScript pour le composant board.
    │   │   │   │       ├── kanban-routing.module.ts: Module de routage pour le module Kanban.
    │   │   │   │       ├── kanban.module.ts: Fichier de définition du module pour Kanban.
    │   │   │   │       ├── settings: Composant pour la vue des paramètres.
    │   │   │   │       │   ├── settings.component.html: Template HTML pour le composant settings.
    │   │   │   │       │   ├── settings.component.scss: Feuille de style pour le composant settings.
    │   │   │   │       │   └── settings.component.ts: Fichier TypeScript pour le composant settings.
    │   │   │   │       └── task-details: Composant pour afficher les détails d'une tâche.
    │   │   │   │           ├── task-details.component.html: Template HTML pour le composant task-details.
    │   │   │   │           ├── task-details.component.scss: Feuille de style pour le composant task-details.
    │   │   │   │           └── task-details.component.ts: Fichier TypeScript pour le composant task-details.
    │   │   │   ├── assets: Répertoire pour les ressources statiques telles que les images, les polices, etc.
    │   │   │   ├── favicon.ico: L'Icon de l'application Angular.
    │   │   │   ├── index.html: Le fichier HTML principal qui charge l'application Angular.
    │   │   │   ├── main.ts: Le point d'entrée principal pour l'application Angular.
    │   │   │   └── styles.scss: Styles globaux pour l'application Angular.
    │   │   ├── tsconfig.app.json: Fichier de configuration TypeScript pour l'application Angular.
    │   │   ├── tsconfig.json: Fichier de configuration TypeScript de base.
    │   │   └── tsconfig.spec.json: Fichier de configuration TypeScript pour les tests.
    │   ├── java: Contient l'application backend Java.
    │   │   └── ch: Package de base pour l'application backend.
    │   │       └── ethann: *
    │   │           └── tpi: *
    │   │               ├── KanbanWebApplication.java: Classe principale pour exécuter l'application Spring Boot.
    │   │               ├── configuration: Contient les classes de configuration.
    │   │               │   ├── BeanConfiguration.java: Classe de configuration pour les beans Spring.
    │   │               │   └── WebConfig.java: Classe de configuration web.
    │   │               ├── controller: Contient les contrôleurs REST pour gérer les requêtes HTTP.
    │   │               │   ├── KanbanController.java: Contrôleur pour les endpoints liés à Kanban.
    │   │               │   └── TaskController.java: Contrôleur pour les endpoints liés aux tâches.
    │   │               ├── dto: Contient les Data Transfer Objects (DTO) pour les échanges de données.
    │   │               │   ├── CreateKanbanDTO.java: DTO pour la création d'un Kanban.
    │   │               │   ├── CreateTaskDTO.java: DTO pour la création d'une tâche.
    │   │               │   ├── UpdateKanbanDTO.java: DTO pour la mise à jour d'un Kanban.
    │   │               │   └── UpdateTaskDTO.java: DTO pour la mise à jour d'une tâche.
    │   │               ├── excpetion: Contient les classes d'exception pour la gestion des erreurs.
    │   │               │   ├── Kanban: Package pour les exceptions liées à Kanban.
    │   │               │   │   ├── KanbanAlreadyExistException.java: Exception pour Kanban existant déjà.
    │   │               │   │   ├── KanbanException.java: Exception générale pour Kanban.
    │   │               │   │   └── KanbanNotFoundException.java: Exception pour Kanban introuvable.
    │   │               │   ├── KanbanApplicationExcpetion.java: Exception générale pour l'application.
    │   │               │   └── Task: Package pour les exceptions liées aux tâches.
    │   │               │       ├── TaskAlreadyExistException.java: Exception pour tâche existant déjà.
    │   │               │       ├── TaskException.java: Exception générale pour tâche.
    │   │               │       └── TaskNotFoundException.java: Exception pour tâche introuvable.
    │   │               ├── model: Contient les classes de modèle pour les entités de l'application.
    │   │               │   ├── Kanban.java: Classe de modèle pour Kanban.
    │   │               │   └── Task.java: Classe de modèle pour Task.
    │   │               ├── projection: Contient les projections pour les requêtes de projection.
    │   │               │   ├── KanbanProjection.java: Projection pour Kanban.
    │   │               │   └── TaskProjection.java: Projection pour Task.
    │   │               ├── repository: Contient les interfaces de repository pour l'accès aux données.
    │   │               │   ├── KanbanRepository.java: Interface de repository pour Kanban.
    │   │               │   └── TaskRepository.java: Interface de repository pour Task.
    │   │               └── service: Contient les services pour la logique métier.
    │   │                   ├── KanbanService.java: Interface pour le service Kanban.
    │   │                   ├── TaskService.java: Interface pour le service Task.
    │   │                   └── impl: Implémentations des services.
    │   │                       ├── DefaultKanbanService.java: Implémentation par défaut du service Kanban.
    │   │                       └── DefaultTaskService.java: Implémentation par défaut du service Task.
    │   └── resources: Contient les ressources statiques et les fichiers de configuration.
    │       ├── application-test.yml: Fichier de configuration pour les tests.
    │       └── application.yml: Fichier de configuration principal pour l'application.
    └── test: Contient les tests unitaires Java.
        └── java: *
            └── ch: *
                └── ethann: *
                    └── tpi: *
                        ├── KanbanWebApplicationTest.java: Test pour l'application Spring Boot.
                        ├── controller: Contient les classes de test pour les contrôleurs.
                        │   ├── KanbanControllerTest.java: Test unitaire pour le contrôleur Kanban.
                        │   └── TaskControllerTest.java: Test unitaire pour le contrôleur Task.
                        └── service: Contient les classes de test pour les services.
                            ├── KanbanServiceTest.java: Test unitaire pour le service Kanban.
                            └── TaskServiceTest.java: Test unitaire pour le service Task.

43 directories, 82 files
```

## Description des tests effectués
### Tests Unitaires (Backend)

![Test unitaire réaliser pour tester les controlleurs](img/test/unitaire/controller.png) \
*Test unitaire réaliser pour tester les controlleurs* \
![Test unitaire réaliser pour tester les services](img/test/unitaire/service.png) \
*Test unitaire réaliser pour tester les services*

### Tests Manuels (Frontend)
#### Testeur Nathan 

![Test réaliser par Nathan Chauveau un de mes camarades de classe](img/test/manuel/Nathan%201.png) \
![Test réaliser par Nathan Chauveau un de mes camarades de classe](img/test/manuel/Nathan%202.png) \
*Test réaliser par Nathan Chauveau un de mes camarades de classe*

#### Testeur Romain 

![Test réaliser par Romain Humbert-Droz-Laurent un de mes camarades de classe](img/test/manuel/Nathan%201.png) \
![Test réaliser par Romain Humbert-Droz-Laurent un de mes camarades de classe](img/test/manuel/Nathan%202.png) \
*Test réaliser par Romain Humbert-Droz-Laurent un de mes camarades de classe*

## Erreurs restantes

Je n'ai pas rencontré de problèmes majeurs dans le fonctionnement de mon application et la majorité des problème rencontré en cours de development on étais corrigées directement, mais j'ai reçu de nombreux commentaires concernant le choix des couleurs et le design général de celle-ci. Les utilisateurs ont exprimé des réserves et des suggestions sur l'esthétique et l'ergonomie de l'interface, ce qui indique qu'il y a peut-être un besoin d'amélioration dans ces aspects visuels pour offrir une meilleure expérience utilisateur.

## Liste des documents fournis

Documents fournis avec le produit :
- Manuel de déploiement (en annexe)
- Manuel d'utilisation (en annexe)

### Autres documents du projet

- [Cahier des charges](pdf/technical%20specifications.pdf)
- [Journal de travail](https://github.com/EthannSchneider/KanbanWebApp/wiki/WorkLog)
- [Dossier de projet (Wiki)](https://github.com/EthannSchneider/KanbanWebApp/wiki/TPI-Report)
- [Dossier de projet (PDF)](pdf/TPI-Report.pdf)
- [Repository GitHub](https://github.com/EthannSchneider/KanbanWebApp)
- [Projet GitHub](https://github.com/users/EthannSchneider/projects/4)

# Conclusions

En Conclusion, tous les objectifs qui avaient été fixés ont été atteints dans le temps qui a été mis à disposition. Le projet a été réalisé en respectant les délais et les exigences. L'application fonctionne correctement et offre une expérience utilisateur satisfaisante. Les tests unitaires et manuels ont permis de valider le bon fonctionnement de l'application et d'identifier les erreurs restantes. La planification a été assez bien suivie avec un peu d'avance sur la réalisation. Il y a quand même eu 1 point qui a pris plus de temps que prévu :
- La réalisation de la partie frontend a pris plus de temps que prévu, en raison d'une mauvaise analyse du temps nécessaire pour la réalisation de certaines fonctionnalités pars rapport au backend.

## Points positifs

- Respect des délais et des exigences du projet.
- Application fonctionnelle.
- Le Drag&Drop des tâches sur le board kanban fonctionne correctement.
- Tests unitaires et manuels pour valider le bon fonctionnement.
- Planification et suivi du projet avec la méthodologie Kanban.

## Points négatifs

- Temps de développement plus long que prévu pour la partie frontend.
- Les choix de couleur et le design général de l'application sont critiqués par les testeurs. 
- La tâche de réalisation du système de déplacement entre les tâches (Drag&Drop) a étais faite avant le réalisation de la création de la tâche par rapport a la planification initiale détaillé.

## Difficultés

- La partie du board avec les tâches qui se deplace (Drag&Drop) m'a demander une réflexion plus longue que prévu pour la réalisation de la partie frontend.
- Problème de dépendance avec la librairie material qui me permettait de faire des pop-up pour la création de tâche et de board. Ce qui a demander une réflexion plus longue pour la réalisation de la partie frontend.
- Aucun de mes testeurs n'a eu de problème pour utiliser l'application, mais j'ai personnelement rencontré des problème lors de test personnel.

## Améliorations possibles

- Amélioration du design et de l'ergonomie de l'application.
- Ajout d'une confirmation lors de la suppressions d'un board ou d'une tâches.
- Ajout de fonctionnalités de colone sur le board personnalisable.
- Ajout d'une gestion des utilisateurs avec des rôles et des permissions.
- Ajout de fonctionnalités avancées telles que des notifications en temps réel et des commentaires sur les tâches.
- Ajout de fonctionnalités de recherche et de filtrage pour faciliter la navigation dans l'application.
- Ajout de fonctionnalités de reporting et de suivi pour analyser les performances et les tendances des projets.

# Annexes
## Résumé du rapport du TPI

Le besoin d'une application Kanban efficace a été identifié pour améliorer la gestion des tâches et la collaboration au sein des équipes de projet. L'objectif était de développer une application intuitive, réactive et capable de gérer des tâches à travers différentes colonnes (To Do, In Progress, To Test, Done).

L'application a été développée en utilisant une approche Agile, avec Spring Boot pour le backend et Angular pour le frontend. Le backend gère les entités Kanban, Board et Task via des API REST, tandis que le frontend fournit une interface utilisateur réactive avec des composants Angular Material. Les tests unitaires et d'intégration ont été réalisés pour assurer la qualité et la fiabilité de l'application.

L'application offre des fonctionnalités complètes de gestion des tâches. Les principaux avantages incluent une interface simple, des technologies modernes et une gestion efficace des tâches. Cependant, des améliorations sont possibles en termes de d'interface graphique. Les défis rencontrés ont inclus l'intégration frontend-backend et la configuration de la base de données.

## Sources
### Angular

https://angular.io/guide/setup-local \
https://angular.io/tutorial/tour-of-heroes/toh-pt0 \
https://v6.material.angular.io/ \
https://angular.io/guide/event-binding \
https://stackoverflow.com/questions/42664974/how-to-pass-data-to-dialog-of-angular-material-2 

### Java

https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html

### Spring Boot 

https://medium.com/paysafe-bulgaria/springboot-dto-validation-good-practices-and-breakdown-fee69277b3b0 \
https://github.com/FraktonDevelopers/spring-boot-angular-maven-build \
https://stackoverflow.com/questions/3825990/http-response-code-for-post-when-resource-already-exists 

### HTML/CSS

https://css-tricks.com/snippets/css/a-guide-to-flexbox/ \
https://github.com/TomIsLoading/drag-and-drop-kanban/tree/main \
https://stackoverflow.com/questions/4094126/how-to-add-border-radius-on-table-row 

### Documentation

https://app.diagrams.net/ \
https://www.markdownguide.org/basic-syntax/ \
https://www.ganttproject.biz/ \
https://en.wikipedia.org/wiki/Kanban_(development)#:~:text=Kanban%20(Japanese%3A%20%E7%9C%8B%E6%9D%BF%2C%20meaning,A%20Kanban%20board

### GitIgnore

https://github.com/github/gitignore/blob/main/Maven.gitignore \
https://github.com/github/gitignore/blob/main/Java.gitignore 

### Outils

https://dbeaver.io/ \
https://regex101.com/ 

## Glossaire

- **Kanban** : La méthode Kanban est une technique de gestion visuelle des projets qui utilise des tableaux pour représenter les tâches à réaliser, en cours et terminées. Cette méthode est largement utilisée dans le domaine de la gestion de projets et de la production, notamment dans les environnements Agile.
- **Agile (Méthodologie)** : L'Agilité est une approche itérative et incrémentale du développement logiciel qui met l'accent sur la collaboration, la flexibilité et la réactivité aux changements. Les méthodologies Agile, telles que Scrum et Kanban, visent à améliorer la qualité, la productivité et la satisfaction des clients en favorisant une approche itérative et collaborative du développement.
- **MVC** : Modèle-Vue-Contrôleur, un modèle d'architecture logicielle qui sépare les données (Modèle), la présentation (Vue) et la logique de contrôle (Contrôleur) dans une application.
  - **Modèle** : Le modèle représente les données et la logique métier d'une application. Il est responsable de la gestion des données, des opérations CRUD (Create, Read, Update, Delete) et de la validation des données.
  - **Vue** : Une vue est une interface utilisateur graphique qui affiche les données et les éléments interactifs d'une application. Elle est responsable de la présentation des données, de la collecte des entrées utilisateur et de l'affichage des résultats des opérations.
  - **Contrôleur** : Le contrôleur est un composant qui gère les requêtes HTTP, la communication entre le modèle et la vue. Il est responsable de la coordination des actions, de la gestion des événements et de la mise à jour de l'interface utilisateur.
- **Spring** : Un framework Java populaire pour le développement d'applications d'entreprise. Il offre une architecture modulaire, des fonctionnalités de sécurité avancées et une intégration transparente avec d'autres technologies Java.
- **REST API** : Une interface de programmation d'application basée sur les principes REST pour l'accès aux ressources et la manipulation des données. Elle utilise des méthodes HTTP standard telles que GET, POST, PUT et DELETE pour les opérations CRUD.
- **Spring Boot** : Spring Boot est un framework open source basé sur Java qui simplifie considérablement le développement et la mise en déploiement d'applications autonomes, évolutives et fiables. Il s'appuie sur le puissant framework Spring, offrant une expérience de développement exceptionnellement productive grâce à l'utilisation d'outils dits « opinionated », c'est-à-dire qui proposent des solutions par défaut judicieuses et configurables.
- **HTTP** : Hypertext Transfer Protocol, un protocole de communication utilisé pour transférer des données sur le Web. Il définit les méthodes de requête, les codes de statut et les en-têtes pour la communication entre les clients et les serveurs.
- **CRUD** : Create, Read, Update, Delete, les opérations de base pour la gestion des données dans une application. Elles correspondent aux actions de création, de lecture, de mise à jour et de suppression des données.
- **Projection** : Une requête de projection est une requête qui renvoie une vue partielle ou transformée des données d'une entité. Elle permet de sélectionner uniquement les champs nécessaires et d'éviter le surchargement des données.
- **Exception** : Une exception est un événement anormal ou une erreur qui se produit pendant l'exécution d'un programme. Les exceptions sont utilisées pour gérer les erreurs, les conditions exceptionnelles et les situations imprévues dans une application.
- **Repository** : Un repository est un composant de Spring Data qui fournit des méthodes pour accéder et manipuler les données d'une entité. Il encapsule les opérations CRUD (Create, Read, Update, Delete) et fournit des méthodes de requête personnalisées pour interagir avec la base de données.
- **Service** : Un service est un composant de Spring qui contient la logique fonctionnelle d'une application. Il est responsable de la gestion des opérations métier, de la coordination des actions et de la communication entre les différentes couches de l'application.
- **DTO** : Un Data Transfer Object (DTO) est un modèle de conception utilisé pour transférer des données entre les différentes couches d'une application. Les DTO sont particulièrement utiles dans les applications complexes où il est nécessaire de séparer les préoccupations, de réduire les dépendances et de faciliter la gestion des données.
- **Angular** : Un framework JavaScript pour le développement d'applications web front-end. Il est basé sur TypeScript et suit une architecture modulaire pour organiser les composants, les services et les modules de l'application.
- **Gantt Chart** : Un diagramme de planification pour représenter les tâches et les délais dans un projet. Il est largement utilisé dans la gestion de projets pour visualiser les dépendances et les échéances des tâches.
- **Maven** : Un outil de gestion de projet pour la construction, le test et le déploiement d'applications Java. Il utilise un modèle de projet basé sur des fichiers de configuration XML pour définir les dépendances, les plugins et les tâches de build.
- **NodeJS** : Un environnement d'exécution JavaScript basé sur le moteur V8 de Google Chrome. Il permet d'exécuter du code JavaScript côté serveur et de construire des applications web dynamiques.
- **NPM** : Node Package Manager, un gestionnaire de paquets pour les applications JavaScript. Il permet d'installer, de mettre à jour et de gérer les dépendances des projets NodeJS.
- **Angular Material** : Une bibliothèque de composants pour Angular basée sur le Material Design de Google. Elle offre une variété de composants prêts à l'emploi pour la conception d'interfaces utilisateur modernes et réactives.
- **Backend** : La partie serveur d'une application web qui gère les requêtes HTTP, les opérations de base de données et la logique métier. Il communique avec le frontend pour fournir des données et des services aux utilisateurs.
- **Frontend** : La partie client d'une application web qui interagit avec les utilisateurs finaux. Il affiche l'interface utilisateur, collecte les entrées des utilisateurs et communique avec le backend pour récupérer des données et des services.
- **Git** : Un système de contrôle de version distribué pour le suivi des modifications du code source, la collaboration et la gestion des branches de développement. Il est largement utilisé dans le développement logiciel pour gérer les versions du code et faciliter le travail en équipe.
- **Regex** : Les expressions régulières sont des motifs de recherche utilisés pour la correspondance de chaînes de caractères. Elles permettent de rechercher, de valider et de manipuler des données textuelles de manière efficace.
- **Markdown** : Un langage de balisage léger pour la rédaction de documents structurés en texte brut. Il est largement utilisé pour la documentation, les fichiers README et les pages web statiques.
- **GitIgnore** : Un fichier de configuration utilisé pour ignorer les fichiers et les répertoires dans un dépôt Git. Il permet de spécifier les fichiers qui ne doivent pas être suivis par Git, tels que les fichiers de configuration locaux et les fichiers temporaires.
- **HTML** : HyperText Markup Language, le langage de balisage standard pour la création de pages web. Il définit la structure et le contenu des pages web en utilisant des balises et des attributs.
- **CSS** : Cascading Style Sheets, un langage de feuille de style utilisé pour la présentation et la mise en forme des pages web. Il permet de définir les styles, les couleurs, les polices et les mises en page des éléments HTML.
- **JavaScript** : Un langage de programmation de script utilisé pour ajouter de l'interactivité et de la dynamique aux pages web. Il est largement utilisé pour la validation des formulaires, les animations et les effets visuels.
- **TypeScript** : Un sur-ensemble de JavaScript qui ajoute des fonctionnalités de typage statique et de programmation orientée objet au langage. Il est largement utilisé dans le développement d'applications Angular pour améliorer la productivité et la qualité du code.
- **Java** : Un langage de programmation orienté objet largement utilisé pour le développement d'applications web, mobiles et d'entreprise. Il est connu pour sa portabilité, sa fiabilité et sa performance.
- **Bean** : Un objet Java qui est instancié, assemblé et géré par un conteneur IoC (Inversion of Control) tel que Spring. Les beans sont des composants réutilisables qui encapsulent la logique métier, les données et les services d'une application.
- **Drag&Drop** : Une fonctionnalité qui permet de déplacer des éléments d'une interface utilisateur en les faisant glisser et en les déposant à un nouvel emplacement. Elle est largement utilisée dans les applications web pour organiser, trier et réorganiser les éléments de l'interface utilisateur.
- **JSON** : JavaScript Object Notation, un format de données léger et lisible par l'homme pour l'échange de données. Il est largement utilisé dans les applications web pour représenter les objets, les tableaux et les valeurs de manière structurée.
- **OpenApi** : Une spécification de description d'API pour définir et documenter les API RESTful. Elle permet de décrire les ressources, les opérations, les paramètres et les réponses des API de manière standardisée et lisible par machine.
- **Swagger** : Un outil open source pour la conception, la documentation et le test d'API RESTful. Il génère automatiquement une documentation interactive à partir de la spécification OpenAPI pour faciliter l'intégration et la consommation des API.
- **Swagger UI** : Une interface utilisateur interactive pour visualiser et tester les API RESTful générées par Swagger. Elle permet aux développeurs d'explorer les ressources, les opérations et les paramètres des API de manière conviviale.

## Manuel de déploiement
### Prérequis

- Obtenez la dernière version de l’application [ici](https://github.com/EthannSchneider/KanbanWebApp/releases/tag/1.0.0) 
- Disposez d’un serveur avec Java 17 installé

### Installation

1. Transférer le jar sur le serveur
2. Lancer le jar avec la commande `java -jar <nom_du_jar>.jar`
3. Le serveur est maintenant accessible sur le port 8080 ou le port spécifié dans le fichier `application.yml`

### Configuration

Pour configurer l'application, il est possible de modifier le fichier `application.yml` à la racine du jar.
1. Créer un fichier `application.yml` à la racine du jar
2. Ajouter les propriétés suivantes:
```yml
spring:
  datasource:
    url: "jdbc:derby:${user.home}/.kanbanWebAppDB/app;create=true" # chemin de la base de données peut être modifié
server:
  port: 8080 # port d'écoute du serveur peut être modifié
```
3. Redémarrer l'application

## Manuel d'Utilisation
### Page d'accueil

La page d'accueil de l'application affiche la liste des kanban disponibles. Vous pouvez créer un nouveau kanban en cliquant sur le bouton "Create a board". Pour accéder à un kanban existant, cliquez sur le kanban dans la liste.

![La page d'accueil du site](img/site/Acceuil.png) \
*La page d'accueil du site*

### Création d'un nouveau board

Pour créer un nouveau board, cliquez sur le bouton "Create a board" sur la page d'accueil. Entrez le nom du board (le nom est le seul champ obligatoire) et cliquez sur "Create" pour créer le board.

![La pop-up pour la création d'un nouveau board](img/site/CreateBoard.png) \
*La pop-up pour la création d'un nouveau board*

### Edition d'un board

Pour éditer un board, premierment selectionner le board dans la liste puis cliquez sur le bouton "⚙️" en haut à droite du board. Vous pouvez modifier le nom du board, la description et la couleur sur la page d'acceuil. Les modification sont sauvegarder automatiquement. Vous pouvez supprimer le board en cliquant sur le bouton "Delete" en haut a gauche de la page.

![La page d'édition d'un board kanban](img/site/EditBoard.png) \
*La page d'édition d'un board kanban*

### Board Kanban

Le board kanban affiche les colonnes "To Do", "In Progress", "To Test" et "Done" pour gérer les tâches. Vous ne pouvez pas ajouter une nouvelle tâche sur cette page. L'ajout d'une tâche se passsent sur la page backlog. Pour déplacer une tâche d'une colonne à une autre, faites glisser la tâche vers la colonne souhaitée. Si vous cliquer simplement sur la tâche, Vous serez rediriger sur la page de details/modification de la tâche.

![Le board avec les tâches en cours](img/site/Board.png) \
*Le board avec les tâches en cours*

### Backlog kanban

Le backlog kanban affiche la liste des tâches à réaliser. Vous pouvez ajouter une nouvelle tâche en cliquant sur le bouton "Create a task". Si vous cliquer sur la tâche vous serez rediriger sur la page de details/modification de la tâche. Sur cette page, vous pourrez modifié le status pour la mettre dans le board.

![Le backlog avec toutes les tâches en création](img/site/Backlog.png) \
*Le backlog avec toutes les tâches en création*

### Création d'une nouvelle tâche

Pour créer une nouvelle tâche, cliquez sur le bouton "Create a task" sur la page backlog.  Remplissez tout les champs avec des informations (Touts les champs sont obligatoire) et cliquez sur "Create" pour créer la tâche.

![La pop-up pour la création d'une nouvelle tâche](img/site/CreateTask.png) \
*La pop-up pour la création d'une nouvelle tâche*

### Les details d'une tâche

La page des details d'une tâche affiche toutes les informations de la tâche. Vous pouvez modifier les informations de manière dynamique. Vous pouvez supprimer la tâche en cliquant sur le bouton "Delete" en haut a gauche de la page. 

![La page des details d'une tâche](img/site/TaskDetails.png) \
*La page des details d'une tâche*