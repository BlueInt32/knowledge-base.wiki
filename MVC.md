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

##### Why does an ASP.NET MVC design improve testability?
* It can automatically create the unit test project.
* It enforces a separation of concerns.
* It has a powerful routing system.
* All of the above.

##### What is the purpose of the (_ViewStart.cshtml) View Start File?
* IT CONTAINS THE HTML LAYOUT FOR A VIEW.
* It contains the parameters used to communicate between View and Controller.
* It sets the Layout for multiple views at the same time.
* None of the above.

##### Consider the following route definition:

`routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}", new { controller = "Home", action = "Index",  id = UrlParameter.Optional }); `

##### What is the value for “catchall” for the following input URL:
* /Customer/List/All/Action/Do
* ACTION/DO
* Null
* /Action/Do
* None of the above.

##### Which of the following statements is true?
The default ASP.NET value providers extract values from:
1. Request Form data
2. Querystring
3. Route Data
4. Session

* 1,2
* 1,2,3
* 1,2,3,4
* 2

##### Consider the following Razor view code segment:

`...
    @section Body {
        <div class="view">
            This is a list of fruit names:
            @foreach (string name in Model) {
                <span><b>@name</b></span>
            }
        </div>
    }
`

Which of the following statements is true?
* The @ before the name variable is not necessary.
* If the controller does not supply a Model then the ViewBag is used.
* The view is strongly typed with IEnumerable<string>.
* The view is strongly typed with String.


##### Consider the following code:

`
    public ActionResult Index()
    {
         TempData["Name"] = "test";
         ...
    }

What is the purpose of the TempData dictionary?
* It stores data that can be read only by Layout files.
* It stores data that can be read only by temporary view files.
* It stores data that can be read by an action/view after a redirect.
* None of the above.

##### Consider the following code:

`
    bundles.Add(new StyleBundle("~/Content/themes/base/css").Include(
    "~/Content/themes/base/jquery.ui.core.css",
    "~/Content/themes/base/jquery.ui.resizable.css",
    "~/Content/themes/base/jquery.ui.selectable.css",
    "~/Content/themes/base/jquery.ui.accordion.css",
    "~/Content/themes/base/jquery.ui.autocomplete.css",
    "~/Content/themes/base/jquery.ui.button.css",
    "~/Content/themes/base/jquery.ui.dialog.css",
    "~/Content/themes/base/jquery.ui.slider.css",
    "~/Content/themes/base/jquery.ui.tabs.css",
    "~/Content/themes/base/jquery.ui.datepicker.css",
    "~/Content/themes/base/jquery.ui.progressbar.css",
    "~/Content/themes/base/jquery.ui.theme.css"));
`

What is the end result of visiting the “/Content/themes/base/css” URL in a release build?
* Error page. /Content/themes/base/css is only the name of the bundle.
* All the CSS files are returned as separate resources. Each file is minified.
* A single CSS file is returned. It contains a minified aggregation of all the files.
* None of the above.

##### By default, how does the MVC 4 routing system handle URLs that point to existing files?
* It serves the file only if no route matches the URL.
* It serves the file without evaluating the registered routes.
* These URLs are handled directly by IIS and the MVC routing system is not aware of them.
* None of the above.

##### Consider the following model class:

`
    public class TestModel
    { 
         public Address Address { get; set; } 
    }
    public class Address
    {
         public string Home { get; set; } 
    }
`

Also consider an action that uses a TestModel parameter. How does the MVC 4 default ModelBinder search for the Home property in the value providers?
* It searches for Home.
* It searches for Address#Home.
* It searches for Address.Home.
* The default model Binder only fills simple properties from the model (not complex types like Address).

##### Consider that a Razor view contains the following code:

`@{ 
    Layout = null; 
} `

Which of the following statements is true?
* The established layout from the controller is overridden and the standard MVC conventions apply.
* The layout from _ViewStart will be used.
* The view will not use a layout.
* None of the above.

##### How can an http client control the content type from a Web API action result?
* By using the Content-Type header filed.
* By using the http Accept header field.
* By using the contentType query string parameter.
* None of the above.

##### Which of the following statements is true?
* Browsers can load and execute multiple JS files simultaneously.
* Browsers can load and execute multiple CSS files simultaneously.
* Same Origine Policy applies to both JavaScript and HTML.
* All of the above.

##### Which of the following is the best method for protecting against over posting attacks?
* Using TryUpdateModel with a clear white list of properties.
* Using a specific View Model for the task at hand.
* Using TryUpdateModel with a clear black list of properties.
* Using html encode on all the model fields.

##### How are bundling and minification affected when the application is executed in debug mode?
* ASP.NET MVC 4 will not switch over to CDN in this case.
* Debug mode has no effect on bundling and minification.
* Bundling and minification are effectively disabled.
* Bundling behaves normally but the minification is done less aggressively than in release mode.

##### How do you create a custom editor template for a “Person” model class?
* By placing a Person.cshtml inside /Views/Templates.
* By creating a PersonEditorTemplate class and derive it from EditorTemplate.
* By placing a Person.cshtml inside /Views/Shared/EditorTemplates.
* None of the above.

#####  Which of the following is an example of an ASP.NET MVC result filter?
* AuthorizeAttribute
* RequireHttpsAttribute
* OutputCache
* None of the above.

##### How does the anti-forgery token from MVC 4 protect an HTML form?
MVC adds a hidden field to the form with a random value. It also stores the value on the server. Before executing the POST action method, MVC verifies that the form value is identical to the one stored on the server for the user.
MVC adds a checksum hidden field to the form. Before executing the POST action method, MVC checks that the checksum value is still valid.
MVC adds a hidden field to the form with a random value. It places the same value in a http only cookie. Before executing the POST action method, MVC verifies that the values from the cookie and the form are identical.
None of the above.

##### Which of the following helps identify the time it takes for a view to be executed?
We use an Action Filter and measure the time difference between OnActionExecuting and OnActionExecuted.
We place code statements that store the current time at the beginning and at the end of the view. The result is the difference between the measured times.
We use a Results Filter and measure the time difference between OnResultExecuting and OnResultExecuted.
None of the above.

##### Which of the following presents a case where asynchronous controllers are less useful than synchronous ones?
When the action method is I/O-intensive.
When the action method is network-intensive.
When the action method is CPU-intensive.
None of the above.

##### Which of the following statements is true regarding the Razor View Engine?
The cshtml view files are parsed by the Razor View Engine at runtime.
The cshtml view files are compiled by the Razor View Engine into .NET DLLs.
When the first request arrives, the cshtml view files are translated to C# classes and then compiled.
None of the above.


***

##### Qu'est-ce que le type WebViewPage<T> en ASP.NET MVC ?