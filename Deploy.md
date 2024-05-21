# Manuel de déploiement
## Prérequis
- Obtenez la dernière version de l’application [ici](https://)
- Disposez d’un serveur avec Java 17 installé

## Installation
1. Transférer le jar sur le serveur
2. Lancer le jar avec la commande `java -jar <nom_du_jar>.jar`
3. Le serveur est maintenant accessible sur le port 8080 ou le port spécifié dans le fichier `application.yml`

## Configuration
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