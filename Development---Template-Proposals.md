Templates proposals are code assist elements like the following screenshots

<img width="418" alt="screen shot 2016-07-12 at 22 55 43" src="https://cloud.githubusercontent.com/assets/4428120/16789420/d238bb1c-4883-11e6-857f-bd7f8591ce35.png">

XText has a way to add new proposals for your language described in (this link)[http://www.eclipse.org/Xtext/documentation/310_eclipse_support.html#templates] (also check xtext doc in depth)

But **we have built our own small internal DSL to make it easier to add new templates** for a given language element (semantic model).

You need to modify the class **WollokTemplateProposalProvider**

Add a new entry like the following

```xtend
<< WNamedObject >>
'''object ${objectName} {
	
}'''
```

Internally they are all messages and it is a tricky way to model a DSL in xtend with operator overloading.
But that's internal details.
Overall you need to understand that it has 2 parts:
* **The class of the language element** (semantic model). Which is usually the same name as the **grammar rule**
* **A template** with the form of a string

For example if you want to add a new template for an if expression

```xtend
<< WIfExpression >>
'''if() {
   }
   else {
   }
```

In the template you can **include variables** with the form 

```${name}```

For example
'''if(${condicion}) {
       ${then}
   }
   else {
   }
```

Names are arbitrary. They won't do much, just that it tells de IDE that the user will need to fill something there.
So the cursor will be positioned automatically in the first variable and he will be able to navigate to the next one with TAB.


