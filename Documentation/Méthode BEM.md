# Méthode BEM

BEM est l'acronyme pour (Boc, Element, Modifier). C'est une convention de nommage.

-Bloc = Element indépendant qui fonctionne seul
-Element = Element qui dépend d'un bloc
-Modifier = Etat d'un bloc ou d'un élément

Lorsqu'on code en CSS, on a deux problèmes.

## Premier problème : La spécificité

En CSS, lorsqu'on utilise un ciblage trop précis, cela devient un enfer à changer.

-> La solution est d'utiliser la méhtode BEM qui permet d'utiliser une convention de nommage qui évite les répétitions et qui permet d'être précis sans risquer de modifier deux éléments sans faire exprès. 

## Deuxième problème: l'effet de bord

En CSS, un ciblage pas suffisament précis devient un risque de faire des erreurs. Par exemple: si on cible un span on risque de cibler des icônes non voulues.

-> Le solution est d'utiliser la méthode BEM qui permet de cibler précisement un élément.

## Exemples d'utilisation

Prenons l'exemple d'un formulaire: 

Avec la méthode BEM, on a :

- Le bloc formumaire
- Les éléments (lables, inputs, boutons)
- Le modifier (mode sombre par exemple)

On l'écrira de la manière suivante:

.formulaire__button--darkmode

-> Pour les éléments contenu dans le bloc on va les rajouter à la suite du bloc avec __

-> Pour les modifiers qui sont les états on va les rajouter en utilisant les --

Remarque: 

- Il faut utiliser des noms de class suffisament unique pour ne pas risquer les duplications mais suffisament spécifique pour être prévisible. 

Par exemple: header-main (c'est bien) mais header (trop générique)
- Il faut éviter d'empiler les éléments sur plus de deux niveaux
- Les éléments prévus pour fonctionner seul deviennent des blocs car ils sont indépendants
