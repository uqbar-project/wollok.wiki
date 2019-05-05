# Type variables and schemas

[TypeVariable](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.typeSystem/src/org/uqbar/project/wollok/typesystem/constraints/variables/TypeVariable.xtend)s associate any expression in a program with a type (or more precisely, a [TypeInfo](https://github.com/uqbar-project/wollok/blob/dev/org.uqbar.project.wollok.typeSystem/src/org/uqbar/project/wollok/typesystem/constraints/variables/TypeInfo.xtend)).

Some parts of the program do not have the same type each time they are used, for example the method `filter` in collections can be of type `Set<Number>` in one usage and `Set<String>` another time. 
Therefore, these kind of expressions can not have a unique type variable: each collection has its own type variable for its elements. A type annotation of this type produces a **TypeVariableSchema**, that is used as a factory of type variables, that will be created when they are used, according to necessity and depending on the type of variable (more on the possible options later).

TypeVariables and TypeVariableSchemas are used polimorphically in some places, through the **ITypeVariable** interface.

# More on schemas
