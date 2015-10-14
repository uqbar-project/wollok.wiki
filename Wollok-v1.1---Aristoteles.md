# Language #

## Program and test files allow for named objects and class declarations
Now you can combine your objects and classes declarations in the same file as your programs or tests.

## New test syntax
Simplified test syntax, added "assert" object, for example:

```xtend
    object foo {
      method bar = 10
    }

    test "foo.bar() should return 10" {
      assert.equals(10, foo.bar())
    }
```

## Improved imports
* Each .wlk file defines an importable package
* Also you can define a package inside a file
* Allow to import packages, individual classes or named objects

More examples can be found [here](https://github.com/uqbar-project/wollok/blob/dev-%23135-imports/org.uqbar.project.wollok.tests/src/org/uqbar/project/wollok/tests/interpreter/imports/ImportsTest.xtend)


## Named Objects can now inherit from classes

Now, when you define an object you can specify which class it inherits from.

```xtend
class MyClass {
	method myMethod() = "1234"
}
object myObject extends MyClass {
	method something() = "abc"
}
```

## Wollokdoc

Wollok now supports a special kind of multiline comments called *wollokdoc*. In the same fashion as javadoc's and many other languages documentation.

![Screenshot](https://cloud.githubusercontent.com/assets/4428120/8638944/6361ce6c-28a0-11e5-8b2e-dfb10b0ba153.png)

## New Static Checks #

### Wrong usage of 'if' statement for computing a boolean value ###

There is a new static check for wrong usages of the if statement.
When you use the 'if' just for evaluating into a boolean value, then the check will fail.

![Screenshot](https://cloud.githubusercontent.com/assets/4428120/8521919/426df91e-23bf-11e5-9598-95866221a7e5.png)

### No further expressions after a return ###

![screenshot](https://cloud.githubusercontent.com/assets/4428120/8524669/fce33576-23d2-11e5-848c-30e65eca0ae4.png)

### No return in constructor ###
![screenshot](https://cloud.githubusercontent.com/assets/4633913/9186991/d9d61798-3fa1-11e5-8742-e39e5cb052c6.png)


# IDE
## New generation console
* Allow to define a variable or constant and remember it for future usage.
* Add history support
* Add previously launched programs to the Eclipse launch history

## Internationalization

Support for UI internationalisation. By default wollok supports english and spanish languages. More languages could be added in the future.

// TODO: image

##  Settings for Validations and Severity

Almost all language validations can be configured now, either defining them from the workspace-wide preferences or overriding that for specific projects.

For each validation you can define the severity.

![Validations Screenshot](https://cloud.githubusercontent.com/assets/4428120/8398171/17dba46c-1dbb-11e5-94a3-eab5d97a07bd.png)

### Filtering elements in the Package Explorer View
![screenshot](https://cloud.githubusercontent.com/assets/4633913/9187087/f54ed43c-3fa2-11e5-93e6-23280cbada8d.png)

## Better feedback for the user
* New hover documentation provider shows more understandable names

## Performance improvements
* Simplify manifest resolution

# Bugfixes

* [#147: Autocomplete for methods is completely broken](https://github.com/uqbar-project/wollok/issues/147)
* [#149: Remove Filtering from console](https://github.com/uqbar-project/wollok/issues/149)

# Milestone
* [Issues](https://github.com/uqbar-project/wollok/milestones/Wollok%20v1.1%20Aristoteles)