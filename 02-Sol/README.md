# Classification and Enumeration of Minimal Triangulations of Closed Sol 3-Manifolds

**Jingxing NI** · The Chinese University of Hong Kong  
Paper II of IV · v1.6 · 30 December 2026 · Research preprint

This is the second of four papers in the series Triangulations of Torus Bundles and Semi-Bundles.

[English manuscript · 32 pages](Sol-Classification-v1.6-EN.pdf) · [XeLaTeX source](Sol-Classification-v1.6-EN.tex)

## Main claims

We propose a classification and enumeration of minimal triangulations of closed Sol 3-manifolds up to combinatorial isomorphism. For bundles, a normal fibre with four triangular discs leads to an interval on the monodromy axis and a pair of chords. For semi-bundles, the count comes from the two twisted ends and their symmetries. We argue that every minimal triangulation of a nonorientable Sol bundle is layered and that at least one begins with Burton’s specified six-tetrahedron product.

## Reading the proof

The table on page 3 explains which conclusions transfer to the original triangulation. Section 3 distinguishes height counts from colour counts. Figures 1 and 2 in Section 7 explain the equality argument. Sections 10–12 treat the semi-bundle case. The complexity formulas and several local arguments come from Paper I.

## AI contribution and verification status

**AI assistance.** OpenAI Codex developed substantial parts of the mathematical arguments, drafted and edited the manuscript, and assisted with computational checks.

**Lean 4.** A list of statements and a map of proof dependencies have been prepared for Lean 4. Formalization has not begun. No theorem in this release is presented as machine-verified.

**Independent verification.** Six internal AI-assisted reviews led to revisions, followed by a separate AI readability review. No complete external expert review or completed journal peer review has been documented. Full independent third-party verification is pending. The internal reviews examined proofs and cross-paper dependencies. The final readability pass examined the explanations and diagrams. Finite calculations cover only the cases tested.

I welcome reports of gaps, counterexamples and independent checks. Please identify the paper, version, page and statement so that the argument can be traced precisely.

## Files and citation

The source contains its figures and bibliography. Use XeLaTeX in this directory. Repeat the following command until the references and table of contents are stable.

```sh
xelatex -no-shell-escape -halt-on-error Sol-Classification-v1.6-EN.tex
```

Jingxing NI. *Classification and Enumeration of Minimal Triangulations of Closed Sol 3-Manifolds*. Triangulations of Torus Bundles and Semi-Bundles, Paper II of IV, v1.6. Preprint, 30 December 2026.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Please credit the author, identify the version and indicate any changes.
