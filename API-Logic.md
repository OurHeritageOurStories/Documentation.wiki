# Logic of the API

## Set notation

The API logic will be described in Set notation due to its theoretical basis and compactness.

For our purposes, a set is a collection of distinct objects. Sets will be named using capital letters, $A$, $B$ etc.

Subscripts may also be used to distinguish specific subsets, $A_{1}$

The Union of two sets is a set containing all of the objects which are contained in either, or both, of the two sets. The $\cup$ symbol is used to signify a union, $A \cup B$

The Intersection of two sets is a set containing all of the objects which are contained in both sets. The $\cap$ symbol is used to signify and intersection, $A \cap B$

Two important results from Set theory are that:

$A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$

$A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$

If all of the members of a set, $A$, are also members of another set, $B$, we say $A$ is a subset of $B$ and use the notation $A \subseteq B$

# API notation

Specific to this API we will work with the following sets:

| Set | Description |
| --- | ----------- |
| $A$ | The set of all archives |
| $C$ | The set of all collections |
| $D$ | The set of all documents |
| $E$ | The set of all entities (actors, locations, events, objects) |

There is an explicit hierarchical structure in the first three entries. Archives contain collections which contain documents.

Since each of the four sets $A, C, D, E$ are collections of different types of objects we will introduce some shorthand to keep the notation clean.

For two sets $A_{1}, D$, $A_{1} \cap D$ is shorthand for $D \subseteq A_{1}$; i.e. the set of Documents contained in the Archives in the set $A_{1}$
