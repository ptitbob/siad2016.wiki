# Projet SIAD - Web service

> Ce projet vous permettra d'exposer des services web à l'ancienne et de créer une API REST.

## Le modele

![Le modele](images/modele.png)

## Recommandations

Les web service devront être localisés dans les repertoires correct, ainsi que les bean que vous jugerez utile de créer.

Vous devrez créer les services d'acces et de manipulation des données en accord avec le framework JavaEE (EJB), *les entités JPA sont déjà créées*.

Les web service REST devront renvoyer les données au format ```JSON``` & ```XML```.

Le code devra être en anglais, ***mais les URL devront être en français ainsi que les identifiants XML***.

Les variable et nom de méthode doivent être significatif

## Web services SOAP

Créer un service SOAP permettant de récupérer la liste de toutes les ville d'un département.

***Vous devrez fournir le WSDL généré par l'application*** (*petit conseil, regardez le TD 30-jaxws*).

## API REST

***Vous devrez fournir dans le document attaché à votre projet les URLs, ainsi que les paramètres (incluant le verbe)***.

### Gestion d'accès aux villes.

* Mettez en place une API permettant de liste toutes les ville d'un département, de rendre une ville seule selon son code postal.
* D'ajouter un code postal
    * Si le code postal existe, l'application devra renvoyer une erreur ```466```.


### Gestion des personnes (*et adresse*)

* Mettez en place une API ```CRUD-List``` pour gérer les personnes
* Sur le même URL de base, ajouter les méthode pour créer une adresse liée à une personne.
    * *Pensez à la lier avec un code-postal*

## Barême

* Respect des recommandations (organisation du code) : 2 points
* Respect des bonnes pratique Java et respet des consignes y afférent : 2 points
* Projet compilant (et au moins un peu modifié) : 1 points
* Annotation des beans renvoyés pour le binding XML : 3 points
* SOAP (4 points)
    * developpement : 3 points
    * wsdl : 1 points
* REST (8 points)
    * Gestion ville : 3 points
    * Gestion personne : 5 points

Have fun :thumbsup: