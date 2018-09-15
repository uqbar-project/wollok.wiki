Read this in [[Español|Resolución de problemas]]

# Wollok hung up while building
Sometimes Wollok can hang up while building. You can see messages like this:

![Wollok hangs up while building](https://user-images.githubusercontent.com/4633913/45590523-6599e580-b910-11e8-9470-eb790a7c4121.png)

This has been a hard to reproduce bug, and therefore we're having a hard time fixing it. 
While we find a final solution for this problem, is you see this, most of the time you can work around it just *restarting Wollok*.

Still, there have been reported cases in which this has not been enough. In those cases, you will have to:
* Close wollok
* Look for your workspace metadata directory and delete it. It is a directory named `.metadata`, frequently placed inside the `workspace` directory in your Wollok instalation.
* Re-open Wollok and re-import all your previous projects using "Import" => "Existing projects"