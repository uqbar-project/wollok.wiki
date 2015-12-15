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


