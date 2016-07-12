# Wollok Development

Wollok is being developed on top of XText stack. So, if you are not familiar with it, maybe it would be a good start to take a look at the following links:
* [https://eclipse.org/Xtext/documentation/] (https://eclipse.org/Xtext/documentation/)
* [https://eclipse.org/Xtext/documentation/101_five_minutes.html](https://eclipse.org/Xtext/documentation/101_five_minutes.html)

# Wollok Design

* [Interpreter Design](Development - Design - Interpreter)
* [Natives Objects Implementation](Development---Design---Natives-Mechanism-Implementation)
* [Changing the Language] (Development - Design - Changing the Language)


# Contribution workflow

// TODO: feature branch with PR
We use standard open source practices with github.

**If you don't have access to the repository then**
1. Fork the repository
1. Create a feature branch for you to work
1. Commit changes and push the new branch to your repo
1. Once you think it is ok and passes all the tests then **create a Pull Request to integrate that branch agains our repository's **dev branch**

**If you have access to our repository then**
1. Same as above but without the need to fork the repository.
1. Still use feature branches with PR

# Useful sections

The following pages contain useful information for Wollok developers.

* [Developer Environment Setup](https://github.com/uqbar-project/wollok/wiki/Development---Environment-Setup)
* [Testing](https://github.com/uqbar-project/wollok/wiki/Development---Testing): how to run wollok tests and how to write them.
* [Generating Products Locally](Development - Generating Products)
* [[Mirroring Eclipse Repositories]]: to make the maven build faster.
* [Releasing](https://github.com/uqbar-project/wollok/wiki/Development---Releasing): explains a little bit of SCM, CI/CD, and the way to create new releases.
* [[Icons]]