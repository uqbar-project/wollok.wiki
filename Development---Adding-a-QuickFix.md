
Quick Fixes are a useful tool in order to accelerate development and learning to the student.

![image](https://cloud.githubusercontent.com/assets/4549002/24683448/74e38d20-1975-11e7-9d1e-a386a37cf89e.png)

If you want to develop a Quick Fix, you should take a look to **WollokDslQuickfixProvider** class in `org.uqbar.project.wollok.ui.quickfix` package (wollok.ui project).

There is also an important class: QuickFixUtils in the same package, which provides utilities for quickfixes.
For example extension methods for common tasks when directly manipulating the document text, like adding a variable or defining a new method.

## An example
In a method there is an invalid assignment to an unexistent variable. So, Quick Fix should create it.
In WollokDslQuickfixProvider.

TODO: Explain the link between WollokDslQuickfixProvider method and its menu.
 

## Further information
Please see [Xtext online documentation](http://www.eclipse.org/Xtext/documentation/310_eclipse_support.html#quick-fixes)
