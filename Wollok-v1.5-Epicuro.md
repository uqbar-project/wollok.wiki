# Language

## New Features
There are several new classes:

* Date
* Interval: a continuous set of real numbers
* Dictionary: a key/value implementation

But also, there are new helpful methods in several classes:
* String
* numbers
* Collections

## Wollokdoc
(Almost) every class & method is now documented in (Wollok)doc, with examples

```java
	/**
	 * Answers a new List that contains the elements of self collection 
	 * sorted by a criteria given by a closure. The closure receives two objects
	 * X and Y and Answers a boolean, true if X should come before Y in the 
	 * resulting collection.
	 * @returns a new List
	 * Example:
	 *      const usersByAge = users.sortedBy({ a, b => a.age() < b.age() }) 
	 */
	method sortedBy(closure) = self.copy().asList().sortBy(closure)
```

## Check

# IDE

## Editor
Fixes: There was a strange behavior when editing a Wollok class, object, program or test. Duplicate lines appeared or disappeared.

## SVN Integration
Now Wollok comes with SVN integration through subversive plugin.

// TODO: Window

## Quickfixes

## Refactors

## REPL
**New features:**

* Now REPL allows pasting text from clipboard
* It also copies plain text and RTF without adding ANSI escape characters
* You can run a REPL without needing a Wollok file

## Diagrams
Static Diagram is fixed. So you can add this view whenever you want:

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

