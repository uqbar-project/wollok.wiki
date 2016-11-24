# Preparing the development environment #

## General requirements
* Maven 3.2.x
* Java 1.8.x (wollok >= 1.3.0)
* Java 1.7.x (wollok <= 1.2.0)

## For Current Wollok Versions

### IDE

 * Download Eclipse Neon from http://www.eclipse.org/downloads/
 * Download **XText 2.10.x** (install xtext with its update site, from this link: http://www.eclipse.org/Xtext/download.html)
 * Install **xsemantics** plugin from update site (use the version that matches xtext 2.10.x. Currently 1.10)
```
http://master.dl.sourceforge.net/project/xsemantics/updates/releases/
```
 * Install **xpect** from update site (same as for xsemantics)
```
http://www.xpect-tests.org/updatesite/nightly/
```
 * You'll need to install some eclipse maven connectors (check below in "importing into the IDE")


# Working with the code #

This should work independently of your IDE (eclipse)

* Clone the repository
```bash 
# using ssh
git clone git@github.com:uqbar-project/wollok.git
# or https
git clone https://github.com/uqbar-project/wollok.git
```
* Switch to "dev" branch, which is our main development branch. We don't directly modify the "master" branch

```bash
git checkout dev
```

Be sure that

* you are pointing to a JDK 1.8 in JAVA_HOME environment variable
* it is recommended to configure MAVEN_OPTS with this setting 

```bash
MAVEN_OPTS=-Xmx2048m
```

You can check this configuration

```bash
fernando@dodain-pc ~ $ mvn -v
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T13:41:47-03:00)
Maven home: /usr/local/apache-maven-3.3.9
Java version: 1.8.0_45, vendor: Oracle Corporation
Java home: /usr/lib/jvm/jdk1.8.0_45/jre
Default locale: en_US, platform encoding: UTF-8
```

Then run perform a maven build to run all the tests and make sure it all runs fine

```bash
cd org.uqbar.project.wollok.releng/
mvn clean install
```
**You need to have an internet connection for the build, since maven tycho plugins required this :(**


# Importing the code into the IDE #

After you have built it with maven you can import all the projects into eclipse by using the **"Import existing Maven project"** option and selecting all the projects in the repository.

There will be a couple (3?) of pom files with errors similar to "Plugin Execution not covered...". That's because you need to install some extensions (connectors) to eclipse's maven plugin. Hit CTRL+1 or right-click and select "Install connector" (or something like that). Then select it and install it. You need to do this for: 
* **Tycho**, 
* **buildhelper**, etc. 

After that you should have 0 errors.

# Settings

## Target Platform 

Window > Preferences > Find "target" and set "Target Platform" to definition in org.uqbar.project.wollok.targetplatform

If there are errors in this target platform definition, you should Edit it, and then Reload it (you must have Internet connection).


## For Wollok <= 1.2.0

# IDE

Similar steps as the current version, just that you need to use **XText 2.7.3**, and it's a little bit more complicated to get.

 * Download [Eclipse Luna version](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr2) (you MUST use LUNA and not a newer version!) 
 * Download [eclipse's XText distribution v2.7.3](http://www.eclipse.org/downloads/download.php?file=/modeling/tmf/xtext/downloads/drops/2.7.3/R201411190455/tmf-xtext-Update-2.7.3.zip)
 * Install it as an archived repository - Help -> Install New Software -> Add (work with) -> Archive
 * XSemantics: use version 1.7


# Running tests

Run all JUNIt tests from eclipse by right-clicknig the "org.uqbar.project.wollok.test" project.

If your machine is in a different locale/language than english, then some tests will fail, since they expect english messages.
To fix that configure the Run Configuration for the test adding the following JVM arguments

```
-Duser.language=en -Duser.country=US -Dnl=
```

# Running an embedded Wollok environment

If you want to test Wollok environment from a User point of view, go to org.uqbar.project.wollok.ui, open plugin.xml file and in Overview Tab (first of all) > Launch an Eclipse application (or Launch an Eclipse application in Debug mode). This opens a new environment in User mode.
