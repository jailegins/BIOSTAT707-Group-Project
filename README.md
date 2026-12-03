\# Does an ICU mortality model travel?

BIOSTAT 707 group project: leave-one-ICU-type-out validation.



\## Run order

1\. Knit `group\_project\_prep\_JL.Rmd` (builds `output/set-a\_wide.csv` from `data/`).

2\. Knit `group\_project\_analysis\_JL.Rmd` (models, bootstrap, recalibration, figures).

The random forest can take up to an hour on the first run. Results are in

`output/predictions.rds`; delete it to refit.



\## Data

PhysioNet/Computing in Cardiology Challenge 2012, training set A (4,000 adult ICU stays).

Open Data Commons Attribution License v1.0. Cite: Goldberger et al. (2000), PhysioNet.



\## Packages

dplyr, tidyr, readr, ggplot2, glmnet, ranger, gtsummary, here, rmarkdown (pROC optional)

