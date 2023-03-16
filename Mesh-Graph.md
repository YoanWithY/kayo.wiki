The mesh graph describes how the vertices of the mesh form the mesh.

# Meta Mesh Graph
The meta mesh graph describes how the concepts of the mesh are related to one another. The meta mesh graph in UML-style for Kayo is:

![Meta Mesh Graph](https://github.com/YoanWithY/kayo/blob/main/wiki/MetaMeshGraph.svg)

which reads:
* a `Face` is parent of at least 3 `Edge`s and indirect parent of these `Edge`s `SharedEdge`
* an `Edge` is child of at most 1 `Face`
* an `Edge` is a compositional part of exactly 1 `SharedEdge`
* an `Edge` is parent of exactly 2 `Vertex`s
* a `Vertex` is child of at most 2 `Edge`s
* a `Vertex` is a compositional part of exactly 1 `SharedVertex`
* a `SharedEdge` contains any number `Edge`s
* a `SharedEdge` is parent of exactly 2 `SharedVertex`
* a `SharedVertex` is child of any number of `SharedEdge`s
* a `SharedVertex` contains any number of `Vertex`s

Also: For each `SharedEdge` $E_0$ associated with a `Face` there must exist two other `SharedEdges` $E_1,E_2$ such that one is associated with one same `SharedVertx` as $E_0$ and the other is associated with the other `SharedVertex` from $E_0$. Or more formaly:
* $\text{FE} \subseteq \text{Face} \times \text{SharedEdge}$
* $\text{EV} \subseteq \text{SharedEdge} \times \text{SharedVertex}$
$$\forall F \in \text{Face} : \forall (F, E_0) \in \text{FE}: \exists! (F,E_1),(F,E_2) \in \text{FE}: E_0\ \text{EV}\ V_0 \land E_1\ \text{EV}\ V_0 \land E_0\ \text{EV}\ V_1 \land E_2\ \text{EV}\ V_1$$
* with $E_0 \neq E_1$ and $E_0 \neq E_2$ and $E_1 \neq E_2$ and $V_0 \neq V_1$

# Building Intuition with Examples
While the concept of points, edges and faces seams simple and intuitive there are some properties that are not that obvious. Let us focus on the simple cases though as understanding them will reveal why the meta scene graph is the way it is.
## Vertices
Let's say you want to store single vertices. The structure is straight forward.

![Vertices Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphVerticesGeometry.svg) yields 
![Vertices Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphVerticesGraph.svg)

A "V" represents a `SharedVertex` and a "v" a `Vertex`. Now let's test against the requirements of the model:
- [x] a `Vertex` is child of at most 2 `Edge`s
- [x] a `Vertex` is a compositional part of exactly 1 `SharedVertex`
- [x] a `SharedVertex` is child of any number of `SharedEdge`s
- [x] a `SharedVertex` contains any number of `Vertex`s

Having the extra `SharedVertex` wrapper on top seams redundant at the moment. As soon as multiple faces come into play it will make sense why having them is beneficial.

## Edges
Let's create two edges. Now the graph is more complicated:

![Edge Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphEdgesGeometry.svg) yields 
![Edge Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphEdgesGraph.svg)

An "E" represents a `SharedEdge` and an "e" an `Edge`. Now let's test against the requirements of the model:
- [x] a `SharedEdge` contains any number `Edge`s
- [x] a `SharedEdge` is parent of exactly 2 `SharedVertex`
- [x] a `Vertex` is child of at most 2 `Edge`s
- [x] a `Vertex` is a compositional part of exactly 1 `SharedVertex`
- [x] a `SharedVertex` is child of any number of `SharedEdge`s
- [x] a `SharedVertex` contains any number of `Vertex`s

## Faces
Let's create a Face. The graph gets even more complicated:

![Face Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphFaceGeometry.svg) yields 
![Face Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphFaceGraph.svg)

- [x] a `Face` is parent of at least 3 `Edge`s and indirect parent of these `Edge`s `SharedEdge`
- [x] an `Edge` is child of at most 1 `Face`
- [x] an `Edge` is a compositional part of exactly 1 `SharedEdge`
- [x] an `Edge` is parent of exactly 2 `Vertex`s
- [x] a `Vertex` is child of at most 2 `Edge`s
- [x] a `Vertex` is a compositional part of exactly 1 `SharedVertex`
- [x] a `SharedEdge` contains any number `Edge`s
- [x] a `SharedEdge` is parent of exactly 2 `SharedVertex`
- [x] a `SharedVertex` is child of any number of `SharedEdge`s
- [x] a `SharedVertex` contains any number of `Vertex`s

Now the benefit of `SharedVertex` is apparent. $V_1$ and $V_2$ are connected to two `Vertex`s. Changing one will adjust both underling vertices. The concept expands to edges as well. 

## Shared Vertex & Shared Edge
Let's focus on the interaction layer first. The concept of what I call a ***shared vertex*** is one of the intuitively counterintuitive concepts. Consider the following graphic:

![Mesh Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphSharedGeometry.svg)

Structurally these are 2 triangles each defined by 3 vertices. 6 Vertices in total. But one intuitively understands this structure as build by 4 vertices. This is because two vertices share the same position attribute value. As $V_1$ is moved we would expect both triangles to adapt. The position attribute is somewhat special as it is what will eventually build the geometry, which kind of is the point of all the effort. The graph of the structure would look like this (interaction layer):

![Mesh Graph](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphSharedGraphOrdered.svg) or
![Mesh Graph](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphSharedGraphSorted.svg)

The fully featured version would look like:

![Mesh Graph](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphSharedGraphFull.svg)

As you can see it is not as trivial as it first seams. Finding a data structure that is both easily navigable for algorithms and humans that is also space efficient and GPU vertex data layout friendly is anything but trivial.