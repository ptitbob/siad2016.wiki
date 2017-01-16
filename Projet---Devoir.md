# Projet SIAD - Web service

> Ce projet vous permettra d'exposer des services web à l'ancienne et de créer une API REST.

Vous prendrez comme base le module **```50-project```** afin de le compléter avec les réponses au demandes ci-dessous.

## Erratum

> Une de vos collègue m'a signalé une erreur concernant la configuration de la base de donnée. Il s'agit d'un loupé de mise à jour entre mon espace de travail et vos machines virtuelles.

***Pour cela, executez le script suivant sur la base de donnée :***

```sql
alter table person add COLUMN ADDRESS_FK BIGINT;



CREATE TABLE address
(
    address_id BIGINT PRIMARY KEY NOT NULL,
    line2 VARCHAR(100),
    floor INTEGER,
    line1 VARCHAR(100),
    city_fk BIGINT,
    zipcode_fk BIGINT,
    CONSTRAINT fk_address_city_fk FOREIGN KEY (city_fk) REFERENCES city (id),
    CONSTRAINT fk_address_zipcode_fk FOREIGN KEY (zipcode_fk) REFERENCES zipcode (id)
);

ALTER TABLE ONLY "address"
  ADD CONSTRAINT "PK_address_id" PRIMARY KEY ("address_id");

CREATE SEQUENCE "address_sequence"
  START WITH 1
  INCREMENT BY 1
  NO MINVALUE
  NO MAXVALUE
  CACHE 1;


````


## Le modele

![Le modele](images/modele.png)

## Élements à rendre

Afin de valider votre projet, vous devrez me rendre :

* Un document PDF contenant : 
    * Vos deux identité (nom, prenom, n° universitaire)
    * Une presentation du votre projet contenant pour chaque éléments : 
        * Les URLs de chaque API exposée (ou l'accès) au WSDL
    * Vos choix (facultatif) d'implementation
    * La documentation de votre API REST.
* Le repertoire ```src``` de votre module ```50-projet```
* le fichier ```WSDL``` généré par votre web service SOAP

Le tout dans un fichier zip/rar a envoyer sur l'adresse ***siad-m2@shipstone.org*** ou me remettre en main propre le 20/01.
Le fichier compressé devra être nommé par vos deux identifiant universitaire séparé par le signe moins (-).

> ***Dernier délai : 25 janvier 2017*** *(via un envoi de mail)*.
>
> *Mais vous pouvez aussi me le rendre en main propre le vendredi 20 janvier 2017, je serai présent à l'université*.

## Recommandations

Les web service devront être localisés dans les packages correct, ainsi que les bean que vous jugerez utile de créer.

Vous devrez créer les services d'acces et de manipulation des données en accord avec le framework JavaEE (EJB), *les entités JPA sont déjà créées*.

Les web service REST devront renvoyer les données au format ```JSON``` & ```XML```.

Le code devra être en anglais, ***mais les URL devront être en français ainsi que les identifiants XML***.

Les variables et noms de méthode doivent être significatif.

> ***Attention*** même si le monde de l'informatique est un formidable lieu d'échange et de coopération, essayez de faire ce travail par binôme, l'entraide est entendu, mais la recopie de code est à eviter.
> Si vous recupérez du code d'un binôme de collegues, indiquez le, c'est une marque d'honnêteté.


> Utilisez la machine virtuelle, elle est configurée pour vos developpement. Mais vous pouvez aussi choisir votre propre envirronnement de developpement (*vous trouverez les fichier source Docker afin de configurer votre envirronnement si vous le souhaité*)

## Web services SOAP

Créer un service SOAP permettant de récupérer la liste de toutes les ville d'un département.

***Vous devrez fournir le WSDL généré par l'application*** (*petit conseil, regardez le TD 30-jaxws*).

## API REST

***Vous devrez fournir dans le document attaché à votre projet les URLs, ainsi que les paramètres (incluant le verbe)***.

> *Une attention particulière sera apporté à la cohérence au nommage des URLs ainsi qu'a la norme employée (qui devra être indiquée dans votre documentation)*.

### Gestion des personnes (*et adresse*)

* Mettez en place une API **```CRUD-List```** pour gérer les personnes
* Sur le même URL de base, ajouter les méthode pour créer une adresse liée à une personne.
    * *Pensez à la lier avec un code-postal* et *une ville* (attention à la cohérence des données - vous aurez a determiner en accord avec les code HTTP existant celui qui pourrai être le plus cohérent/satisfant)
* Modifier une adresse associé à une personne
* Supprimer l'adresse d'une personne
* Renvoyer le nombre de personne pour
    * une ville
    * un département
    * une région

## Barême

* Projet compilant (et au moins un peu modifié :trollface: ) : 2 points
* Respect des recommandations (organisation du code) et des bonnes pratiques de codage Java : 2 points 
* Annotation des beans renvoyés pour le binding XML : 3 points
* SOAP (4 points)
    * developpement : 3 points
    * wsdl : 1 points
* REST (9 points)
    * Forme et cohérence de l'API exposé : 1 points
    * Gestion personne : 8 points

Have fun :thumbsup:

> nota bene : ce projet neccessite entre 3h et 10h d'effort.