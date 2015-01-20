## Constructing rigid body models

### Setting up mass and inertial properties
* Can do this from primitives or manually (using `RigidBody::set_inertia()` or _mass_ and _inertia_ XML attributes for <RigidBody>)
* To set from primitives in XML use InertiaFromPrimitive:
```
<RigidBody id="box" enabled="true" position="0 .5000 0" angular-velocity="0 10.00 0" visualization-id="b1" linear-velocity="0 0 0">
  <InertiaFromPrimitive primitive-id="b1" />
</RigidBody>
```

### Setting up geometries for collision
* Set geometries for collision from a primitive with CollisionGeometry
```
<RigidBody id="box" enabled="true" position="0 .5000 0" angular-velocity="0 10.00 0" visualization-id="b1" linear-velocity="0 0 0">
  <InertiaFromPrimitive primitive-id="b1" />
  <CollisionGeometry primitive-id="b1" />
</RigidBody>
```

### Setting up geometries for visualization 
* Can do this from primitives using visualization-id
```
<RigidBody id="box" enabled="true" position="0 .5000 0" angular-velocity="0 10.00 0" visualization-id="b1" linear-velocity="0 0 0">
</RigidBody>
```
* If you wish to use a more sophisticated geometry than what comes from a primitive, specify that with vvisualization-filename
```
<RigidBody name="ground" id="ground" enabled="false" vvisualization-filename="ground.wrl" position="0 -.25 0">
</RigidBody>
```

## Constructing articulated body models
* Setup whether the base is affixed to the environment or "floating"
* Setup each link like a rigid body
* Setup body kinematics (set where each joint is located and its axis/axes)

[[Wiki home|Home]]