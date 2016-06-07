So, I want to define a new class. What should I do?

# Define a Wollok class/object

Edit wollok.wlk file in project org.uqbar.project.wollok.lib, source folder src.
Let's suppose you want to define a **Range** class. Choose a name, like Range. Then you have to think
* whether you will use a native class behind
* or if you want to define a pure Wollok class/object

The latter option is easy to implement...

```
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

