#Introduction

Cette page décrit le modèle de données de la BAN (Base Adresse Nationale).

Elle présente le schéma UML et une description sommaire des principales classes du modèle.

Elle décrit ensuite les champs des différentes classes puis les champs communs.

Elle présente également les autres classes du modèle, comme la classe Version qui contient les différentes versions 
d'un objet

#Ressources principales
![diagrammesimplifie](https://cloud.githubusercontent.com/assets/23050425/20427125/bb2be3f4-ad82-11e6-92f0-4362f692815f.png)

Le modèle comprend les ressources principales suivantes :

- __housenumber__ définit une adresse logique (numéro, ordinal (bis, ter, A, B …) …). C'est la classe centrale du modèle
- __group__ permet de modéliser les regroupements d'adresses, typiquement les voies, les lieux-dits, quartier, ancienne commune…. Un « HouseNumber » a un groupe principal et éventuellement des groupes secondaires (relation Hn\_group\_through )
- __postcode__ définit les codes postaux. Un « HouseNumber » a un « Postcode ». Attention dans la BAN, les codes postaux sont découpés aux communes
- __municipality__ définit les communes. Un « PostCode » et un « Group » sont liés à une « Municipality ».
- __position__ précise la localisation physique d’une adresse. Elle peut aussi contenir des informations complémentaires (source de la donnée, type de localisation (« Entrance», « Building »…) et un nom ).   C’est la seule classe géométrique du modèle. Un « HouseNumber » peut avoir 0 ou n positions de sources différentes. Une position peut avoir des positions filles. Par exemple une position "Entrance" précisant l'entrée principale d'une propriété pourra avoir des positions filles de type "building" précisant chaque bâtiment de la propriété.

Une adresse est au final représentée par la composition de ces différents éléments.

#Champs spécifiques des ressources principales

## Municipality

La classe « Municipality » regroupe les communes. 

Ces données proviennent principalement du Code Officiel  Géographique (COG) publié par l’INSEE.

Les données de cette classe sont en lecture seule pour la plupart des utilisateurs.

Champs|Type|Description            
:-----|:---|:----------
name|varchar(200)|Nom
alias|varchar(255)[]|Autres noms
insee|varchar(5)|Code insee
siren|varchar(9)|Code siren de la commune

Un « PostCode » et un « Group » sont liés à une « Municipality ».

## PostCode

La classe « Postcode » regroupe les codes postaux. 

Les données de cette classe sont en lecture seule pour la plupart des utilisateurs, sauf pour La Poste qui peut créer/modifier ces codes postaux


Champs|Type|Description              
:-----|:---|:----------
name|varchar(200)|Nom
alias|varchar(255)[]|Autres noms
code|varchar(255)|Code postal
municipality|varchar(50)|Lien vers la municipality
complement|varchar(38)|Nom de l'ancienne commune

Un « HouseNumber » a un « Postcode ». 

Attention dans la BAN, les codes postaux sont découpés aux communes. Par exemple, dans la réalité, le code postal « 01000 » comprend 2 communes : Bourg-en-Bresse (insee = 01053) et Saint-Denis-Lès-Bourg (insee = 01344). Dans la Ban, il y a 2 instances pour modéliser ce code postal : 

* Postcode code =01000, name « BOURG-EN-BRESSE » pointant vers la commune de Bourg-en-Bresse.
* Postcode code =01000, name « ST DENIS LES BOURG » pointant vers la commune de Saint-Denis-lès-Bourg
                 
## Group

La classe « Group » permet de modéliser les regroupements d'adresses, typiquement les voies, les lieux-dits, quartier, ancienne commune…. 

Champs|Type|Description|Liste de valeurs possibles               
:-----|:---|:----------|--------------------------
name|varchar(200)|Nom
alias|varchar(255)[]|Autres noms
kind|varchar(64)|Type du groupe|area : lieu-dit
 ||||way : voie
adressing|varchar(16)|Type d'adressage|anarchical : les numéros de la voie ne sont pas ordonnés
 ||||classical : un côté de la rue porte des numéros pairs, l’autre des numéros impairs. Les numéros sont ordonnés
 ||||linear : les numéros sont ordonnés le long de chaque côté de la rue, mais sans distinction pair ou impair.
 ||||metric : les numéros correspondent à la distance entre leurs positions et le point origine de la rue.
 ||||mixed : la rue comporte 2 types d'adressages différents
fantoir|varchar(255)|code fantoir
laposte|varchar(10)|identifiant poste
ign|varchar(24)|identifiant ign
municipality_id|varchar(50)|Lien vers la municipality
                
Un « HouseNumber » a un groupe principal (relation « parent ») et éventuellement des groupes secondaires (relation « ancestor »)

## Housenumber

La classe « housenumber » définit une adresse logique (numéro, ordinal (bis, ter, A, B …) …). C'est la classe centrale du modèle

Champs|Type|Description               
:-----|:---|:----------
number|varchar(16)|Numéro
ordinal|varchar(16)|Extension ("BIS", "A" ...)
cia|varchar(100)|Clé d’interopérabilité du house number (concaténation du code insee, du code rivoli de la voie/lieu-dit, du numéro et de l’extension)
laposte|varchar(10)|Identifiant poste
ign|varchar(24)|Identifiant ign
parent|varchar(50)|Lien vers le groupe principal
ancestors|varchar(50)[]|Liens vers les groupes secondaires
postcode|varchar(50)|Lien vers le postcode

Une « Position » pointe vers un « HouseNumber ».

Un « HouseNumber » a un groupe principal (champ « parent ») et éventuellement des groupes secondaires (champ « ancestors »).

Considérons l’exemple suivant : le numéro 1 de la rue des pétunias dans le lotissement des fleurs.

Dans ce cas, dans la BAN, le « Housenumber » 1 pointera vers le groupe « Rue des Pétunias » via la relation « parent » (groupe principal). Il pointera via la relation ancestors (groupe secondaire) vers le groupe « Lotissement des Fleurs ». 

La BAN contient des numéros en 0, 5000, 9000 : il s’agit la plupart du temps de numéro inconnu (numéros donnés souvent par la DGFIP)

La BAN contient des « Housenumber » dont le numéro est vide. Par exemple, Il y a un numéro vide sur les groupes ne contenant pas de « Housenumber » pour faire le lien entre le « Group » et le « Postcode ».

## Position

La classe « Position » précise la localisation physique d’une adresse. C’est la seule classe du modèle à posséder une géométrie. Des champs (center, kind, positioning) précisent cette localisation géométrique. Le champ « name » permet de donner un nom à une position (Exemple « Escalier A »). Une position peut ne pas avoir de géométrie. Il convient alors de lui donner un nom.

Champs|Type|Description|Liste de valeurs possibles               
:-----|:---|:----------|--------------------------
center|Point|Géométrie ponctuelle de l'adresse en WGS84
name|varchar(200)|Complément d'adressage (Par exemple "Entrée A", "Résidence des fleurs" ...)|
source|varchar(64)|Source de la donnée
kind|varchar(64)|Type de la localisation géométrique de la position|entrance : identifie le point d'accès principal à une enceinte ouverte ou fermée, un groupe de bâtiments, un terrain
 ||||building : identifie un bâtiment ou une partie de bâtiment.
 ||||staircase : identifie une cage d’escalier, en temps normal à l’intérieur d’un bâtiment
 ||||unit : identifie un logement ou une pièce à l’intérieur d’un bâtiment
 ||||parcel : identifie une parcelle cadastrale
 ||||segment : position dérivée du segment de la voie de rattachement.
 ||||utility : identifie un point d’accès technique (ex : local disposant d’organe de coupure eau, électricité, gaz, etc)
 ||||postal : identifie un point de délivrance postale (boîte aux lettres)
 ||||area : placé dans le lieu-dit
 ||||unknown : type inconnu
positioning|varchar(32)|Méthode de positionnement|dgps : GPS différentiel
 ||||gps : GPS
 ||||imagery : saisie sur ortho ou autre
 ||||projection : projection du centre parcelle sur le tronçon linéaire représentant la rue
 ||||interpolation : placement par interpolation des numéros portés par le le tronçon linéaire représentant la rue 
 ||||other : autre méthode
comment|text|Commentaire
ign|varchar(24)|Identifiant ign
parent|varchar(50)|Lien vers la position mère
housenumber|varchar(50)|Lien vers le housenumber
source_kind|varchar|Type_contributor de la session du created_by


### Exemple 1

Un « HouseNumber » peut avoir 0 ou n positions. 

Un « HouseNumber » peut ne pas avoir de positions, lorsque, par exemple, ni la commune, ni la DGFIP, ni l’IGN n’ont fourni de géométrie pour un numéro particulier que La Poste a indiqué.

Un « HouseNumber » peut avoir plusieurs positions par exemple lorsque n organismes différents ont une géométrie pour ce numéro.

![ex1](https://cloud.githubusercontent.com/assets/23050425/20599553/ea655e2c-b24e-11e6-8515-b3cda61a1a36.png)

Dans cet exemple, les positions sont représentées par des points noirs. On voit que chaque numéro possède 2 positions : 
* Une position de source « DGFIP BANO » plutôt proche du bâtiment. 
* Une position de source « IGN » au niveau de l’entrée principale de la propriété et proche de la rue

Ces positions peuvent être de même « kind » ou non. Dans l’exemple précédent, elles sont par exemple toutes de kind « entrance ».

### Exemple 2

Une position peut être nommé par exemple « Escalier A », « Résidence des Fleurs » … Ce champ correspond en partie à la notion de complément d’adressage dans les données de La Poste. Cependant tous les compléments d’adressage de La Poste ne sont pas stockés dans le champ « name » de Position. Les compléments représentant des groupes de « Housenumber » comme par exemple les lotissements, certaines résidences, les domaines, cités …, ont plutôt leur place dans la classe « Group ».

Illustration|Commentaire
:-----------|:----------
![ex2](https://cloud.githubusercontent.com/assets/23050425/20599949/598489d4-b251-11e6-988e-d7209e11cc50.png)|Dans cet exemple, le « Group » « Rue des Jonquilles » contient 3 « Housenumber » : les numéros 1, 2 et 3. L’ensemble appartient à la cité des Fleurs. La cité des Fleurs a donc sa place dans la classe « Group ». Les 3 « Housenumber » pointeront vers le groupe « Cité des Fleurs » via la relation ancestor (groupe secondaire). Le champ « name » des « Positions » ne sera pas utilisé.
![ex3](https://cloud.githubusercontent.com/assets/23050425/20600096/2495476c-b252-11e6-98fd-08d3a74cda23.png)|Dans cet exemple, le numéro 1 de la rue de l’océan permet d’accéder à un ensemble de 3  résidences nommées. Une position est à placer à l’entrée principale de la propriété. 3 autres positions sont à placer sur chaque résidence avec le champ « Name » précisant le nom de chaque résidence.
![ex4](https://cloud.githubusercontent.com/assets/23050425/20600191/a19369ec-b252-11e6-94e3-7bdbb3431683.png)| Dans cet exemple, le numéro 1 de la rue de l’océan permet d’accéder à un grand bâtiment possédant plusieurs entrées nommées. Une position est à placer à l’entrée principale de la propriété. 3 autres positions sont à placer sur chaque entrée avec le champ « Name » précisant le nom de l’entrée.

### Exemple 3

La relation « parent » permet de lier une position « fille » a une position « parente ».

Ceci permet de modéliser une hiérarchie entre les positions, comme dans l’exemple suivant : 

![ex5](https://cloud.githubusercontent.com/assets/23050425/20600252/f3ea9ada-b252-11e6-97fb-8b8a6c61332b.png)

Dans cet exemple, le numéro 1 de la rue de l’Océan, permet d’accéder à la résidence Surcouf, qui possèdent plusieurs entrées.

Dans la BAN, on peut modéliser cette hiérarchie de positions en créant :
* 1 position de kind « entrance » à l’entrée principale de la propriété
* 1 position de kind « building » et de name « Résidence Surcouf » ayant pour parent la position précédente
* 3 positions de kind « staircase » ayant pour parent la position précédente et pour « name » le nom de chaque entrée.


# Autres champs communs aux ressources principales

Les principales classes du modèle dérivent toutes d'une classe que nous appellerons "Ressource"

Chaque objet possède en plus les champs suivants : 

Champs|Type|Description              
:-----|:---|:----------
id|varchar(50)|Identifiant composé de 3 parties : "ban", un acronyme représentant la ressource, un uuid. Exemple ban-municipality-65e742d51c534d49a45fd7cdf7425572
attributes|hstore|Liste de clé-valeur pour stocker de façon souple différents types d'informations
version|integer|Version de l'objet. Lors de la création de l'objet ce champ vaut 1. Puis à la première modification de l’objet, celui-ci passe à 2...
created_at|timestamp with time zone|Date à laquelle l'objet a été créé
created_by_id|objet session|Session qui a créé l'objet (avec son identifiant, le nom du client, le nom de l'utilisateur)
modified_at|timestamp with time zone|Date à laquelle l'objet a été modifiée pour la dernière fois
modified_by_id|objet session|Session qui a modifié l'objet pour la dernière fois
 
Les champs id, version, created_at, created_by_id, modified_at, modified_by_id sont relatives à la vie des objets de la BAN. Ils sont remplis et modifiés par l'API de la BAN. L'utilisateur n'y accède qu'en lecture seule.

# Les autres ressources

![diagramme_autres_ressources](https://cloud.githubusercontent.com/assets/23050425/20433996/3cbc9db4-ada6-11e6-9a39-9eb8d8b0c170.png)

## Version
Cette ressource contient les différentes versions d'un objet (sa création, ses différentes modifications, sa destruction éventuelle). Les champs sont les suivants :
 
Champs|Type|Description              
:-----|:---|:----------
data|json|La version de l'objet en json
flags|json|Les flags (validation) posés sur cette version de l'objet. Un flag comprend les champs suivants (un identifiant, un client, une session, une date)

Exemple : la version 1 du groupe ban-group-a83a45832b1047309ac6dcae8f5585e7

````
{
	"flags": [0]
	"data": {
		"laposte": null
		"fantoir": "060010020"
		"alias": null
		"version": 1
		"modified_at": "2016-10-18T17:20:15.280993+00:00"
		"id": "ban-group-a83a45832b1047309ac6dcae8f5585e7"
		"addressing": null
		"ign": null
		"kind": "way"
		"name": "RTE D AIGLUN"
		"municipality": "ban-municipality-8ca1bf423fef440eb53ffa90862131eb"
		"attributes": {
		"	source": "DGFIP/FANTOIR (2015-07)"
		}
		"created_at": "2016-10-18T17:20:15.280993+00:00"
                ...
	}
}
````


## Diff
Cette ressource contient les évolutions (créations/modifications) effectuées sur les objets de la ban. Elle contient les champs suivants :

Champs|Type|Description              
:-----|:---|:----------
ressource|varchar|La ressource concernée
diff|json|Le différentiel entre les deux versions de l'objet
old|json|L'ancienne version de l'objet
new|json|La nouvelle version de l'objet

Exemple : le diff d'un changement de nom (nom1 -> nom2 ) de la commune ban-municipality-e3cb056b3170495483638f5fe7c3a8cc

````
"resource": "municipality"
"diff": {
	"name": {
		"new": "nom2"
		"old": "nom1"
	}
}
"old": {
	"alias": null
	"attributes": null
	"name": "nom1"
	"version": 2
	"insee": "99999"
	"id": "ban-municipality-e3cb056b3170495483638f5fe7c3a8cc"
	"siren": null
	...
}

"new": {
	"alias": null
	"attributes": null
	"name": "nom2"
	"version": 3
	"insee": "99999"
	"id": "ban-municipality-e3cb056b3170495483638f5fe7c3a8cc"
	"siren": null
	...
}
````

# Droit sur les ressources (état provisoire - proto-typage)
Actuellement en phase de proto-typage toutes les ressources principales sont accessibles en lecture/écriture/modification/suppression dès que l'on a un token.
Les diff et versions sont accessibles uniquement en lecture.

Tous les champs des ressources principales sont accessibles en lecture/écriture sauf les champs suivants qui sont accessibles en lecture uniquement :
- id
- version
- created_at
- created_by_id
- modified_at
- modified_by_id



