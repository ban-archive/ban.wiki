# Ne pas modifier les positions des autres sources
Chaque objet position est décrit entre autres par un champ "source", correspondant à l'organisme ayant créé cette position, par exemple "DGFIP / ETALAB". Seul l'organisme qui a créé une position pourra la modifier. Par exemple, la DGFiP pourra déplacer une position créée par DGFIP / ETALAB.  Si une position de notre source n'existe pas, il faut créer une nouvelle position, qui aura comme source notre organisme.

Ceci n'est pas le cas pour les objets housenumber et group où des appariements sont effectués entre les sources. Ces objets peuvent donc être modifiés par toutes les sources.

# Récupérer l'identifiant BAN avant importation
Il faut récupérer l'identifiant BAN, déterminé pour chaque objet de chaque classe, avant toute importation: cet identifiant est unique, ce qui permet de récupérer les objets modifiés.

# Compléments d'adressage des positions
Ce sont des champs des objets Position qui permettent de spécifier textuellement les Positions, quand le type de positionnement n'est pas suffisant, par exemple "Entrée A" pour une position de type "Building". Il n'y a pas de règles d'acceptation de ces textes mais il faut bien distinguer un complément d'adressage sur la Position qui affine cette position et un libellé de Group, lui regroupe plusieurs positions, par exemple "résidence des citrons" est valable pour plusieurs adresses regroupée dans un Group résidence.

# Graphie des groupes d'adresses
Créer des groupes d'adresses avec un libellé ou modifier les libellés par un nom en minuscules accentuées capitalisées. De cette façon, les noms en majuscule, de moins bonne qualité, disparaîtront progressivement.

# Adresses particulières
Pas d'intégration d'adresses en 0

