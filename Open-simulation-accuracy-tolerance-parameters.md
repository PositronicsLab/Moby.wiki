_Moby_ attempts to minimize the number of open accuracy and tolerance parameters used for simulation to reduce user effort to run and debug simulations.

## Model accuracy parameters ##

* **Friction cone edges**: the default number of edges of a linearized friction cone for contacts is four. Higher values (multiples of four should be used) will yield more accurate frictional force approximations (at the expense of greater running time and reduced ability to solve the resulting linear complementarity problem/QP). Minimal value is four.

## Simulation accuracy parameters ##

* **Integration step size**: the nominal integration step size (default 1e-3) allows one to specify a numerical integration step size that maximizes the user's desired tradeoff between accuracy, numerical stability, and running time 
* **contact-dist-thresh**: the distance threshold below which closest points on bodies will be treated as contacting. Maximal accuracy is theoretically attained when this value is zero (though using that value would effectively allow bodies to interpenetrate, based on floating point tolerances).

### Accuracy parameters specific to event-driven simulations ### 
* **Integrator tolerances**: integrators with stepsize error control (like the Bulirsch-Stoer integrator) can leverage taking large step sizes when possible and small step sizes when necessary
* **Euler-step**: the step size below which the acceleration-based methods transition to a velocity-based method. The "Euler steps" in question do not permit interpenetration (to floating point tolerances) and are fast to compute, but are relatively inaccurate and do not permit adaptive integration stepsize adjustment. The integrator is momentum-preserving, so stability remains high.
