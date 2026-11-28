# Reproduction plan

[Back to the project](../README.md) · [Model](MODEL.md) · [Extensions](EXTENSIONS.md)

Use [Notebook 02](../notebooks/02_Evolution_and_Reproduction.ipynb). This is a work plan: no reproduction results are currently included.

## Calculation workflow

```mermaid
flowchart TD
    A[Read a figure caption and record settings] --> B[Construct the repeated-game payoff matrix]
    B --> C[Compute population payoffs without self-interaction]
    C --> D[Compute ordered fixation probabilities]
    D --> E[Build the transition matrix]
    E --> F[Solve for stationary frequencies]
    F --> G[Calculate cooperation]
    G --> H[Plot the parameter sweep]
    H --> I[Compare with the source and explain differences]
```

## Reproduction targets

The [preprint](https://arxiv.org/html/2007.11338v1) organises the main numerical results as follows. Confirm figure numbers, all panel settings and the required scope against the assigned version.

### Figure 3: opportunity cost

Vary ε and inspect how strategy frequencies and cooperation change. Compare the full strategy set against ALLC/ALLD/TFT. Begin here because it directly examines the saving from reduced checking.

**Deliver:** parameter grid, fixed settings, numerical outputs, matching plots and a short interpretation.

### Figure 4: length and importance

Reproduce the panels that vary r and γ. Record each panel's interaction length and use the appropriate axis scale. Keep the cost of checking separate from γ-scaled game payoffs.

**Deliver:** consistent panels that show how duration and game importance affect strategy success and cooperation.

### Figure 5: trustfulness and checking

Vary p under the stated cost settings. The source uses 1/p as a measure of trustfulness. A lower p means less frequent checking. Handle p = 0 separately because 1/p is undefined.

**Deliver:** comparisons that can identify both benefits and costs of reduced monitoring. Do not assume adding trust always improves cooperation.

## Validation gates

| Component | Check | Why it matters |
|---|---|---|
| Strategy rules | Hand-worked interaction traces | Detects timing and bookkeeping mistakes |
| Pair payoffs | Simple pairings agree with independent calculations | Tests the input to evolution |
| Population payoffs | Check k = 1 and k = N − 1 | Detects self-interaction/count errors |
| Fixation | At β = 0, every off-diagonal entry is 1/N | Establishes the neutral benchmark |
| Fixation | Compare selected entries with a second formulation | Detects sign and accumulation errors |
| Transitions | Nonnegative entries and rows summing to one | Validates probabilities |
| Stationary distribution | Nonnegative entries, sum one, and πM = π | Validates the long-run calculation |
| Cooperation | Derive the contribution of each strategy | Prevents equating cooperation with TUC frequency |
| Reproducibility | Fresh-kernel run matches saved outputs | Detects hidden state |

With five strategies there are 20 ordered invasions between different strategies. For the three-strategy baseline, rebuild the model using that strategy set. Removing two stationary entries and renormalising is not the same calculation.

## Evidence to retain

For each experiment, save the source figure/section reference, parameter values, grid, code revision, numerical results and plotting settings. If simulation is used, also record seeds, repetitions and uncertainty estimates. Deterministic analytical calculations do not need invented random-seed logs.

Keep raw measurements alongside the final plots. If results differ from the source, check conventions, numerical precision, parameters and paper versions before drawing a conclusion about the cause.

## Progress record

| Item | Status | Evidence |
|---|---|---|
| Strategy and payoff implementation | Pending | None yet |
| Evolutionary calculations | Pending | None yet |
| Figure 3 | Pending | None yet |
| Figure 4 | Pending | None yet |
| Figure 5 | Pending | None yet |

**Baseline completion:** documented checks pass, intended figures exist, and unresolved discrepancies are explicitly recorded. Figure resemblance alone does not complete reproduction.
