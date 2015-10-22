# Preparing the development environment #

 * Download [Eclipse Luna version](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr2) (you MUST use LUNA and not a newer version!) 
 * Download [eclipse's XText distribution v2.7.3](http://www.eclipse.org/downloads/download.php?file=/modeling/tmf/xtext/downloads/drops/2.7.3/R201411190455/tmf-xtext-Update-2.7.3.zip)
   * Install it as an archived repository - Help -> Install New Software -> Add (work with) -> Archive
 * Install xsemantics plugin from update site:
```
http://master.dl.sourceforge.net/project/xsemantics/updates/releases/1.7
```
 * Install debugvisualization plugin from update site:
```
http://eclipse.cubussapiens.hu
```
 * Install xpect from update site:
```
http://www.xpect-tests.org/updatesite/nightly/
```
 * In the resulting Eclipse, import all the projects below https://github.com/uqbar-project/wollok
 * Run GenerateWollokDsl.mwe2
 * Install Tycho from  Marketplace
 * Install `buildhelper` from Marketplace