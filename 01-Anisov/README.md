# Anisov's Conjecture and the Complexity of Torus Bundles and Semi-Bundles

**Jingxing NI** · The Chinese University of Hong Kong  
Paper I of IV · v1.7 · 30 December 2026 · Research preprint

This is the first of four papers in the series Triangulations of Torus Bundles and Semi-Bundles.

[English manuscript · 14 pages](Anisov-Torus-v1.7-EN.pdf) · [XeLaTeX source](Anisov-Torus-v1.7-EN.tex)

## Main claims

We propose a proof of Anisov’s conjecture for orientable torus bundles and extend the formula to orientation-reversing monodromy. The proposed minimum number of tetrahedra is max{6, 5 + ℓ(A)}, where ℓ(A) is the least displacement of a vertex in the dual Farey tree. For torus semi-bundles the corresponding distance is measured between the fixed edge midpoints of two boundary reflections. A bound on connected orientable double covers explains how three successive doublings recover the constant term for infinite-order monodromy.

## Reading the proof

Sections 2–3 establish the construction and the linear lower bound. Sections 4–7 analyze the double-cover gap. The key local move in Section 6 takes place at the neighbouring bridge $y$. Section 8 combines the bounds for bundles and semi-bundles.

## AI contribution and verification status

**AI assistance.** OpenAI Codex developed substantial parts of the mathematical arguments, drafted and edited the manuscript, and assisted with computational checks.

**Lean 4.** A list of statements and a map of proof dependencies have been prepared for Lean 4. Formalization has not begun. No theorem in this release is presented as machine-verified.

**Independent verification.** Six internal AI-assisted reviews led to revisions, followed by a separate AI readability review. No complete external expert review or completed journal peer review has been documented. Full independent third-party verification is pending. The internal reviews examined proofs and cross-paper dependencies. The final readability pass examined the explanations and diagrams. Finite calculations cover only the cases tested.

I welcome reports of gaps, counterexamples and independent checks. Please identify the paper, version, page and statement so that the argument can be traced precisely.

## Files and citation

The source contains its figures and bibliography. Use XeLaTeX in this directory. Repeat the following command until the references and table of contents are stable.

```sh
xelatex -no-shell-escape -halt-on-error Anisov-Torus-v1.7-EN.tex
```

Jingxing NI. *Anisov's Conjecture and the Complexity of Torus Bundles and Semi-Bundles*. Triangulations of Torus Bundles and Semi-Bundles, Paper I of IV, v1.7. Preprint, 30 December 2026.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Please credit the author, identify the version and indicate any changes.
