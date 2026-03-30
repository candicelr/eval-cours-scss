# Les variables

En CSS, on a souvent du code qui se répète. Par exemple pour les couleurs dominantes du site que l'on va retrouver casiment partout. Ainsi, on va devoir rentrer les couleurs sur tout les éléments.

Le problème : si un jour mon client me dit qu'il veut changer les couleurs de son site, je vais devoir les changer sur tous les éléments.

## Solution: Les variables

Les variables consistent à stocker des valeurs réutilisables. Ainsi, on pourra les appliquer partout où on en aura besoin et le jour où on voudr amodifier une couleur, on aura juste à modifier la couelur de la varibale, et le chagement s'appliquera partout où j'ai appliquer ma variable (ce qui est un grand gain de temps)

- En CSS, on déclare les variables avec la speudo-classe :root

![variables css](./assets/img/screen%207.png)

- En SCSS, on déclare les variables avec le $

![variable scss](./assets/img/screen%202.png)

Pourquoi les variables SCSS sont préférées aux variables CSS ?

- Elles sont plus facile à écrire et à utiliser
- Elles sont techniquement plus performantes car contrairement aux variables CSS qui existent rellement lors de l'execution dans le navigateur, les variables, SCSS, elles, sont supprimées, et remplacées par les valeurs brutes, donc pas de stockage crée sur la RAM du PC. (Ce point reste secondaire car en réalitré, il faudrait créer des milliers de variables CSS pour voir la différence)
-Elles disposent de fonctionnalités que les variables CSS n'ont pas

Cependant, les variables CSS ont un avantage que les variables SCSS n'ont pas !

En effet, puisqu'elles existent lors de l'execution dans le navigateur, on peut changer leurs valeurs pour créer un thème clair ou sombre par exemple. Contrairement aux variables CSS qui ne leur permettent pas car elles n'existent pas au moment de l'execution dans le navigateur donc elles ne sont pas dynamiques (on ne peut pas changer leur valeur). On préféra donc utiliser les variables CSS, lorsqu'on utilisera des variables qui peuvent prendre plusieurs valeurs différentes.