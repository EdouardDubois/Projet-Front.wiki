Il est possible de créer simplement un niveau dans le fichier niveaux.js en ajoutant un objet au bon format.
les niveaux sont générés à partir d'un _Array_ en deux dimensions de 12 de large pour 8 de haut.
Ci dessous un exemple d'un niveau vide.

    var vide = [
      [0,0,0,0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0,0,0,0],
    ];

Chaque 0 représente un bloc et peut être remplacé par une de ces valeurs possibles :

1 à 6 : bloc normal cassable en 1 à 6 coups.
"metal" : bloc en metal incassable.

Ils sont alors placés dans la div.boiteBrique.