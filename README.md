# Crystallization Learning

**Backpropagation-free continual learning of source trust and change in a partly deceptive world**

Yushin Jeon (colorAI) · preprint, December 2026 · [paper (PDF)](paper/crystallization_learning.pdf)

This repository contains the paper and the preregistration records behind its main claims. Source code is not public at this time.

## What it is

Crystallization learning is a learning method that uses no backpropagation at any stage. It is part of PNR, a small cognitive architecture built from scratch.

- Facts are first written to a **fast slot memory**.
- Patterns that are confirmed repeatedly are **crystallized** into slow cells in one step, without gradients.
- Only the k cells that win a competition learn, and only when something is surprising. High confidence makes a cell change less (metaplasticity). Sustained contradiction empties it.

Around this core, the learner adds a key projection learned by a two-compartment delta rule toward an apical target, a familiarity-gated **context router** that opens a new context instead of overwriting an old one, verification-counted **source trust** with a learned prior over source types, **change-point evidence combination** with a learned hazard rate, and a short Dawid–Skene-style re-entry.

## Main results (preregistered, fresh seeds, one shot each)

| Preregistration | What was tested | Result |
|---|---|---|
| CTX | Learning new contexts without forgetting old ones | retention 0.999 (worst seed 0.997); self-detected context within 0.002 of an oracle label; +0.28 over random context choice |
| EVID | Evidence combination vs. the same architecture trained by backpropagation (R0) | +0.017 / +0.006 / +0.007 accuracy (L = 256 / 1024 / 4096) |
| EVID2 | Change-aware trust counting | +0.033 / +0.033 / +0.026 over R0; fewer post-change errors |
| EVID3 | Intermediate-value trust (final configuration) | **0.828 / 0.838 / 0.843 vs. 0.794 / 0.810 / 0.813 for R0** (+0.028 to +0.034) |

All four verdicts passed. R0 had earlier been shown, also under preregistration, to be non-inferior on this task to a transformer with about 100 times more parameters.

**Limits, stated in the paper:** the main task is synthetic and was designed by the author; R0 is the author's own model; several components are hand-designed; transfer to real truth-discovery data is mixed (passes on stock quotes and restaurant status, no gain on flights, loses on package versions).

## Preregistration records

`preregistration/<NAME>/` holds, for each verdict:

- `PREREG_<NAME>.md`: the plan, fixed **before** the run. It covers the configuration, seeds and data ranges, pass criteria and predictions. The verdict and any post-hoc notes were only appended afterwards.
- `verdict_<name>.md`: the verdict table produced by the judging script.
- `<name>.sha256`: SHA-256 hashes of the frozen code copy. The run script refused to run if any file differed.

These files are published as they were written, without edits, so they are in Korean. In them, "사용자" (the user) refers to the author, and "세션" (session) refers to AI assistant sessions that carried out the work under the author's direction. They record who approved each step.

## Author contributions and use of AI tools

The research ideas are the author's own: the concept of crystallization learning, the PNR architecture and its guiding principle ("you don't need to know everything"), the choice of problems and the overall direction. AI coding and writing assistants were used under the author's direction to implement the code, to run and analyse the experiments, to help develop specific technical fixes, and to draft the text. The author reviewed the work and takes full responsibility for it.

## Citation

```
@misc{jeon2026crystallization,
  title  = {Crystallization Learning: Backpropagation-Free Continual Learning of Source Trust and Change in a Partly Deceptive World},
  author = {Jeon, Yushin},
  year   = {2026},
  note   = {Preprint}
}
```
