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
|![concave polygon](https://github.com/YoanWithY/kayo/blob/main/wiki/graphics/svg/concave_polygon.svg)|![coressed_polygon](https://github.com/YoanWithY/kayo/blob/main/wiki/graphics/svg/crossed_polygon.svg)|![skew_polygon](https://github.com/YoanWithY/kayo/blob/main/wiki/graphics/svg/skew_polygon.svg)|

Note that there are more edge cases like a polygon with an area of zero or a polygon that has some vertices at the same location. Polygons with an area of zero are called [degenerate polygons](https://en.wikipedia.org/wiki/Degeneracy_(mathematics)#In_geometry). For this case I define the following behavior:

If a triangle has an area of 0, 3 NAN-Valued-Vertices will be stored instead of the triangle that would have been generated.

## Triangulating Crossed 2D Polygons
While there are some sophisticated methods to generate a shape from crossed polygons in 2D, there is not really a way to triangulate such a polygon without major drawbacks. From now on all considerations will assume non crossed polygons. With other words: we will develop the algorithms as if we knew to have non crossed polygons and only make adjustments if absolutely necessary. In short: we don't care about making crossed polygons look good.

Note: in 3D a crossed polygon is a weird edge case. A set of vertices must lie in one plane and than be ordered in such a way that the edges intersect. While this is unlikely, it is not difficult to construct such a situation.

## Triangulating Concave 2D Polygons
The issue with concave polygons is, that not every consecutive 3-tuple of vertices is a valid triangle of the polygon. Gladly, for [simple polygons](https://en.wikipedia.org/wiki/Simple_polygon) with known winding it is not difficult to determine which triangles are valid and which not. Every convex vertex and its left and right vertex form a triangle. This triangle is an [ear](https://en.wikipedia.org/wiki/Vertex_(geometry)#Ears) if no other vertex lies inside this triangle. Every ear is a valid triangle of the triangulation. The [Two Ears theorem](https://en.wikipedia.org/wiki/Two_ears_theorem) guaranties that each simple polygon with more than 3 vertices has at least two ears. Consider the following graphics:

![ear_and_mouth](https://github.com/YoanWithY/kayo/blob/main/wiki/graphics/svg/ear_and_mouth_polygon.svg)

Try finding an ear that does not hold to the requirements and you will start to build an intuition for why that is the case. I did not try to mathematically proof that, so feel free to find a counterexample.

Note: with crossed polygons allowed, most of this considerations do not hold:

![selfintersecting_polygon](https://github.com/YoanWithY/kayo/blob/main/wiki/graphics/svg/selfintersecting_polygon.svg)
## Triangulating skew polygon
Now this may actually be the hardest part. The issue is that skew polygons create a volume with multiple possible "valid" triangulations that are not equivalent. The goal is to find an algorithm that produces results that feel intuitive by human standards. My idea is to first simplify the problem by finding a 2D, possibly not self intersecting, representation of the arbitrary skew polygon and running the triangulation on that. Given a polygon P and a tuple of points as doubly linked list, this is some pseudo typescript showing the algorithm.
```typescript
function triangulate(P: Polygon) {
    P.emitDegenerate(); // emits all triangles that have no area

    // -> At this point the polygon has no degenerate triangles any more.

    if (P.size < 3)		// If the number of vertices in the polygon is smaller than 3, we are done.
        return;

    if (P.size == 3) {		// If the number of vertices in the polygon is equal to 3, the triangulation is clear.
        P.emitTriangle();	// Emits the current triangle.
        return;
    }

    // -> At this point the polygon has more than 3 vertices but no degenerate triangles.

    if (
	P.normal.length == 0	/* If normal is 0 some weird symetric edge case occured.
				We do not even bother trying to solve that systematically. */
        || P.isConvex()
				/* If the winding of all vertices against the estimated normal is counter clockwise,
 				we triangulate it as if it was a simple convex polygon. */
    ) {
        P.emitSequentially();	// Emit all triangles as a fan. O(n) case.
        return;
    }

    // -> At this point the polygon has more than 3 vertices, is concave at some point but has no degenerate triangles.

    const projectedPolygon = P.projection();	// project the polygon on the plane of the estimated normal

    while (true) {
        if (projectedPolygon.current.isEar()) {
            P.current = projectedPolygon.current.vertex;
            P.emitTriangle();
            break;
        }

        projectedPolygon.next();
    }

    triangulate(P);
}
```