# Trusting Intelligent Machines

A group project for **INFO-F409: Foundations of Multi-Agent Learning**, reproducing and investigating:

> **When to (or not to) trust intelligent machines: Insights from an evolutionary game theory analysis of trust in repeated games**
>
> The Anh Han, Cedric Perret and Simon T. Powers (2021). *Cognitive Systems Research*, 68, 111–124.
>
> [Published paper](https://doi.org/10.1016/j.cogsys.2021.02.003) · [Author preprint](https://arxiv.org/abs/2007.11338)

**Current stage: project planning and notebook scaffolding.** The notebooks contain explanations, implementation tasks and checks. Research functions, reproduced figures and extension results are still to be developed by the team. The presentation is maintained separately and is excluded from this repository.

## Contents

- [The question](#the-question)
- [An example with numbers](#an-example-with-numbers)
- [Components of the model](#components-of-the-model)
- [What we plan to reproduce](#what-we-plan-to-reproduce)
- [Possible work beyond the paper](#possible-work-beyond-the-paper)
- [Repository guide](#repository-guide)
- [Getting started](#getting-started)
- [Work plan](#work-plan)
- [Sources and AI assistance](#sources-and-ai-assistance)

## The question

Checking whether a partner cooperated can take time and effort. Trust lets an individual check less often, saving some of that cost. It also gives an opportunistic partner more time to exploit them.

The paper models this trade-off using repeated Prisoner's Dilemma interactions and evolutionary game theory. We will keep two questions separate:

1. **When does trust succeed?** How often does the population use the trust-based cooperative strategy, TUC?
2. **When does trust help cooperation?** How does overall cooperation change when trust-based strategies are available?

The model offers theoretical insights relevant to human–machine interactions. It does not directly measure the behaviour of real users or deployed AI systems.

## An example with numbers

![A user builds trust in an AI assistant, checks less often, and risks exploitation. Seven cooperative rounds cost 1.75 points to check continuously versus 1 point in expected checking cost after trust.](assets/illustrations/trust-scenario.png)

Imagine a shopping assistant repeatedly recommending products. The user checks whether each recommendation serves their needs. A helpful recommendation represents cooperation, and a deliberately poor deal represents defection. This is an analogy for the strategic model, not an empirical claim about AI intentions.

**Cost-saving example:** assume both players cooperate throughout seven rounds, earning the focal player 1 point per round before checking costs. A check costs 0.25 points. After three verified cooperative rounds, the trusting player checks with probability 0.25 per remaining round.

| Over seven cooperative rounds | Check every round | Trust after round 3 |
|---|---:|---:|
| Reward before checking costs | 7 | 7 |
| Checks | 7 | 3 + 4 × 0.25 = 4 in expectation |
| Checking cost | 1.75 | 1.00 in expectation |
| Total net payoff | 5.25 | 6.00 in expectation |

The **expected saving is 0.75 points**, provided cooperation continues. These are cumulative payoffs for a short teaching example; the paper's payoff matrix uses interaction averages. The illustration's exploitation scene describes a different possible outcome from this all-cooperative calculation.

**The problem:** if the partner defects while the trusting player cooperates, the paper's baseline stage-game payoffs give the trusting player −1 and the defector +2, before checking costs. Reduced checking can delay detection. The project investigates how this trade-off changes which strategies spread and how much cooperation occurs.

Random checking means an average frequency, not a guarantee of one check in every four rounds. This calculation illustrates the mechanism; it is not a reproduced experiment.

## Components of the model

![Illustrated roadmap: five strategies, repeated encounters, pair payoffs, evolution in a population of 100, and long-run trust and cooperation outcomes.](assets/illustrations/model-roadmap.png)

The avatars represent behavioural rules, not fixed human or machine categories. The population illustration is symbolic. The 1% value is the neutral fixation benchmark, not a measured outcome.

| Strategy | Main rule |
|---|---|
| **ALLC** | Always cooperate. |
| **ALLD** | Always defect. |
| **TFT** | Cooperate first, then copy the partner's previous action. |
| **TUC** | Begin as TFT, then cooperate with occasional checking once the trust threshold is reached. Return to TFT after detecting defection. |
| **TUD** | Begin as TFT, then defect once the trust threshold is reached. |

The paper defines trust level using accumulated cooperative moves minus defective moves by the partner. Checking probability, trust threshold and selection strength have different roles. See the [model guide](docs/MODEL.md) for the parameter map, interaction diagram and implementation decisions.

## What we plan to reproduce

Figure numbering below follows the **author preprint**. Confirm the assigned version and project brief before fixing the final scope.

| Target | Main change | Evidence to produce | Status |
|---|---|---|---|
| Figures 1–2 | Illustrative strategy interactions | Hand-checked traces that clarify trust and exploitation | Planned supporting checks |
| Figure 3 | Checking cost ε | Strategy frequencies and cooperation with/without trust strategies | First reproduction target |
| Figure 4 | Interaction length r and game importance γ | Matched panels showing the role of duration and stakes | Planned |
| Figure 5 | Checking frequency p across cost settings | Savings from checking less versus vulnerability to exploitation | Planned |

The comparison uses five strategies versus the three-strategy baseline **ALLC, ALLD and TFT**. Each model needs its own stationary calculation.

We will compare numerical values, qualitative trends and parameter settings. Matching a figure's visual appearance alone is insufficient. Details and completion criteria are in the [reproduction guide](docs/REPRODUCTION.md).

## Possible work beyond the paper

Our main candidate is **imperfect checking**: a check may fail to detect a defection. Introduce detection accuracy q while keeping p as the probability of performing a check. The extension should recover the original model when q = 1.

![Imperfect detection example: of 100 defection opportunities, 25 are checked on average; with 80% detection accuracy, 20 are detected and 5 are missed.](assets/illustrations/imperfect-detection.png)

For illustration, p = 0.25 and q = 0.80 give a detection probability of p × q = 0.20 per opportunity. The counts are expectations over 100 comparable opportunities with defection present, not a population composition or one uninterrupted evolving interaction. The baseline is recovered at q = 1.

Other possibilities include checking how sensitive the findings are to population size or selection strength, or relaxing the rare-mutation assumption. These are **candidate investigations**, not completed work or claims of novelty. Frequent-mutation simulations would require substantially more implementation than the current reduced model.

See the [extension guide](docs/EXTENSIONS.md) for questions, controls, expected effort and decision criteria.

## Repository guide

```text
.
├── README.md
├── requirements.txt          # Notebook-reading and validation tools
├── assets/illustrations/     # Generated educational images and exact prompts
├── docs/
│   ├── MODEL.md              # Components, strategies and parameters
│   ├── REPRODUCTION.md       # Figure targets, workflow and checks
│   └── EXTENSIONS.md         # Candidate additions and experiment design
└── notebooks/
    ├── README.md             # Order, purpose and handoffs
    ├── 01_Understanding_the_Model.ipynb
    ├── 02_Evolution_and_Reproduction.ipynb
    └── 03_Extension_and_Presentation.ipynb
```

## Getting started

Read the notebooks directly on GitHub, or open them locally:

```bash
git clone https://github.com/syedmouaazfarrukh/trusting-intelligent-machines.git
cd trusting-intelligent-machines
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab notebooks
```

On Windows, activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell. Use Python 3.11 or newer.

Begin with **Notebook 01**. Its code cells are intentionally comment-only placeholders. Running them successfully does not validate a research implementation. Add numerical dependencies as the team writes the implementation, then record a reproducible environment.

## Work plan

| Stage | Deliverable | Completion condition |
|---|---|---|
| Understand | Strategy rules and short interaction traces | Everyone can explain the timing and costs |
| Implement | Pair-payoff and evolutionary calculations | Independent examples and numerical checks agree |
| Reproduce | Figures and parameter records | Agreements and differences are documented |
| Investigate | One justified extension | Baseline recovery and matched comparisons pass |
| Explain | Critical interpretation and presentation | Each claim points to evidence or an explicit assumption |

Suggested initial responsibilities: one member leads strategy/payoff work, one leads evolutionary calculations, and one prepares experiment settings and figure comparisons. All members review the model and conclusions. Names and workload remain for the team to agree.

**Immediate next step:** confirm the assigned paper version and figure requirements, then work through TUC–TFT and TUC–TUD interactions by hand.

## Sources and AI assistance

Model descriptions and initial figure mapping use the [author preprint](https://arxiv.org/html/2007.11338v1), especially Sections 2–3. The [published article](https://doi.org/10.1016/j.cogsys.2021.02.003) remains the bibliographic reference. We will record any version differences that affect reproduction.

AI assistance was used to prepare the explanatory text, notebook structure, documentation and image-generated educational illustrations in this starter repository. The exact image prompts and arithmetic notes are recorded in [the asset guide](assets/illustrations/README.md). Research implementation is left to the team. Maintain an accurate record of further assistance and follow the course's disclosure requirements. These documents describe proposed work, not completed experimental results.
