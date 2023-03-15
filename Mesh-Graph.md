The mesh graph describes how the vertices of the mesh form the mesh.

# Meta Mesh Graph
The meta mesh graph describes how the concepts of the mesh are related to one another. The meta mesh graph in UML-style for Kayo is:

![Meta Mesh Graph](https://github.com/YoanWithY/kayo/blob/main/wiki/MetaMeshGraph.svg)

which reads:
* a Face contains at least 3 SharedEdges
* a SharedEdge is associated with an number of Faces
* a SharedEdge contains exactly 2 SharedVertxs
* a SharedVertex is associated with any number of SharedEdges
* a SharedVertex contains any number Vertexs
* a Vertex can only exist as a child of exectly one SharedVertex