# WDK #

The Wollok Development Kit is the core of wollok language. It has the interpreter (runtime) as well as a couple of executable tools.
What it doesn't have it the UI, meaning all the eclipse plugins like the editor.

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

* **wast**: given an input program (filepath) it prints json that represents the Abstract Syntax Tree of that file.
* **wcheker**: given an input file it performs all the static checks and reports the errors.
* **winterpreter**: is the main executable. Given an input file it will execute it. It has some options for debugging a program.
* **wrepl.sh**: the REPL (interactive console)