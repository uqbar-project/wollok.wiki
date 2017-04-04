
Outline view offers a hierarchical view of Wollok Objects.

![image](https://cloud.githubusercontent.com/assets/4549002/24660291/87b35a20-1925-11e7-853f-724901841440.png)

If you want to change the default view (that is, all elements are displayed in a hierarchical tree) you can check **WollokDslOutlineTreeProvider** implementation in `org.uqbar.project.wollok.ui.outline` package.

For example, if you want to show WSuite elements 
* first, the variable declarations
* then, a fixture if it is present
* then methods & tests definitions
no matter how it is defined in .xtext file, you can do

```xtend
def _createChildren(IOutlineNode parentNode, WSuite it) {
    #[members].children(parentNode)
    parentNode.createEObjectNode(fixture)
    #[tests].children(parentNode)
}
```

## Outline elements
You can customize these properties of each outline element
* text
* image

This is achieved in **WollokDslLabelProvider** class in `org.uqbar.project.wollok.ui.labeling` package, using dispatch methods. For example, if you want to customize the way *Fixture* elements appear, you define 2 dispatch methods:

```xtend
def image(WFixture it) { 'fixture.png' } 
    /** fixture.png must be placed in *icons* folder of the same project */
def text(WFixture it) { 'fixture' }
```

You can also use variables and messages for a certain element:

```scala
def text(WNamedObject it) { name }
```

# Further information
Please see [Xtext Outline documentation](http://www.eclipse.org/Xtext/documentation/310_eclipse_support.html#outline)