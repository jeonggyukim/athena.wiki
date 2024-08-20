# Photochemistry

Photochemistry handles gas thermodynamics and chemistry of gas (source terms appearing in the right-hand side of the energy equation and the continuity equations for chemical species) and is essential to realistic modeling of the multiphase ISM (see Section 2 of [Kim et al. (2023)](https://ui.adsabs.harvard.edu/abs/2023ApJS..264...10K/abstract) for concise introduction to this subject). It is most useful when coupled to radiation modules like ray tracing, but it should be available for use without direct radiation transfer or with approximate treatment of radiation field, such as constant background combined with local shielding approximation.

Currently, the following derived classes of `Photochemistry` is implemented.

- `PhotochemistrySimple` : hydrogen only photochemistry as described in [Kim et al. (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJ...851...93K/abstract)

In principle, one can implement more sophisticated chemistry such as NCR photochemistry [Kim et al. (2023)](https://ui.adsabs.harvard.edu/abs/2023ApJS..264...10K/abstract), or primordial chemistry.

## Implementation

- Source files are located under the folder: `src/photchem`

- `PhotochemistryDriver` : Class for photochemistry driver owned by each rank. If `<photchem>/photchem` is set to `true`, a pointer (`pphotchemd`) to `PhotochemistryDriver` is initialized as a member of `Mesh` class. Currently, it doesn't do much useful other than creating `Photochemistry` instance for meshblocks.

- `Photochemistry` : Class for photochemistry owned by each meshblock. Depending on the mode of photochemistry (`<photchem>/mode=simple`), a factory method `PhotochemistryDriver::CreatePhotochemistry` will create a pointer to the derived class of `Photochemistry` initialized as a member of `MeshBlock` class.

- Currently, photochemistry performs updates of chemical species and/or internal energy inside the main time integrator, similar to the source term update.

## Simple hydrogen photochemistry

As described [Kim et al. (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJ...851...93K/abstract), this module considers hydrogen photochemistry including only photoionization and recombination. Gas temperature and hence pressure is set as a function of hydrogen neutral fraction $x_{\rm n}$:

$$T = T_{\rm ion} - \frac{x_{\rm n}}{2 - x_{\rm n}} (T_{\rm ion} - T_{\rm neu})$$

$$P = (2 + x_{\rm He} - x_{\rm n}) k_{\rm B}T$$

where $x_{\rm He}=0.1$ and $T_{\rm neu}$ and $T_{\rm ion}$ are the temperature of fully ionized and fully neutral gas, respectively.

### How to use

Add a block `<photchem>` and set `photchem=true` and `mode=simple` to turn on simple photochemistry.

```
<photchem>
photchem = true            # true of false
mode = simple              # Mode of photochemistry [simple,ncr]
bookkeeping = true         # Keep track of net creation term for HI (add uov to <output2>/type)
flag_op_split  = true      # Operator split update
flag_rad_force = false     # Turn on radiation pressure force
flag_update_dt_main = true # Update dt_main if dt_chem < dt_main
f_dt_rad       = 0.1       # Ensure less than 10% change in x_n per photchem update
hnu[0]         = 18.0      # SED-averaged energy of photons [eV]
sigma_d[0]     = 0.0       # Mean dust extinction cross section [cm^2/H]
sigma_pi_HI[0] = 3.0e-18   # Mean photoionization cross section [cm^2/H]
hnu[1]         = 9.0       # SED-averaged energy of photons [eV]
sigma_d[1]     = 1e-21     # Mean dust extinction cross section [cm^2/H]
sigma_pi_HI[1] = 0.0       # SED-averaged energy of photons [eV]
tgas_HII       = 8000.0    # Temperature of fully ionized gas [K]
tgas_HI        = 100.0     # Temperature of fully neutral gas [K]
```

## Regression tests

Currently, there are one regression test that include `PhotochemistrySimple` and another test.

- `rayt/hii_rtype.py` : Using `src/pgen/hii.cpp`, it tests expansion of R-type ionization front in a uniform background medium.