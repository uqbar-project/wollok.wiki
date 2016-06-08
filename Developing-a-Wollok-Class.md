So, I want to define a new class. What should I do?

# Define a Wollok class/object

Edit [wollok.wlk](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.lib/src/wollok.wlk)  file in project org.uqbar.project.wollok.lib, source folder src.
Let's suppose you want to define a **Range** class. Choose a name, like Range. Then you have to think
* whether you will use a native class behind
* or if you want to define a pure Wollok class/object

# Wollok classes, references and methods
The latter option is easy to implement... Go to [wollok.wlk](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.lib/src/wollok.wlk) and write your definition

``` java
	/**
	 * @author jfernandes
	 * @since 1.3
	 */
	class Range {
		const start
		const end
		constructor(_start, _end) { start = _start ; end = _end }
		
		method map(closure) {
			const l = []
			self.forEach{e=> l.add(closure.apply(e)) }
			return l
		}
		
		override method internalToSmartString(alreadyShown) = start.toString() + ".." + end.toString()
	}
``` 

Here you define
* a Wollok class (or object)
* references named start & end
* methods like map, internalToSmartString & a 2-params constructor

# Native methods
Certain methods are awkward to implement, like forEach. Then you can use native clause in [wollok.wlk](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.lib/src/wollok.wlk):

``` java
		method forEach(closure) native
```

There should be a corresponding Range class in WDK (see below).

# Native classes in WDK Lib
Project org.uqbar.project.wollok.lib has several packages
* wollok.lang
* wollok.lib

There you can code a Range class, in Java/Xtend/any JVM language.

package wollok.lang has this definition of Range.xtend

``` java
/**
 * 
 * @author jfernandes
 */
class Range extends AbstractJavaWrapper<IntegerRange> {
	
        ...
	
	def void forEach(WollokObject proc) {
		val c = (proc.getNativeObject(CLOSURE) as Closure)
		initWrapped.forEach[e| c.doApply(e.javaToWollok) ]
	}
	
	def initWrapped() {
		if (wrapped == null)
			wrapped = new IntegerRange(obj.resolve("start").wollokToJava(Integer) as Integer, obj.resolve("end").wollokToJava(Integer) as Integer)
		wrapped
	}

	
}
```
You can see here the real implementation of forEach method

## Native methods in depth
Every wollok "native" method has its corresponding native implementation in Java/Xtend/etc.

| wollok.wlk - Wollok Range class | Range.xtend |
| --- | --- |
| `method forEach(closure) native` | `def void forEach(WollokObject proc) {` |

But, what happens if you want to map a method with a different name in Java? And what if you want to use a reserved Java word or symbol? Then you can use @NativeMessage annotation, like in < message for WDates:

| wollok.wlk - Wollok WDate class | WDate.xtend |
| --- | --- |
| `method <(_aDate) native` | `@NativeMessage("<")` <br> `def lessThan(WDate aDate) {` |

NativeMessage annotation needs the name of the wollok method, then Wollok Interpreter is able to find the correct native method implementation for a wollok object.

Just to clarify: if you don't change the wollok method name, you don't need to use @NativeMessage.

# Constructors
How should I define a constructor? Well, if you model a **wollok wko** object is already instantiated and you can jump to next section.

## Wollok class
A Wollok class should define its own constructors. Let's take a look into WDate wollok definition in wollok.wlk:

``` java
class WDate {
    constructor()
    constructor(_day, _month, _year) { self.initialize(_day, _month, _year) }
    method initialize(_day, _month, _year) native
```

So, users can instantiate wollok dates these ways:

``` java
const el2001 = new WDate(4, 5, 2001)
const hoy = new WDate()
``` 

Native objects have instead 3 possible constructors:

``` java
new()

new(WollokObject)  
     // here you can access wollok object 
     // (referenced in Wollok as el2001 or hoy)

new(WollokObject, WollokInterpreter)   
     // interpreter allows you to evaluate 
     // a wollok expression
``` 

First

# Returning and receiving Wollok Objects and Natives



