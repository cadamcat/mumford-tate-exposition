# The Mumford–Tate conjecture for abelian varieties: the period argument and its Lean formalization

An exposition of OpenAI's December 2026 proof of the Mumford–Tate conjecture for abelian varieties over number fields: the classical comparison between the Hodge and Galois groups, the period argument that descends connected dyadic monodromy and tests normality at Hecke points, four formulations of the equality, and the Lean route from the realization-system theorem to a standard statement.

[Read the article (PDF)](https://github.com/cadamcat/mumford-tate-exposition/releases/latest/download/mumford-tate-exposition-article.pdf) · [MathDB problem #332879](https://mathdb.com/p/332879) · [Lean formalization](https://github.com/cadamcat/mumford-tate-lean)

- Author: Yao Xu.
- Version: v1.2.0.
- Date: 26 December 2026.

## Status

OpenAI's manuscript *The Mumford–Tate conjecture for abelian varieties* (Theorem 1.1) claims a proof of the conjecture for every abelian variety over a number field and every prime ℓ; one step uses a theorem of the companion manuscript on monodromy and periods. The manuscripts are preprints, and we found no refereeing report. The standard statement `MumfordTateConjecture` is proved in [mumford-tate-lean](https://github.com/cadamcat/mumford-tate-lean) v1.0.0 (commit `8b94b8cc`), by the author of this exposition, from the realization-system theorem of OpenAI's Lean library (commit `0a7d702b`). The recorded build, run once on one large-memory machine, exited with status 0, and the transitive axioms of the theorem and of three framework results are `propext`, `Classical.choice` and `Quot.sound`. As of 26 December 2026 we know of no independent reproduction, and MathDB's record of 14 December 2026 shows no verification of the formalization. The exposition does not establish independent refereeing of the manuscripts, nor a machine check that the bridge's identifications match the standard objects beyond our clause-by-clause reading (Sections 3.3 and 7).

This exposition is not peer reviewed. Our contribution is the explanation, the comparison of the four formulations, and the Lean statement and bridge it describes. The mathematics of the proof is due to the authors cited. Developed with AI assistance.

## Changes in v1.2.0

- The four paragraph labels and the paragraph explaining them are gone. Each sentence now says whether it reports a manuscript, classical work, our Lean build or our reading; classical background is unmarked.
- Section 1 states once what is claimed, what we built and checked, and what we did not; Section 7 keeps the full build record.
- Short explanations in the manuscripts' own words precede the tensor and adelic comparison, the monodromy orbit estimate and the Hecke-point normalizer criterion (Section 5). Section 4 says why the descent comes first.
- Credits the manuscripts give and v1.0.0 left out: Commelin on products, Jossen on 1-motives, Vasiu and Ullmo–Yafaev on the centers, Zywina on the passage between primes, and Grothendieck and Chudnovsky on the periods of elliptic curves.
- Status lines carry dates (the build of 14 December 2026, MathDB's record of 14 December 2026); time-relative wording is gone.
- The text of v1.0.0 stays available in the [v1.0.0 release](https://github.com/cadamcat/mumford-tate-exposition/releases/tag/v1.0.0).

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
