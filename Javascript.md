- 10 things every javascript dev should know (2017) 
https://benmccormick.org/2017/07/19/ten-things-javascript/
- modern javascript cheatsheet
https://github.com/mbeaudru/modern-js-cheatsheet

##### Quelle est la différence entre window.onload et $(document).ready() ?
L'évènement onload n'est levé que lorsque toutes les resources contenues dans la page (images/scripts/styles/...) ont été chargées.
Au contraire, jquery utilise des mécanismes specifiques aux navigateurs afin de déterminer le plus tot possible que le DOM est chargé. C'est le premier moment où le javascript peut accéder au DOM en ayant la garantie qu'il a sa forme finale. Cela arrive en général bien avant le onload natif. 


##### Combien y a-t-il d'éléments window dans une page contenant 2 iframes ?

##### Qu'est-ce que la propriété "prototype" en javascript ?
La propriété prototype, accessible sur tous les objets javascript permet de modifier la définition de cet objet dynamiquement. 
```Javascript
    //Define a functional object to hold persons in JavaScript
    var Person = function(name) {
    	this.name = name;
    };
    
    //Add dynamically to the already defined object a new getter
    Person.prototype.getName = function() {
    	return this.name;
    };

    //Create a new object of type Person
    var john = new Person("John");
    
    //Try the getter
    alert(john.getName());

    //If now I modify person, also John gets the updates
    Person.prototype.sayMyName = function() {
      alert('Hello, my name is ' + this.getName());
    };
    
    //Call the new method on john
    john.sayMyName();
```
Lorsqu'on essaye d'accéder à une propriété ou méthode d'un objet, le runtime tente de trouver celle-ci d'abord sur l'objet courant, puis dans l'objet prototype, puis son parent, etc. Modifier le prototype permet donc de modifier dynamiquement le comportement d'un objet défini comme référence pour ses instanciations (avec new).

##### Comment prototype peut-il être utilisé pour simuler l'héritage ?
```Javascript
    //Create a new object of type Customer by defining its constructor. It's not 
    //related to Person for now.
    var Customer = function(name) {
    	this.name = name;
    };
    
    //Now I link the objects and to do so, we link the prototype of Customer to 
    //a new instance of Person. The prototype is the base that will be used to 
    //construct all new instances and also, will modify dynamically all already 
    //constructed objects because in JavaScript objects retain a pointer to the 
    //prototype
    Customer.prototype = new Person();     
    
    //Now I can call the methods of Person on the Customer, let's try, first 
    //I need to create a Customer.
    var myCustomer = new Customer('Dream Inc.');
    myCustomer.sayMyName();
    
    //If I add new methods to Person, they will be added to Customer, but if I
    //add new methods to Customer they won't be added to Person. Example:
    Customer.prototype.setAmountDue = function(amountDue) {
    	this.amountDue = amountDue;
    };
    Customer.prototype.getAmountDue = function() {
    	return this.amountDue;
    };
    
    //Let's try:       
    myCustomer.setAmountDue(2000);
    alert(myCustomer.getAmountDue());
```
##### Connaissez-vous une méthode élégante pour tester si le navigateur supporte le localstorage ?
``` Javascript
if(typeof sessionStorage!='undefined')
{
   console.log("sessionStorage Ok !");
}
```

##### Qu'est-ce qu'une closure, à quoi ça sert et dans quel contexte peut-on l'utiliser ?

##### A quoi sert 'use strict' ?

##### Define a function that returns n lines of [Pascal’s Triangle](https://en.wikipedia.org/wiki/Pascal%27s_triangle). (this question was the entire interview)

##### Define a function that takes an array of strings, and returns the most commonly occurring string that array (this question came with an execution time limit)

##### Use recursion to log a fibonacci sequence of n length.


##### Explain the use cases for, and differences between — bind, apply and call.

##### Explain event delegation and why it is useful.

##### What is the event loop?

##### How does hoisting work in JavaScript?


##### Walk us through the process of creation of an application or website you've built.

##### Which new JavaScript / browser features are you most excited about and why?

##### What are the differences between functional and imperative programming styles, and explain your preference, if any.