# Preparing the development environment #

## General requirements
* Maven >3.2.x (please refer to [installation instructions](https://maven.apache.org/install.html))
* Java 1.8.x (wollok >= 1.3.0)

## For Current Wollok Versions

### IDE

#### Wollok 1.7 (current stable build)

* Download Eclipse Neon for Java Developers should be fine. Do not install "Eclipse DSL Tools" , because it comes with 2.10 XText Version which we are not willing to use.

* Install XText Complete SDK 2.11 and XTend IDE 2.11 from update site. 
  To do so, go to "Help" -> "Install New Software" and add this URL:  http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/, be sure to check "show older versions" to see them).

* Install xsemantics plugin from update site (use the version that matches xtext 2.11.0. Currently 1.11), using this URL: http://master.dl.sourceforge.net/project/xsemantics/updates/releases/

* Install xpect from update site (same as for xsemantics). Xpect 0.2.0 Version & JDT Unit Extension 0.1.0.
http://www.xpect-tests.org/updatesite/nightly/

You'll need to install some eclipse maven connectors (check below in "importing into the IDE")

#### Wollok 1.8 (bleeding edge build) is based on Eclipse Oxygen - still not available for deploy

 * Download [Eclipse Oxygen for Java Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/oxygen1a) should be fine.


 * Install Xtext and XTend 2.13 from the Release update site. Listed [here](http://www.eclipse.org/Xtext/download.html), the update site is: http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/
This should be done through:

 1. Choose Help -> Install New Software... from the menu bar and Add....
 2. Insert the update site URLs above. This site aggregates all the necessary and optional components and dependencies of Xtext.
 3. Select the "Xtext Complete SDK" and "Xtend IDE" options from the category Xtext and complete the wizard by clicking the Next button until you can click Finish.
 4. After a quick download and a restart of Eclipse, Xtext is ready to use.

* Install "Xpect 0.2.0" from: http://www.xpect-tests.org/
Using the update site: http://www.xpect-tests.org/updatesite/nightly/

* You'll need to install some eclipse maven connectors (check below in "importing into the IDE")

# Working with the code #

This should work independently of your IDE (eclipse)

* Install git
Following [this instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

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
* you have to configure MAVEN_OPTS with this setting 

```bash
MAVEN_OPTS=-Xmx2048m -Duser.language=en -Duser.country=US -Dnl=  -Dfile.encoding=UTF-8 -Darguments='-Dtycho.disableP2Mirrors=true' -Dtycho.disableP2Mirrors=true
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

* Default locale is en, otherwise your build **will fail** if you are in a Spanish OS installation. That is because some XPECT tests need a locale validation message.
* We are telling maven not to use mirrors, because when using *archived* p2 repositories, [a NullPointerException is thrown during build](http://fourest.thomas.free.fr/dotclear-1.2.8/index.php?2016/11/09/22-p2-mirrors-error). 

Then run perform a maven build to run all the tests and make sure it all runs fine:

``` bash
cd org.uqbar.project.wollok.releng/
mvn clean install
```

**You need to have an internet connection for the build, since maven tycho plugins required this :(**


# Importing the code into the IDE #

After you have built it with maven you can import all the projects into eclipse by using the **"Import existing Maven project"** option and selecting all the projects in the repository.

There will be a couple (3?) of pom files with errors similar to "Plugin Execution not covered...". That's because you need to install some extensions (connectors) to eclipse's maven plugin. Hit CTRL+1 or right-click and select "Install connector" (or something like that). Then select it and install it. You need to do this for: 
* **Tycho**, 
* **buildhelper**, etc. 

Don't worry if errors appear, they will be corrected next step.

# Settings

## Configuring Eclipse ini file

- Close Eclipse
- Add following line to eclipse.ini of your Eclipse installation:
- Open Eclipse again

```
-vmargs
-Dosgi.requiredJavaVersion=1.8
-XX:+UseG1GC
-XX:+UseStringDeduplication
-Dosgi.requiredJavaVersion=1.8
-Xms256m
-Xmx1024m
-Declipse.p2.max.threads=10
-Declipse.p2.mirrors=false
```

## Setting JRE language in Eclipse

If you are in a spanish OS installation, in Eclipse, you could alternatively set the VM arguments. To this aim, go to `Preferences -> Java -> Installed JRE`, then  select the JRE in which the tests are to be run, "Edit" and in the pop-up window, fill the "Default VM Arguments" field.
 
``` bash
-Duser.language=en -Duser.country=US -Dnl=
```

## Default encoding to UTF-8

If you are in a Windows installation, please go to Window > Preferences > Find "encoding" and set all configs to UTF-8.

## Target Platform 

Window > Preferences > Find "target" and set "Target Platform" to definition in org.uqbar.project.wollok.targetplatform

If there are errors in this target platform definition, you should Edit it, and then Reload it (you must have Internet connection).


# Running tests

Run all JUNIt tests from eclipse by right-clicking the "org.uqbar.project.wollok.test" project.

If your machine is in a different locale/language than english, then some tests will fail, since they expect english messages.
To fix that configure the Run Configuration for the test adding the following JVM arguments

```
-Duser.language=en -Duser.country=US -Dnl=
```

# Running an embedded Wollok environment

If you want to test Wollok environment from a User point of view, go to org.uqbar.project.wollok.ui, open plugin.xml file and in Overview Tab (first of all) > Launch an Eclipse application (or Launch an Eclipse application in Debug mode). This opens a new environment in User mode.
