# Collections : List & Map

-> Sur un site on a souvent des espaces, des tailles de typos qui se répète. Pour cela on va crer des variables pour chacune des tailles de typos, des marges...

On aura quelque chose comme cela:

![variables](./assets/img/screen%202.png)

Les List & map permettent de créer plusieurs variables en une seule et même variables.

### Les list et les maps s'utilisent de la manière suivante: 

#### Les list

$spaces: 4px, 8px, 50px, 64px,

Pour les utiliser, on va utiliser nth:

    margin-top: nth($space, 1);

Ici on va chercher la première valeur du tableau qui est 4px

#### Les maps

$spaces: (
    "sm": 12px,
    "md": 16px,
    "lg" : 24px,
)

Pour les utiliser, on va utiliser map-get:

    margin-top: map-get($space, "sm");

Ici on va chercher la première valeur qui est 12px

Remarques : Les list & les maps sont surtout utile dans les boucles