###  Installer frictionless
`C:\Python39\Scripts\pip install -r requirements.txt`

[Le requirements.txt est celui du repo](https://github.com/CEREMA/schema-arrete-permanent-circulation/blob/master/requirements.txt), avec la version de frictionless ad-hoc

### Contrôler un schéma vis-à-vis d'un fichier CSV
`C:\Python39\Scripts\frictionless validate --schema schema.json exemple-valide.csv`

Attention, l'ordre des colonnes doit être respecté par rapport au schema.json

### Contrôler un schéma
`C:\Python39\Scripts\frictionless validate --type schema schema.json`

### Branche `develop`
Elle contient différentes ressources utiles à l'admin et au créateur de schéma.

### Comparer master à une version taggée
https://github.com/CEREMA/schema-arrete-circulation-marchandises/compare/v0.4.1...master

### Tester des regexes
Aller sur le site regexr. Exemple pour les multivalues séparées par une virgule : https://regexr.com/5t28l