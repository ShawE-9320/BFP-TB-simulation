# BFP-TB-simulation
Simulation code and results for BFP-TB causal estimation with binary and continuous exposures using IPW, AIPW, and TMLE.

## Code
The Rmd files can be run in the following order:
1. `DGP.Rmd`: Defines the data-generating processes for the binary and continuous exposure settings.
2. `Monte_Carlo_True_Effects.Rmd`: Calculates the Monte Carlo true causal effects used in the simulation analyses.
3. `Binary_Exposure.Rmd`: Runs the binary-exposure analyses, including IPW, AIPW, TMLE, diagnostics, and sample-size analyses.
4. `Continuous_Exposure.Rmd`: Runs the continuous-exposure analyses under shift interventions, including IPW, AIPW, TMLE, diagnostics, shift-amount analyses, and sample-size analyses.

## Result folders
1. `binary-comparison/`: Saved binary-exposure simulation results used for the sample-size comparison.
2. `continuous-comparison/`: Saved continuous-exposure simulation results used for the sample-size comparison.
3. `continuous-shift-curves/`: Saved curve summaries used to reproduce the continuous shift-amount figures without rerunning the full simulations.
4. `plots/`: Figures produced in the simulation study.
