# Type variables and schemas

[TypeVariable](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.typeSystem/src/org/uqbar/project/wollok/typesystem/constraints/variables/TypeVariable.xtend)s associate any expression in a program with a type (or more precisely, a [TypeInfo](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.typeSystem/src/org/uqbar/project/wollok/typesystem/constraints/variables/TypeInfo.xtend)).

Some parts of the program do not have the same type each time they are used, for example the method `filter` in collections can be of type `Set<Number>` in one usage and `Set<String>` another time. 
Therefore, these kind of expressions can not have a unique type variable: each collection has its own type variable for its elements. A type annotation of this type produces a [TypeVariableSchema](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.typeSystem/src/org/uqbar/project/wollok/typesystem/constraints/variables/TypeVariableSchema.xtend), that is used as a factory of type variables, that will be created when they are used, according to necessity and depending on the type of variable (more on the possible options later).

TypeVariables and TypeVariableSchemas are used polimorphically in some places, through the **ITypeVariable** interface. 

Cuando un schema se usa, se crea una TypeVariable, a este proceso se lo llama instanciar.

# More on schemas
Los schemas pueden ser simples o compuestos. Los esquemas simples referencian a un único type parameter, es decir, la E en List<E>. Al instanciarse producirá una TypeVariable simple.

Un esquema compuesto es el que al instanciarse produce un tipo genérico, es decir, que incluye type parameters, por ejemplo List<A> o { A => B }.