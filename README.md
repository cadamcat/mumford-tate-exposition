# The Mumford–Tate conjecture for abelian varieties: the period argument and its Lean formalization

An exposition of OpenAI's December 2026 proof of the Mumford–Tate conjecture for abelian varieties over number fields: the classical comparison between the Hodge and Galois groups, the period argument that descends connected dyadic monodromy and tests normality at Hecke points, four formulations of the equality, and the Lean route from the realization-system theorem to a standard statement.

[Read the article (PDF)](https://github.com/cadamcat/mumford-tate-exposition/releases/latest/download/mumford-tate-exposition-article.pdf) · [MathDB problem #332879](https://mathdb.com/p/332879) · [Lean formalization](https://github.com/cadamcat/mumford-tate-lean)

- Author: Yao Xu.
- Version: v1.0.0.
- Date: 23 December 2026.

## Status of each part

- **Paper claim:** OpenAI's manuscript *The Mumford–Tate conjecture for abelian varieties* (Theorem 1.1) proves the conjecture for every abelian variety over a number field and every prime ℓ. One step uses a theorem of the companion manuscript on monodromy and periods. The manuscripts are preprints; no refereeing report was found.
- **Lean:** the standard statement `MumfordTateConjecture` is proved in [mumford-tate-lean](https://github.com/cadamcat/mumford-tate-lean) v1.0.0 (commit `8b94b8cc`), by the author of this exposition, from the realization-system theorem of OpenAI's Lean library (commit `0a7d702b`). The recorded build exited with status 0, and the transitive axioms of the theorem and of three framework results are `propext`, `Classical.choice` and `Quot.sound`. The build ran once on one large-memory machine; there has been no independent reproduction. MathDB has not yet verified the formalization.
- **Not established here:** independent refereeing of the manuscripts, and a machine check that the bridge's identifications match the standard objects beyond the article's clause-by-clause reading (Sections 3.3 and 7).

Every paragraph of the article carries one of four labels: **Classical** (established literature, cited), **Paper claim** (asserted in a cited OpenAI manuscript, with section and page), **Proved in Lean (built and axiom-checked)** (a declaration of the released formalization, with the recorded build and axiom check), and **Interpretation** (our explanation or comparison).

This exposition has not been peer reviewed. Our contribution is the explanation, the comparison of the four formulations, and the Lean statement and bridge it describes. The mathematics of the proof is due to the authors cited. Developed with AI assistance.

## Sources

- OpenAI, the December 2026 manuscripts cited in the article's bibliography, published with the Lean library in [openai/math](https://github.com/openai/math) (commit `0a7d702ba75db81ba09de7600adeefcd637588c1`).
- The formalization: [cadamcat/mumford-tate-lean](https://github.com/cadamcat/mumford-tate-lean/tree/8b94b8cc9e0373a62f6c8957239a38a844401bb8), v1.0.0 (Lean v4.34.1, Mathlib `d13f23b723b8a846827a245b89c10fc7d3f11612`).

## Build

```bash
cd article
latexmk -xelatex main.tex
```

## Licences

- Article text and figures: [CC BY 4.0](LICENSE-CC-BY-4.0.txt).
- Third-party material keeps its rights; the quoted Lean statements in `article/generated/` are under the Apache License 2.0. See [THIRD_PARTY.md](THIRD_PARTY.md).
