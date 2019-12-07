
## Useful tips for upgrading a development environment

In order to prepare a new development environment you should find

- the latest version of Eclipse
- the latest version of Xtext
- any new version of Xpect

## Eclipse

- [Eclipse Download page](https://www.eclipse.org/downloads/)

As a rule of thumb, we always prefer Eclipse for Java Developers because Eclipse DSL environment has older versions than recreating the environment manually.

## Xtext

- [Xtext release update site](https://www.eclipse.org/Xtext/download.html)

## Xpect

- you can refer to the [Jenkins nightly build](https://ci.eclipse.org/xpect/job/Xpect/job/master/lastSuccessfulBuild/artifact/org.eclipse.xpect.releng/p2-repository/target/repository/), [this is the main page](https://ci.eclipse.org/xpect/job/Xpect/job/master/)

## Generating a new product

Eclipse uses p2 repositories which contain **bundles** of jars, and Wollok uses [Tycho](https://wiki.eclipse.org/Tycho/Target_Platform) as a plugin for using those p2 repositories in a **target platform** and generate the final product (so you don't have to sync Maven and p2 repositories).

So, if you want to succesfully build a product, you must look for the latest bundles and the right p2 repositories (common failure is that you are looking for a newer version of a component in an old repository, or you try to use two versions of the same component)

- **TODO:** add an image

## Which files you should take into account

You can point to [this commit](https://github.com/uqbar-project/wollok/commit/a39851aa595d49def9c25ae3286fa958d96e5e07) as the first step to collect the files you should review whenever you want to upgrade.

- **TODO**: List of files... MANIFEST.MF, pom.xml, wollok.product, target.platform

## Additional information

These are _must-see_ pages if you plan to release new products:

- [Eclipse Bundles Migration Support](https://help.eclipse.org/2019-09/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fporting%2F4.12%2Ffaq.html) ([and previous one](https://help.eclipse.org/2019-09/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fporting%2F4.12%2Ffaq.html))
- [Xtext Continuous Integration](https://www.eclipse.org/Xtext/documentation/350_continuous_integration.html)
- [Xtext Release Notes](https://www.eclipse.org/Xtext/releasenotes.html)

And also take a look at:

- [P2 FAQ](https://wiki.eclipse.org/Equinox/p2/FAQ)
- [Babel download page](https://www.eclipse.org/babel/downloads.php) & [Babel repository](https://download.eclipse.org/technology/babel/update-site/R0.17.0/2019-06/features/). Babel has the translation for spanish products.
- [This video explaining integration among Maven, Tycho, p2 and target platforms](https://www.youtube.com/watch?v=9ycwjX6z_3g)
