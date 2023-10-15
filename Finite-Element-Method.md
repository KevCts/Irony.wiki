Finite Element Method is a method used to solve partial differential equations.

The system we study is reduced to several smaller systems called finite elements. Such elements are called finite because the solution is evaluated on a finite amount of [[integration points]] and extrapolated to the whole element.

# How do we use it for mechanics of materials ?

The idea of Finite Element Method is to reduce the system to generalized springs : 

$$ K \times \overrightarrow{U} = \overrightarrow{F} $$

Where $\overrightarrow{F}$ is the vector gathering the loads applied on the system, $\overrightarrow{U}$ is the vector gathering the displacements and $K$ is the stiffness matrix of the system.

Since this equation is linear, the stiffness matrix of the system can be built using the stiffness matrixes of the finite elements constituting it.

There are several solutions to find the stiffness matrix of a finite element the way to find the stiffness matrix of a given finite element can be found on its page of the wiki.