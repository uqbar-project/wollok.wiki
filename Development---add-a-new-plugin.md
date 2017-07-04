If you want to add a plugin to the Wollok project, you only have to do 3 simple steps:

First is to add the repository from which you want to add the plugin. You must have internet connection to perform this step. This is accomplished by opening the **targetplatform.target** file for the _org.uqbar.project.wollok.targetplatform_ project.

![targetplatform.target](https://user-images.githubusercontent.com/1617224/27834335-f060e1f4-60ac-11e7-87bc-c0978c5626e8.png)

In the window you must press the _add button -> software site_, and this will open the wizard to add / remove plugins.

![Plugin wizard](https://user-images.githubusercontent.com/1617224/27834334-f0425f68-60ac-11e7-8a00-87617c1d9d18.png)

Then you press the add button and complete the data for the URL of the repository and the name that you want to give it. This will take a while and will appear in the listbox below the list of possible plugins that can be installed for the added repository. You should check the ones you want. When you accept, all data in the repositories will be updated. This process will take some time. If there is a problem, you must press the reload button.


***

As a second step you should open the **wollok-product.product** file that is located inside the _org.uqbar.project.wollok.updatesite project_. Here we will proceed to add the plugin inside the plugins that will include the final product.

![wollok-product.product](https://user-images.githubusercontent.com/1617224/27834333-f0133490-60ac-11e7-8d04-005ec8c7337c.png)

With the add button you look for the plugin that we added in the previous step and press ok. The one you selected should appear in the list of plugins.

***

As a last step you should add to the list of plugins allowed in the wollok environment. The **RemoveWizardsStartup** file is responsible for removing all plugins that are not displayed in the user interface, maintaining a simple aesthetic and with little _"noise"_ for the student.

There is a list called _includeWizards_ which lists the plugins that want to be displayed. You must add the package name in the following format. For example:

```xtend
"My \\. Awesome \\. Plugin \\ .. *"
```
And in this way the final wollok product will include the plugin that you want.