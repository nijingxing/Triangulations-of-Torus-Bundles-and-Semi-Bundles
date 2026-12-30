# Finite Covers and Commensurability of Closed Sol 3-Manifolds

**Jingxing NI** · The Chinese University of Hong Kong  
Paper IV of IV · v1.6 · 30 December 2026 · Research preprint

This is the fourth and final paper in the series Triangulations of Torus Bundles and Semi-Bundles.

[English manuscript · 16 pages](Sol-Covers-v1.6-EN.pdf) · [XeLaTeX source](Sol-Covers-v1.6-EN.tex)

## Main claims

For a closed Sol 3-manifold M, let a_M(d) count connected degree-d covers up to isomorphism over M. We propose that, for all sufficiently large primes p, the count a_M(2p) exceeds a_M(2) precisely when p splits in the associated real quadratic field. This gives a criterion for commensurability. We also determine the maximum triangulation complexity among covers of each degree and the number attaining it. The finite discriminant test identifies integer candidates without asserting that each is realized by a matrix of the prescribed length.

## Reading the proof

Sections 1–5 develop the counting and length arguments independently of the exact complexity formula in Paper I. Sections 6–7 use that formula for the extremal counts and comparison with other torus bundles. Figure 2 distinguishes the input word from the output word in the change-of-lattice argument.

## AI contribution and verification status

**AI assistance.** OpenAI Codex developed substantial parts of the mathematical arguments, drafted and edited the manuscript, and assisted with computational checks.

**Lean 4.** A list of statements and a map of proof dependencies have been prepared for Lean 4. Formalization has not begun. No theorem in this release is presented as machine-verified.

**Independent verification.** Six internal AI-assisted reviews led to revisions, followed by a separate AI readability review. No complete external expert review or completed journal peer review has been documented. Full independent third-party verification is pending. The internal reviews examined proofs and cross-paper dependencies. The final readability pass examined the explanations and diagrams. Finite calculations cover only the cases tested.

I welcome reports of gaps, counterexamples and independent checks. Please identify the paper, version, page and statement so that the argument can be traced precisely.

## Files and citation

The source contains its figures and bibliography. Use XeLaTeX in this directory. Repeat the following command until the references and table of contents are stable.

```sh
xelatex -no-shell-escape -halt-on-error Sol-Covers-v1.6-EN.tex
```

Jingxing NI. *Finite Covers and Commensurability of Closed Sol 3-Manifolds*. Triangulations of Torus Bundles and Semi-Bundles, Paper IV of IV, v1.6. Preprint, 30 December 2026.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Please credit the author, identify the version and indicate any changes.
