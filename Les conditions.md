# Les condition 

En scss, les condition permettent de rendre les fonctions ou les mixins multi-usage et de créer des framework avec plusieurs partern design.

## Exemple pour les fonctions

Il existe des fontions pour convertir les px en Rem, mais on peut aussi vouloir des fonctions pour convertir les px en em. Cela veut dire, que l'on va devoir ecrire plusieurs fonctions, donc plusieurs fois le même code. Ainsi, si je veux modifier ma conversion plus tard je vais devoir la modifier dans toutes mes fonctions. 

La solution est d'utiliser les conditions pour convertir selon l'unité de mesure entrée par l'utilisateur.

Les fonctions fonctionnent avec: 

    -@if (si)
    -@else if (sinon si)
    -@else (si aucune des conditions précedante n'est valable, j'effectue une autre action -> souvent utilisé pour les erreurs)

Voici la fonction:

![les condition](./assets/img/screen%209.png)

Ici on renvoit la valeur selon l'unité rentré par l'utilisateur de la manière suivante:

    toRem("rem");