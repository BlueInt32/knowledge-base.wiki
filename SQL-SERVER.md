#####Différences entre inner join et outer join, éventuellement donner un exemple
Le join étant une manière de correler deux jeux de données (deux tables en l'occurence), le inner join correspond à l'intersection des deux ensembles par un identificateur donné (souvent l'id). Le outer join correspond à l'union.
Si un élément se trouve uniquement dans une table A mais pas dans la B, il ne se trouvera pas dans le inner mais bien dans le outer (et aussi dans un left outer join).
![Joins diagram](http://journeyman.fr/images/joins.png)


#####A quoi sert une procédure stockée ? Dans quel contexte peut-on préférer mettre des fonctionnalités dans la bdd plutot que coté objet ? (infrastructure)
#####Quelles sont les différences entre truncate table et delete from
#####quels sont les différents types de tables temporaires ? (tables préfixées avec #, @, ...)
#####(pas posée car j'en ai parlé avant) Qu'est-ce qu'un trigger ?

#####SQL, no lock ? comment il est utlisé dans un select ?
Le nolock signale au moteur qu'il n'a pas à attendre qu'une eventuelle transaction soit commitée avant de lire les données. Cela peut donc économiser de la resource systême, mais on risque de lire des données "sales" pouvant faire l'objet d'un rollback de transaction.
`Select * from dbo.product(nolock)` ou `Select * from dbo.product with (NOLOCK)`


> Question similaire : différence entre `Select * from tableA` et `Select * from tableB(nolock)` ?

##### Que retournerait cette requete : select top 1 * from Product order by newid() ?
Retourne un élément de la table Product au hasard.

##### Comment copier/coller les données d’une table source vers une table cible qui fait 800 000 lignes ?
Si la table n'est pas vraiment énorme, l'utilisation de la requete 
Select * into dbo.newTable from dbo.Product peut suffire (il faudra recréer les contraintes et indexes)
En changeant le Recovery mode à Bulk_logged, on minimise la création de logs et on peut gagner beaucoup de temps sur la requete.


##### Qu'est-ce qu'un index ? Un index clusterisé ?


##### Corriger la requête suivante 
`Delete * from TableA where ename = ‘toto’`

L'étoile ne sert à rien, car on supprime toute la ligne de toute façon.

##### Comment lister les indexes d’une table donnée ?
Il faut requeter la table sys.indexes avec object_id= object_id('nomtable') 

##### Comment écrit-on un curseur ?

##### Comment écrit-on un trigger ?

##### Peut-on faire un delete dans une Function ?

##### Comment connaitre rapidement le nombre de lignes d'une table ?
Utiliser une procédure systeme : 
EXEC sp_spaceused N'Purchasing.Vendor';

##### Savez-vous ce que signifie l'acronyme A.C.I.D ?