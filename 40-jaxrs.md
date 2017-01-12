##JAXRS aka Java API for Rest Services

Le TD ```40-JAXRS``` sera l'occasion de mettre en application au long de deux exercices les principes d'exposition d'API REST (ou le developpement d'une application Restful).

Pour cela nous allons travailler sur le même modèle que pour le TD ```30-JAXWS```.

### Le modele

![Le modele](images/modele.png)

Le liaison ```OneToMany``` sont implémenté sous forme Lazy.

> ***Petit rappel*** : une liaison (```@OneToMany```, ```@OneToOne```, ```@ManyToOne```) implique que les donnée seront chargé via une requete différente lorsque celle-ci seront accédées.
> Parfois, cela implique un nombre considérable de requête, parfois non... :smiley: 

---

Ouvrez le module ```40-jaxrs``` et appliquer la procedure de re-enregistrement du serveur glassfish indiqué ici : "[Que faire en cas de problème d'execution du serveur Glassfish via Netbeans](http://www.shipstone.org/siad/ConfigGlassfish.pdf)".

Un fois cela fait, lancer le projet en mode **debug**.

Vous pouvez lancer chrome, et le plugin *Advance rest client* afin de pouvoir lancer des requêtes REST.

Pour voir que cela fonctionne, vous pouvez executer les deux requête GET suivante : 

* ```http://localhost:8080/siad/regions``` 
    * sans content-type (header)
    * avec content-type
        * ```application/xml```
        * ```application/json```
* ```http://localhost:8080/siad/regions/24```

un fois cela fait, passons au TD : 

### ***Exercice 1***

Développez une ressource permettant d'exposer deux URL permettant de renvoyer :

* Une chaine de caractère disant bonjour via le verbe GET
    * URL souhaitée : ```http://localhost:8080/siad/bonjour/lemonde```
* Disant bonjour à la personne passé en paramètre d'une requête GET
    * Exemple : ```http://localhost:8080/siad/bonjour?qui=Tony``` qui devra renvpyer la chaine "*Bonjour Tony, comment allez vous aujourd'hui ?*".

Vous testerez ces deux URL via *Advance Rest Client*.

### ***Exercice 2*** - Gestion des départements

Vous créez une ressource afin d'acceder aux information liées aux départements. Pour cela vous devrez développez quelques point d'accès de votre API.

* GET
    * Renvoyez la liste des départements globale
    * Le détail d'un département via son identifiant INSEE
    * Renvoyer le chef-lieu d'un département
* PUT
    * Changer le chef-lieu d'un département
        * Si la ville n'est pas dans le département, renvoyez une erreur dont vous justifirez le code (*petit indice, regarder comment sont gérées les exception au niveau de l'API région* :stuck_out_tongue_winking_eye:)
        * Attention, cette vérification est une vérification "métier", développez la en conséquence :satellite:

***Vous testerez vos méthodes via Advance Rest Client***

### ***Exercice 3*** - Les villes

Créer une ressource afin de manipuler les villes.

* GET
    * endpoint renvoyant la liste des ville pour un département, pour une région (prioritaire)
        * Il est impératif que cela soit la même URL qui renvoi ces informations.
    * Détail d'une ville selon son numéro INSEE
* POST
    * Création d'une ville qui doit être relié à une région et un département
        * Paramètres
            * n° INSEE de la région
            * n° INSEE du département
            * nom de la ville
* DELETE
    * Suppression d'une ville
* PUT
    * Modifier le nom de la ville
* Créer et affecter des code postaux (sans vérification :innocent: )

***Vous testerez vos méthodes via Advance Rest Client***
