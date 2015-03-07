Rigid bodies in _Moby_ use a number of poses to facilitate fast and correct computations between frames. The poses and their relationships follow:

* **pose** (also known as the **link pose**): a pose defined at an arbitrary point on the rigid link. You can get this pose through `RigidBody::get_pose()`
* **inertial pose**: a pose defined relative to the **link pose** such that the center-of-mass of the link is defined at the center of the coordinate frame. For increased speed, it would also be straightforward to define this pose such that it is aligned to the principle moments of inertia of the link, but this is not necessary or exploited (this modification is planned for a future update of _Ravelin_). You can get this pose through `RigidBody::get_inertial_pose()`. The generalized coordinates of the link are defined with respect to this pose.
* **mixed pose**: a pose defined relative to the global frame, with origin at the center-of-mass of the link and aligned with the global frame. The **mixed pose** is good for debugging because all linear and angular vectors are aligned with the global frame (and therefore easy to interpret). You can get this pose through `RigidBody::get_mixed_pose()`.

Joints (actually _Ravelin_ joints) similarly use a number of poses. The poses and their relationships follow:

* **pose**: the joint's pose defined arbitrarily with respect to the inboard link's pose
* **outboard pose**: the joint's pose defined arbitrarily with respect to the outboard link's pose. _Note: the absolute pose (with respect to a fixed, "global" pose) of both **pose** and **outboard pose** should match exactly._
* **induced pose**: the pose induced by the joint's kinematics and defined relative to **pose**. If the joint is at its zero position (and there is no "tare" value), **induced pose** will be collocated with **pose**.  

TODO: show an image giving the pose representations
