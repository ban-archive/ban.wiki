Cette page est pédagogique. Elle décrit quelques choix effectués dans la BAN pour modéliser les données adresse, avant toute modélisation informatique (https://github.com/BaseAdresseNationale/ban/wiki/Ressources-de-l'API-de-gestion). Ces choix sont  particuliers à la BAN.

# Multi-positions
Les adresses ont la possibilité d'être décrite par plusieurs positions. Imaginez un grand site, comme une zone commerciale. Dans la BAN, on référence ainsi plusieurs entrées pour un même ensemble de bâtiment (par exemple: entrées A, B, C et entrée secours). Il y a donc plusieurs objets de Position pointant sur une seule adresse sémantique, soit Housenumber. Le type de position est lui spécifié grâce à l'attribut de Position appelé Kind.

# Le groupe d'adresses
Les adresses sont groupées selon des ensembles: rues, lieux-dits ou même résidence.
Dans la BAN, ces groupes d'adresse sont référencés dans la classe Group, qui contient plusieurs adresses sémantiques, soit Housenumber. 

# Le coup de tampon / le flag


# La redirection
