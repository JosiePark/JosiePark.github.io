---
title: "Combining models to generate a consensus effective reproduction number R for the COVID-19 epidemic status in England"
collection: publications
permalink: /publications/2024-consensus-r-england
excerpt: "How the R number published on the UK Government Dashboard was produced by combining an ensemble of epidemiological models, and how we tested whether that consensus was robust."
date: 2024-03-14
venue: "Epidemiology & Infection"
paperurl: "https://doi.org/10.1017/S0950268824000347"
citation: "Manley, H., <b>Park, J.</b>, Bevan, L., Sanchez-Marroquin, A., Danelian, G., Bayley, T., Bowman, V., Maishman, T., Finnie, T., Charlett, A., Watkins, N. A., Hutchinson, J., Medley, G., Riley, S., Nowcasts Model Contributing Group and Panovska-Griffiths, J. (2024). &quot;Combining models to generate a consensus effective reproduction number R for the COVID-19 epidemic status in England.&quot; <i>Epidemiology &amp; Infection</i>, 152, e59."
---

**Open access:** [read the paper on Cambridge Core](https://doi.org/10.1017/S0950268824000347) (CC BY 4.0).

### In brief

* **What:** the method behind England's official COVID-19 R number. We combined estimates from an ensemble of epidemiological models, built by government and academic teams, into one consensus range that was published weekly on the UK Government Dashboard.
* **My role:** second author. I was joint technical lead of the UKHSA team that ran the ensemble, and I ran and fitted many of the models in it myself, including Bayesian hierarchical models and agent-based models. These model runs were scheduled weekly or fortnightly to feed the published R number. I also presented and explained the ensemble outputs at every weekly (later fortnightly) meeting of SPI-M-O, the expert modelling group advising the UK government through SAGE, so the group could review the models and agree the consensus R. On the paper, I contributed to the conceptualisation, methodology, software, analysis, validation and visualisation, and co-wrote the original draft.
* **Skills it shows:** explaining complex model results to senior expert panels to reach a decision, fitting Bayesian and agent-based models to real data, running models reliably on a regular production schedule, ensemble modelling, statistical combination of uncertain estimates, sensitivity analysis, time-series analysis, and producing analysis that informed national decisions under time pressure.

### The problem

R, the average number of people each infected person goes on to infect, was the headline measure of whether the COVID-19 epidemic was growing (R above 1) or shrinking (R below 1). But R can't be observed directly. It has to be estimated from data such as positive tests and hospital admissions, and every way of estimating it rests on assumptions. Any single model could therefore be biased by its assumptions or by the data it used.

### What we did

* **Ran an ensemble of models.** The ensemble drew on 15 models from UKHSA and academic groups, and each week the models that were available estimated R. They included population-based, data-driven and agent-based models, fitted to case data, hospital data or both.
* **Combined them statistically.** We converted each model's percentile estimates into a mean and standard deviation, then pooled them with a random-effects meta-analysis. This method allows for genuine differences between models, and does not assume they share one true answer. The published range was rounded *outwards* to one decimal place, to avoid giving a false sense of precision.
* **Reviewed the results with experts.** Each week, modellers from government and academia discussed the individual and combined estimates. A model was excluded only if its outputs had a clear error or could not be justified epidemiologically. The agreed consensus then went to a review group for approval and publication.
* **Tested robustness.** For April to December 2021, we re-ran the combination with different weighting schemes and a smaller ensemble. We also compared the published R with the trends in cases, hospital admissions and deaths.

### What we found

**The consensus is robust to how models are weighted.** On 6 April 2021, equal weighting gave a 90% confidence interval of [0.81, 0.93]. Weighting by data source gave [0.82, 0.93], and weighting by model type gave [0.80, 0.94].

**Combining different data sources matters.** In September 2021, models fitted only to case data put R at [0.98, 1.15], suggesting the epidemic was growing. Models fitted only to hospital data put it at [0.80, 0.93], suggesting it was shrinking. A single model, or a single data source, could have told the wrong story. Combining across both gave a more balanced estimate.

<figure>
  <img src="../images/publications/consensus-r-model-estimates.png" alt="R estimates from individual models on 29 September 2021, with combined estimates from different weighting methods">
  <figcaption>R estimates from each model on 29 September 2021 (left of the dashed line), coloured by the data they were fitted to, and the combined ranges from different weighting methods (right). Figure from Manley et al. (2024), CC BY 4.0.</figcaption>
</figure>

**The ensemble doesn't need to be huge.** Using only the models run inside UKHSA and the devolved administrations gave a similar R, with wider uncertainty. The two diverged only in summer 2021, when the smaller ensemble fell to as few as two models. The process was robust provided more than five models went into each combination.

<figure>
  <img src="../images/publications/consensus-r-ensemble-size.png" alt="Combined R for England from April to December 2021, comparing the full ensemble with a UKHSA-only ensemble">
  <figcaption>Combined R for England, April to December 2021: the full ensemble (blue) compared with a smaller ensemble of UKHSA and devolved administration models only (orange). Figure from Manley et al. (2024), CC BY 4.0.</figcaption>
</figure>

**R is a good, but delayed, indicator of the epidemic.** Across the Delta and Omicron waves, R was strongly correlated with the rate of change in cases, admissions and deaths (Spearman's ρ between 0.71 and 0.84). The strongest correlations appeared only after shifting R in time by up to 18 days, so R should be read alongside other measures.

### Lessons for future ensembles

* Models should agree on what their uncertainty intervals represent, so that they can be combined fairly.
* Because R can't be observed, models can't be scored against the truth. Developing an unbiased way to score them would make future ensembles more reliable.
* Ensembles take significant resources and specialist expertise, so formal modelling hubs between government and academia are worth building before the next pandemic.
