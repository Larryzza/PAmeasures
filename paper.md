---
title: 'PAmeasures: A Comprehensive R Package for Evaluating Predictive Performance with Survival Data'
tags:
  - R
  - Survival
  - Model diagnostics
authors:
  - name: Zian Zhuang
    affiliation: 1
  - name: Tong Zhu
    affiliation: 1
  - name: Wen Su
    affiliation: 2
  - name: Xiaowu Dai
    affiliation: 1
  - name: Gang Li
    affiliation: 1
    corresponding: true
affiliations:
  - name: Department of Biostatistics, University of California at Los Angeles
    index: 1
  - name: Department of Biostatistics, City University of Hong Kong
    index: 2
date: 2026-12-29
bibliography: paper.bib
header-includes:
  - |
    \usepackage{etoolbox}
    \AtBeginEnvironment{longtable}{\scriptsize\setlength{\tabcolsep}{1.5pt}\renewcommand{\arraystretch}{1.15}}
---

# Summary

The evaluation of predictive performance is critical for survival models in biomedical
research, where time-to-event data exhibit unique characteristics, such as censoring,
competing risks, and inherited data structures from specialized designs such as the
nested case-control and case-cohort studies, which require specialized analytical
approaches. Predictive performance measures enable the evaluation and comparison of the
predictive or prognostic performance of different models or variables. These measures
fall into four broad categories: discrimination measures, which quantify a model's
ability to distinguish between high- and low-risk subjects through outcome ranking
(e.g., C-index, time-dependent AUC) [@harrell1982yield; @uno2011c; @heagerty2000roc], calibration measures, which
assess the agreement between predicted probabilities and observed event rates (e.g.,
Integrated Calibration Index), overall prediction error measures (e.g., Brier score)
[@brier1950verification; @graf1999assessment], and generalized $R^2$ measures
[@li2019prediction; @zhuang2026competing].

`PAmeasures` addresses these challenges by delivering a unified framework for
performance evaluation across diverse survival data scenarios, including right-censored
data, competing risks data, and specialized designs such as nested case-control and
case-cohort studies. Designed for ease of implementation, `PAmeasures` allows
researchers to compute a suite of metrics for evaluating the predictive performance of a
model or algorithm.

# Statement of Need

Existing packages offer implementations for some evaluation metrics, but each provides a
different set of measures and supports different study settings and input formats.
Evaluating a model across a broader range of metrics therefore often requires combining
multiple packages, with substantial additional effort to prepare compatible inputs and
select procedures appropriate for censoring, competing risks, and the sampling design.
`PAmeasures` integrates generalized $R^2$ measures with discrimination, calibration, and
prediction-error measures in a common workflow, including evaluation procedures for
case-cohort and nested case-control sampling. The target audience of `PAmeasures`
includes statistical method developers, machine learning researchers, and applied
investigators who develop, implement, or compare prediction models for time-to-event
outcomes. Rather than being restricted to a particular modeling approach, `PAmeasures`
provides a unified framework for evaluating the predictive or prognostic performance of
any model or algorithm that produces predicted survival probabilities or cumulative
incidence functions.

# State of the Field

Table \ref{tab:metrics} compares predictive performance measures implemented in selected
`R` packages. The general-purpose survival-analysis package `survival` includes
concordance measures [@therneau2026survival], while `survcomp` emphasizes the assessment
and comparison of prognostic models [@schroder2011survcomp]. AUC-based evaluation is the
primary focus of `survAUC` [@potapov2025survauc], whereas `SurvMetrics` offers a broader
collection of survival prediction metrics [@zhou2023survmetrics]. For prediction-error
estimation and model comparison, `pec` provides dedicated tools [@mogensen2012pec].
Estimation of time-dependent ROC curves and AUC is supported by `timeROC`
[@blanche2013auc]. Another related package, `riskRegression`, supports evaluation using
Brier scores, AUC, and calibration plots [@gerds2026riskregression].

+-----------------------------+----------------------------------------------------------------------------------------------------------------------+
|                             | **Packages**                                                                                                         |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| **Metric**                  | PAmeasures     | survival   | survcomp     | survAUC     | SurvMetrics    | pec    | timeROC     | riskRegression    |
+=============================+:==============:+:==========:+:============:+:===========:+:==============:+:======:+:===========:+:=================:+
| *Right-Censored Data*                                                                                                                              |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Generalized $R^2$           | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| C-index                     | ×              | ×          | ×            | ×           | ×              | ×      |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Brier Score                 | ×              | ×          | ×            |             | ×              | ×      |             | ×                 |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Time-Dependent AUC          | ×              |            | ×            | ×           |                |        | ×           | ×                 |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| ICI                         | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| *Right-Censored Competing Risks Data*                                                                                                              |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Generalized $R^2$           | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| C-index                     | ×              | ×          |              |             |                | ×      |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Brier Score                 | ×              |            |              |             |                | ×      |             | ×                 |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Time-Dependent AUC          | ×              |            |              |             |                |        | ×           | ×                 |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| ICI                         | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| *Right-Censored Case-Cohort Data*                                                                                                                  |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Generalized $R^2$           | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| C-index                     | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Brier Score                 | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Time-Dependent AUC          | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| ICI                         | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| *Right-Censored Nested Case-Control Data*                                                                                                          |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Generalized $R^2$           | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| C-index                     | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Brier Score                 | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| Time-Dependent AUC          | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+
| ICI                         | ×              |            |              |             |                |        |             |                   |
+-----------------------------+----------------+------------+--------------+-------------+----------------+--------+-------------+-------------------+

: Availability of Performance Evaluation Metrics Across Selected Packages. The symbol $\times$ indicates that the corresponding package provides an implementation of the metric. \label{tab:metrics}

Although several existing `R` packages implement selected predictive performance
measures for survival data, these tools are often limited to specific metrics or data
settings. The contribution of `PAmeasures` is to provide an integrated framework that
brings together generalized $R^2$ measures, the C-index, the Brier score, time-dependent AUC,
and the Integrated Calibration Index (ICI) across right-censored data, competing risks
data, right-censored case-cohort studies, and right-censored nested case-control
studies. `PAmeasures` 2.0.0 integrates two earlier packages: `PAmeasures` 0.1.0, which
provides the original PA-measure implementations, and
[`TimeMetric`](https://github.com/toz015/TimeMetric), which was subsequently developed
for survival prediction and evaluation. It provides a unified workflow for evaluating
and comparing models across multiple performance measures and survival data structures.
Keeping this evaluation workflow independent of model fitting allows the performance
measures and sampling-design adjustments to be reused across prediction models.
Extending `PAmeasures` made it possible to retain its original generalized $R^2$
implementations while integrating additional performance measures and sampling-design
adjustments within a common framework that was unavailable in the existing
alternatives.

# Software Design

For each type of survival data, `PAmeasures` provides two key modules. First, the
`Performance Metric Module` incorporates a comprehensive suite of performance evaluation
metrics, including generalized $R^2$ measures ($R^2$ and $L^2$)
[@li2019prediction; @zhuang2026competing], discrimination indices (Harrell's C-index
[@harrell1982yield] and Uno's C-index [@uno2011c] for right-censored data, and a C-index
for competing risks), overall probability prediction error (the Brier score
[@brier1950verification; @graf1999assessment]), calibration assessment using the
Integrated Calibration Index (ICI) [@austin2020calibration], and time-dependent AUC
[@heagerty2000roc]. A summary of the available metrics for each data type is presented
in Table \ref{tab:metrics}. The `Performance Metric Module` takes predicted survival
probabilities (or cumulative incidence functions for competing risks data) in the
documented formats, together with observed follow-up times, event indicators, and any
additional inputs required by the selected metric or sampling design, as inputs to
compute predictive performance metrics.

Second, the `Prediction Module` provides functions for several common survival models to
calculate predicted survival probabilities (or cumulative incidence functions for
competing risks data) on the relevant prediction time grid and provide associated time
summaries for all individuals in a test dataset.

The design of `PAmeasures` separates prediction generation from performance metric
evaluation. This modular design allows users to use the prediction functions provided by
`PAmeasures` or supply predictions from external models or algorithms. As a result, the
same evaluation framework can be used across different performance measures and survival
data settings. Although this separation requires users supplying external predictions to
conform to the specified input formats, it enables consistent evaluation across
different modeling approaches without requiring model-specific evaluation functions.

# Research Impact Statement

`PAmeasures` has been used to support methodological work on time-restricted generalized
$R^2$ measures for competing risks data. This work provides one of the motivating
applications for the package [@zhuang2026competing]. In addition, a tutorial and
simulation-based study [@zhuang2026tutorial] uses `PAmeasures` to compare commonly used
prediction performance metrics across different survival data scenarios using simulated
and real-world datasets, including PBC mortality data, Framingham hypertension data with
death as a competing event, and a GBSG case-cohort example.
[Analysis scripts and reproduction instructions](https://github.com/Larryzza/PAmeasures/blob/main/docs/reproduce-paper.md)
for these workflows are publicly available. For example, the PBC analysis used
`PAmeasures` to compare Cox and Weibull accelerated failure time models using
discrimination, prediction-error, and generalized $R^2$ measures. Together, these
efforts highlight the package's role in implementing recent methodological developments
and supporting broader comparative evaluation of survival prediction models.

`PAmeasures` is available on [CRAN](https://CRAN.R-project.org/package=PAmeasures), with
automated tests, continuous integration, and contribution guidelines provided in its
[public repository](https://github.com/Larryzza/PAmeasures).

# AI Usage Disclosure

GPT-6 assisted with code development and refactoring, test-script preparation,
documentation, and manuscript drafting, editing, and formatting. Claude Opus 5.5
assisted with code fixes. Software changes were verified through automated tests and
numerical comparisons, and the authors reviewed the manuscript and documentation for
accuracy. The authors reviewed, edited, and validated all AI-assisted outputs, made
the core design decisions, and take full responsibility for the work.

# Acknowledgements

This work received no specific funding.

# References
