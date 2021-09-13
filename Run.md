There are two examples available for ExaMPM: free fall and dam break. For each, problem setup is set on the command line with the following inputs:
- cell_size
- particles per cell
- halo size
- time step (delta_t)
- simulation time
- write frequency
- Kokkos device type

As an example (running from wherever the code was installed):
```
./DamBreak 0.01 2 0 0.0001 0.01 250 cuda --kokkos-threads=7
```
This will run the second example with `Kokkos::Cuda`