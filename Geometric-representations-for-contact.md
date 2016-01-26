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

To save memory, Moby allows multiple rigid bodies to use the same geometric shape. 