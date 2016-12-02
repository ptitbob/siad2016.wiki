##Java API for WebService - aka SOAP

> Old fashioned WebService :smirk:

Dans ce module, le but sera d'exposer un webservice SOAP.

Vous vous appuyerez sur les entités définies dans le module ```91-data```

Afin de produire le résultat attendu, vous devrez créer des services (EJB) qui vous permettrons de recupérer les données depuis la base.

Puis au niveau de chaque ws, au cas selon vos choix d'implementation, renvoyer les données directement ou les transformer sous forme d'objet de transfert.

> ***Pour cet exercice, vous devrez utiliser*** (*exceptionnellement*) ***Netbeans et glassfish*** ainsi que SOAPUI (*que vous devrez installer* - cf ci-dessous).

---

#### Installation de SOAPUI

Rendez vous sur [Page de download SOAPUI](https://www.soapui.org/downloads/soapui.html)

Une fois téléchargé, lancer l'installeur et suivez l'installation par défaut (sans inclure source ou autre, limitez vous à l’essentiel)

Une fois installé, passez à la suite.

---

### Le modele

![Le modele](images/modele.png)

Le liaison ```OneToMany``` sont implémenté sous forme Lazy.

> ***Petit rappel*** : une liaison (```@OneToMany```, ```@OneToOne```, ```@ManyToOne```) implique que les donnée seront chargé via une requete différente lorsque celle-ci seront accédées.
> Parfois, cela implique un nombre considérable de requête, parfois non... :smiley: 

---

## Les webservices

### Webservice de politesse :smirk:

Implementer un webservice qui vous dit bonjour en réponse au passage d'un nom, et un autre qui renvoi la chaine "*Bienvenue à Blois*"

Le nom du webservice sera : ```siadHelloService```

Le nom du "port" sera : ```siadHello```

### Webservice region

Vous devrez implementer un webservice exposant 3 méthodes : 

* La liste des régions
    * Informations renvoyées : 
        * Nom de la région
        * n° INSEE de la région
    * Nom de la méthode (en terme wsdl) : ```region_liste```
* Information de la région
    * Information neccessaire
        * n° INSEE de la région
    * Informations renvoyées
        * Nom de la région
        * n° INSEE de la région
        * Nom du chef lieu (listes des code postaux)
        * Liste des département
    * nom de la méthode : ```region_information```
* Liste de toutes les villes de la région
    * Information neccessaire
        * nombre d'item max
        * index de départ (permet avec le precedent de limité et donc d'assurer une pagination)
        * N° INSEE de la région
    * Informations renvoyées
        * Nom de la ville
            * liste des code postaux attachés
    * nom de la méthode : ```region_liste_villes```

Le nom du webservice sera : ```siadRegionService```

Le nom du "port" sera : ```siadRegion```

---

#### Que faire du wsdl avec SOAPUI ?  :smiling_imp:

* Lancez SOAPUI, clic droit sur projet : sélectionnez "***new SOAP Project***
* Dans le dialogue ouvert, choisissez un nom et fournissez le wsdl téléchargé.
* ...
