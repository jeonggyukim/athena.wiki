# Adaptive ray tracing

As described in [Kim et al. (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJ...851...93K/abstract), adaptive ray tracing solves the time-independent equation of radiation transfer around point sources, ignoring diffuse emission and scattered light:

$$\mathbf{\hat{n}} \cdot \nabla I = - \chi I,$$

where $I$ is the intensity, $\mathbf{\hat{n}}$ is the direction of light propagation, and $\chi$ is the absorption coefficient per unit length. Photon packets (or rays) are created at the locations of point sources and traced outward until they are exhausted. The direction of ray propagation is determined using the HEALPix scheme of Górski et al. (2005). Rays split into four children to ensure that the number of rays intersecting each grid cell (from each point source) remains approximately constant. Ray orientations are rotated randomly to reduce geometrical artifacts arising from the use of the crossing length rather than the ray–cell volume intersection (Krumholz et al. 2007).

## Implementation in tigris

- Source files are located under the folder: `src/ray_tracing`

- `RayTracingDriver` : Class for ray tracing driver owned by each rank. If `<ray_tracing>/ray_tracing` is set to `true`, a pointer to `RayTracingDriver` is initialized as a member of `Mesh` class.

- `RayTracing` : Class for ray tracing owned by each meshblock. If `<ray_tracing>/ray_tracing` is set to `true`, a pointer to `RayTracing` is initialized as a member of `MeshBlock` class.

- Ray tracing is performed before entering the main time integrator in `main.cpp`, assuming that density (or opacity) field is frozen in time. Subsequently, the volume-averaged radiation energy density and flux are used by the photochemistry module to update the hydro variables as part of the source term update.

## How to use

Add a block `<ray_tracing>` and set `ray_tracing=true` to turn on ray tracing.

```
<ray_tracing>
ray_tracing     = true # true or false
rays_per_cell   = 4.0  # Nominal angular resolution (can be a real number)
healpix_lev_min = 4    # HealPix level at creation
nexit_max       = 50   # Maximum number of rays to send to neighbor ranks (MPI only)
tau_max         = 30.0 # Stop following a ray if tau > tau_max at all freq bins
rotate_rays     = true # Apply random rotation to ray directions
rseed           = 0    # Default value added at run time
```

The number of frequency bins is set by preprocessor definition `NFREQ_RAYT` using the Athena++ configuration script as `./configure.py --nfreq_rayt=xxx`.

A user or other physics modules (e.g., photochemistry, feedback) should use `EnrollOpacityFunction` method to provide source information and opacity arrays. The example usage can be found in `src/pgen/hii.cpp`.


## Regression tests

Currently, there are two regression tests that include ray tracing.

- `rayt/vacuum.py` : Radiation field in vacuum. Performs adaptive ray tracing by placing a point source with luminosity L=1 at the center and setting opacity to a very small value. With speed of light c=1, checks if the error `(4*pi*r^2*rad_energy_density) - 1` is small for different values of `rays_per_cell`. Consistency between MPI and serial runs is also checked.

- `rayt/hii_rtype.py` : Expansion of R-type ionization front in a uniform background medium. This test checks if `PhotochemistrySimple` and `RayTracing` modules are properly working together. The relative difference between the radius of ionization front calculated analytically (Eq 25 in Kim et al. 2017) and numerically are compared.

## To do

- Coupling with more sophisticated chemistry and feedback/particle modules.

- Injection of plane-parallel radiation sources for modeling shielding of background radiation.
