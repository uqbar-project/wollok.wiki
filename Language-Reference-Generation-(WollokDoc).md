
Based on wollokdoc comments near every class, wko, mixin, constructor and method definitions, we can generate our "Complete Language Reference Guide".

# How to generate html files

Using the Development Environment, you have to launch WollokDocParser in package `org.uqbar.project.wollok.wollokDoc`, in `org.uqbar.project.wollok.launch` project.

![image](https://user-images.githubusercontent.com/4549002/33188821-cda49cc0-d07b-11e7-9dd0-20271967ba74.png)

You must set two configurations:

- **input folder**: generally pointing to `org.uqbar.project.wollok.lib` project, `src/wollok` folder. This configuration has no preffix, you just set it.
- **output folder**: ideally you should clone [wollok site](https://github.com/uqbar-project/wollok-site), get a local copy and point to that folder. In my case I'm using "home/fernando/workspace/wollok-doc/wollok-site/wollokDoc". If your wollok-site folder is in `"~/wollok-site"`, you must configure your output directory to `"~/wollok-site/wollokDoc"`. This configuration must be set using *-folder* preffix.

![image](https://user-images.githubusercontent.com/4549002/33188939-e8bd08ac-d07c-11e7-9c3c-058bf8ceaeb1.png)

When you launch generation, the output folder should have this structure:

```
+  {root wollok-site folder}
 + wollokDoc <== {this must be your root output folder}
   +- index.html 
   +- lang.html
   +- vm.html
   +- lib.html
   +- etc.
 + js subfolder
```

You **must not** delete js subfolders, otherwise navigation will be broken.

Then, you can start jekyll server and test it:

```bash
$ cd {root wollok site}  # do not use wollokDoc folder, but root instead
$ jekyll s -i
```

# How it is implemented

![wollokdocgenerator](https://user-images.githubusercontent.com/4549002/33192450-732d69f4-d0a1-11e7-9f4e-e0ef43e904e0.png)


