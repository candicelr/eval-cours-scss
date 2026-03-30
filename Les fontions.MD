# Les fonctions

Les fonctions permettent d'effectuer des calculs automatiquement.

SCSS nous permet de créer nos propres fonctions ce qui n'est pas le cas de CSS.

# Comment ça marche 

On déclare une fonction de la manière suivante:

    @function nom fonction()

Remarque: Ici les parenthèses sont obligatoires contrairement aux mixins où elles sont facultatives.

On va pouvoir définir quelle valeur retourne la fonction, contrairement aux misins qui renvoient tout, en utilisant: 

    @return

### La polarisation

Cela consiste à demander une variable dans les parenthèses en l'intégrant dans la function de la manière suivante : #($nom-variable)

Les fonctions permettent de:

- Faciliter l'écriture des variables
- De créer des fonctions pratiques: par exmemple une fonction pour convertir les px en Rem

![fonction toRem](./assets/img/screen%203.png)

pour appeler la fonction on devra écrire:

    toRem(12px);
