## Java API XML Binding

---

Pour les exercices de ce chapitre, nous utiliserons ```JUNIT``` le framework de test le plus populaire de Java (il y en a d'autre).

Chaque exercice de ce TD implique que tous les tests passe au vert (aidez vous de votre IDE) 

> *Les classes a modifier se trouve dans le package ```fr.univ.tours.siad.jaxb.model``` du dossier ```src/main/java``` du module 20-jaxb-td1.*

---
## TD 1

> Les tests a executer pour le TD1 se trouve dans la classe ```fr.univ.tours.siad.jaxb.td1``` dans le dossier ```src/test/java``` du module 20-jaxb-td1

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

> ***L'exercice 2 depends de l'exercice 1, si celui-ci ne passe pas les tests, l'exercice 2 ne les passeras pas*** 

---

## TD 2

> Les tests a executer pour le TD1 se trouve dans la classe ```fr.univ.tours.siad.jaxb.td2``` dans le dossier ```src/test/java``` du module 20-jaxb-td1

***Pour valider la serialisation d'une association, vous devrez respecter l'exemple fourni ci-dessous (aussi fourni dans le code du test)***

Les nom doivent être francisé
* Association : le nom de l'élément doit être association_sportive
    * ```id``` : *identifiant* en attribut
    * ```sport``` : en attribut
    * ```sportType``` : en attribut et leur valeur doit être un entier (respectivement 10 et 100)
    * teamCount : *nombre_equipe* en attribut
* La liste d'adherent doit être nommée "membres"
    * pour les adherent membre du bureau : chaque element de cette classe doit être nommé membre_bureau
        * le type de membre du bureau doit être en français (respectivement président, trésorier, secretaire) et doit être placé en attribut
    * Pour les adhérents simple, le nom doit être adherent
    * Pour les donnateur, le nom doit être donnateur
Aidez vous de l'exemple ;)

***Exemple*** :
```XML
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<association_sportive sport="basketball" sport_type="100" nombre_equipe="10" identifiant="42">
    <nom>Vivas Basket</nom>
    <membres>
        <membre_bureau poste="président" identifiant="10">
            <Prenom>machin</Prenom>
            <Nom>truc</Nom>
            <addresse_principale identifiant="1">
                <Ligne>Ligne 1.1</Ligne>
                <Ligne>Ligne 1.2</Ligne>
                <code_postal>37000</code_postal>
                <ville>Tours</ville>
            </addresse_principale>
            <membershipDate>1999-12-31</membershipDate>
        </membre_bureau>
        <membre_bureau poste="trésorier" identifiant="11">
            <Prenom>bidule</Prenom>
            <Nom>truc</Nom>
            <addresse_principale identifiant="2">
                <Ligne>Ligne 2.1</Ligne>
                <Ligne>Ligne 2.2</Ligne>
                <code_postal>37250</code_postal>
                <ville>Veigné</ville>
            </addresse_principale>
            <membershipDate>2005-02-12</membershipDate>
        </membre_bureau>
        <adherent identifiant="101">
            <Prenom>Player</Prenom>
            <Nom>One</Nom>
            <addresse_principale identifiant="2001">
                <Ligne>Ligne 2001.1</Ligne>
                <Ligne>Ligne 2001.2</Ligne>
                <code_postal>37250</code_postal>
                <ville>Veigné</ville>
            </addresse_principale>
            <membershipDate>2005-02-12</membershipDate>
        </adherent>
        <adherent identifiant="102">
            <Prenom>Player</Prenom>
            <Nom>Two</Nom>
            <addresse_principale identifiant="2002">
                <Ligne>Ligne 2002.1</Ligne>
                <Ligne>Ligne 2002.2</Ligne>
                <code_postal>37250</code_postal>
                <ville>Veigné</ville>
            </addresse_principale>
            <membershipDate>2004-01-16</membershipDate>
        </adherent>
        <adherent identifiant="103">
            <Prenom>Player</Prenom>
            <Nom>Three</Nom>
            <addresse_principale identifiant="2003">
                <Ligne>Ligne 2003.1</Ligne>
                <Ligne>Ligne 2003.2</Ligne>
                <code_postal>37250</code_postal>
                <ville>Veigné</ville>
            </addresse_principale>
            <membershipDate>2008-05-01</membershipDate>
        </adherent>
        <adherent identifiant="104">
            <Prenom>Tony</Prenom>
            <Nom>Parker</Nom>
            <addresse_principale identifiant="2004">
                <Ligne>Ligne 2004.1</Ligne>
                <Ligne>Ligne 2004.2</Ligne>
                <code_postal>37250</code_postal>
                <ville>Veigné</ville>
            </addresse_principale>
            <membershipDate>2013-09-20</membershipDate>
        </adherent>
        <adherent identifiant="105">
            <Prenom>Rudy</Prenom>
            <Nom>Gobert</Nom>
            <addresse_principale identifiant="2005">
                <Ligne>Ligne 2005.1</Ligne>
                <Ligne>Ligne 2005.2</Ligne>
                <code_postal>37250</code_postal>
                <ville>Veigné</ville>
            </addresse_principale>
            <membershipDate>2013-09-20</membershipDate>
        </adherent>
        <donnateur type="PP" identifiant="2">
            <Prenom>Anthony Jr</Prenom>
            <Nom>Stark</Nom>
            <addresse_principale identifiant="255">
                <Ligne>Ligne 2.1</Ligne>
                <Ligne>Ligne 2.2</Ligne>
                <code_postal>37000</code_postal>
                <ville>Tours</ville>
            </addresse_principale>
            <donnation>10000000</donnation>
        </donnateur>
    </membres>
    <adherentCount>7</adherentCount>
    <address identifiant="3">
        <Ligne>Rue du stade</Ligne>
        <code_postal>37250</code_postal>
        <ville>Veigné</ville>
    </address>
</association_sportive>
```