There are two examples available for ExaMPM: free fall and dam break. For each, problem setup is set on the command line with the following inputs:
- physical cell size
- particles per cell (per dimension)
- halo size
- time step (delta_t)
- simulation time
- write frequency
- Kokkos device type

As an example (running from wherever the code was installed):
```
./DamBreak 0.01 2 0 0.0001 0.01 250 cuda --kokkos-threads=7
```
This will run the second example with the `Kokkos::Cuda` backend for 100 time steps, resulting in a relatively small system for a single GPU:
- 1e6 mesh cells
- 8 particles per cell
- 768,000 total particles

This problems simulates an initially static water column which only partially fills the domain with [0,0.4] in X, [0,0.6] in Z, and the entire Y domain filled, that then flows and eventually rests at the bottom of the domain in Z.