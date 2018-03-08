Welcome to the Constrained-based Wollok Type System. 

# What is a Type System?

> A Type System is a method for reasoning about programs, classifying expressions according to the kinds of values they compute

> -- <cite>Benjamin Pierce, Types and Programming Languages, MIT Press</cite>


# Main purpose

A type system has several objectives:

* It can determine whether a program has errors or not (related to __language safety__)
* It helps to find concepts and abstractions (specially for large systems)
* They provide important information for documentation tools such as Static Diagram, Outline view, etc. ...
* ...and in Wollok language, which has no explicit type definition, **type system is a key tool for type inference**.

# General Overview

Main process begins in ConstraintBasedTypeSystem class.
