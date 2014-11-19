##### Quelle est la différence entre window.onload et $(document).ready() ?
L'évènement onload n'est levé que lorsque toutes les resources contenues dans la page (images/scripts/styles/...) ont été chargées.
Au contraire, jquery utilise des mécanismes specifiques aux navigateurs afin de déterminer le plus tot possible que le DOM est chargé. C'est le premier moment où le javascript peut accéder au DOM en ayant la garantie qu'il a sa forme finale. Cela arrive en général bien avant le onload natif. 


##### Combien y a-t-il d'éléments window dans une page contenant 2 iframes ?

##### Qu'est-ce que la propriété "prototype" en javascript ?
La propriété prototype est très bien nommée car elle permet de modifier la définition d'un objet à la volée
    //Define a functional object to hold persons in JavaScript
    var Person = function(name) {
    	this.name = name;
    };
    
    //Add dynamically to the already defined object a new getter
    Person.prototype.getName = function() {
    	return this.name;
    };

##### Comment prototype peut-il être utilisé pour simuler l'héritage ?