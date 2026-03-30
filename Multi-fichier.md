# Multifichier 

En CSS, on peut creer plusieurs fichiers mais cela créer 2 poblèmes:

1- On va devoir importer tous les fichiers dans le html (problème mineur)
2-Problème plus important : si on a plusieurs fichier CSS cela va demander au navigateur de téléchager chaque fichier 1 par 1, et chaque téléchargement demande une connexion serveur qui peut prendre quelques secondes selon le réseau, donc mutliplier par beaucpup de fichier, cela peut vite alourdir le temps de chargement. 

SCSS résout le problème car il permet de diviser le projet en plusoeurs fichier, tout en ayant à la fin qu'un seul fichier CSS combiné. Cela permet au developpeur de rnager son projet comme il veut et l'utilisateur aura a la fin qu'un seul fichier CSS a télécharger. 

## Comment cela marche ? 

On va creer des fichiers séparés pour les différentes parti autonomes que l'on va placer dans un dossier modules. On va également pouvoir creer des fichiers séparés pour les variables, les mixins et les fontions pour mieux s'y retrouver. 

On aura aussi un fichier pages dans lequel on va devoir réintégrer les bouts de codes créer dans modules.

## Le @use
Pour cela on va avoir besoin du @use qui permet d'importer des fichiers sur la page.

exemple dans la page d'accueil on va importer la barre de navigation et le footer de la manière suivante:

    @use "../../modules/nav.scss";
    @use "../../modules/footer.scss";

Les ../.. signifie que l'on retourne deux fois en arrières par rapport à là où je suis dans la hierarchie du projet.

On va également avoir besoin d'importer les variables sur la plupart des pages et modules. 

On va donc utiliser le @use pour les importer: 

    @use "../../abstract/variables.scss";

-> Dans ce cas là, pour utiliser les variables on va devoir utiliser ce que l'on appelle un namespace (le nom du fichier) pour pouvoir utiliser les variables. 

Par exemple:

    variables.$text-sm

Pour éviter d'avoir à utiliser ces namespaces, on va utiliser ce que l'on appel un allias. Il s'utilise de la manière suivante: 

    @use "../../abstract/variables.scss" as v;

Ici on aura plu a écrire variables mais v, pour utiliser les variables

-> Encore mieux: il existe un allias qui permet de ne plus du tout avoir à utiliser de nom de fichier, c'est le allias *. Voici un exemple:

    @use "../../abstract/variables.scss" as *;

Remarque : Pour éviter que les fichiers soient convertis en CSS on va utiliser _ devant le nom des fichiers, ainsi ils seront considérés comme des fichiers abstraits, qui sont considérés comme utilisés ailleurs.

## Le @forward

Pour la plupart des fichiers on va avoir besoin d'importer les variables, les mixins, et les fonctions. On va donc devoir importer les 3 à chaque fois.

La solution est de créer un dossier abstract dans lequel vous aller mettre vos 3 fichiers. 

Puis creer un fichier _index.scss dans lequel vous aller importer vos 3 fichiers en utilisant le @forward, de la manière suivante: 

    @forward "fonctions.scss";
    @forward "variables.scss";
    @forward "mixins.scss";

Le @forward permet de creer un pont, c'est à dire que les ficiers seront utilées uniquement en dehors du dossier astracts. Cela va permettent d'importer uniquement le dossier asbract, pour importer nos 3 fichiers, de la manière suivante: 

    @use "../../abstract"as *;

Remarque : Ici on a pas besoin de préciser le nom du fichier index car lorsqu'on ne renseigne pas de fichier, par défaut le dossier va chercher le fichier qui se nomme index.