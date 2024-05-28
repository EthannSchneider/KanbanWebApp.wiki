# Manuel de déploiement
## Prérequis

- Obtenez la dernière version de l’application [ici](https://github.com/EthannSchneider/KanbanWebApp/releases/tag/1.0.0).
- Assurez-vous d'avoir un serveur avec Java 17 installé.

## Installation

1. Transférez le fichier JAR sur votre serveur.
2. Lancez le JAR en utilisant la commande `java -jar <nom_du_jar>.jar`.
3. Le serveur est maintenant accessible sur le port 8080 ou sur le port spécifié dans le fichier `application.yml`.

## Configuration

Pour configurer l'application, vous pouvez modifier le fichier `application.yml` à la racine du JAR.
1. Créez un fichier `application.yml` à la racine du JAR.
2. Ajoutez les propriétés suivantes :
```yml
spring:
  datasource:
    url: "jdbc:derby:${user.home}/.kanbanWebAppDB/app;create=true" # le chemin de la base de données peut être modifié
server:
  port: 8080 # le port d'écoute du serveur peut être modifié
```
3. Redémarrez l'application.