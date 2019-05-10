# WDK #

The Wollok Development Kit is the core of wollok language. It has the interpreter (runtime) as well as a couple of executable tools. It doesn't have the UI plugins required by Eclipse like the editor.

It is located in `org.uqbar.project.wollok.launch/wdk/bin` folder.

# Executables #

The WDK has a folder with a couple of executables.
```
/bin
  |-- wast.sh
  |-- wchecker.sh
  |-- winterpreter.sh
  `-- wrepl.sh
```

This are all java applications so, it should be a way to execute them in windows. We just don't have right now the 'bat' files, but you can contribute that if you like :) Should be easy to create

* **wast.sh**: given an input program (filepath) it prints json that represents the Abstract Syntax Tree of that file.
* **wchecker.sh**: given an input file it performs all the static checks and reports the errors.
* **winterpreter.sh**: is the main executable. Given an input file it will execute it. It has some options for debugging a program.
* **wrepl.sh**: the REPL (interactive console)

## Examples

Having a file named `pepita.wlk`, you can open an interactive console REPL in the command line by running:

```bash
./wrepl.sh pepita.wlk
```

You can also run a test file:

```bash
./winterpreter.sh pepita.wtest
```

If no errors are found, you will see nothing. Otherwise, you'll get the stack trace of the failing tests.
