# REVEAL-EM

**Reveal the Hidden Physics**  
*Acquisition-efficient electron-optical calibration through computational physics and scientific inference.*

[**Open the interactive platform**](https://othmanayari049-wq.github.io/reveal-em-poc/) · [**Calibration Laboratory**](https://othmanayari049-wq.github.io/reveal-em-poc/#/lab) · [**Research Results**](https://othmanayari049-wq.github.io/reveal-em-poc/#/results)

## Overview

REVEAL-EM is a scientific proof of concept developed for Machine Learning for Microscopy Hackathon 3, Challenge 2.4, Titan 300 Column, Level 1. It investigates how hidden electron-optical parameters can be inferred from a carefully selected set of simulated camera observations.

The public website presents the research question, inference methodology, interactive visualizations, evaluation results, and limitations. This repository hosts the static demonstration website. The frozen scientific solver is maintained separately and is not included here.

## The scientific problem

An electron microscope's optical column shapes the images recorded by its camera. Changes in lens and deflector parameters can alter magnification, rotation, and image displacement. Calibration asks which underlying parameters could have produced the observed image features.

This is an inverse problem. Different parameter combinations can produce similar observations, making some parameters harder to identify than others. REVEAL-EM explores how physics-based modeling and acquisition selection can help constrain these unknowns within a limited observation budget.

The Level 1 challenge concerns 18 hidden parameters across four projection lenses and two image deflectors. The interactive column illustration is conceptual and is not a scale engineering drawing of the Titan 300.

## Research approach

1. **Observe** — Select permitted control settings and obtain simulated camera observations. Extract measurable image features, including changes in scale, rotation, and position.
2. **Model** — Use a physics-based forward model to relate candidate optical parameters and control settings to predicted observations.
3. **Infer** — Estimate hidden parameters by comparing predicted and observed features. Examine parameter sensitivity and the ambiguity of solutions.
4. **Select** — Use information from previous observations to guide further acquisitions within the permitted budget.
5. **Evaluate** — Compare predictions on held-out simulated practice seeds and document remaining uncertainty and limitations.

The [Methodology](https://othmanayari049-wq.github.io/reveal-em-poc/#/methodology) section explains the inference workflow. The [Research Notebook](https://othmanayari049-wq.github.io/reveal-em-poc/#/research) explores hypotheses and the limits of identifiability.

## Explore the platform

| Section | What you can explore |
| --- | --- |
| [Overview](https://othmanayari049-wq.github.io/reveal-em-poc/#/) | Research motivation and key benchmark indicators |
| [Calibration Laboratory](https://othmanayari049-wq.github.io/reveal-em-poc/#/lab) | Conceptual column, parameter estimates, measured features, and workflow replay |
| [Methodology](https://othmanayari049-wq.github.io/reveal-em-poc/#/methodology) | The stages of the computational inference process |
| [Results](https://othmanayari049-wq.github.io/reveal-em-poc/#/results) | Held-out practice results and evaluation evidence |
| [Research Notebook](https://othmanayari049-wq.github.io/reveal-em-poc/#/research) | Research hypotheses, rejected directions, and identifiability challenges |
| [Reproducibility](https://othmanayari049-wq.github.io/reveal-em-poc/#/reproducibility) | Evaluation context and disclosures |

## Evaluation snapshot

The website reports results on five predeclared held-out simulated practice seeds.

| Metric | Reported value |
| --- | --- |
| Hidden parameters | 18 |
| Mean held-out practice score | 0.5342 |
| Score range | 0.485–0.613 |
| Acquisitions per evaluated seed | 146 |
| Permitted acquisitions | 3,000 |
| Acquisition budget used | 4.87% |

The budget percentage is calculated as 146 / 3,000 × 100, rounded to two decimal places. It measures acquisition count only and does not quantify electron dose, energy consumption, or elapsed time.

## Scientific limitations

- Results come from simulated practice cases. They do not establish performance on a physical microscope or the official secret evaluation.
- Some parameter directions remain difficult to constrain from available observations. Similar predicted images can arise from different parameter settings.
- The website describes uncertainty intervals as provisional and uncalibrated.
- The public visualization layer does not contain or modify the frozen scientific solver.

## Access and local viewing

Open the [live platform](https://othmanayari049-wq.github.io/reveal-em-poc/) in a modern browser. The navigation menu provides direct access to the laboratory, results, research notebook, and reproducibility sections.

To inspect the website locally, clone this repository and serve its static files from the repository directory using a local HTTP server.

```bash
git clone https://github.com/othmanayari049-wq/reveal-em-poc.git
cd reveal-em-poc
python -m http.server 8000
```

Then open http://localhost:8000/ in your browser. Stop the server with Ctrl+C.

## Challenge context

- [Official Machine Learning for Microscopy Hackathon 3 site](https://kalinigroup.github.io/mic_hackathon_3/)
- [Titan 300 Level 1 challenge documentation](https://github.com/christophys/MLM3_Challenges/blob/7043f1dde98d5efa0c4d75bc4a541c51acc56750/titan_column_L1/README.md)

Event organizers and sponsors do not endorse or sponsor REVEAL-EM.
