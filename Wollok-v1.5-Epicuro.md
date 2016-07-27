# Language

## New Features
There are several new classes:

* **Date**
* **Interval:** a continuous set of real numbers
* **Dictionary:** a key/value implementation

But also, there are new helpful methods in several classes:
* **String**
* **numbers**
* **collections**

## Wollokdoc
(Almost) every class & method is now documented in (Wollok)doc, with examples

![image](https://cloud.githubusercontent.com/assets/4549002/17155608/2dff4762-535c-11e6-92e7-733bf93d880d.png)

## Check

# IDE

## Editor
Fixes: There was a strange behavior when editing a Wollok class, object, program or test. Duplicate lines appeared or disappeared.

## SVN Integration
Now Wollok comes with SVN integration through subversive plugin.

// TODO: Window

## Quickfixes

## Refactors

## Debugger
Wollok Debugger was fully refactored to improve performance and be thread-safe.



## REPL
**New features:**

* Now REPL allows pasting text from clipboard
* It also copies plain text and RTF without adding ANSI escape characters
* You can run a REPL without needing a Wollok file

## Diagrams
You can activate Static Diagrams by selecting Window > Show View > Other... Static Diagram

**New Features:**

* You can now export diagram to PNG
![image](https://cloud.githubusercontent.com/assets/4549002/17155290/cff20804-535a-11e6-85da-2dfad3f9a7e3.png)
* WKO & Mixins are located at first row
 * Classes are below that line, but if no objects and mixins are found, classes take their place
 * WKO locate left-side Mixins
* Now WKO don't show inheritance line to _Object class_. 
 * But if a WKO inherits from another class, this connector appears in the diagram. 
 * Inheritance connections between WKO and mixins are always shown
* Superclasses located in a centered-align position based on how many subclasses they have
* **Accessors methods** are now filtered, checking a method that has same name as a variable, as Wollok convention establishes (not checking for set/get methods)

**Fixed bugs:**

* connections were in a weird position if you scrolled down or resized the diagram. 
* If a WKO & a class shared the same mixin, it appeared twice. 
* Instance variable names didn't appear in diagram. 
