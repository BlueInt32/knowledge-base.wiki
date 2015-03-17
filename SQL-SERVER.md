
##### Corriger la requête suivante : `Delete * from TableA where ename = ‘toto’`
L'étoile est une erreur, car on supprime toute la ligne de toute façon.

#####Différences entre inner join et outer join, éventuellement donner un exemple
Le join étant une manière de correler deux jeux de données (deux tables en l'occurence), le inner join correspond à l'intersection des deux ensembles par un identificateur donné (souvent l'id). Le outer join correspond à l'union.
Si un élément se trouve uniquement dans une table A mais pas dans la B, il ne se trouvera pas dans le inner mais bien dans le outer (et aussi dans un left outer join).
![Joins diagram](http://journeyman.fr/images/joins.png)


#####A quoi sert une procédure stockée ? Dans quel contexte peut-on préférer mettre des fonctionnalités dans la bdd plutot que coté objet ? (infrastructure)
#####Quelles sont les différences entre `truncate table` et `delete from` ?
Truncate est beaucoup plus rapide mais ne gère en aucun cas la cascade de relations. 
#####Quels sont les différents types de tables temporaires ? (tables préfixées avec #, @, ...)
[Article très précis sur le sujet](https://www.simple-talk.com/sql/t-sql-programming/temporary-tables-in-sql-server/)

##### Qu'est-ce qu'un trigger ?

##### Que veulent dire les sigles DML et DDL ?

#####SQL, no lock ? comment il est utlisé dans un select ?
Le nolock signale au moteur qu'il n'a pas à attendre qu'une eventuelle transaction soit commitée avant de lire les données. Cela peut donc économiser de la resource systême, mais on risque de lire des données "sales" pouvant faire l'objet d'un rollback de transaction.
`Select * from dbo.product(nolock)` ou `Select * from dbo.product with (NOLOCK)`


> Question similaire : différence entre `Select * from tableA` et `Select * from tableB(nolock)` ?

##### Quelle est la différence entre Login, User et Role ?
[Explications ici](http://blogs.msdn.com/b/lcris/archive/2007/03/23/basic-sql-server-security-concepts-logins-users-and-principals.aspx)

##### Que retournerait cette requete : select top 1 * from Product order by newid() ?
Retourne un élément de la table Product au hasard.

##### Comment copier/coller les données d’une table source vers une table cible qui fait 800 000 lignes ?
Si la table n'est pas vraiment énorme, l'utilisation de la requete 
Select * into dbo.newTable from dbo.Product peut suffire (il faudra recréer les contraintes et indexes)
En changeant le Recovery mode à Bulk_logged, on minimise la création de logs et on peut gagner beaucoup de temps sur la requete.


##### Qu'est-ce qu'un index ? Un index clusterisé ?
Un index non cluster est une structure redondante et triée, rattachée à une table en associant à chaque valeur indexée l'adresse (n° de fichier, n° de page, n° de ligne dans la page) de la ligne correspondante dans la table. Souvent, l'index "heap" (par opposition à cluster) est représenté sous forme d'arbre pour un parcours rapide).

Un index cluster est fusionné directement dans la table : en fait la table est directement triée suivant les valeurs d'index. Conséquences : il ne peut y avoir qu'un index cluster par table. Le temps d'insertion est ralongé.

![](http://ft.trillian.im/c2a84595dff2f3996be7ab956b7da2aed2218726/6uxXE4Pd9XvnmzwYsmMX7U0gonUTK.jpg)


##### Comment lister les indexes d’une table donnée ?
Il faut requeter la table sys.indexes avec object_id= object_id('nomtable') 

##### Comment écrit-on un curseur ?

##### Comment écrit-on un trigger ?

##### Peut-on faire un delete dans une Function ?
Etant donné que les fonctions sql ne peuvent pas effectuer de modification de tables, on ne peut pas faire de delete dans une fonction.

Les fonctions sont des valeurs calculées et ne peuvent pas faire de modification permanentes sur l'environnement SQL Server (c.à.d aucun INSERT ni UPDATE).

Une fonction peut etre utilisée en inline si elle retourne une valeur scalaire ou peut être utilisée dans une jointure si elle retourne un ensemble de résultats.

##### Comment connaitre rapidement le nombre de lignes d'une table ?
Utiliser une procédure systeme : 
EXEC sp_spaceused N'Purchasing.Vendor';

##### Savez-vous ce que sont les propriétés A.C.I.D ? [wikipedia](http://fr.wikipedia.org/wiki/Propri%C3%A9t%C3%A9s_ACID)
Les propriétés ACID permettent de garantir qu'une transaction informatique est exécutée de façon fiable.
+ Atomicité : la transaction est executée completement ou pas du tout.
+ Cohérence : le système passe d'un état valide à un autre état valide selon les règles définies.
+ Isolation : les transactions effectuées meme de manière simultanée sont indépendantes les unes des autres
+ Durabilité : la transaction une fois confirmée est sauvegardée, même en cas de compromission du système.

##### A quoi sert la fonction sp_help ? sp_helptext ?

##### Connaissez-vous les 3 premières formes normales ?
Les formes normales permettent de garantir qu'un schéma est conforme au modèle relationnel. Elles sont structurées en imbrication, c'est à dire que le respect de la i-ème forme normale implique le respect de toutes les j-èmes où j < i et j > 0 (je n'ai pas précisé cela à chaque définition).
+ première forme normale : une table est en première forme normale lorsque toutes les colonnes contiennent des données simples. Par exemple, si une colonne Téléphones d'une table Client stocke les différents téléphones d'un client, cette table n'est pas en première forme normale. 
![](http://ft.trillian.im/c2a84595dff2f3996be7ab956b7da2aed2218726/6urPm0cgr9WsVLBK7xiOb5lGDp2UQ.jpg)
On normalise en créant une colonne Bureau et une colonne Mobile.
![](http://ft.trillian.im/c2a84595dff2f3996be7ab956b7da2aed2218726/6urPpdpARWGB2zEUbMeot3Hc6RIEa.jpg)
+ deuxième forme normale : 
Une table est en deuxième forme normale lorsque toutes ses colonnes non clés dépendent fonctionnellement de la clé primaire. Dans l'exemple plus haut, la clef primaire étant composite (Numero+Commande) ,des données dépendent du client (Nom, Prenom, Mobile, Bureau) et d'autres  d'une commande (Du). La table n'est donc pas en deuxième forme normale. On doit créer une table pour chaque donnée fonctionnelle : 
![](http://ft.trillian.im/c2a84595dff2f3996be7ab956b7da2aed2218726/6urPEylLpRYwfKKRQFWsmXF5HOhga.jpg)
+ troisième forme normale : une table est en troisième forme normale lorsque chaque colonne non clé est indépendante fonctionnellement des autres colonnes non clé. La table suivante n'est pas en troisième forme normale vis à vis des colonnes Civilité et Sexe car il est possible de déduire le sexe de la civilité.
![](http://ft.trillian.im/c2a84595dff2f3996be7ab956b7da2aed2218726/6urPTNEcJYF6YixDHHYgCH32RytnM.jpg)
On créera donc une table civilité comme cela : 
![](http://ft.trillian.im/c2a84595dff2f3996be7ab956b7da2aed2218726/6urPZMvNxd8m5CDPaqm1dlsyrIqdu.jpg)

##### Que signifie le sigle SSIS ?