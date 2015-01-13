### General layout of Moby's XML files
* Add a driver and set camera, window location using DRIVER tags
```
<DRIVER>
  <camera position="0 0 10" target="0 0 0" up="0 1 0" />
  <window location="0 0" size="640 480" />
</DRIVER>
```

* Add Primitives, RigidBodies, Integrators, etc. within MOBY tags
```
<MOBY>
  <!-- Example Primitive -->
  <Box id="b1" xlen="2" ylen="0.001" zlen="2" density="10.0" />
</MOBY>
```

### Primitives
* Primitives that are available to add to a simulation include Sphere, Box, Triang\
leMesh, Cylinder, Cone, Heightmap, Plane
* Syntax for each primitive:
```
<MOBY>
  <Sphere id="" radius="" density="" />
  <Box id="" xlen="" ylen="" zlen="" density="" />
  TriangleMesh
  <Cylinder id="" height="" radius="" density="" rpy="" />
  Cone
  Heightmap
  <Plane id="" />
</MOBY>
```

### RigidBody
* Add a RigidBody to the simulation and link it to a primitive through visualizati\
on-id
* Add CollisionGeometry or InertiaFromPrimitive through your primitive's id
```
<MOBY>
  <Sphere id="s1" radius=".5" density="1.0" />

  <RigidBody id="sphere" enabled="true" position="0 .5000 0" visualization-id="s1"\
 linear-velocity="1 0 0" angular-velocity="1 2 3">
    <InertiaFromPrimitive primitive-id="s1" />
    <CollisionGeometry primitive-id="s1" />
  </RigidBody>
</MOBY>
```

### RCArticulatedBody

### GravityForce
* To add a gravity force:
```
<GravityForce id="" accel="0 -9.81 0" />
```

### Joints

### Integrators
* Integrators available include BulirschStoerIntegrator, EulerIntegrator, Rosenbro\
ck4Integrator, RungeKuttaFehlbergIntegrator, RungeKuttaImplicitIntegrator, RungeKu\
ttaIntegrator
* Syntax:
```
<MOBY>
  <BulirschStoerIntegrator id="" abs-err-tol="1e-1" rel-err-tol="1e-1" />
  <EulerIntegrator id="" />
  Rosenbrock4Integrator
  <RungeKuttaFehlbergIntegrator id="" abs-err-tol="1e-1" rel-err-tol="1e-1" />
  RungeKuttaImplicitIntegrator
  <RungeKuttaIntegrator id="" />
</MOBY>
```

### Simulators
* When setting up the simulator, link your rigid bodies to a DynamicBody through t\
heir id, then you can add contact parameters between objects
```
<MOBY>
  <EventDrivenSimulator id="simulator" integrator-id="rk4" Euler-step="0">
    <DynamicBody dynamic-body-id="sphere" />
    <DynamicBody dynamic-body-id="ground" />
    <RecurrentForce recurrent-force-id="gravity"  />
    <ContactParameters object1-id="ground" object2-id="sphere" epsilon="0" mu-c\
oulomb="10" mu-viscous="0" friction-cone-edges="8" />
  </EventDrivenSimulator>
</MOBY>
```


* General layout of Moby's XML files (Use XML files under /example path as examples)
* Specific documentation for primitives (SpherePrimitive, BoxPrimitive, TriangleMeshPrimitive, CylinderPrimitive, ConePrimitive, HeightmapPrimitive, PlanePrimitive); RigidBody; RCArticulatedBody; GravityForce; joints (FixedJoint, PrismaticJoint, RevoluteJoint, SphericalJoint, UniversalJoint); integrators (BulirschStoerIntegrator, EulerIntegrator, Rosenbrock4Integrator, RungeKuttaFehlbergIntegrator, RungeKuttaImplicitIntegrator, RungeKuttaIntegrator); ContactParameters; and simulators (Simulator; EventDrivenSimulator). Use XML files under /example path as examples, scour   load_from_xml()/save_to_xml() in various .cpp files (e.g., src/RungeKuttaImplicitIntegrator), and don't forget to examine parent classes!

[[Wiki home|https://github.com/PositronicsLab/Moby/wiki/Home]]