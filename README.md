# Triangulations of Torus Bundles and Semi-Bundles

**Jingxing NI** · The Chinese University of Hong Kong  
Four research preprints · 30 December 2026

Four preprints on Anisov’s conjecture, minimal triangulations and finite covers. OpenAI Codex developed much of the proofs and text. Lean 4 preparation only. Six internal AI reviews and an AI readability review completed. Full independent third-party verification pending.

## The problem

How many tetrahedra does a closed torus bundle require? If $A$ is the monodromy, the proposed answer is

$$
c(M_A)=\max\{6,5+\ell(A)\},
$$

where $\ell(A)$ is the least distance that $A$ moves a vertex of the dual Farey tree. Paper I addresses Anisov’s conjecture. Papers II and III ask which triangulations attain the minimum and how one can move between them. Paper IV asks what the finite covers of a manifold reveal about its geometry.

## Manuscripts

| Paper | Title | Version | English files |
|---|---|---|---|
| [I](01-Anisov/README.md) | Anisov's Conjecture and the Complexity of Torus Bundles and Semi-Bundles | v1.7 | [PDF · 14 pp.](01-Anisov/Anisov-Torus-v1.7-EN.pdf) · [TeX](01-Anisov/Anisov-Torus-v1.7-EN.tex) |
| [II](02-Sol/README.md) | Classification and Enumeration of Minimal Triangulations of Closed Sol 3-Manifolds | v1.6 | [PDF · 32 pp.](02-Sol/Sol-Classification-v1.6-EN.pdf) · [TeX](02-Sol/Sol-Classification-v1.6-EN.tex) |
| [III](03-Nil/README.md) | Minimal Triangulations and Pachner Graphs of Nil Torus Bundles | v1.6 | [PDF · 22 pp.](03-Nil/Nil-Pachner-v1.6-EN.pdf) · [TeX](03-Nil/Nil-Pachner-v1.6-EN.tex) |
| [IV](04-Covers/README.md) | Finite Covers and Commensurability of Closed Sol 3-Manifolds | v1.6 | [PDF · 16 pp.](04-Covers/Sol-Covers-v1.6-EN.pdf) · [TeX](04-Covers/Sol-Covers-v1.6-EN.tex) |

## Reading order and scope

### I. Anisov's Conjecture and the Complexity of Torus Bundles and Semi-Bundles

We propose a proof of Anisov’s conjecture for orientable torus bundles and extend the formula to orientation-reversing monodromy. The proposed minimum number of tetrahedra is max{6, 5 + ℓ(A)}, where ℓ(A) is the least displacement of a vertex in the dual Farey tree. For torus semi-bundles the corresponding distance is measured between the fixed edge midpoints of two boundary reflections. A bound on connected orientable double covers explains how three successive doublings recover the constant term for infinite-order monodromy.

Sections 2–3 establish the construction and the linear lower bound. Sections 4–7 analyze the double-cover gap. The key local move in Section 6 takes place at the neighbouring bridge $y$. Section 8 combines the bounds for bundles and semi-bundles.

### II. Classification and Enumeration of Minimal Triangulations of Closed Sol 3-Manifolds

We propose a classification and enumeration of minimal triangulations of closed Sol 3-manifolds up to combinatorial isomorphism. For bundles, a normal fibre with four triangular discs leads to an interval on the monodromy axis and a pair of chords. For semi-bundles, the count comes from the two twisted ends and their symmetries. We argue that every minimal triangulation of a nonorientable Sol bundle is layered and that at least one begins with Burton’s specified six-tetrahedron product.

The table on page 3 explains which conclusions transfer to the original triangulation. Section 3 distinguishes height counts from colour counts. Figures 1 and 2 in Section 7 explain the equality argument. Sections 10–12 treat the semi-bundle case. The complexity formulas and several local arguments come from Paper I.

### III. Minimal Triangulations and Pachner Graphs of Nil Torus Bundles

For a unit shear L, the monodromies Lⁿ and −Lⁿ act identically on slopes and have the same minimum tetrahedron count, n + 5, for n ≥ 1. We propose a classification of their different minimal triangulations and compute their automorphism groups. At negative trace, connecting all minima by one-vertex Pachner moves requires two extra tetrahedra. We determine unrestricted distances for several families of pairs. In the final n = 9 example the distance remains either 14 or 16.

This paper uses Paper I and selected arguments from Paper II. Figures 2 and 3 describe the same negative-trace example. Section 7 separates octahedron moves from Pachner paths with a prescribed excess. Proposition 7.4 gives exact values under explicit overlap conditions.

### IV. Finite Covers and Commensurability of Closed Sol 3-Manifolds

For a closed Sol 3-manifold M, let a_M(d) count connected degree-d covers up to isomorphism over M. We propose that, for all sufficiently large primes p, the count a_M(2p) exceeds a_M(2) precisely when p splits in the associated real quadratic field. This gives a criterion for commensurability. We also determine the maximum triangulation complexity among covers of each degree and the number attaining it. The finite discriminant test identifies integer candidates without asserting that each is realized by a matrix of the prescribed length.

Sections 1–5 develop the counting and length arguments independently of the exact complexity formula in Paper I. Sections 6–7 use that formula for the extremal counts and comparison with other torus bundles. Figure 2 distinguishes the input word from the output word in the change-of-lattice argument.

## AI contribution and verification status

**AI assistance.** OpenAI Codex developed substantial parts of the mathematical arguments, drafted and edited the four manuscripts, and assisted with computational checks.

**Lean 4.** A list of statements and a map of proof dependencies have been prepared for Lean 4. Formalization has not begun. No theorem in this release is presented as machine-verified.

**Independent verification.** Six internal AI-assisted reviews led to revisions, followed by a separate AI readability review. No complete external expert review or completed journal peer review has been documented. Full independent third-party verification is pending. The internal reviews examined proofs and cross-paper dependencies. The final readability pass examined the explanations and diagrams. Finite calculations cover only the cases tested.

I welcome reports of gaps, counterexamples and independent checks. Please identify the paper, version, page and statement so that the argument can be traced precisely.

## Reproducing and citing the manuscripts

Each directory contains a standalone XeLaTeX source, its PDF and a paper-specific README. Figures and references are included in the source. Run XeLaTeX from the paper directory until cross-references stabilize. The individual READMEs give the command and citation.

Please cite the individual paper by author, title, series number, manuscript version and year. The version printed in each PDF identifies the text discussed here.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Please credit the author and indicate any changes.
