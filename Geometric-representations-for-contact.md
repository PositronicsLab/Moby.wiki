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

To save memory, Moby allows multiple rigid bodies to use the same geometric shape. Because the pose of a primitive in space can be defined with respect to multiple `CollisionGeometry` objects, _each primitive stores a separate pose relative to each `CollisionGeometry` it is associated with_. The following fragment of code illustrates:

    void associate(shared_ptr<CollisionGeometry> g1, shared_ptr<CollisionGeometry> g2)
    {
      // create the primitive
      shared_ptr<PolyhedralPrimitive> P(new PolyhedralPrimitive);

      // set the primitive from a Wavefront OBJ file

      // rotate the primitive by 90 degrees around the x-axis

      // associate the primitive with the two collision geometries
      g1->set_geometry(P);
      g2->set_geometry(P);

      // get the two poses out
      Pose3d pose1 = *P->get_pose(g1); 
      Pose3d pose2 = *P->get_pose(g2); 

      // relative poses will be identical
      assert((pose1.x - pose2.x).norm() < NEAR_ZERO &&
             Quatd::to_omega(pose1.q, pose2.q - pose1.q).norm() < NEAR_ZERO);

      // global pose will not necessarily be (depends on the global poses of g1 and g2)
      pose1.update_relative_pose(GLOBAL);
      pose2.update_relative_pose(GLOBAL);
      std::cout << "positional difference: " << (pose1.x - pose2.x) << std::endl;
      std::cout << "orientational difference (time derivative of quaternion): " << (pose1.q - pose2.q) << std::endl;
    }