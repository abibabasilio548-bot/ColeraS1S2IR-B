# Cholera Transmission Model in R

This repository contains an ODE-based cholera transmission model implemented in R.

## Files

- `cholera_model.R` – model, simulation and sensitivity analysis.
- `plots/` – generated figures.
- `data/` – optional datasets.
- `docs/equations.md` – model notes.

## Required packages

```r
install.packages(c("deSolve","ggplot2","tidyr","dplyr","rlang"))
```

## Run

```r
source("cholera_model.R")
```

Author: Abacar Basilio Ibraimo
