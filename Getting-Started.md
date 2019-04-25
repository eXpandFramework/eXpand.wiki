[eXpandFramework in Scott Hanselman](http://www.hanselminutes.com/297/framework-series-the-expand-framework-with-apostolis-bekiaris)

**Additional standalone well documented/tested modules that work with ALL XAF versions and may not distributed from this repository can be found at [DevExpresss.XAF](https://github.com/eXpandFramework/DevExpress.XAF) repository.**

**Instalation**

Get eXpandFramework from the [download page](http://www.expandframework.com/downloads) and chose your installation flavor.

* The installer  adds the assemblies in the GAC, adds components in the toolbox includes the sources, adds a registry entry @ HKLM/Software/Wow6432Node/Microsoft/.NetFramework/AssemblyFolders/Xpand and installs the Xpand.VSIX package. You can install a module by performing any of the following actions.
 1. Drag & drop from the toolbox on a module designer. (The first time you open the toolbox it will populate all components and it may take some time.)\
 ![](http://www.expandframework.com/images/toolbox.png)
 1. Use the eXpandFramework Solution Wizard to create a new solution.\
 ![](http://www.expandframework.com/images/solutionwizard.png)\
 The Wizard first will display the XAF solution wizard allowing to configure your XAF solution.\
 ![](http://www.expandframework.com/images/xafwizard.png)\
 When the XAF wizard will finish and depending on your configuration a popup form will allow you to choose which eXpandFramework modules you wish to install.\
 ![](http://www.expandframework.com/images/expandpopu.png)\
 If you have an existing solution Xpand.VSIX adds an entry to the related menu that will display the same module chooser form.\
![](http://www.expandframework.com/images/addXpand.png)
1.  Add the module in the requiredModuleTypes collections. For e.g say you want to register the WorldCreator module you need to add this line in your WinModule.Designer.cs, 
```
 this.RequiredModuleTypes.Add(typeof(Xpand.ExpressApp.WorldCreator.Win.WorldCreatorWinModule));
```
registering the agnostic platform WorldCreator can also be done similarly in your Module.Designer.cs but is optional. You will be notified in details what you have to do If further actions required by the compiler.


* Nugget packages do not provide a design time support so you need to register manually the modules you want as described previously.
The nugget packages also include the symbols (pdb files) which link to the online repo so you do not need the sources in order to debug the framework.
* VSIX package contains VS commands, menus, tools, templates for working with XAF and eXpandFramework (optional).
* The libs contained a pre-compiled version of all assemblies along with the symbols which are linked to the online repo so you do not need to get the sources for debugging the framework.
* The sources may differ a bit from the online repro as they are optimized from the buildserver. So we recommend you use them from the download page instead of github unless you know what you are doing.


**OverView**

eXpandFramework follows XAF best practices so everything you know already about XAF (modules,controllers, propertyeditors etc) are avaliable as well here under a similar folder structure. So, instead of spending our limited recourse to doument what you already know about XAF artifacts we chose to make new implementations and assure a stable framework . The source code is open sourced and by exploring it a bit is easy to tell what is supported from each module. In addition you may also get a brief from the blogposts linked to each module in www.expandframework.com

For example an overview of the framework can be obtained by browsing the next links (note that the links point to 17.1 branch and you may need to change it to see future branches):

**[System Modules](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp)**
* [Platform agnostic System Module](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp)\
[Controllers](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp/SystemModule)
* [Win System Module](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp.Win)\
[Controllers](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp.Win/SystemModule), [PropertyEditors](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp.Win/PropertyEditors), [ListEditors](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp.Win/ListEditors)
* [Web System Module](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp.Web)\
[Controllers](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp.Web/SystemModule), [PropertyEditors](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp.Web/PropertyEditors), [ListEditors](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp/Xpand.ExpressApp.Web/ListEditors)

**[Shared Libs](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.Persistent)** (referenced from all modules)

**[Extra Modules](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp.Modules)**  (This link lists all modules and you can explore its one seperately, similary to the next links)

[ModelDifference Module](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp.Modules/ModelDifference)
* [Controllers](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp.Modules/ModelDifference/Controllers)
* [Business Objects](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp.Modules/ModelDifference/DataStore/BaseObjects)

[ModelDifference Module Win](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp.Modules/ModelDifference.Win)

* [Controllers](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp.Modules/ModelDifference.Win/Controllers)
* [Property Editors](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp.Modules/ModelDifference.Win/PropertyEditors)

[ModelDifference Module Web](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.ExpressApp.Modules/ModelDifference.Web)

* [Controllers](https://github.com/expand/eXpand/tree/17.1/Xpand/Xpand.Persistent/Xpand.Persistent.Base/General/Web/SyntaxHighlight)
    

All eXpandFramework artifacts are mapped to the XAF model allowing you to declaratively control them. 

To get a taste of how much eXpandFramework will enrich your model compare the next screenshots.

Model Options

![](http://www.expandframework.com/images/Options.png)

ListView Options

![](http://www.expandframework.com/images/ListView.png)

DetailView

![](http://www.expandframework.com/images/DetailView.png)

Mapped Controls 

![](http://www.expandframework.com/images/MapControls.png)

The above links are just an indication and not a complete list of what is included in the framework. Feel free to explore the rest and ask questions in the public forums.