So, I want to define a new class. What should I do?

# Define a Wollok class/object

Edit [wollok.wlk](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.lib/src/wollok.wlk)  file in project org.uqbar.project.wollok.lib, source folder src.
Let's suppose you want to define a **Range** class. Choose a name, like Range. Then you have to think
* whether you will use a native class behind
* or if you want to define a pure Wollok class/object

# Wollok classes, references and methods
The latter option is easy to implement...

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
* a Wollok class
* references named start and end
* methods like map, internalToSmartString and 2-params constructor

# Native methods
For certain methods awkward to implement, like forEach, you can use native clause:

``` java
		method forEach(closure) native
```

There should be a corresponding Range class in WDK (see below).

