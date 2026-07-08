# SEIR Modeling of Infectious Disease Spread in East Africa

A SEIR compartmental model applied to Uganda, Rwanda, Kenya, and Zambia. The notebook simulates a hypothetical outbreak under four control strategies and quantifies epidemic burden and hospital-system strain per country.

## What's in the notebook

1. Country data (population, hospital bed density, seed cases)
2. SEIR ODE system and solver
3. Baseline parameters and four intervention scenarios
4. 16 simulation runs (4 countries x 4 scenarios) over a 500-day horizon
5. Epidemic curves per country
6. Summary table: peak infections, peak day, attack rate
7. Hospital strain: peak demand vs bed capacity
8. Sensitivity of the attack rate to R0
9. Herd immunity thresholds
10. Takeaways and possible extensions

## Setup

```bash
pip install numpy pandas matplotlib scipy jupyter
jupyter notebook infectious_disease_model.ipynb
```

Run all cells top to bottom.

## Model

Standard SEIR:

- S -> E at rate beta * S * I / N
- E -> I at rate sigma * E
- I -> R at rate gamma * I

Baseline parameters: R0 = 2.5, incubation ~5.1 days, infectious period ~7 days. Vaccination is modeled by moving a fraction of the population directly into R at t = 0.

## Scenarios

| Scenario | beta multiplier | gamma multiplier | Vaccinated |
|---|---|---|---|
| No intervention | 1.00 | 1.0 | 0% |
| Social distancing (40%) | 0.60 | 1.0 | 0% |
| Vaccination (50%) | 1.00 | 1.0 | 50% |
| Combined | 0.65 | 1.3 | 30% |

## Key results

- Without intervention every country hits ~89% attack rate and peak hospitalization demand between 5x and 20x national bed capacity.
- 40% contact reduction roughly halves the peak.
- 50% vaccination cuts the peak by more than half at R0 = 2.5.
- The combined scenario suppresses the outbreak in every country tested.

## Caveats

Parameters are commonly cited SEIR textbook values, not fitted to any specific pathogen or country. Population and bed-density figures are approximate. Vaccination is treated as instantaneous. For real policy use, beta and gamma should be fit to surveillance data.

## Possible extensions

- Age-structured or district-level spatial model
- Fit beta and gamma to real case-count time series (least squares or MCMC)
- Vaccinated compartment with waning immunity (SEIRV / SEIRS)
- Metapopulation coupling across the four countries with cross-border mobility

## License

MIT
