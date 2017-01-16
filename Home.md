# Les services Web

Vous trouverez sur ce wiki destinés aux étudiants de SIAD/M2 de l'université de Blois les énoncés des exercices. Les liens utiles, etc...

# Erratum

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



***
### Configuration du proxy pour Git & Maven

Vous trouverez sous le répertoire de partage un fichier ```VMLinuxSIAD_UpdateProxy.sh```, copiez le sur votre bureau windows.

Lancez votre machine virtuelle linux webservice. Une fois lancée, rendez vous dans l'explorateur de fichier et sélectionnez le point de montage de partage.

Copiez le fichier à la racine de votre répertoire ```~/dev/```.

Lancez un terminal, et exécutez les commande suivante : 

```shell
cd dev

chmod +x VMLinuxSIAD_UpdateProxy.sh

./VMLinuxSIAD_UpdateProxy.sh
``` 

Après retournez à la racine de votre repertoire et lancez le script d'update : 

```shell
cd

~./siadUpdate.sh

```

et le tour est joué  :metal:
