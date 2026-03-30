## Instalation: npm & package manager

Pour installer SASS on va devoir installer un package manager. C'est comme un play store. 

Npm est un programmes qui contient des applications et que l'on va installer directement sur notre projet. Les éléments installés avec npm se trouveront alors dans un dossier node modules. 

## Pourquoi on a besoin d'installer npm sur notre projet ? 

Pour pouvour utiliser SASS, on a besoin du package SASS et ce package se trouve sur npm.

Remarque: On a besoin d'installé le package directement sur le projet pour qu'il focntionne quoiqu'il arrive. Par exemple si je partage le projet à un collègue. 

## Comment faire ?

Pour installé SASS on va entrer la commande suivante dans le Terminal:

npm i -d SASS

Une fois que l'on a fait cette commande, on a voir apparaître le dossier node-modules qui contient SASS et le fichier package.json qui indique sa présence.

Maintenant on va devoir écrire le script suivant dans le fichier package.json:

![script SASS](<screen 1.png>)


-> Celui-ci va permetttre de convertir le SCSS en CSS

Pour lancer le script, on devra entrer la commande suivante dans le Terminal:

npm run build

Remarque: Lors d'une collaboration, ile st recommandé de supprimer le dossier node-modules car celui -ci peut alourdir le projet et corrompre le partage. De plus, il ne contiendra pas obligatoirement la dernière mise à jour de SASS. 

Lorsque votre collègue recevra le projet, il aura plus qu'à rentrer la commande suivante dans le Terminal pour récupérer tout ce qui est décrit dans package.json.