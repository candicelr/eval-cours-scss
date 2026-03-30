# Les Mixins

Les mixins sont des blocs de style réutilisable.

### On déclare les mixins de la manière suivante:

    @mixin nom mixin()

### On les appel de la manière suivante

    @include nom mixin()

-> Les mixins doivent toujours se mettre en premier dans le code car cela va permette d'écraser leur valeur en cas de changement.

### Les paramètres

Les mixins peuvent prendre des paramètres en rentrant une variable dans les parenthèses, de la manière suivante:

    @mixin card($margin,$radius){
        margin : $margin;
        border-radius : $radius;
    }

    @include card(50px, 5px)

-> Ici la card prendra 50px de marge et 5px pour le radius.

On peut également renseigner une valeur par défaut aux variables de la manière suivante:

    @mixin card($margin= 50px, $radius=5px){
        margin : $margin;
        border-radius : $radius;
    }

Ainsi, si on ne renseigne pas de valeur lors de l'apppelle de la mixin, elle prendra par défaut 50px de marge et 5px de radius.