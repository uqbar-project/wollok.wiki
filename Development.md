# Introductory reading

Wollok is being developed on top of XText stack. So, if you are not familiar with it, maybe it would be a good start to take a look at the following links:
* [https://eclipse.org/Xtext/documentation/] (https://eclipse.org/Xtext/documentation/)
* [https://eclipse.org/Xtext/documentation/101_five_minutes.html](https://eclipse.org/Xtext/documentation/101_five_minutes.html)

# Wollok Design

* [Interpreter Design](Development - Design - Interpreter)
* [Natives Objects Implementation](Development---Design---Natives-Mechanism-Implementation)

# Contribution workflow

We use standard open source practices with github.

**If you don't have access to the repository then**

1. Fork the repository
1. Create a feature branch for you to work
1. Commit changes and push the new branch to your repo
1. Once you think it is ok and passes all the tests then **create a Pull Request to integrate that branch agains our repository's **dev branch**

**If you have access to our repository then**

1. Same as above but without the need to fork the repository.
1. Still use feature branches with PR

# Useful sections (How-To's)

The following pages contain useful information for Wollok developers.

* [Developer Environment Setup](https://github.com/uqbar-project/wollok/wiki/Development---Environment-Setup)
* [Testing](https://github.com/uqbar-project/wollok/wiki/Development---Testing): how to run wollok tests and how to write them.
* [Generating Products Locally](Development - Generating Products)
* [Releasing](https://github.com/uqbar-project/wollok/wiki/Development---Releasing): explains a little bit of SCM, CI/CD, and the way to create new releases.
* [Developing a Wollok SDK Class](Developing a Wollok Class): Contribute a class to the Wollok lib SDK
* [Changing the Language] (Development - Design - Changing the Language): how to add a syntax element and change all parts of the language to intepret, check, run and test that element
* [Adding a Template Proposals] (Development - Template Proposals): how to add a template proposal (autocomplete) for a language element. 
* [Adding a New Static Validation] (Development - Adding a New Static Validation): how to add a new static check/validation (warning / error)
* [[Icons]]

Others:
* [[Mirroring Eclipse Repositories]]: to make the maven build faster.