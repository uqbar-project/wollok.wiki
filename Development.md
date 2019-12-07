# Introductory reading

Wollok is being developed on top of XText stack. So, if you are not familiar with it, maybe it would be a good start to take a look at the following links:

* [Xtext Documentation](https://eclipse.org/Xtext/documentation/)
* [Xtext Notes Written by the Chair (spanish)](https://sites.google.com/site/programacionhm/conceptos/dsls/domainspecificlanguage/dsl---xtext)
* [Xtext Notes Written by the Chair (english)](http://blog.uqbar-project.org/2015/06/tutorial-language-development-with.html)
* [Xtext in 5 minutes](https://eclipse.org/Xtext/documentation/101_five_minutes.html)

# Contribution workflow

We use standard open source practices with github.
We are using [Github projects](https://github.com/uqbar-project/wollok/projects/1) to handle the issues. To look for an issue to fix, the best thing is looking at the **Ready to develop** category (avoid the column `Rainy day fund / Discuss`).

**If you don't have access to the repository then**

1. Fork the repository
1. Create a feature branch for you to work with a descriptive name.
1. Commit changes and push the new branch to your repo. You may solve feature in [Wollok or with native code](https://github.com/uqbar-project/wollok/wiki/Developing-a-Wollok-Class)
1. Then you should [add some tests](https://github.com/uqbar-project/wollok/wiki/Development---Testing).
1. Once you think it is ok and passes all the tests then **create a Pull Request (PR)** to integrate that branch against our repository's **dev branch**. 
1. Ask for a reviewer!
1. Take another issue and start again!!!

... or ask for permissions to **fernando.dodino@gmail.com**

**If you have access to our repository then**

1. Same as above but without the need to fork the repository.
1. Put the Issue "in progress" and assign it to you, and also set the milestone to the future release.
1. Still use feature branches with PR.
1. Once you have created the PR, move the issue to "To Check"

> In both cases it is important to refer to the issue in a single commit, and also in the PR, using `#number_of_github_issue`. For example: *fix-#1013-removing-elements-of-collection-during-iteration*. This will relate the github issue with the corresponding commit and PR, fostering traceability.

# Wollok Design

* [Interpreter Design](Development---Design---Interpreter)
* [Natives Objects Implementation](Development---Design---Natives-Mechanism-Implementation)

# Wollok Architecture

Since 2020 (Wollok 2.0 I), we have new architecture:

![Wollok Development Architecture](https://user-images.githubusercontent.com/4549002/70379283-972e1080-1909-11ea-85b7-fceae26d37cf.png)

This repo contains the Xtext implementation of Wollok Language, which is stored in a different github repository:

- [Wollok Language](https://github.com/uqbar-project/wollok-language) contains `src` core libraries, such as lang, lib, game, etc. as well as sanity tests and examples, but is implementation-agnostic
- **Wollok Xtext** has the JDK + Xtext implementation of Wollok Language in `org.uqbar.project.wollok.lib` folder

You must install development environment and run either `wollokInstall.sh` or `wollokInstall.bat` script, which will clone recursively Wollok-Language github repository and link the core library files to `org.uqbar.project.wollok.lib`. Any change you do in `lang.wlk`, `lib.wlk` or any core library file, will be directly linked to `wollok-language` subfolder. You must take into account that you should create two separate PRs for any change involving a language change, and register that change in the CHANGELOG file.

# Lifecycle of a change (both Wollok Xtext & language implementations)

Lets say you must add a parameter to a native method of a class in `lang.wlk`. Expected tasks should be the followings, assuming we are solving issue 2140:

- Checkout `dev` branch, pull latest remote changes, create a new branch `fix-#2140-adding-parameter-to-foobar`
- Go to `lang.wlk` file, add parameter in `foobar` class. This could be done either from `wollok-language` or `org.uqbar.project.wollok.lib`, because they are linked together, but we recommend using `wollok-language`
- Go to `org.uqbar.project.wollok.lib`, `src/wollok/WFoobar.xtend` class and modify native implementation
- Go to `wollok-language` and change the tests according to the new expected parameter.
- Run the sanity tests from Wollok Xtext (you can also run it using wollok-cli from wollok-language folder: `WOLLOK_DEV_ROOT=../ wollok test -dontValidate`)
- Change any Xtext tests associated with `foobar` class
- Run all the tests, they should end succesfully
- Open a PR for `wollok-language`, adding it also to the CHANGELOG file
- Open a second PR for `wollok-xtext`
- Link both PRs

## Lifecycle of a change (only xtext implementation)

If a change does not involve a core library file, or it involves a change for the autocomplete, formatter, validator, testing or any other component, then you should'n be aware of wollok-language functionality, resulting in less tasks:

- Checkout `dev` branch, pull latest remote changes, create a new branch `fix-#2140-validate-wko`
- Modify xtext classes
- Run all the tests, they should end succesfully
- Open a PR for `wollok-xtext`

## Lifecycle of a wollok language change

If a change does not involve xtext implementation, then you should create only a wollok-language PR but you should be aware of running sanity tests from Xtext or wollok-cli.

# Useful sections (How-To's)

The following pages contain useful information for Wollok developers.

* <img src="https://cloud.githubusercontent.com/assets/4549002/24625277/e39387bc-1884-11e7-8645-19f96354381e.png" height="24px" width="24px"/>[ Developer Environment Setup](https://github.com/uqbar-project/wollok/wiki/Development---Environment-Setup)
* <img src="https://cloud.githubusercontent.com/assets/4549002/24625352/2494e198-1885-11e7-8e74-d45a503feb12.png"  height="24px" width="24px"/>[ Developing a Wollok SDK Class](Developing-a-Wollok-Class): Contribute a class to the Wollok lib SDK
* <img src="https://cloud.githubusercontent.com/assets/4549002/24624961/d31a3224-1883-11e7-9be7-3e742b4e5ae8.png" height="24px" width="24px"/>[ Changing the Language](Development---Design---Changing-the-Language): how to add a syntax element and change all parts of the language to intepret, check, run and test that element
* <img src="https://cloud.githubusercontent.com/assets/4549002/24625307/f9431f32-1884-11e7-9c81-bec5cfbd8926.png" height="24px" width ="24px"/>[ Testing](Development---Testing): how to run wollok tests and how to write them.
* <img src="https://cloud.githubusercontent.com/assets/4549002/24625778/76ccf10c-1886-11e7-8cfe-24ea228a1789.png" height="24px" width="24px"/>[ Adding a Template Proposals](Development---Template-Proposals): how to add a template proposal (autocomplete) for a language element. 
* <img src="https://cloud.githubusercontent.com/assets/4549002/24626124/a49457ba-1886-11e7-932b-21c7ee7a4fa9.png" height="24px" width="24px"/>[ Adding a New Static Validation](Development---Adding-a-New-Static-Validation): how to add a new static check/validation (warning / error)
* <img src="https://cloud.githubusercontent.com/assets/4549002/24626202/e232d222-1886-11e7-902b-f60732001e48.png" height="24px" with="24px"/>[ Adding a QuickFix](Development---Adding-a-QuickFix) that solves validation issues directly into the editor
* <img src="https://user-images.githubusercontent.com/1617224/27834927-3f7a24e2-60af-11e7-85f3-249473423f67.png" height="24px" width="24px"/>[ Adding a Plugin](Development---add-a-new-plugin) to the final product.
* <img src="https://cloud.githubusercontent.com/assets/4549002/24667208/086f096c-1939-11e7-9163-86a79e2b4096.png" height="24px" width="24px"/>[ Changing outline view of Wollok objects](Development---Outline-change)
* <img src="https://cloud.githubusercontent.com/assets/4549002/24626250/0a6e4ece-1887-11e7-8b7d-45e410b89ee0.png" height="24px" with="24px"/>[[Deploying Wollok]]: how to build & release Wollok products in a SCM environment

