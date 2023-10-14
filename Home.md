# Welcome to IronyWiki

Irony is an implementation of the [[Finite Element Method]] using the rust programming language made to solve [[mechanics of materials]] problems.

## How does it work ?

[[Finite Element Method]] is a way to solve partial differential equations.

To do so, we reduce the system in smaller pre-solved systems called finite elements. Such elements are called finite because the solution is evaluated on a finite amount of [[integration points]] and extrapolated to the whole element.

## What elements are already implemented ?

So far, the following elements have been implemented :

* [[Trusses]] : Unidimensionnal Tensile/Compressive element.