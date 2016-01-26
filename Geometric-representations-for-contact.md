Moby supports the following geometric representations for contact between rigid bodies:

* Plane (halfspace, `PlanePrimitive`)
* Sphere (`SpherePrimitive`)
* Box (`BoxPrimitive`)
* Cone (`ConePrimitive`)
* Cylinder (`CylinderPrimitive`)
* Torus (`TorusPrimitive`)
* Heightmap (`HeightmapPrimitive`)
* Convex polyhedron (`PolyhedralPrimitive`)

### Data sharing

To save memory, Moby allows multiple rigid bodies to use the same geometric shape. Because the pose of a primitive in space can be defined with respect to multiple `CollisionGeometry` objects, _each primitive stores a separate pose relative to each `CollisionGeometry` it is associated with_.