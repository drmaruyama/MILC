# MILC-ER Coefficients

This directory provides the coefficients of the multi-input linear correction method based on energy representation theory (MILC-ER) for solvation free energy (SFE) calculations.

## Files

| File | Contents |
|:---|:---|
| [coefficients_pure_solvents.md](milc_er_coefficients_pure_solvents.md) | Coefficients for pure water, ethanol, and benzene at 298.15 K |
| [coefficients_water_ethanol.md](milc_er_coefficients_water_ethanol.md) | Coefficients for water–ethanol mixtures from 0 to 100 wt% ethanol in increments of 10 wt% at 283.15, 298.15, and 313.15 K, together with the numbers of water and ethanol molecules in each solvent system |

## How to use the coefficients

In MILC-ER, the SFE is predicted as a zero-intercept linear combination of quantities obtained from energy representation (ER) calculations:

$$
\Delta\mu_\mathrm{MILC} = c_1 \Delta\mu_\mathrm{mPH} + c_2 U + c_3 \Delta\mu_\mathrm{Zero0} + c_4 U_0 + E_\mathrm{lrc}
$$

The descriptors of the mPY–HNC set are obtained from two ER calculations for each solute, one with full atomic charges and one with all solute charges set to zero:

| Descriptor | Description |
|:---|:---|
| $\Delta\mu_\mathrm{mPH}$ | SFE calculated using the modified PY–HNC (mPY–HNC) functional for the fully charged solute |
| $U$ | Average solute–solvent interaction energy for the fully charged solute |
| $\Delta\mu_\mathrm{Zero0}$ | SFE calculated using the Zero functional for the zero-charge solute |
| $U_0$ | Average solute–solvent interaction energy for the zero-charge solute |

$E_\mathrm{lrc}$ is the long-range dispersion correction to the SFE.
The coefficients were determined by ordinary least squares using $\Delta\mu_\mathrm{BAR} - E_\mathrm{lrc}$ as the target value, where $\Delta\mu_\mathrm{BAR}$ is the SFE obtained using the Bennett acceptance ratio (BAR) method.
All energies are in kcal/mol.

## Calculation conditions

- Reference set: 18 molecules (14 amino acid side-chain analogues and 4 additional molecules) from the FreeSolv database
- Force field: GAFF with AM1-BCC partial charges for solutes, ethanol, and benzene; TIP3P for water
- MD: GROMACS 2024.1
- ER calculations: ERmod-OpenACC

The coefficients are expected to be valid only under the same calculation conditions.
See the paper below for details of the simulation and ER calculation settings.

## Reference

Y. Maruyama, N. Matubayasi, and N. Yoshida, "Extending Multi-Input Linear Correction to Energy Representation Theory: Accurate Solvation Free Energy Prediction Independent of Volume Information", J. Phys. Chem. B, (2026) 130, 6185-6197 (DOI: 10.1021/acs.jpcb.6c02734)

Y. Maruyama and N. Matubayasi, "Solvation Free Energy Calculations in Pure and Water–Ethanol Mixed Solvents Using the MILC-ER Method," submitted.
