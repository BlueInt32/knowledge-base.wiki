##### Comment définit-on les routes en asp.net MVC?
##### Qu'est-ce qu'une vue partielle ? A quoi cela correspond-il en webform ?
##### Comment définit-on une vue partielle ?
##### Savez-vous ce que sont les editor templates et display templates ? Quelle est la différence avec une vue partielle ?
Les templates sont des composants réutilisables plutot orientés model, c'est à dire qu'ils sont développés pour représenter l'édition (editorfor) ou l'affichage (display) d'une instance de model, d'ailleurs leur appel n'a qu'une surcharge possible : 

`@Html.EditorFor(model => model.Foo)`

Les vues partielles sont moins rigides et permettent d'embarquer des morceaux de markup sans forcément qu'un model soit lié. 

Note : on définit les templates dans Views/Shared/DisplayTemplates/Person.cshtml ou Views/Shared/EditorTemplates/Person.cshtml. Ensuite, aucune différence de définition dans le fichier cshtml par rapport à une vue partielle.



##### Que signifie un _ devant le nom d'un fichier cshtml ?

##### Quelle est la différence entre Html.Partial() et Html.RenderPartial() ?

***

##### Qu'est-ce que le type WebViewPage<T> en ASP.NET MVC ?