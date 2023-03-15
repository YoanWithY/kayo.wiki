The mesh graph describes how the vertices of the mesh form the mesh.

# Meta Mesh Graph
The meta mesh graph describes how the concepts of the mesh are related to one another. The meta mesh graph in UML-style for Kayo is:

![Meta Mesh Graph](https://github.com/YoanWithY/kayo/blob/main/wiki/MetaMeshGraph.svg)

which reads:
* a `Face` contains at least 3 `SharedEdge`s
* a `SharedEdge` is associated with an number of `Face`s
* a `SharedEdge` contains exactly 2 `SharedVertx`s
* a `SharedVertex` is associated with any number of `SharedEdge`s
* a `SharedVertex` contains any number ´Vertexs´
* a `Vertex` can only exist as a child of exactly one `SharedVertex`

Also: For each `SharedEdge` $E_0$ associated with a `Face` there must exist two other `SharedEdges` $E_1,E_2$ such that one is associated with one same `SharedVertx` as $E_0$ and the other is associated with the other `SharedVertex` from $E_0$. Or more formaly:
* $\text{FE} \subseteq \text{Face} \times \text{SharedEdge}$
* $\text{EV} \subseteq \text{SharedEdge} \times \text{SharedVertex}$
$$\forall F \in \text{Face} : \forall (F, E_0) \in \text{FE}: \exists! (F,E_1),(F,E_2) \in \text{FE}: E_0\ \text{EV}\ V_0 \land E_1\ \text{EV}\ V_0 \land E_0\ \text{EV}\ V_1 \land E_2\ \text{EV}\ V_1$$
* with $E_0 \neq E_1$ and $E_0 \neq E_2$ and $E_1 \neq E_2$ and $V_0 \neq V_1$