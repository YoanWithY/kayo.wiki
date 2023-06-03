The mesh graph describes how the vertices of the mesh form the mesh.

# Meta Mesh Graph
The meta mesh graph describes how the concepts of the mesh are related to one another. The meta mesh graph in UML-style for Kayo is:

![Meta Mesh Graph](https://github.com/YoanWithY/kayo/blob/main/wiki/MetaMeshGraph.svg)

which reads:
* a `Face` is parent of at least 3 `Vertex`s and indirect parent of these `Vertex`'s `SharedVertex`
* a `Vertex` is child of at most 1 `Face`
* a `Vertex` is a compositional part of exactly 1 `SharedVertex`
* a `SharedEdge` is parent of exactly 2 `SharedVertex`
* a `SharedVertex` is child of any number of `SharedEdge`s
* a `SharedVertex` contains any number of `Vertex`s

The structure is designed to store only thew information explicitly. This data structure is rather simple and a lot of information is stored implicitly. For example a geometrical face is defined by a tuple of points. Note that it is a tuple and not a set. Thus, the order is relevant. Another example are the faces that a shared edge touches. This information is not stored explicitly but rather can be queried by analyzing the connected shared vertices.
# Building Intuition with Examples
While the concept of points, edges and faces seams simple and intuitive there are some properties that are not that obvious. Let us focus on the simple cases though as understanding them will reveal why the meta scene graph is the way it is.
## Vertices
Let's say you want to store single vertices. The structure is straight forward.

![Vertices Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphVerticesGeometry.svg) yields 
![Vertices Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphVerticesGraph.svg)

Nothing special here.

## Edges
Let's create two edges. Now the graph gets some shape:

![Edge Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphEdgesGeometry.svg) yields 
![Edge Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphEdgesGraph.svg)

Now let's test against the requirements of the model:
- [x] a `SharedEdge` is parent of exactly 2 `SharedVertex`
- [x] a `SharedVertex` is child of any number of `SharedEdge`s

## Faces
Let's create a Face. The graph now starts to get a little more complicated:

![Face Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphFaceGeometry.svg) yields 
![Face Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphFaceGraph.svg)

- [x] a `Face` is parent of at least 3 `Vertex`s and indirect parent of these `Vertex`'s `SharedVertex`
- [x] a `Vertex` is child of at most 1 `Face`
- [x] a `Vertex` is a compositional part of exactly 1 `SharedVertex`
- [x] a `SharedEdge` is parent of exactly 2 `SharedVertex`
- [x] a `SharedVertex` is child of any number of `SharedEdge`s
- [x] a `SharedVertex` contains any number of `Vertex`s

Now the benefit of `SharedVertex` is apparent. $V_1$ and $V_2$ are connected to two `Vertex`s. Changing one will adjust both underling vertices. 

## Shared Vertex & Shared Edge
Let's focus on the interaction layer first. The concept of what I call a ***shared vertex*** is one of the intuitively counterintuitive concepts. Consider the following graphic:

![Mesh Geometry](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphSharedGeometry.svg)

Structurally these are 2 triangles each defined by 3 vertices. 6 Vertices in total. But one intuitively understands this structure as build by 4 vertices. This is because two vertices share the same position attribute value. As $V_1$ is moved we would expect both triangles to adapt. The position attribute is somewhat special as it is what will eventually build the geometry, which kind of is the point of all the effort. The graph of the structure would look like this:

![Mesh Graph](https://github.com/YoanWithY/kayo/blob/main/wiki/MeshGraphSharedGraph.svg)

As you can see it is not as trivial as it first seams. Finding a data structure that is both easily navigable for algorithms and humans that is also space efficient and GPU vertex data layout friendly is anything but trivial.

# Polygon Triangulation
Triangulation (in CG) is the process of finding a representation for a shape entirely made of triangles. This step is necessary because GPUs can only (effectively) render triangles. By looking at the definition of a face in the mesh, one can tell that a polygon is defined as a tuple of vertices. Unlike common mathematical definitions, this one does not demand the vertices to lie in one plane. This is a problem as there is no uniquely defined surface anymore. Depending on the type of polygon, the triangulation process may be more or less complicated. The following properties of polygons make the process more complicated.
| [concavity](https://en.wikipedia.org/wiki/Concave_polygon) | [self-intersection](https://en.wikipedia.org/wiki/Crossed_polygon) | [skew](https://en.wikipedia.org/wiki/Skew_polygon) |
| --- | --- | --- |
|![concave polygon](https://github.com/YoanWithY/kayo/blob/main/wiki/graphics/svg/concave_polygon.svg)|![coressed_polygon](https://github.com/YoanWithY/kayo/blob/main/wiki/graphics/svg/crossed_polygon.svg)|![skew_polygon](https://github.com/YoanWithY/kayo/blob/main/wiki/graphics/svg/skew_polygon.svg)
