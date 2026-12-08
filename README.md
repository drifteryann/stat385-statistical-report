# R statistical reporting portfolio

A reproducible R Markdown report inspired by work in STAT 385 at the University of Illinois Urbana-Champaign. This portfolio uses an original greenhouse example and a fixed seed so every reader can regenerate the same synthetic observations and report.

## Analyses

| Section | What it demonstrates |
| --- | --- |
| Two-way ANOVA | Fit a substrate-by-light interaction, inspect the ANOVA table, and visualize the observed groups. |
| Multiple linear regression | Model final height from initial height and experimental conditions. Inspect residuals and a normal Q–Q plot. |
| Scenario predictions | Change one experimental setting at a time, hold the rest fixed, and compare fitted mean heights with 95% confidence intervals. |
| Permutation tests | Compare pooled and within-block permutations using a fixed seed and finite-simulation p-value correction. |

## Render the report

1. Install [R](https://cran.r-project.org/) and [Pandoc](https://pandoc.org/installing.html). RStudio Desktop also bundles Pandoc.
2. Clone this repository or download and unzip it using GitHub’s **Code → Download ZIP**.
3. From the repository directory, run:

   ```sh
   Rscript -e 'install.packages("rmarkdown", repos="https://cloud.r-project.org")'
   Rscript -e 'rmarkdown::render("report.Rmd")'
   ```

   In RStudio, open `report.Rmd` and select **Knit → Knit to HTML**. On Windows, run the two R expressions inside the RStudio console if your shell handles quotation differently.
4. Open `report.html` in a browser. The report generates its data locally and needs no CSV, credentials, or network connection after installation.

## How to read the results

The unit of analysis is a simulated plant. The greenhouse analysis simulates substrate, light, starting height, and final height in centimeters. The separate permutation experiment simulates two batches with imbalanced treatment allocation. Scenario intervals describe the fitted mean. The permutation section explains why preserving the blocked allocation matters when batch affects both the outcome and treatment proportions. Statistical results are illustrations on synthetic data.

## Files

- `report.Rmd` — data generation, models, contrasts, figures, and explanation.
- `.gitignore` — R workspace and local-file exclusions.
- `LICENSE` — MIT license for the code and documentation in this repository.

To regenerate with a different sample, change the seed or greenhouse settings at the top of the report. Keep the recorded seed when comparing runs.
