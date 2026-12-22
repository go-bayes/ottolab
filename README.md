# OTTO Lab

Observational Target Trial Operations (OTTO), School of Psychological Sciences, Te Herenga Waka — Victoria University of Wellington.

We mostly care about getting better causal inferences for psychological science. 


## Site

- Quarto source lives in this repository.
- Published at <https://ottolab.nz/>; <https://www.ottolab.nz/> redirects to the canonical domain.

## Build

```sh
quarto render        # renders the site to docs/
quarto preview       # local preview with live reload
```

GitHub Pages serves the site from the `main` branch `/docs` folder.

## Describing incremental propensity score results

For δ > 1, our incremental propensity score interventions divide the probability of *not* being in the target state by δ (the risk-ratio form in the `lmtp` R package). Describe δ = 5 as dividing a baseline non-attender's probability of non-attendance by five. Do not describe it as a fivefold increase in the chance, or the odds, of attending.
