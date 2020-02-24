Cette page est pédagogique. Elle décrit quelques choix effectués dans la BAN pour modéliser les données adresse, avant toute modélisation informatique (https://github.com/BaseAdresseNationale/ban/wiki/Ressources-de-l'API-de-gestion). Ces choix sont  particuliers à la BAN.

# Multi-positions
Les adresses ont la possibilité d'être décrite par plusieurs positions. Imaginez un grand site, comme une zone commerciale. Dans la BAN, on référence ainsi plusieurs entrées pour un même ensemble de bâtiments (par exemple: entrées A, B, C et entrée secours). Il y a donc plusieurs objets de Position pointant sur une seule adresse sémantique, soit Housenumber. Le type de position est lui spécifié grâce à l'attribut de Position appelé Kind.

# Multi-sources
Les adresses sont également décrites par plusieurs sources, selon les organismes origines de ces adresses. Pour le même ensemble de bâtiments, il peut y avoir 3-4 sources d'adresses qui se combinent avec les Kind précédent: Entrée A - Mairie, Entrée B - DGFIP, Entrée C - IGN, Entrée Secours - SDIS. Il y a cependant 1 seul objet Housenumber, issu de l'appariement de ces sources. 

# Le groupe d'adresses
Les adresses sont groupées selon des ensembles: rues, lieux-dits ou même résidence.
Dans la BAN, ces groupes d'adresses sont référencés dans la classe Group, qui contient plusieurs adresses sémantiques, des Housenumber. 

# Les libellés des groupes d'adresses
Les noms des groupes ont une graphie hétérogène:
* majuscules désaccentuées abrégées.
* majuscules désaccentuées non abrégées.
* minuscules accentuées capitalisées. 
Cette différence vient de l'initialisation de données, qui provient de producteurs de données différents (IGN, La Poste, DGFiP).
Les contributeurs doivent eux-mêmes modifier la graphie pour la rendre homogène et de bonne qualité: minuscules accentuées capitalisées > majuscules désaccentuées non abrégées > majuscules désaccentuées abrégées.

# Le coup de tampon / le flag


# La redirection
