#####Quelle est l'utilité de using ? 
<details>
<summary>Montrer</summary>
La directive using sert à éviter l'écriture d'un namespace qualifié dans un fichier pour chaque utilisation d'une de ses classes. On peut également créer un alias de ce namespace.
using peut également être utilisée dans un bloc de code pour assurer la bonne utilisation d'un type implémentant IDisposable.
</details>

#####A quoi servent les mots clef is et as ?
Is sert à tester le type d'une variable, assurant que le cast ne remontera pas d'exception.
As permet de caster une variable vers un type sans remontée d'exception en cas d'erreur. La variable sera null dans ce cas.

#####Qu’est-ce qu'une classe générique ?
Les classes génériques sont des templates de classes agissant sur un ou plusieurs types non définis, évitant au développeur d'avoir à dupliquer certaines fonctionnalités similaires, n'ayant comme variation qu'un ou plusieurs types manipulés par la classe générique.
Une classes générique prend un ou plusieurs paramètres de types qu'elle manipule, pour permettre de différer la spécification de ces types au moment de la déclaration et de l'instanciation. On aura ainsi la possibilité de n'écrire qu'une classe manipulant de manière similaires plusieurs types différents.

#####Que signifie le mot default dans du code générique ?

##### Quelle est la différence de base entre type valeur et type référence ?
Les types sont dits "valeur" lorsqu'ils contiennent la donnée dans leur propre mémoire d'allocation : tous les types numériques, les types bool, char et Date ainsi que les struct sont des types valeur.
A l'inverse, les types référence ne sont que des pointeurs vers une zone mémoire (heap) contenant les données. les string, tableaux (meme s'ils contiennent des types valeurs), les types définis avec "class", les délégués sont des types référence.

##### Comment peut-on envisager d'utiliser un type valeur n'ayant potentiellement pas de valeur ?
En utilisant la struct générique Nullable<T> [Voir ici](http://msdn.microsoft.com/en-us/library/ms235245.aspx)

##### Que sont la stack et le heap ?

##### Que signifient boxing et unboxing ?
Boxing : c'est le fait de convertir un type valeur en object. La donnée est donc stockée non plus dans la stack mais dans le heap. Cette opération est couteuse en terme de performance.
`object o = (object)123;`

Unboxing : c'est l'opération inverse. 
`int i = (int)o;`

#####Qu’est-ce qu’un delegate ? A quoi ça peut servir ? Et une lambda expression ?
C'est un pointeur de fonction. Il peut être typiquement utilisé en tant que handler d'evenement, ou dans le cadre d'utilisation de requetes LINQ pour effectuer facilement des actions sur des collections. Depuis la version 3 de .net on peut utiliser les expressions lambda qui encapsulent les delegates dans une syntaxe particulière. 
Le delegate est une notion qu'on rencontre beaucoup en javascript.

#####Comment fonctionnent Async, await, Task ?
[Introduction to Async/Await on ASP.NET](http://msdn.microsoft.com/en-us/library/hh191443.aspx)

[Best practices in asynchronous programming](http://msdn.microsoft.com/en-us/magazine/jj991977.aspx)


##### Quels sont les différents niveaux d'encapsulsation en .NET ? A quoi servent-ils ?
public private protected internal, que fait "protected internal" ?

#####Si une classe mère est développée dans une assembly non modifiable et que je veux redéfinir une méthode dans une classe fille, comment faire ? 
Utiliser le mot clef new pour redéfinir (et masquer) la méthode de la classe mère, meme si celle-ci n'a pas été marquée comme virtual.

#####Qu'est-ce qu'une shallow copy ?

#####Quelle est la différence entre les mots clef c# var et object ?

#####Qu'est-ce qu'une lambda expression ? Dans quel contexte l'utilise-t-on souvent ?

#####Avez-vous déjà utilisé les types anonymes ?

#####Avez-vous déjà utilisé le type dynamic ? 

#####Savez-vous pourquoi on dit que le xmlserializer n'est pas très optimisé ?

##### Qu'est-ce que le DependencyResolver ?

##### Un élément disposable sera-t-il disposé si une exception est levée dans un bloc using ?

##### Que sont les types immutables ? (http://tipsandtricks.runicsoft.com/CSharp/Immutables.html)
Ce sont des types dont on ne peut modifier les valeurs après leur construction. String est le meilleur exemple de type immutable : une fois créé, on ne peut plus directement changer la valeur, on est obligé de procéder par affectation d'une nouvelle valeur. Par exemple `ToLower()` renvoie une nouvelle instance de string, ne modifie pas l'objet sur lequel il a été appelé. 
Pour créer un objet immutable on utilise le mot clef readonly et les méthodes doivent systématiquement renvoyer une nouvelle instance.
On parle souvent d'immutabilité dans le cadre du multithreading, car un type immutable est par essence thread-safe.

##### Qu'est-ce qu'une monade ?

##### Comment fonctionne et à quoi peut servir un constructeur statique ? [constructeurs statiques sur MSDN](https://msdn.microsoft.com/en-us/library/k9x6w0hc.aspx)

##### Quelle est la différence entre Shallow copy et deep copy ? Comment fait on en C# pour chacun des types de copie ?
http://stackoverflow.com/questions/184710/what-is-the-difference-between-a-deep-copy-and-a-shallow-copy
