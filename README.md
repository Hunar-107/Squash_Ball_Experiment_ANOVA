# Squash Ball Bounce Experiment

How do ball grade and temperature affect the height of a squash ball's first bounce? This Franklin & Marshall College Design and Analysis of Experiments project uses a controlled drop experiment and two-way ANOVA in R to answer that question.

## Experimental design

| Factor | Levels |
| --- | --- |
| Ball grade | Double yellow dot, single yellow dot, blue dot |
| Temperature | Cold, room temperature, warm |

The 3 × 3 factorial design included 12 drops per combination for 108 total observations. Drops were randomized across four sessions. Each ball was released from 22 inches, and the first rebound height was measured in inches. A pilot study informed the sample-size planning.

## Findings

- Warm balls bounced higher than room-temperature balls, and room-temperature balls bounced higher than cold balls, across all three grades.
- Blue balls had the highest mean rebound at each temperature, followed by single yellow and double yellow.
- The two-way ANOVA found a grade-by-temperature interaction. Warming increased rebound more for some grades than for others.

The report includes confidence intervals, treatment comparisons, residual diagnostics, and sensitivity checks. Repeated drops of individual balls, hand release, and measurement precision are limitations discussed in the report.

## Repository files

| File | Contents |
| --- | --- |
| [Final report](Squash_Ball_experiment.pdf) | Experimental design, results, figures, and limitations |
| [R Markdown source](Squash_Ball_experiment.Rmd) | Analysis code and report source |
| [Experiment data](data.csv) | Run order, ball ID, grade, temperatures, and rebound height |

## Reproduce the analysis

Keep the R Markdown file and `data.csv` in the same directory. Install R, Pandoc, and a LaTeX distribution such as TinyTeX. Run the following in R from the repository directory.

```r
install.packages(c("rmarkdown", "knitr", "tidyverse", "emmeans", "pwr", "kableExtra"))
rmarkdown::render("Squash_Ball_experiment.Rmd")
```
