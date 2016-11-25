## Java API XML Binding

---

Pour les exercices de ce chapitre, nous utiliserons ```JUNIT``` le framework de test le plus populaire de Java (il y en a d'autre).

Chaque exercice de ce TD implique que tous les tests passe au vert (aidez vous de votre IDE) 

---
## TD 1

#### Exercice 1

Le but de cet exercice est de rendre sérialisable la classe ```Address``` en terme XML.

Pour cela, respectez les règles suivantes :

**Le nom des balises XML doivent être en Français** :

* ```Address``` : *adresse*
* ```id``` : identifiant
* ```lineList``` : *Ligne* 
* ```zipCode``` : *code_postal*
* ```town``` : ville

L'identifiant doit être un attribut XML

#### Exercice 2

Validation des annotations portée sur la classe Donor (et pas seulement ;) )

* La classe doit être sérialisable
    * le nom doit être *donnateur*
*  La sérialisation doit se baser sur les champs
* **les nom doivent être en français, et parfois différents du nom du champs**
    * ```donationAmount``` : *donnation*
    * ```donorType``` : *type*
    * ```id``` : *identifiant*
        * *Doit être placé en tant qu'attribut*
    * ```name``` : *Nom*
    * ```surname``` : *Prenom*
    * ```phoneNumberList``` : *telephones*
    * ```address``` : *addresse_principale*

    ***L'exercice 2 depends de l'exercice 1, si celui-ci ne passe pas les tests, l'exercice 2 ne les passeras pas*** 

