## Constructing rigid body models

### Setting up mass and inertial properties
* Can do this from primitives or manually (using `RigidBody::set_inertia()` or _mass_ and _inertia_ XML attributes for <RigidBody>)

### Setting up geometries for collision
* Can do this from primitives

### Setting up geometries for visualization 
* Can do this from primitives
* Doesn't have to match collision geometries (may want to use more sophisticated geometries for visualization)

## Constructing articulated body models
* Setup whether the base is affixed to the environment or "floating"
* Setup each link like a rigid body
* Setup body kinematics (set where each joint is located and its axis/axes)

[[Wiki home|Home]]