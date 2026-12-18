# Probability & SDA widgets

The interactive widgets in the Probability & SDA courses on MIT Learn. The courses load each widget from
this folder through GitHub Pages, so every link below opens the exact page learners see inside
the lesson.

## 6.3710.1x Probability & SDA: Foundations & Exploratory Data Analysis

| Widget | Where | What it shows |
| --- | --- | --- |
| [Standard notation for entering answers](https://codey-m.github.io/prob_stats/widgets/notation-guide.html) | 39 places across 6.3710.1x, 6.3710.2x, 6.3710.3x, 6.3710.4x, 6.3710.5x |  |
| [Beach Beeps](https://codey-m.github.io/prob_stats/widgets/widget-bayes-base-rate.html) | Unit 1, Lec. 2: Conditioning and Bayes' rule | Bayes' rule and the base rate |
| [What does a goal tell you?](https://codey-m.github.io/prob_stats/widgets/unit-summary-what-does-a-goal-tell-you.html) | Unit 1, Lec. 2: Conditioning and Bayes' rule | Unit 1 synthesis: what does a goal tell you? |
| [How many pots do we need?](https://codey-m.github.io/prob_stats/widgets/unit-summary-how-many-pots-do-we-need.html) | Unit 2, Lec. 4: Counting | Unit 2 synthesis: how many pots do we need? |
| [6.3710x — Glossary](https://codey-m.github.io/prob_stats/widgets/glossary-module1.html) | Glossary tab | Module 1 Glossary |

## 6.3710.2x Probability & SDA: Discrete Distributions & Categorical Data

| Widget | Where | What it shows |
| --- | --- | --- |
| [Discrete distributions: PMF and CDF](https://codey-m.github.io/prob_stats/widgets/widget-discrete-dist.html) | Unit 1, Lec. 1: PMFs and expectation |  |
| [Which distribution fits the count?](https://codey-m.github.io/prob_stats/widgets/unit-summary-which-distribution-fits-the-count.html) | Unit 1, Lec. 2: Variance and conditioning | Unit 1 synthesis: which distribution fits the count? |
| [Normal probabilities](https://codey-m.github.io/prob_stats/widgets/widget-normal-probability.html) | Unit 2, Lec. 3: Probability density functions | Standard normal probability lookup |
| [Why are more cookies late?](https://codey-m.github.io/prob_stats/widgets/unit-summary-why-are-more-cookies-late.html) | Unit 2, Lec. 4: Conditioning on an event | Unit 2 synthesis: why are more cookies late? |
| [What's wrong with the patient?](https://codey-m.github.io/prob_stats/widgets/unit-summary-whats-wrong-with-the-patient.html) | Unit 3, Lec. 6: Conditional PDFs and Bayes' rule | Unit 3 synthesis: what's wrong with the patient? |
| [6.3710x — Glossary](https://codey-m.github.io/prob_stats/widgets/glossary-module2.html) | Glossary tab | Module 2 Glossary |

## 6.3710.3x Probability & SDA: Multivariate Statistics & Bayesian Inference

| Widget | Where | What it shows |
| --- | --- | --- |
| [Pairing Bench](https://codey-m.github.io/prob_stats/widgets/widget-pairing-bench.html) | Unit 1 overview | Pairing Bench, arrange six cup-and-saucer sets |
| [Sliding convolution](https://codey-m.github.io/prob_stats/widgets/widget-sliding-convolution.html) | Unit 1, Lec. 2: Sums, covariance, and correlation |  |
| [Bivariate normal: correlation and conditioning](https://codey-m.github.io/prob_stats/widgets/widget-bvn-ellipse.html) | Unit 1, Lec. 2: Sums, covariance, and correlation | Correlation and conditioning |
| [Will the next deliveries fit on one tender?](https://codey-m.github.io/prob_stats/widgets/unit-summary-will-the-next-deliveries-fit-on-one-tender.html) | Unit 1, Lec. 3: Conditional expectation and random sums | Unit 1 synthesis: will the next deliveries fit on one tender? |
| [Bayesian updating: prior, likelihood, posterior](https://codey-m.github.io/prob_stats/widgets/widget-bayes-update.html) | Unit 2, Lec. 5: Linear models with normal noise | Bayesian updating |
| [6.3710x — Glossary](https://codey-m.github.io/prob_stats/widgets/glossary-module3.html) | Glossary tab | Module 3 Glossary |

## 6.3710.4x Probability & SDA: Uncertainty Quantification & Data-Driven Decisions

| Widget | Where | What it shows |
| --- | --- | --- |
| [Tipping Point](https://codey-m.github.io/prob_stats/widgets/widget-clt.html) | Unit 1, Lec. 2: The central limit theorem | The Central Limit Theorem |
| [How big is a typical scoop?](https://codey-m.github.io/prob_stats/widgets/unit-summary-how-big-is-a-typical-scoop.html) | Unit 1, Lec. 3: Properties of estimators | Unit 1 synthesis: how big is a typical scoop? |
| [Firefly Field Guide](https://codey-m.github.io/prob_stats/widgets/widget-firefly-field-guide.html) | Unit 2 overview | Firefly Field Guide, photograph a firefly swarm from two places |
| [6.3710x — Glossary](https://codey-m.github.io/prob_stats/widgets/glossary-module4.html) | Glossary tab | Module 4 Glossary |

## 6.3710.5x Probability & SDA: Hypothesis Testing & Machine Learning Model Validation

| Widget | Where | What it shows |
| --- | --- | --- |
| [Wonder Fold](https://codey-m.github.io/prob_stats/widgets/widget-ht-power.html) | Unit 2, Lec. 6: Power and optimal tests | Significance, error, and power |
| [6.3710x — Glossary](https://codey-m.github.io/prob_stats/widgets/glossary-module5.html) | Glossary tab | Module 5 Glossary |

## Review tips

- Each widget is one self-contained HTML file. It makes no network requests, so a downloaded copy works too.
- In the course each widget sits in a column about 880 pixels wide. Narrow the browser window to that width to see the layout learners get.

## How this folder works

Nothing here is edited by hand. Each widget is developed in the course repository, and that
repository's `docs/publish_widgets.py` copies it here and rewrites this README. A push to `main`
updates the live widget a minute or two later, with no course import. The repository name is part
of every widget address, so it must never change.
