# Gas Cloud Collapse – N-Body Gravitational Simulation

## Overview

This project implements a three-dimensional gravitational N-body simulation in C++ to investigate the evolution of a rotating, self-gravitating gas cloud.

The simulation represents the cloud using 1,000 equal-mass particles interacting through Newtonian gravitational forces. Initial particle positions are generated using exponential probability distributions, while their velocities combine rotational motion with random velocity perturbations.

The system evolves under mutual gravitational interactions using the **position Verlet integration method**. The simulation also calculates several physical quantities, including kinetic energy, gravitational potential energy, total mechanical energy, angular momentum, and the average vertical extent of the cloud.

The project combines concepts from classical mechanics, computational astrophysics, numerical integration, and scientific computing.

## 1. Physical Model

The simulation represents a gravitationally interacting system consisting of:

- **Number of bodies:** 1,000.
- **Total cloud mass:** 2.0 × 10³⁰ kg.
- **Individual particle mass:** 2.0 × 10²⁷ kg.
- **Spatial dimensions:** Three.
- **Gravitational constant:** 6.67430 × 10⁻¹¹ m³ kg⁻¹ s⁻².

All particles have equal masses, calculated using $m=M_c/N$, where $M_c$ is the total cloud mass and $N$ is the number of particles.

The total mass corresponds approximately to one solar mass.

**Modeling approach:** Although the simulation represents a gas cloud, the implementation uses discrete gravitationally interacting particles rather than hydrodynamic gas equations. It does not explicitly model gas pressure, collisions, viscosity, or radiative processes.

There is no central massive object in the active implementation. A central proto-stellar object considered in an earlier version of the initialization code is commented out.

## 2. Gravitational Interactions

The gravitational force between two particles is calculated using Newton's law of universal gravitation, with an additional softening parameter to prevent singular accelerations at very small particle separations.

For two particles i and j, their separation vector has components $dx=x_j-x_i$, $dy=y_j-y_i$, and $dz=z_j-z_i$.

The softened distance is calculated as $r_{ij}^{*}=\sqrt{dx^2+dy^2+dz^2+\epsilon^2}$, where $\epsilon$ is the gravitational softening length.

The gravitational force components acting on particle i due to particle j are:

- $F_{ij,x}=Gm_im_jdx/(r_{ij}^{*})^3$
- $F_{ij,y}=Gm_im_jdy/(r_{ij}^{*})^3$
- $F_{ij,z}=Gm_im_jdz/(r_{ij}^{*})^3$

The force on particle j is equal and opposite:

$F_{ji}=-F_{ij}$

The implementation calculates each unique particle pair once, accumulating the corresponding force components on both particles.

### Gravitational softening

The softening parameter is configured as:

**ε = 1.0 × 10¹¹ m**

This prevents the gravitational force from becoming singular when two particles approach extremely small separations.

The corresponding softened gravitational potential energy of a pair is $U_{ij}=-Gm_im_j/r_{ij}^{*}$.

The total potential energy is calculated by summing over all unique particle pairs:

$U=-\sum_{i=1}^{N-1}\sum_{j=i+1}^{N}Gm_im_j/\sqrt{(x_i-x_j)^2+(y_i-y_j)^2+(z_i-z_j)^2+\epsilon^2}$

The use of gravitational softening is particularly relevant in particle-based simulations where close encounters can otherwise produce extremely large accelerations.

## 3. Initial Conditions

The gas cloud is initialized using randomized spatial coordinates and velocities.

The initial positions and velocities are generated using C++ random-number facilities, including the Mersenne Twister pseudorandom number generator.

### 3.1 Spatial Distribution

Each particle is assigned a random angular coordinate between 0 and 2π.

Its radial coordinate is sampled from an exponential distribution with the rate parameter $\lambda=1/(5.0\times10^{11})$ m⁻¹.

The mean radial coordinate is therefore $1/\lambda=5.0\times10^{11}$ m.

The absolute vertical coordinate is also sampled from an exponential distribution, using the rate parameter $\lambda_z=1/(1.0\times10^{12})$ m⁻¹.

The sign of the vertical coordinate is selected randomly, producing a distribution on both sides of the xy-plane.

The resulting Cartesian coordinates are calculated using:

- $x_i=R_i\cos(\theta_i)$
- $y_i=R_i\sin(\theta_i)$
- $z_i=\pm|z_i|$

This produces a spatially distributed, rotating particle cloud.

### 3.2 Initial Velocities

The initial velocities combine an approximate orbital component with random peculiar velocities.

The orbital velocity magnitude is calculated using $v_{\mathrm{orb}}=0.6\sqrt{GM_c/r}$, where r is the three-dimensional distance from the origin.

The factor 0.6 scales the velocity below the corresponding point-mass circular-orbit estimate.

The rotational velocity components are:

- $v_x=-v_{\mathrm{orb}}\sin(\theta)$
- $v_y=v_{\mathrm{orb}}\cos(\theta)$
- $v_z=0$

Random velocity perturbations are then added independently to each component. Each perturbation is sampled from a zero-mean Gaussian distribution with a standard deviation of 300 m/s.

This introduces random thermal-like motion into the initial particle distribution.

## 4. Numerical Integration: Position Verlet Method

The evolution of the gravitational system is calculated using the position Verlet method.

For a particle with position coordinate q and corresponding acceleration a, the position update is:

$q_i^{n+1}=2q_i^n-q_i^{n-1}+a_i^n(\Delta t)^2$

Here, q represents any of the three Cartesian coordinates (x, y, or z), and a represents the corresponding acceleration component.

The acceleration is obtained from the total gravitational force using $a_i=F_i/m_i$.

### Initial integration step

Since the Verlet method requires two initial position states, the first subsequent position is calculated using a second-order Taylor expansion:

$q_i^1=q_i^0+v_i^0\Delta t+\frac{1}{2}a_i^0(\Delta t)^2$

The subsequent time steps use the Verlet recurrence relation.

The implementation recalculates gravitational forces and accelerations at each time step.

### Velocity estimation

The code estimates velocities using a finite difference between successive positions:

$v_i^n\approx(q_i^{n+1}-q_i^n)/\Delta t$

These estimated velocities are used for calculating kinetic energy and angular momentum.

## 5. Simulation Parameters

The default simulation uses the following parameters:

| Parameter | Value | Description |
|---|---:|---|
| Number of bodies | 1,000 | Total number of particles |
| Total mass | 2.0 × 10³⁰ kg | Total cloud mass |
| Individual mass | 2.0 × 10²⁷ kg | Mass of each particle |
| Gravitational constant | 6.67430 × 10⁻¹¹ | Universal gravitational constant |
| Softening length | 1.0 × 10¹¹ m | Gravitational softening parameter |
| Time step | 1,500 s | Integration time step |
| Number of time points | 2,000,000 | Simulation time points |
| Peculiar velocity scale | 300 m/s | Standard deviation of random velocity components |
| Orbital velocity factor | 0.6 | Scaling factor for initial orbital velocity |

The approximate simulated duration is calculated using $t_{\mathrm{total}}=(2,000,000-1)\times1,500$ s.

This corresponds to approximately 3.0 × 10⁹ seconds, or 95 years.

## 6. Physical Quantities and Diagnostics

The simulation records several quantities throughout the evolution of the particle system.

### 6.1 Kinetic Energy

The total kinetic energy is calculated as $K=\sum_{i=1}^{N}\frac{1}{2}m_i(v_{x,i}^2+v_{y,i}^2+v_{z,i}^2)$.

The individual particle kinetic energies are calculated from the velocity components.

### 6.2 Gravitational Potential Energy

The total gravitational potential energy is calculated by summing the softened pairwise potential over the system:

$U=-\sum_{i=1}^{N-1}\sum_{j=i+1}^{N}Gm_im_j/\sqrt{(x_i-x_j)^2+(y_i-y_j)^2+(z_i-z_j)^2+\epsilon^2}$

### 6.3 Total Mechanical Energy

The total mechanical energy is calculated as $E_{\mathrm{total}}=K+U$.

Tracking this quantity provides a way to investigate the numerical behavior of the simulation and monitor changes in the system's energy.

### 6.4 Angular Momentum

The implementation calculates the angular momentum components for every particle using the velocity and position components.

The accumulated components are:

- $L_x=\sum_{i=1}^{N}m_i(v_{y,i}z_i-v_{z,i}y_i)$
- $L_y=\sum_{i=1}^{N}m_i(v_{z,i}x_i-v_{x,i}z_i)$
- $L_z=\sum_{i=1}^{N}m_i(v_{x,i}y_i-v_{y,i}x_i)$

The total angular momentum magnitude is:

$L_{\mathrm{total}}=\sqrt{L_x^2+L_y^2+L_z^2}$

**Sign convention:** The component expressions in the source code correspond to the cross product of velocity and position, rather than the conventional position and velocity order. This reverses the direction of the angular momentum vector but does not change its magnitude.

This quantity can be used to investigate the rotational behavior of the cloud.

### 6.5 Vertical Distribution

The simulation also calculates the average absolute vertical coordinate:

$Z_{\mathrm{mean}}=\frac{1}{N}\sum_{i=1}^{N}|z_i|$

This provides a measure of the cloud's average distance from the xy-plane.

It is an average absolute height, rather than a statistical standard deviation or a maximum vertical extent.

## 7. Data Export and Output Files

The simulation exports its diagnostics into separate text files.

| File | Description |
|---|---|
| `TotalEnergy.txt` | Total mechanical energy over time |
| `TotalAngMom.txt` | Magnitude of total angular momentum |
| `TotalPotEng.txt` | Total gravitational potential energy |
| `TotalKinEng.txt` | Total kinetic energy |
| `ZSpread.txt` | Average absolute vertical coordinate |
| `particle_positions.txt` | Particle coordinates at selected time steps |

The first five files contain a header followed by one numerical value per time step. They do not include an explicit time column; the corresponding simulation time can be reconstructed from the step index and the time step.

The position file stores the coordinates of all particles at intervals of 1,000 time steps.

Each saved snapshot is marked using:

```text
TIMESTEPNUM <step>
```

followed by the x, y, and z coordinates of each particle, and an `END_TIMESTEP` marker.

Position snapshots are exported in a separate loop after the main integration and diagnostic calculations have completed.

These outputs can be used for further numerical analysis and visualization of the system's evolution.

## 8. Implementation Details

The project is written in C++ and uses the standard library.

Its main components include:

**`CalculateForces()`**

Calculates the softened gravitational forces between all unique particle pairs and accumulates their gravitational potential energy.

**`initializeGasCloud()`**

Generates the initial particle positions, velocities, and masses using randomized spatial and velocity distributions.

**`writePositionData()`**

Exports particle coordinates for selected time steps to `particle_positions.txt`.

**Main simulation loop**

Calculates gravitational accelerations, advances particle positions using the Verlet method, estimates velocities, and accumulates the physical diagnostics.

The implementation uses:

- Three-dimensional particle coordinates.
- Pairwise gravitational interactions.
- Gravitational softening.
- Randomized initial conditions.
- Position Verlet integration.
- Kinetic and potential energy calculations.
- Angular momentum calculations.
- Numerical data export.

## 9. Requirements

- C++ compiler supporting C++11 or later.
- Standard C++ library.

No external libraries are required.

**Portability note:** The supplied source uses `M_PI`, which is not guaranteed by the C++11 standard. For portability across compilers, it can be replaced with a constant defined using `std::acos(-1.0)`.

## 10. Compilation and Execution

### Compile

From the repository directory, compile the source code:

```bash
g++ -std=gnu++11 -O2 GasCloudCollapse.cpp -o gas_cloud_collapse
```

### Run

**Linux / macOS:**

```bash
./gas_cloud_collapse
```

**Windows (PowerShell):**

```powershell
.\gas_cloud_collapse.exe
```

The simulation generates the output files in the current working directory.

**Computational note:** The default configuration is extremely resource-intensive. For initial testing, consider reducing `numtimes` and `numbodies` in the source code.

## 11. Implementation Considerations and Limitations

Several aspects of the current implementation are important when interpreting its results.

- The model represents the cloud using gravitationally interacting particles, not hydrodynamic gas equations. Gas pressure, collisions, viscosity, and radiative effects are not included.
- The initial orbital velocities are a prescribed approximation based on the total cloud mass and distance from the origin. They do not establish an exact equilibrium for the distributed self-gravitating system.
- Gravitational softening modifies the interaction at short distances, making it a softened rather than an exact Newtonian point-particle model.
- The damping factor of 0.9995 is applied to velocities estimated from successive positions. These damped velocities are used for energy and angular momentum diagnostics but are not fed back into the Verlet position recurrence. Consequently, this factor does not actually introduce physical damping into the simulated trajectories.
- The diagnostic velocities are calculated using a forward finite difference. The resulting kinetic energy and angular momentum quantities are therefore numerical approximations.
- The potential energy is calculated using the positions at the current time step, whereas the kinetic energy uses velocities estimated from two successive positions. The two diagnostics are therefore not evaluated at exactly the same effective time.
- The vertical diagnostic is the mean absolute vertical coordinate, not the conventional standard deviation of the vertical distribution.

### Computational complexity

The gravitational force calculation examines every unique particle pair.

For N bodies, the number of pairwise interactions per force evaluation is $N(N-1)/2$.

For 1,000 particles, this gives 499,500 pairwise interactions per force evaluation.

With approximately two million force evaluations, the simulation requires roughly one trillion pairwise interaction evaluations.

The algorithm therefore has a computational complexity of $O(N_{\mathrm{steps}}N^2)$.

The implementation also stores particle positions, angular momentum components, and kinetic energies for every particle at every time point.

The seven per-particle time-history matrices alone require approximately 112 GB of memory (approximately 104 GiB), excluding additional allocations and overhead.

The default configuration is therefore impractical for many ordinary computers without substantial memory and computational resources or a redesign of the storage strategy.

The memory deallocation section also requires improvement: the cleanup loop releases rows only for the first 1,000 entries of arrays containing 2,000,000 time rows. Additionally, the allocated kinetic-energy matrix and several diagnostic arrays are not explicitly released.

## 12. Project Structure

The repository is organized as follows:

```text
GasCloudCollapse/
├── README.md
├── GasCloudCollapse.cpp
└── SpaceBodyInteractionPresentation.pptx
```

The PowerPoint presentation accompanies the source code and provides additional context for the original space-body interaction project.

## 13. Reference

1. N. Drakos and R. Moore, "Verlet Method," University of Delaware.

   https://www.physics.udel.edu/~bnikolic/teaching/phys660/numerical_ode/node5.html

---

**Technologies and concepts:** C++ | Computational Physics | Computational Astrophysics | N-Body Simulation | Newtonian Gravitation | Gravitational Softening | Verlet Integration | Classical Mechanics | Angular Momentum | Energy Diagnostics | Numerical Methods | Scientific Computing
