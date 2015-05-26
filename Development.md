# Running Tests
Test suites are no longer necessary. To run all the tests, just right-click on `org.uqbarproject.wollok.test` project and run as JUnit tests.

Another way is to simply run

```
cd org.uqbar.project.wollok.releng/
mvn clean install
```

That will run all of our tests cases. That includes:
* JUnit test cases
* XPect tests

# Writing Tests

There are a number of features that we might want to test in wollok, and depending on the nature of the feature there is a different strategy to write a test for it.

Here are some:
* Runtime behaviour
* Static Validations/Checks
* Formatter
* Scoping

## Runtime Behaviour (interpreter execution)

This tests validates the expected behaviour of a wollok program execution.
For example when if I call a method that changes the value of an instance variable, then I expect exactly that. After calling it, the instance variable must have changed.

The best way to test this is to extend from
```
org.uqbar.project.wollok.tests.interpreter.AbstractWollokInterpreterTestCase
```

Then the tests methods are basically **wollok code** as a rich string which will include this pattern:
```
   << some code to be tested >>
   << some code that executes the case >>
   << some code asserting expecting post execution state >>
```

Then basically the wollok program is already self-testeable so you just need to call a helper superclass method which will fail in case the wollok program fails or if the assertions fails.

Here is a sample method:

```
class ListTestCase extends AbstractWollokInterpreterTestCase {
	
	@Test
	def void testSize() {
		'''
		program p {
			val numbers = #[23, 2, 1]		
			this.assertEquals(3, numbers.size())
		}'''.interpretPropagatingErrors
	}
}
```

Also sometimes you need to define an scenario simulating more than one "wollok file".
You can use xtend list literals and an similar extension method as the one we've seen before:

```
    @Test
    def void testSuperInvocation() { #['''
	class Golondrina {
		var energia = 100
		
		method energia() {
		    return energia
		}
		
		method volar(kms) {
		    energia = energia - kms
		}
	}
	''',
	'''
	program p {
	    val pepita = new Golondrina()
            pepita(50)
            this.assert(pepona.energia() == 50)
	}'''].interpretPropagatingErrors
    }
```

# Update Site
// TODO: write down here instructions on how to publish a new version in the update site

# Building distributions

// TODO: write down here instructions on how to generate new distributions and publish them