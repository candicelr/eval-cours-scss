# Architecture

Dans un projet il est important d'avoir une bonne architecture pour se repérer plus facilement dans le projet.

A la racine du projet, on va trouver les fichiers html, package.json,package-lock.json ainsi que les dossiers node-modules et assets: 

![hierarchie](./assets/img/screen%204.png)

Dans assets, on va retrouver les dossiers: css, scss, img, js, et vidéo (si ily en a)

![hierarchie](./assets/img/screen%205.png)

Maintenant ce qui va nous importer, c'est ce que l'on va trouver dans scss. On va trouver les dossiers: asbtact, base, modules et pages ainsi que le fichier style.scss

![hierarchie](./assets/img/screen%206.png)

- Abstract: contient les fichiers variables, mixins, fonctions et index
- Base : contient les fichiers de reset (pour le reset de la feuille de style du navigateur par defaut) et le fichier global (pour le code commun à toutes les apges)
- Modules: pour les partis autonomes et réutilisables par exemples on va retrouver des fichiers comme : nav, footer, about,...
- Pages : contient toutes les pages du site avec dans chacune d'elles les import des modules correspondant
- Style.css: contient les import des fichiers reset et global

Remarque : Sur chaque page html il faut penser à importer le css de la page et le style.css qui contient le style commun à toutes les pages