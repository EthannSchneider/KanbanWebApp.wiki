# Analyse préliminaire
## Introduction
Ce rapport présente le projet de travail pratique individuel (TPI) réalisé dans le cadre de ma formation en 4ème année de CFC Informaticien. Ce projet consiste en le développement d'une application web de gestion de projet utilisant la méthode Kanban. Cette application sera dotée d'un backend développé en Java Spring Boot et d'un frontend en Angular.

## Objectifs
Les objectifs de ce projet sont les suivants :
- Développer une application de gestion de projet kanban
  - Une page d'acceuil avec la liste des kanban
  - Une page pour ajouter des tâches sur le tableau kanban et les déplacer de a faire, en cours, finis, ect...
  - Le Kanban doit permettre à plusieurs personnes de travailler simultanément sur différentes tâches, ce qui nécessite une gestion efficace de la concurrence.
- Faire une applications avec le frameworks spring boot 
- Faire une applications avec le frameworks angular

## Planification initiale
![PlanificationInitial](img/PlanificationInitial.png)

## Planification initiale détaillé
![PlanificationDetailler](img/PlanificationDetailler.png)

# Analyse / Conception
## Concept
### MCD
![Modele Conceptuelle de données créer avec draw.IO](img/MCD.jpg)
Modele Conceptuelle de données créer avec draw.IO

### MLD
![Modele logique de données générer avec DBeaver](img/MLD.png)
Modele logique de données générer avec DBeaver

### Maquette Frontend
#### Acceuil
![La maquette de la page d'acceuil du site](img/maquette/Home.png)
La maquette de la page d'acceuil du site

#### Création d'un nouveau board (pop-up)
![La popup qui permet de créer un nouveau board kanban](img/maquette/popupCreationKanban.png)
La popup qui permet de créer un nouveau board kanban

#### Création d'une nouvelle tâche (pop-up)
![La popup qui permet de créer une nouvelle tâche dans le board kanban](img/maquette/popupCreationTache.png)
La popup qui permet de créer une nouvelle tâche dans le board kanban 

#### L'aperçu du board kanban 
![le board kanban avec les tache que l'on peut déplacer](img/maquette/KanbanBoard.png)
Le board kanban avec les tache que l'on peut déplacer

#### Backlog kanban 
![le backlog avec toutes les tâche en création](img/maquette/KanbanBacklog.png)
le backlog avec toutes les tâche en création

#### Les details d'une tâche 
![la page des details d'une tâche](img/maquette/TacheDetails.png)
la page des details d'une tâche

#### Les réglage du board kanban
![Les réglage du board kanban avec la possibilté de supprimé et modifier](img/maquette/boardSetting.png)
Les réglage du board kanban avec la possibilté de supprimé et modifier

## Stratégie de test
La stratégie de test pour ce projet comprendra l'utilisation de tests unitaires pour le backend, ainsi que des tests manuels pour le frontend.

### Tests Unitaires (Backend)
Les tests unitaires seront mis en place pour évaluer le bon fonctionnement des différentes composantes du backend développé en Java Spring Boot. Ces tests visent à vérifier le comportement des méthodes et des fonctionnalités unitaires de manière automatisée. Ils seront écrits en utilisant des frameworks de test tels que JUnit et Mockito.

### Tests Manuels (Frontend)
Les tests manuels seront réalisés sur le frontend développé en Angular. Ils consisteront en des vérifications humaines interactives pour s'assurer que l'interface utilisateur fonctionne comme prévu et offre une expérience utilisateur optimale. Les tests manuels couvriront différents scénarios d'utilisation, en simulant les actions des utilisateurs finaux. Les résultats des tests seront consignés dans un tableau. À long terme, une solution de test automatique, telle que Selenium ou un autre framework, pourrait être une alternative bénéfique. Toutefois, en raison des contraintes de temps, les tests manuels suffiront pour assurer la qualité du projet. Je prévois de faire tester mon application par quelques personnes.

## Planification

## Dossier de conception
### Logiciels
- Visual Studio Code 1.89.0 (Universal)
- Spring boot 3.2.2
- Java 17.0.10 2024-01-16
  - Maven 3.9.6
- Angular 17.3.6
  - NodeJS 21.6.2
  - NPM 10.5.0
- DBeaber 24.0.4.202405051837

# Réalisation
## Dossier de réalisation

## Description des tests effectués

## Erreurs restantes

## Liste des documents fournis

# Conclusions
 
# Annexes
## Résumé du rapport du TPI

## Sources
https://github.com/FraktonDevelopers/spring-boot-angular-maven-build
https://github.com/github/gitignore/blob/main/Maven.gitignore
https://github.com/github/gitignore/blob/main/Java.gitignore
https://angular.io/guide/setup-local
https://angular.io/tutorial/tour-of-heroes/toh-pt0
https://v6.material.angular.io/
https://angular.io/guide/event-binding
https://css-tricks.com/snippets/css/a-guide-to-flexbox/
https://medium.com/paysafe-bulgaria/springboot-dto-validation-good-practices-and-breakdown-fee69277b3b0
https://stackoverflow.com/questions/4094126/how-to-add-border-radius-on-table-row
https://stackoverflow.com/questions/3825990/http-response-code-for-post-when-resource-already-exists
https://stackoverflow.com/questions/42664974/how-to-pass-data-to-dialog-of-angular-material-2
https://app.diagrams.net/
https://dbeaver.io/

## Bibliographie

## Manuel de déploiement

