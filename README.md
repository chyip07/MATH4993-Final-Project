# Which Way Is Home?

This HKUST MATH 4993 final project examines how two sensory nerve treatments affect the direction pigeons take after release. We analyse 108 vanishing bearings from Gagliardo et al. (2008). Each bearing records the direction in which a bird disappeared from view, with 0° pointing toward home.

| Treatment group | Recorded bearings | Within 45° of home |
| --- | ---: | ---: |
| Control (C) | 41 | 28 (68%) |
| Olfactory nerves cut (ON) | 27 | 7 (26%) |
| Ophthalmic branch of the trigeminal nerve cut (V1) | 40 | 29 (73%) |

We fit a von Mises distribution to each group to estimate its mean direction and concentration. A permutation test found that the ON bearings differed from both control and V1. We detected no difference between control and V1. The dataset pools release sites and has no site labels, so these comparisons describe the pooled observations.

## Project files

- [Final presentation (PowerPoint)](presentation/MATH4993_final_ppt_public.pptx)
- [Pigeon bearings (CSV)](data/candidates/02_homing_pigeons.csv)
- [Final R analysis (TXT)](scripts/pigeons_vonmises_analysis_final.txt)
- [Course project brief (PDF)](Final_Project.pdf)

## Reproduce the analysis

Install the R packages once, then run the script from the repository root.

```sh
Rscript -e 'install.packages(c("circular", "jsonlite"), repos = "https://cloud.r-project.org")'
Rscript scripts/pigeons_vonmises_analysis_final.txt
```

The script loads the bearings directly from the `circular` package. It writes a two-column copy of the observations to `02_homing_pigeons.csv`, saves the numerical results in `results.json`, and generates eight PNG figures in `fig/`.
