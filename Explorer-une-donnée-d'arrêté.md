Nous allons afficher toutes les règles relatives aux véhicules de 9 tonnes.

# Filtrer
Activez les auto-filtres sur le fichier

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/2.png)

Affichons les règles relatives aux véhicules de 9 tonnes en PTAC (Poids Total Autorisé en Charge), qui correspond au tonnage maximal autorisé.

Pour cela, sélectionnons les valeurs de VEH_TONNAGE_MAX à 9

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/3.png)

On voit que les lignes relatives à cette règlementation s'affichent :

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/4.png)

On peut aussi filtrer selon les articles

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/6.png)

Ce qui donne

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/7.png)

Les filtres sont les suivants :

- Article 9-4-1
- Véhicules de 9 tonnes

# Interpréter
Parcourons le fichier horizontalement, le long des différentes colonnes.

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/12.png)

On voit que les règles de l'article 9-4-1 interdisent la circulation de tous les véhicules...

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/13.png)

...d'un PTAC de 9 tonnes, à différents jours et heures de la journée...

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/14.png)

...sur différentes rues...

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/15.png)

...car s'y effectuent le marché paysan (c'est le motif entourant cette règle).

Ainsi, la règlementation sur la rue Victor Hugo ne s'applique qu'à la période du 1er Avril à la fin des vacances de la Toussaint.

# Parcourir le fichier plus confortablement
Nous voyons pas mal de colonnes vides.

Voici comment les cacher pour faciliter la navigation.

On sélectionne les colonnes à masquer puis on clique sur "Masquer les colonnes"

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/9.png)

Pour les réafficher, on sélectionne la rangée de colonnes qui masquent les colonnes, ou bien toutes les colonnes, et on clique sur "Afficher les colonnes"

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/11.png)

Les colonnes réapparaîtront.

# Autres filtres
Vous pouvez également filtrer le fichier par usage du véhicule. Filtrons par exemple les lignes relatives aux véhicules de livraison

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/5.png)

Ce qui donne :

![](https://raw.githubusercontent.com/wiki/CEREMA/schema-arrete-circulation-marchandises/files/lire-csv/17.png)