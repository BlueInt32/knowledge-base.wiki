#####Quels sont les 3 fondamentaux de la Poo ?
- Encapsulation :les objets sont définis dans des entités bien définies, dont l'accès à certaines fonctionnalités sont restreintes afin d'en garantir l'intégrité.
- Polymorphisme : possibilité de définir une forme de nomenclature commune pour utiliser les fonctionnalités différentes. Le polymorphisme est mis en oeuvre à différents niveaux : surchage de fonction, génériques afin de rendre le typage paramétrique, déclaration d'un type parent ou abstrait pour l'utilisation d'un ou plusieurs de ses sous-types
- Héritage : possibilité pour un type d'hériter des fonctionnalités d'un autre type, et de l'étendre.

#####Quelle est la différence entre abstract et virtual ?
Le mot clef abstract permet de définir une fonction comme devant être implémentée dans une classe fille. Une classe contenant une méthode abstraite doit être marquée comme abstraite. Hériter d'une classe abstraite, c'est donc devoir remplir le contrat de l'implémentation de ses méthodes ou propriétés. Une classe abstraite ne peut pas être instanciée.
Le mot clef virtuel signale au compilateur qu'une méthode peut être redéfinie dans une classe fille. Virtuel permet donc la notion d'implémentation par défaut, ouvrant la possibilité de donner un comportement plus spécifique aux classes filles.

##### Une méthode static peut-elle être virtual ? Pourquoi ?

##### A quoi sert une interface ?
L'interface permet de définir un contrat de fonctionnalités pour les classes qui l'implémentent. On utilise les interfaces pour encapsuler les modules et les rendre interchangeables, un module interagissant avec un autre n'ayant comme référence que l'interface n'a pas besoin de savoir les détails d'implémentations ce qui est sain pour la maintenance et la souplesse des programmes.

##### Quand doit-on préférer développer une interface ou une classe abstraite ?

##### Qu’elle est la différence entre type valeur et type référence ?
Le type valeur n'a comme empreinte mémoire que la valeur directe dans la stack, alors que le type référence en a 2 : l'objet lui-meme dans le heap, et sa référence dans la stack.
La différence se trouve dans la manière dont ils sont gérés par le CLR lors de la copie ou lors du passage en paramètres d'une fonction. Le type valeur est transféré tel quel alors que le type référence est manipulé via sa référence. Cela est important quand on manipule un 

##### Quelle est la différence entre une classe et un objet ?
La classe représente le prototype de création d'un objet : comment il sera construit, quels seront ses attributs et ses fonctionnalités. L'objet est l'instance d'une classe, il a été créé et sera détruit. On développe des classes qui instancient des objets.

##### Qu'est-ce que l'encapsulation ? Donnez un exemple.

##### Qu'est-ce que le polymorphisme. Donnez un exemple. [Trace One]

#####Citer 5 design pattern ? les expliquer
- MVC : http://weblogs.asp.net/stephenwalther/the-evolution-of-mvc
- Singleton : une seule instance
- Factory : construction d'objet, il en existe 3 types. 
- Observer : gestion d'abonnement aux evenement d'un objet
- Adapter : permet d'adapter un objet à une interface afin d'encapsuler un comportement a priori incompatible
- Décorateur : ajouter des fonctionalités à un objet sans modifier cet objet.

##### Concernant le singleton, quel est le piège dans un environnement web (ou multithread) ?

##### Qu’est-ce que le transtypage ?
C'est le fait de convertir un type dans un autre type compatible. Le transtypage peut etre implicite quand la conversion est validée comme ne pouvant pas impliquer de perte de données, par exemple de int vers float.
La conversion doit être explicite (cast) quand il y a potentiellement une perte de données.

#####Quelle est la différence entre overloading et overriding ?

##### Que veut dire l'acronyme SOLID ? [Trace One]
Principes de bonnes pratiques de la POO.
S : Single Responsability principle. Une classe ne doit avoir qu'une seule raison de changer. Autrement dit, une classe doit effectuer une seule chose. Par exemple, un controlleur mvc ne devrait pas instancier des services.
O : Open/Close principle. Une classe doit être ouverte à l'extension mais fermée à la modification.
L : Liskov substitution principle. 

##### Qu'est-ce que la ségrégation d'interface ? [Trace One]
C'est le I de SOLID. Le respect de ce principe objet garantie qu'une classe ne devrait pas être forcée de dépendre de méthodes qu'elle n'utilise pas. Cela implique en pratique qu'on va éviter de créer une grosse interface "qui fait tout", mais plutôt la séparer en interfaces remplissant chacune un groupe atomique de fonctionnalités. Afin que des objets de natures différentes ne soient pas forcés d'implémenter des fonctionnalités qu'ils ne devraient pas avoir à remplir.

##### Qu'est-ce que l'adaptation sémantique d'un contrat ? Comment peut-on la mettre en place en C# ?
Il faut utiliser un patron d’implémentation spécifique. Pour cela nous allons utiliser le concept de déclaration explicite d’interface et réduire la porte du membres pour que le compilateur valide le contrat de service.
![](http://i.cubeupload.com/9TtLnN.jpg)
