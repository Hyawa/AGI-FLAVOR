# AGI FLAVOR

**AGI FLAVOR: A Hybrid Cognitive Architecture for General-Purpose Domestic Humanoid Robotics**

Lucas Richard dos Santos Silva — December 2026

Architecture and position paper made available for **peer review** in PDF format.

> **Note for reviewers:** This is a theoretical architecture paper. No empirical results are claimed; the text states testable hypotheses (H1–H4), a typed JSON contract, a validation plan, and falsification criteria.

## Preprint for peer review

[`preprint.pdf`](preprint.pdf)

This repository publishes only the PDF — the LaTeX sources are kept locally and are not versioned, to keep sharing and collaborative evaluation simple.

## Languages

- [English](README.md) (main)
- [Português](README.pt.md)
- [Español](README.es.md)
- [中文（简体）](README.zh.md)
- [Français](README.fr.md)

## Contents of the paper

- **Architecture (Section 3):** formal formulation of $\mathcal{A} = (\mathcal{S}_2, \mathcal{S}_1, \mathcal{M}, \mathcal{J}, \Pi, \mathcal{K})$, separating asynchronous deliberation (0.5–1 Hz) from local control (30–50 Hz).
- **JSON Contract (Section 4):** typed, auditable interface between deliberation and action, with an embedded success criterion.
- **Learning without continuous retraining (Section 5):** a multimodal judge consolidates experience into episodic memory, separating cognitive learning from motor learning.
- **Testable hypotheses (Section 3.2 and Section 7):** H1 (decoupling), H2 (amortization through memory), H3 (closed-loop improvement), H4 (safety enforced by the local kernel).
- **Validation roadmap (Section 7):** phases, baselines, ablations, metrics, and falsification criteria.

---

**Footnote — Citation:** you are welcome to cite this work in your own research and articles, provided that you credit the author and reference this preprint.

To cite it in LaTeX, add the following entry to your `.bib` file:

```bibtex
@misc{silva2026agiflavor,
  author       = {Lucas Richard dos Santos Silva},
  title        = {AGI FLAVOR: A Hybrid Cognitive Architecture for General-Purpose Domestic Humanoid Robotics},
  year         = {2026},
  month        = {dec},
  howpublished = {Preprint, https://github.com/Hyawa/AGI-FLAVOR}
}
```

Then reference it in your text with `\cite{silva2026agiflavor}`.
