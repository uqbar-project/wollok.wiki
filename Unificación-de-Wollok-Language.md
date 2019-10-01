## Object

el constructor de wollok-ts llama al initialize(). Deberíamos hacer en principio eso... en lugar de mágicamente llamar al initialize

### Introspección
- `instanceVariableFor()`
- `instanceVariables()`
- `resolve()`

### Action Items
- issue asociado: https://github.com/uqbar-project/wollok/issues/378
- **propuesta**: crear una clase ObjectMirror que reciba un objeto y al que le pueda invocar esos tres mensajes. Eliminarlos de la implementación de `lang.wlk`

### Diagrama dinámico
- `shortDescription()`       ==> ver si podemos evitarlo en el diagrama dinámico

- `toString()`                => simplificarlo?
- `toSmartString()`           => volarlo?
- `simplifiedToSmartString()` => volarlo?
- `internalToSmartString()`   => volarlo?

issue asociado: https://github.com/uqbar-project/wollok/issues/1822
**propuesta**: sacar los atributos, abrir un issue para mejorar el assertion error en los tests (para que no aparezca "expected pepita but found pepita")

- `generateDoesNotUnderstandMessage`: falta en wollok-ts, es para mostrar un mensaje de error piola (no está este método pero hay otros con diferentes parámetros). 
- `checkNotNull`: falta en wollok-ts (muestra un mensaje piola cuando un parámetro es nulo, NicoS no se qué tiene en mente). 

___

## Pair

- representación vieja en ambas versiones
- equals falta en wollok-ts.

=============================================================================

## object `void`

- no está implementado en wollok-ts

=============================================================================

## COLLECTION

- `initialize` no está implementado en wollok-ts
- `maxIfEmpty` => cómo funciona? si no hace el apply
- method `toStringPrefix()`  => está en wollok-ts, desapareció en wollok-xtext
- method `toStringSuffix()`  => está en wollok-ts, desapareció en wollok-xtext
- `asSet` es un método abstracto en wollok-ts, tiene una implementación en wollok-xtext
- `copyWithout` => falta en wollok-ts
- `copyWith` => falta en wollok-ts
- `add, fold, remove, size` son nativos en wollok-ts y por defecto tiran error en wollok-xtext
- `clear` es nativo en wollok-ts y abstracto en wollok xtext
- `join(separator)` y `join()` son abstractos en wollok xtext y no existen en wollok-ts
=============================================================================

## SET

- `constructor(elements...)` existe en wollok-ts, no existe en wollok xtext (eliminado por los constructores). Sería bueno volarlo.
- `toString` implementado en wollok-xtext, no existe en wollok-ts
- `toStringPrefix, toStringSuffix` existe en wollok-xtext, no existen en wollok-ts
- `asSet` en wollok-ts devuelve `self`, en wollok-xtext hereda de wollok-xtext y genera un nuevo set
- `anyOne` es nativo en wollok-xtext y tiene implementación en Wollok en wollok-ts (`self.asList().anyOne()`), esto se hizo por cuestiones de performance, al convertir a lista tarda mucho con colecciones grandes
- `fold, filter, max, findOrElse, remove, size, clear, contains, equals` en wollok-ts se hereda de Collection, en wollok-xtext es nativo por cuestiones de performance
- `add, join, join(separator), ==` en wollok-ts está implementado en wollok (delega en equals), en wollok-xtext es nativo por cuestiones de performance

=============================================================================

## LIST

- `constructor(elements...)` existe en wollok-ts, no existe en wollok xtext (eliminado por los constructores). Sería bueno volarlo.
- `toStringPrefix` y `toStringSuffix` existen en wollok-ts pero fueron eliminados en wollok-xtext
- `toString()` considera elementos muy largos por performance en wollok-xtext
- `asSet()` está implementado en Wollok en wollok-ts, en wollok-xtext hereda a Collection
- `sublist` con un solo parámetro no existe en wollok-xtext, sí en wollok-ts. Se agregó con la mejora de preguntar si la lista está vacía.
- `sortBy` tiene una implementación en Wollok para wollok-ts, en wollok-xtext es nativa por cuestiones de performance
- `join` y `join(separator)` están implementados en wollok-ts, en wollok-xtext son nativos por cuestiones de performance
- `reverse` no existe en wollok-ts, implementación local
- `add, filter, contains, max, fold, findOrElse, remove, size, clear, withoutDuplicates` son métodos nativos en wollok-xtext, por cuestiones de performance. wollok-ts tiene implementado por herencia
- `==`, `equals` existen en wollok-xtext como métodos nativos, no están en el Set de wollok-ts (se heredan de Collection)

=============================================================================

## DICTIONARY

- La implementación en wollok-ts usa un atributo `entries` local a Wollok. Quizás deberíamos migrar a esa versión.

=============================================================================

## NUMBER

- `simplifiedToSmartString`, `internalToSmartString` molesta otra vez con definiciones en wollok-xtext, en wollok-ts no existen
- `coerceToInteger`, `coerceToPositiveInteger` son polémicos. Habría que ver si los podemos volar de wollok-xtext, no existen en wollok-ts (fuerzan que un número sea positivo o entero, y si no tiran error, son para el get de list, por ejemplo)
- 
