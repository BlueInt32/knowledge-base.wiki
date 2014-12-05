##### Si je dois valider un formulaire, puis-je ne faire une validation que côté client ? Pourquoi ?

##### Citer 3 valeurs possibles de SessionState et celle par défaut. Que signifie la valeur par défaut ?
SessionState peut avoir comme valeur : 
- Inproc : les valeurs de session sont stockées dans la mémoire du worker aspnet. Les valeurs sont perdues lors du redémarrage de l'application.
- StateServer : les valeurs de sessions sont stockées dans un processus dédié, garantissant le maintient de son état en cas de recyclage de l'application et dans le cadre de l'utilisation d'une batterie de serveurs web.
- SqlServer : les données de sessions sont stockées dans une base de données SQLServer
- Custom : elles sont stockées à l'aide d'un provider personnalisé.

##### Très succintement, pouvez-vous différencier le déroulement d'une requete serveur en ASP.NET webform et en ASP.NET MVC ? 

##### Quels sont les différences concrètes (en terme de développement) entre ASP.NET MVC et ASP.NET Webform ? [Trace One]
Le développeur ASP.NET MVC est empiriquement davantage enclin à savoir manipuler le stack HTML5, à effectuer ses requetes ajax lui-même, à modifier les styles, etc, quand le développeur webforms utilise des contrôles serveurs rendant plus abstraits ces notions. 

##### Quelle est la différence entre web.config et global.asax ? 

##### Qu'est-ce que l'asp.net scoffolding ? 





