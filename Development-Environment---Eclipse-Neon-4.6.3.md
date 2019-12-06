# Preparing the development environment #

## General requirements
* Maven >3.2.x (please refer to [installation instructions](https://maven.apache.org/install.html))
* Java 1.8.x

## New Upcoming Version

Wollok 2.0 is planned to run on

- [Eclipse 2019-09](https://www.eclipse.org/downloads/), for Java Developers
- Help > Install New Software, use these two dependencies (follow the links below, be sure to uncheck _"Show only the latest versions of available software"_ to see them)
  - [Xtext - Xtend 2.19.0](http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/)
  - [Xpect 0.2.0 release 201907](https://ci.eclipse.org/xpect/job/Xpect/job/master/19/artifact/org.eclipse.xpect.releng/p2-repository/target/repository/)
- Maven: `-Dtycho.disableP2Mirrors=true` is no longer required. In fact, it should be forced to `false`, otherwise build will fail.

### Problems that we encounter

- [Maven build failed for project with SWT dependencies](https://www.eclipse.org/forums/index.php/t/1096837/): since 4.10 Eclipse will not generate 32-bits product, so any class with a dependency to `Eclipse platform bundle` (like wollok.ui which has a dependency with SWT classes) will cause Maven build to fail. Solution was to remove 32-bits products.
- [Maven build failed in Travis - Linux using GTK headless with SWT](https://developer.ibm.com/answers/questions/163273/orgeclipseswtswterror-no-more-handles-gtk-init-che/), added [Travis config](https://docs.travis-ci.com/user/gui-and-headless-browsers/#using-xvfb-directly) setting the DISPLAY environment variable
- [New Eclipse product built locally crashed at startup](https://bugs.eclipse.org/bugs/show_bug.cgi?id=543428): this happened because `equinox.ds` bundle replaced with `felix.scr` new one. Had to modify wollok_product.product file.

### Some useful links to recreate a new environment (TODO: Migrate to a new page)

- [Xtext Continuous Integration](https://www.eclipse.org/Xtext/documentation/350_continuous_integration.html)
- [Xtext Release Notes](https://www.eclipse.org/Xtext/releasenotes.html)
- [Eclipse Bundles Migration Support](https://help.eclipse.org/2019-09/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fporting%2F4.12%2Ffaq.html) ([and previous one](https://help.eclipse.org/2019-09/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fporting%2F4.12%2Ffaq.html))

And also take a look at:

- [P2 FAQ](https://wiki.eclipse.org/Equinox/p2/FAQ)
- [Babel download page](https://www.eclipse.org/babel/downloads.php) & [Babel repository](https://download.eclipse.org/technology/babel/update-site/R0.17.0/2019-06/features/)
- [What's a Tycho Target Platform](https://wiki.eclipse.org/Tycho/Target_Platform)

## For Current Wollok Versions

### IDE

#### Wollok 1.9 (current stable build)

* Download Eclipse Neon for Java Developers should be fine. Do not install "Eclipse DSL Tools" , because it comes with 2.10 XText Version which we are not willing to use.

* Install XText Complete SDK 2.11 and XTend IDE 2.11 from update site. 
  To do so, go to "Help" -> "Install New Software" and add this URL:  http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/, be sure to uncheck _"Show only the latest versions of available software"_ to see them).

* Install xpect from update site (same as for xsemantics). Xpect 0.2.0 Version & JDT Unit Extension 0.1.0.
http://www.xpect-tests.org/updatesite/nightly/

You'll need to install some eclipse maven connectors (check below in "importing into the IDE")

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
MAVEN_OPTS="-Xmx2048m -Duser.language=en -Duser.country=US -Dnl=  -Dfile.encoding=UTF-8 -Darguments='-Dtycho.disableP2Mirrors=true' -Dtycho.disableP2Mirrors=true"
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

* Default locale is `en`, otherwise your build **will fail** if you are in a Spanish OS installation. That is because some XPECT tests need a locale validation message.
* We are telling maven not to use mirrors, because when using *archived* p2 repositories, [a NullPointerException is thrown during build](http://fourest.thomas.free.fr/dotclear-1.2.8/index.php?2016/11/09/22-p2-mirrors-error). 

## Pointing to wollok-language repo

Since 1.9.1 version, to add a reference to the [wollok-language](https://github.com/uqbar-project/wollok-language), link `.wlk` files and access to sanity tests, you must do this:

```bash
./wollokInstall.sh   # Linux
wollokInstall.bat    # Windows
```

This will create a subfolder `wollok-language` inside your wollok file system.

```bash
+ wollok
  + org.uqbar.project.wollok
  + org.uqbar.project.wollok.lib
    + link to lang.wlk
    + link to game.wlk
    + ... etc ...
  + wollok-language
    + src
    + test
      + sanity
        + (subfolders with a lot of .wtest files)
```

You don't have to do anything else, it'll work. If you want to make changes to sanity tests or .wlk core libraries, you'll have to push in the corresponding repository. Wollok Xtext will link .wlk files to reflect core library changes into Runtime Application and future releases.

## Run Maven Build

Then run perform a maven build to run all the tests and make sure it all runs fine:

``` bash
cd org.uqbar.project.wollok.releng/
mvn clean install
```

**You need to have an internet connection for the build, since maven tycho plugins required this :(**


# Importing the code into the IDE #

After you have built it with maven you can import all the projects into eclipse by using the **"Import existing Maven project"** option and selecting all the projects in the repository.

There will be a couple (3?) of pom files with errors similar to "Plugin Execution not covered...". That's because you need to install some extensions (connectors) to eclipse's maven plugin. Hit CTRL+1 or right-click and select "Discover m2e connectors". Then select it and install it. You need to do this for: 
* **Tycho**, 
* **buildhelper**, etc. 

Don't worry if errors appear, they will be corrected next step.

# Settings

## Configuring Eclipse ini file

- Close Eclipse
- Add following line to eclipse.ini of your Eclipse installation:

```ini
-vmargs
-Dosgi.requiredJavaVersion=1.8
-XX:+UseG1GC
-XX:+UseStringDeduplication
-Dosgi.requiredJavaVersion=1.8
-Xms1024m
-Xmx1768m
-Declipse.p2.max.threads=10
```

Configuration `-Declipse.p2.mirrors=false` is no longer required.

- Open Eclipse again

## Eclipse settings

### JRE language

If you are in a spanish OS installation, in Eclipse, you could alternatively set the VM arguments. To this aim, go to `Preferences -> Java -> Installed JRE`, then  select the JRE in which the tests are to be run, "Edit" and in the pop-up window, fill the "Default VM Arguments" field.
 
``` bash
-Duser.language=en -Duser.country=US -Dnl=
```

### Default encoding to UTF-8

If you are in a Windows installation, please go to Window > Preferences > Find "encoding" and set all configs to UTF-8.

### Target Platform 

Window > Preferences > Find "target" and set "Target Platform" to definition in org.uqbar.project.wollok.targetplatform

If there are errors in this target platform definition, you should Edit it, and then Reload it (you must have Internet connection).

## Warning configuration

![wollokDevDiscouragedAccess](https://user-images.githubusercontent.com/4549002/59196158-4b6dfa80-8b64-11e9-8dd4-146ab2d0a135.png)

Open `Window > Preferences` menu, search for "Discouraged" and set `Discouraged reference` to `Ignore` (third option from `Deprecated and Restricted API`, in Eclipse 2019-xx you have a search input)

Also set to ignore `Unexported package` to avoid confusing warnings:

![WollokPluginConfiguration](https://user-images.githubusercontent.com/4549002/69489837-6f48a280-0e5d-11ea-8914-037a78baf322.png)

# Running tests

Run all JUNIt tests from eclipse by right-clicking the "org.uqbar.project.wollok.test" project.

If your machine is in a different locale/language than english, then some tests will fail, since they expect english messages.
To fix that configure the Run Configuration for the test adding the following JVM arguments

```bash
-Duser.language=en -Duser.country=US -Dnl=
```

# Running an embedded Wollok environment

If you want to test Wollok environment from a User point of view, go to org.uqbar.project.wollok.ui, open plugin.xml file and in Overview Tab (first of all) > Launch an Eclipse application (or Launch an Eclipse application in Debug mode). This opens a new environment in User mode.
