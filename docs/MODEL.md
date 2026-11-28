# Model guide

[Back to the project](../README.md) · [Reproduction](REPRODUCTION.md) · [Extensions](EXTENSIONS.md)

This guide connects the paper's components to the work in [Notebook 01](../notebooks/01_Understanding_the_Model.ipynb). Rules and values follow [Sections 2–3 of the author preprint](https://arxiv.org/html/2007.11338v1). Confirm details against the assigned PDF.

## 1. Repeated interaction

Each round has two actions: cooperate (C) or defect (D). The row player's stage-game payoff is:

| Row player / partner | C | D |
|---|---:|---:|
| C | R | S |
| D | T | P |

The paper principally uses the donation game: R = b − c, S = −c, T = b and P = 0, with b > c > 0. Game importance γ scales the game payoffs. Checking cost ε must be accounted for separately.

## 2. How trust changes behaviour

```mermaid
flowchart TD
    A[Start an interaction as TFT] --> B[Observe the partner and update trust level]
    B --> C{Trust threshold reached?}
    C -- No --> D[Continue TFT behaviour]
    D --> B
    C -- Yes, TUC --> E[Cooperate and check with probability p]
    C -- Yes, TUD --> F[Switch to defection]
    E --> G{A check detects defection?}
    G -- No --> E
    G -- Yes --> H[Return to TFT behaviour]
```

This diagram summarises the mechanism. It does not settle the exact within-round update order, cost timing, or post-detection bookkeeping. Those must follow the payoff equations and documented implementation decisions.

Trust level is the difference between the partner's accumulated cooperative and defective actions. It is not automatically a count of consecutive cooperative rounds.

**Useful examples:** TUC–TFT explains cost savings. TUC–TUD explains delayed detection and exploitation. TFT–ALLD provides a simpler timing check.

## 3. Baseline parameter map

| Parameter | Meaning | Preprint default |
|---|---|---:|
| b, c | Benefit and cost of cooperation | 2, 1 |
| R, S, T, P | Stage-game payoffs | 1, −1, 2, 0 |
| γ | Game importance | 1 |
| r | Interaction length in the payoff expressions | 50 |
| θ | Trust threshold | 3 |
| p | Probability of checking after trust | 0.25 |
| ε | Checking opportunity cost | 0.25 |
| N | Population size | 100 |
| β | Selection strength | 0.1 |

**Three distinct controls:** θ determines when trust begins, p controls checking afterwards, and β determines how strongly payoff differences affect imitation. Do not reuse the parameters of a previous homework without checking this paper.

The text relates r to a random continuation probability, while its payoff expressions use r explicitly. Document the convention used for reproduction before comparing it with independently simulated interactions.

## 4. Evolution in the population

```mermaid
flowchart LR
    A[Population uses resident strategy] --> B[One mutant appears]
    B --> C[Payoffs influence imitation]
    C --> D{Mutant fate}
    D -- Disappears --> A
    D -- Takes over --> E[Population uses mutant strategy]
    E --> F[Next rare mutation]
    A --> F
```

The pairwise-comparison process favours copying higher-payoff strategies. Fixation probability summarises the chance that a single mutant eventually replaces the resident population. Under rare mutation, a small Markov chain tracks homogeneous population states.

Population payoffs exclude self-interactions in Equation 3. For k mutants, use the appropriate k − 1 or N − k − 1 count and divide by N − 1.

Define the matrix orientation explicitly: **row = resident, column = mutant**. This prevents silent transposition errors when building the transition matrix.

## 5. Outcomes to keep separate

- **Stationary frequency of TUC:** long-run time in the homogeneous TUC state.
- **Cooperation:** stationary-weighted cooperation over interactions within each state.
- **Payoff:** game gains after the model's cost accounting.

TUD initially cooperates before switching. Its contribution to cooperation is therefore not always zero. A larger TUC frequency and a larger total cooperation level are different claims.

## Implementation decisions to resolve

1. Exact action, observation and trust-update ordering.
2. Which rounds incur checking cost, including detection rounds.
3. Endpoint handling for p = 0 and interaction lengths near θ.
4. The assigned paper's payoff expressions versus any alternative interpretation.
5. A clear separation between reproduction conventions and proposed corrections or extensions.

Record decisions alongside hand-worked examples before constructing the full payoff matrix.
