#####Comment te sens-tu sur HTML/CSS ?

##### Que sont les nouveaux DocType et Charset en HTML 5 ?
Le doctype est la première ligne d'un fichier HTML qui est censé fournir la version spécifique d'HTML utilisée dans le fichier. En Html 5, le doctype est <!doctype html>
Le charset est l'encodage standard des fichiers HTML 5, UTF-8. On le met en meta : <meta charset='UTF-8' />

##### Comment peut-on embarquer de l'audio en HTML 5 ?
On peut embarquer de l'audio en utilisant la balise audio. Les formats supportés sont mp3, wav et ogg. Le minimum requis est dans la balise suivante : 
``` HTML
    <audio id="audioplayer" controls>
        <source src="truc.mp3" type="audio/mpeg">
        Your browser does’nt support audio embedding feature.
    </audio>
```
Si l'attribut controls n'est pas utilisé, le player est invisible. On peut le manipuler en js par exemple en utilisant document.querySelector('#audioplayer').play()

##### Comment peut-on embarquer de la video en HTML 5 ?
On peut embarquer de la video à l'aide de la balise standard video. Elle supporte les formats mp4, webm et ogg.
``` HTML
<video width="450" height="340" controls>
  <source src="jamshed.mp4" type="video/mp4">
   Your browser does’nt support video embedding feature.
</video>
```

##### Quels sont les nouveaux éléments média autres qu'audio et video en HTML 5 ?
embed permet d'insérer des plugins externes, par exemple quicktime

source, utilisé dans le cadre de la balise video pour spécifier des videos différentes pour une balise video

track, utilisé dans le cadre de la balise video pour spécifier des fichiers liés par exemple des sous titres.

##### Quel est l'usage de canvas en HTML 5 ?
canvas est une balise définissant une zone dans laquelle on peut dessiner. On ne spécifie pas de markup dedans car le dessin se fait en javascript.

Voir aussi

[Toutes les formes en canvas](http://www.html5canvastutorials.com/)

[Canvas Tutorial (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)


##### Quels sont les différents types de stockage en HTML5 ?
Il est possible de stocker des données dans :
+ un cookie (ancienne méthode) qui est envoyé et retourné à chaque requête (ce qui n'est pas optimal, et mauvais pour des données sensibles).
+ le localstorage, qui est persisté dans le navigateur même s'il est fermé.
+ le sessionstorage qui est persisité dans le cadre de la session de navigation, c'est à dire l'onglet. Les données ne sont pas conservées si l'onglet est fermé.

Pour des raisons de sécurité d'accès à ces données qui ne sont pas cryptées, les navigateurs tendent à n'accepter d'accéder aux storages que via le domaine qui les a settés.

Stockage : le storage est limité à 5Mo par domaine sauf IE qui permet 10Mo.

[Excellent article sur le storage alsacreations](http://www.alsacreations.com/article/lire/1402-web-storage-localstorage-sessionstorage.html)

##### Quels sont les nouveaux types d'input de formulaires introduits avec HTML 5 ?
+ datalist : fournit des fonctionalités d'auto completion
```HTML
<p>Datalist :
    <input list="theDatalist" name="anniversaire">
    <datalist id="theDatalist"><option value="Internet Explorer">
          <option value="Firefox">
          <option value="Chrome">
          <option value="Opera">
          <option value="Safari">
    </datalist>
</p>
```
+ datetime : facilite la saisie d'une date dans des problématiques de timezone.
+ output représente la sortie d'un calcul
+ keygen génère une paire clef-valeur dans un formulaire pour implémenter une authentification sécurisée 
+ date représente une date : 

![](http://ft.trillian.im/c2a84595dff2f3996be7ab956b7da2aed2218726/6uiqNk4KGegBG40whUWbpueV0KsqL.jpg)
+ month représente la saisie d'un mois
+ week pour une semaine
+ time pour une heure
+ color : couleur
+ number : valeur numérique
+ range : plage de valeur
+ email attend un format standard d'email
![](http://ft.trillian.im/c2a84595dff2f3996be7ab956b7da2aed2218726/6uiqF1WKi0kpXjRtrQAYZxHrv0NKg.jpg)
+ url attend un format standard d'url (uniform resource locator)


##### What are the new APIs provided by HTML 5 standard?
HTML 5 standard comes with a number of new APIs. Few of it are as follows:

Media API
Text Track API
Application Cache API
User Interaction
Data Transfer API
Command API
Constraint Validation API
History API
and many more….


##### Quelle est la différence entre cache navigateur et cache d'application (introduit dans html5) ?
Le cache navigateur cache les éléments d'une page visitée, alors que le cache d'application stocke les éléments spécifiés dans le manifeste, alors qu'ils n'ont pas forcément été appelés dans une page.

##### Comment récupère-t-on les données de géolocalisation en javascript ?
```javascript
var x = document.getElementById("demo");
function getLocation() {
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(showPosition);
    } else {
        x.innerHTML = "Geolocation is not supported by this browser.";
    }
}
function showPosition(position) {
    x.innerHTML = "Latitude: " + position.coords.latitude + 
    "<br>Longitude: " + position.coords.longitude; 
}
```

##### Qu'est-ce que l'objet Web Worker ?
C'est une api JS permettant de lancer une tache de fond en javascript sans bloquer l'interface utilisateur. Ça doit être un thread différent auquel on s'abonne pour récupérer son résultat.

##### Faut-il créer un site responsive ou un site mobile  ?

##### A quoi sert la balise fieldset ?