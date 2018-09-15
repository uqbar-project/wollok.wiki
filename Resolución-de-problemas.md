Read this in [[English|Troubleshooting]]

# Wollok se cuelga mientras está _buildeando_.
A veces puede pasar que Wollok se traba mientras _buildea_ y ese proceso no termina nunca. 
Cuando eso pasa solemos ver mensajes parecidos a este:

![Wollok hangs up while building](https://user-images.githubusercontent.com/4633913/45590523-6599e580-b910-11e8-9470-eb790a7c4121.png)

Este problema no es fácil de reproducir y por eso ha pasado un tiempo sin que podamos encontrar la solución definitiva.

Mientras encontramos esa solución, lo que se puede hacer para salir del paso es simplemente *reiniciar Wollok* cuando ocurre.

Sin embargo, en algunos casos eso puede no ser suficiente. En esos casos lo que se puede hacer es:
* Cerrar el Wollok IDE.
* Borrar la _metadata_ de tu espacio de trabajo. Esto es, un directorio llamado`.metadata`, normalmente etsá ubicado en el directorio `workspace` en donde instalaste Wollok.
* Re-open Wollok and re-import all your previous projects using "Import" => "Existing projects"