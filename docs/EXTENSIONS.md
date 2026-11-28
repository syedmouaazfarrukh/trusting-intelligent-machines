# Possible extensions

[Back to the project](../README.md) · [Model](MODEL.md) · [Reproduction](REPRODUCTION.md)

Use [Notebook 03](../notebooks/03_Extension_and_Presentation.ipynb) after validating a useful baseline. These ideas are candidates for discussion. Their originality and suitability for the assignment have not been established.

## Recommended candidate: imperfect detection

**Question:** how does trust change when checking can miss a partner's defection?

The paper assumes that checking can correctly reveal the partner's action (Section 2.3 of the [preprint](https://arxiv.org/html/2007.11338v1)). Add q as the probability of detecting an actual defection conditional on a check. Keep p as the probability of performing that check.

```mermaid
flowchart TD
    A[Partner defects after trust] --> B{Does TUC check?}
    B -- No, probability 1-p --> C[Defection remains undetected]
    B -- Yes, probability p --> D{Does the check detect it?}
    D -- No, probability 1-q --> C
    D -- Yes, probability q --> E[Detected defection triggers return to TFT]
    C --> F[Trust-based behaviour continues under the proposed rule]
```

This diagram assumes false negatives only. It is a proposed rule, not an implemented extension.

### Decisions before coding

- Does every attempted check incur the same cost, even when it misses a defection?
- Does a missed check leave trust unchanged or incorrectly count as evidence of cooperation?
- Are false alarms excluded?
- Does q apply only to TUC's post-trust checks or to all strategies that monitor? State this explicitly.
- What is the earliest round in which detection changes the next action?

If failed checks still cost ε, lowering q is not equivalent to simply lowering p: detection and expenditure are distinct.

### Controlled experiment

1. Write the hypothesis and expected mechanism.
2. Implement the agreed rule and verify exact recovery of the baseline at q = 1.
3. Compare a documented range of q values at matched p, ε, r, γ, N and β.
4. Measure TUC frequency and overall cooperation. Add a precisely defined checking-cost measure if useful.
5. Explain differences using interaction traces and the evolutionary outcomes.

A possible hypothesis is that poorer detection increases exposure to exploitation. The resulting population-level effect must be measured rather than assumed.

## Other options

| Candidate | Question | Work required | Main caution |
|---|---|---|---|
| Selection/population sensitivity | Do conclusions persist for other β and N? | Additional sweeps using the validated model | Check whether the paper or supplement already covers them |
| Alternative trust threshold | How does θ alter cost savings and exposure? | Controlled threshold sweep and endpoint checks | Verify novelty and distinguish from existing experiments |
| More frequent mutation | Do mixed populations change cooperation? | Individual-based simulation or a larger population-state model | More substantial implementation and validation |

Choose **one** focused extension first. These options are not a commitment to implement all of them.

## Decision process

```mermaid
flowchart LR
    A[Candidate question] --> B[Review paper and follow-up work]
    B --> C[Check assignment expectations]
    C --> D[Specify one controlled change]
    D --> E[Agree on feasible scope]
    E --> F[Implement and validate baseline recovery]
    F --> G[Compare and interpret]
```

## Evidence for an additional contribution

The report should distinguish the original model, the changed assumption, the reason for that change, the controls, the measured outcome and the limitations. Parameter sweeps may be useful sensitivity analysis without constituting a novel method. Describe the contribution at the level the evidence supports.
