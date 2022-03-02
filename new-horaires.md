Pour le schéma sur les arrêtés de circulation, le format Opening Hours a été adopté pour définir les heures et jours de circulation, dans le champ `PERIODE_JH`

Vous trouverez sur le wiki OpenStreetMap des éléments sur comment écrire ces chaînes de caractères.

Aussi, l'outil yohours permet d'extraire de façon intuitive les chaînes Opening Hours correspondant à vos périodes.

# Un cas simple
Soit cette règle issue de l'arrêté de Cassis de 2019

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/horaires/simple.png)

Pour mentionner tous les jours, nous pouvons écrire `Mo-Su`

Il est bien de préciser que les jours fériés sont aussi inclus. Les jours fériés sont mentionnés par `PH`

Nous pouvons dès lors écrire `Mo-Su,PH`

Nous devons préciser les heures. Pour indiquer l'on ne peut circuler qu'entre 6h et 10h, nous écrivons `06:00-10:00`, ce qui donne au final pour la chaîne complète `Mo-Su,PH 06:00-10:00`

# Mention du lendemain
Soit l'article 9-3-1 :

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/horaires/lendemain.png)

Ici, nous avons deux périodes :

- du lundi au samedi inclus de 11h à 19h et de minuit à 6h le lendemain
- les dimanches et jours fériés de 10h à 19H puis de minuit à 6h le lendemain

Concentrons-nous dans un premier temps sur du lundi au samedi inclus de 11h à 19h et de minuit à 6h le lendemain.

## Première période
Nous pouvons l'écrire comme ceci : `Mo-Sa 10:00-19:00, 00:00-06:00`

- `Mo-Sa` indique du lundi au samedi
- `11:00-19:00` indique la première période horaire
- `24:00-06:00` indique la seconde période. Elle est séparée de la première période par une virgule. De manière implicite, on déduit que 06:00 ne définit pas l'heure du jour, mais celle du lendemain.

## Seconde période
Concentrons-nous ensuite sur les dimanches et jours fériés de 10h à 19h puis de minuit à 6h le lendemain.

Nous pouvons l'écrire comme ceci : `Su,PH 10:00-19:00, 00:00-06:00`

- `Su,PH` indique le dimanche et les jours fériés
- `10:00-19:00` dinqique de 1àh à 19h
- `00:00-06:00` indique de minuit à 6h le lendemain.

## Chaîne finale
Finalement, on assemble les deux périodes en les séparant par un `;` : `periode1; periode2`

On obtient alors : `Mo-Sa 11:00-19:00, 00:00-06:00; Su,PH 10:00-19:00, 00:00-06:00 `

## Période d'application
A noter que l'article définit une période d'application qui va de la Fin des vacances de la Toussaint au 31 Mars.

Du coup, nous remplissons la colonne PERIODE_DEBUT à et la colonne PERIODE_FIN à 31 Mars.

## Dans le tableau
Voici à quoi ressemblent les informations dans le tableau :

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/horaires/tableau.png)

   
# A partir de

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/horaires/des.png)

Ici, l'heure de fin n'est pas indiquée. Nous écrivons `Su,PH 10:00+`