# Préprocesseur c'est quoi ?

Un preprocesseur permet d'étendre les fonctionnalités CSS via leur propre langage de script. Cela va ainsi facilité la vie du développeur notamment sur des projets volumineux. 

Un préprocesseur utilise un langage proche du CSS qui va être converti ensuite en CSS.

Les avantages d'utiliser un préprocesseur:

-L'apport des variables comme en programmation
-La notation imbriqué pour modulariser le code CSS
-Des fonctionnalités pour organiser de façon logique les CSS en fichiers
-Des opérations et fonctions pour assombrir, éclaicir, traiter les couleurs, effectuer des calculs
-Des fonctions personnalisées selon vos besoins avec des boucles, des paramètres et des conditions
-Des extraits de codes réutilisables



-> En CSS on a 3 problèmes 

## Premier problème: la duplication

Dans des design cohérent, on a souvent du code CSS qui se répète, que ce soit pour la barre de navigation, le footer, des cards... qui ont généralement les mêmes couleurs de fond et les mêmes arrondis. 

Ainsi, soit on va utiliser des class communes pour tout les éléments, mais dans ce cas là, il y a un risque de modifier tous les éléments si on veut changer qu'une seule modale 

Soit on va utiliser des class séparés par éléments mais celà entraine beaucoup de duplication de code. 

Le prépocesseur SCSS va nous permettent d'utiliser ce que l'on appelle des mixins, qui sont des blocs de code réutilisable.

## Deuxième problème : l'absence de logique 

En CSS, on a souvent des morceaux de code redondants: par exemples si on a plusieurs couleurs on va devoir configurés ces couleurs partout où on en a beosin ce qui est long et fastidieux. 

Le préprocesseur SCSS permet de facilier l'écriture et la lecteur en définissant des tableaux de couleurs qui setont ensuite utilisé dans des fonctions (boucles)

## Troisième problème : Structure lourde

Une structure lourdre rend la maintenant difficilie en raison du manque de structure.

En CSS, le manque de structure conduit à des fichiers vomumineux, il est donc compliqué de s'y retrouvé dedans. 

Le prérpocesseur SCSS nous va nous permettent de diviser le projet en plusieurs fichiers sans pour auant avoir plusieurs fichiers CSS à la fin car ces deriers seront combiné en 1 seul fichier CSS.