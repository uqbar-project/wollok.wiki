# Introduction

Wollok is an interpreted language, that means that when you run the interpreter against a file it will read the text and execute the logic as it goes. So the text is directly "interpreted" and executed. There's no intermediate step like compiling to a bytecode, etc.

That was a simplification. Our interpreter doesn't "read text" directly.
As we work on top of XText, that framework does many of the work for us. It identifies tokens, parsers, then links elements (for example a reference to a variable), and performs static validations.
After all that, it will give us "objects".
So our interpreter is basically a java program (written in xtend) that process those objects (instead of text).

A file will become an instance of WFile class.
That will have elements, like WPackage, WClass, etc. etc.
You can check the WollokDSL.xtext file for the full grammar.
XText generates classes for each rule in the grammar.

For more info on this, start with the XText tutorials.

# XInterpreter

As a natural design decision we came up with a separation of concerns.
We have a couple of classes which models a "generic" interpreter, and then we have decoupled the logic to interpret ("evaluate" from now on) each of the elements of the Wollok language.

We call that "generic" layer **XInterpreter**

The following diagram summarizes the main elements of this "mini-framework"

![wollok-design-interpreter](https://cloud.githubusercontent.com/assets/4428120/11825255/ca74a1d8-a35c-11e5-815a-47a3fc520233.png)

The main class and entry point is XInterpreter.
This works like a black-box, you call "evaluate(EObject)" passing to it the WFile object (that came up from parsing the file), and it will "interpret" it and cause whatever effect the program does.

Notice that it is generic, since it uses EObject. EObject is the most generic class on EMF, fwk on which xtext is based on. So this means that this works for any language.

The XInterpreter implementation (because it is an interface) has the following responsibilities
* **Holds the state of the execution** in the form of a Stack
* **Knows how to push and pop a new context into the stack and execute an specific evaluation logic** (performOnStack)
* **Notify the XDebugger about the step by step execution**.
* **Delegates the actual logic of evaluating** an element into a Strategy (XInterpreterEvaluator)

# Stack and EvaluationContext

// TODO

# Flow Control

The flow control of the interpreter depends on your implementation of the XIntepreterEvalutor.
For example this is the implementation for the "if" statement in Wollok

```xtend
def dispatch evaluate(WIfExpression it) {
	val cond = condition.eval
	
	// I18N !
	if (!(cond.isWBoolean)) 
		throw new WollokInterpreterException('''Expression in 'if' must evaluate to a boolean. Instead got: «cond» («cond?.class.name»)''', it)
	if (wollokToJava(cond, Boolean) == Boolean.TRUE)
		then.eval
	else
		^else?.eval
}
```
We notice here a couple of things
* The **flow control** meaning which statement/object needs to be evaluated next, is coded here based on the java/xtend if. That's one of the advantaged of creating the interpreted on top of an existing language.
* **Many times evaluating an object involves evaluating some other objects**, like in this case the "boolean condition".
* **Everytime you must evaluate another object, make sure you pass it over to XInterpreter again!!**. At the end it will come back here to the evaluator, but you need to make it go through the interpreter because he is in control. For example this will make the debugger work fine (more explained later)

## Return

The **return** in wollok is a special case because it breaks the current execution. This is currently implemented, probably not in the best way :P.
When Wollok evaluates a WReturn object it will throw a special exception **ReturnValueException**.
This exception is handled by XIntepreter which will pop the current context getting out of it.

# Debugger

From the interpreter point of view the debugger is just a listener interface. The interpreter needs to call it every time is going to evaluate an object. Before and after.
This is important, and as an **XInterpreterEvaluator** developer you need to know that, you must write small code that evaluates only the given object, and if you need to evaluate an extra element, like a parameter when calling a function, YOU MUST GO THROUGH THE XINTERPRETER "eval()" method.
If you don't go through it will be transparent for the debugger, for example.

Anyway, it is just an interface for the interpreter.
We have two implementations as shown in the following diagram

![wollok-interpreter-debugger](https://cloud.githubusercontent.com/assets/4428120/11825676/4689a28a-a35f-11e5-969a-fbaa96248fe7.png)

The **XDebuggerOff** as the name says is the on used when debugger is off.
This impl/listener won't do anything.

On the other hand the **XDebuggerImpl** handles the execution thread. It has two responsabilities.
From one side, as we said the interpreter will be calling it just before and after evaluating an object.
From the other side, this object will be available to the remote IDE (eclipse for example). The IDE will be calling (remotely and on a different thread) to give it instructions like, "pause".
So this class is multithreaded. Upon a "pause()" event, it will kind of "remember" that it must pause on the next available ocassion.
So when the intepreter calls it again with "aboutToEvaluate(obj)" it will stop that thread (pause it). And it won't return from the method, until it receives other instruction from the IDE, like "resume".

So, basically what happens here is that the interpreter calls the debuggerImpl, and this one ends up controlling the interpreter thread, pausing it for as long as needed.

The XDebuggerImpl also has the list of breakpoints and it evaluates each EObject about to be evaluated to see if it matches the breakpoint. In that case it will pause.
