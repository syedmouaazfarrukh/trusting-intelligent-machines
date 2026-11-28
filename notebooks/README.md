# Notebook guide

[Back to the project](../README.md)

Read and develop these notebooks in order. They are scaffolds containing explanations, tasks and validation criteria. All current code cells contain comments only.

| Notebook | Purpose | Expected handoff |
|---|---|---|
| [01 · Understanding the model](01_Understanding_the_Model.ipynb) | Research question, parameters, strategy rules and payoffs | Documented rules, hand-worked traces and a team-written payoff implementation |
| [02 · Evolution and reproduction](02_Evolution_and_Reproduction.ipynb) | Fixation, stationary frequencies, cooperation and figure reproduction | Checked calculations, parameter records, plots and discrepancy log |
| [03 · Extension and presentation](03_Extension_and_Presentation.ipynb) | Additional investigation, critical interpretation and report structure | Controlled comparison, evidence-based conclusions and presentation plan |

**Reading order:** 01 Understanding → 02 Reproduction → 03 Extension and interpretation → report and presentation.

For illustrated explanations, start with the [worked scenario](../README.md#an-example-with-numbers) and [model overview](../README.md#components-of-the-model).

## Working practices

- Keep explanations close to the relevant calculations.
- Record decisions instead of silently resolving ambiguities.
- Put reusable team-written functions in a shared module once needed. No shared module exists yet.
- Each completed notebook should load its dependencies explicitly and run from a fresh kernel.
- Never depend on variables left in memory by another notebook.
- Keep paper findings, our computed findings and hypotheses clearly separated.
- Record assistance accurately according to the course rules.

The presentation is maintained outside this repository. Notebook 03 includes its section mapping for reference.

## Opening locally

Follow the environment instructions in the [main README](../README.md#getting-started). The initial requirements support notebook editing and schema validation. Add research libraries and their tested versions when implementation begins.
