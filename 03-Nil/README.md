# Minimal Triangulations and Pachner Graphs of Nil Torus Bundles

**Jingxing NI** · The Chinese University of Hong Kong  
Paper III of IV · v1.6 · 30 December 2026 · Research preprint

This is the third of four papers in the series Triangulations of Torus Bundles and Semi-Bundles.

[English manuscript · 22 pages](Nil-Pachner-v1.6-EN.pdf) · [XeLaTeX source](Nil-Pachner-v1.6-EN.tex)

## Main claims

For a unit shear L, the monodromies Lⁿ and −Lⁿ act identically on slopes and have the same minimum tetrahedron count, n + 5, for n ≥ 1. We propose a classification of their different minimal triangulations and compute their automorphism groups. At negative trace, connecting all minima by one-vertex Pachner moves requires two extra tetrahedra. We determine unrestricted distances for several families of pairs. In the final n = 9 example the distance remains either 14 or 16.

## Reading the proof

This paper uses Paper I and selected arguments from Paper II. Figures 2 and 3 describe the same negative-trace example. Section 7 separates octahedron moves from Pachner paths with a prescribed excess. Proposition 7.4 gives exact values under explicit overlap conditions.

## AI contribution and verification status

**AI assistance.** OpenAI Codex developed substantial parts of the mathematical arguments, drafted and edited the manuscript, and assisted with computational checks.

**Lean 4.** A list of statements and a map of proof dependencies have been prepared for Lean 4. Formalization has not begun. No theorem in this release is presented as machine-verified.

**Independent verification.** Six internal AI-assisted reviews led to revisions, followed by a separate AI readability review. No complete external expert review or completed journal peer review has been documented. Full independent third-party verification is pending. The internal reviews examined proofs and cross-paper dependencies. The final readability pass examined the explanations and diagrams. Finite calculations cover only the cases tested.

I welcome reports of gaps, counterexamples and independent checks. Please identify the paper, version, page and statement so that the argument can be traced precisely.

## Files and citation

The source contains its figures and bibliography. Use XeLaTeX in this directory. Repeat the following command until the references and table of contents are stable.

```sh
xelatex -no-shell-escape -halt-on-error Nil-Pachner-v1.6-EN.tex
```

Jingxing NI. *Minimal Triangulations and Pachner Graphs of Nil Torus Bundles*. Triangulations of Torus Bundles and Semi-Bundles, Paper III of IV, v1.6. Preprint, 30 December 2026.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Please credit the author, identify the version and indicate any changes.
