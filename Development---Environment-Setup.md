# Preparing the development environment #

 * Download [Eclipse Luna version](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr2) (you MUST use LUNA and not a newer version!) 
 * Download [eclipse's XText distribution v2.7.3](http://www.eclipse.org/downloads/download.php?file=/modeling/tmf/xtext/downloads/drops/2.7.3/R201411190455/tmf-xtext-Update-2.7.3.zip)
   * Install it as an archived repository - Help -> Install New Software -> Add (work with) -> Archive
 * Install **xsemantics** plugin from update site (current and probed version **1.7.2**)
```
http://master.dl.sourceforge.net/project/xsemantics/updates/releases/1.7
```
 * Install **xpect** from update site (current and probed version **0.1.0**)
```
http://www.xpect-tests.org/updatesite/nightly/
```
 * In the resulting Eclipse, import all the projects below https://github.com/uqbar-project/wollok
 * Run GenerateWollokDsl.mwe2
 * Install Tycho from  Marketplace
 * Install `buildhelper` from Marketplace

# Working with the code #

* Clone the repository
```bash 
# using ssh
git clone git@github.com:uqbar-project/wollok.git
# or https
git clone https://github.com/uqbar-project/wollok.git
```
* Switch to "dev" branch, which is our main development branch. We don't directly modify the "master" branch

```bash
git co dev
```

Then run perform a maven build to run all the tests and make sure it all runs fine

```bash
cd org.uqbar.project.wollok.releng/
mvn clean install
```
**You need to have an internet connection for the build, since maven tycho plugins required this :(**

# Importing the code into the IDE #

After you have built it with maven you can import all the projects into eclipse by using the **"Import existing maven project"** option and selecting all the projects in the repository.

