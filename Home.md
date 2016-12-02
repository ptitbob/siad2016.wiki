# Les services Web

Vous trouverez sur ce wiki destinés aux étudiants de SIAD/M2 de l'université de Blois les énoncés des exercices. Les liens utiles, etc...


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
