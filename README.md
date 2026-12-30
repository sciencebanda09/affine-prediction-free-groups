# Phase Transitions in Affine Prediction on Free Groups

### A sharp comparison of finite-dimensional representations, prediction error, and entropy

**Shashank Dev** · **Jay Aditya** · **Hardit Singh**

Independent mathematical research preprint · 2026 · [Zenodo DOI](https://doi.org/10.5281/zenodo.25808374)

[Read the paper](spectral.pdf) · [Browse the LaTeX source](source/main.tex) · [Zenodo record](https://zenodo.org/records/25808375)

---

## Abstract

Assign independent fair signs to the vertices of a free group. Encode the configuration in a finite-dimensional Euclidean unit ball, requiring opposite signs at the identity to map at distance at least one. How accurately can nonexpansive affine maps predict the encoding after one generator step?

For rank b >= 2, the optimal worst-generator root mean square error equals (sqrt(2b-1)-1)/(2sqrt(b)) for b <= 6, and is strictly smaller for b >= 7. The same infimum holds for uniform error. Allowing expansion produces a single transition to equality in each higher rank. Writing q = 2b-1, the transition in operator norm is located at sqrt(q)/3 - (1436/3645)q^(-1/2) + Theta(q^(-3/2)).

The transition has an information cost. The paper determines the least relative entropy of a certifying sign law on the second shell from an iid law, as a function of the first correction. At the sharp correction, optimizing over all product laws still costs asymptotically 1/10 + (9/10) log(9/10) nats per generator. A parity constraint on row counts gives the lower bound, and a reweighted Poisson law attains it. At every finite rank above six, all exact certificates have the same one-site probabilities.

## Main contributions

- Determines the optimal prediction error in ranks two through six and proves strict improvement from rank seven onward.
- Locates the expansion transition and gives its first asymptotic correction.
- Characterizes the least relative-entropy cost of certifying the sharp correction.
- Proves rigidity of one-site probabilities for exact finite-rank certificates above rank six.
- Includes selected Lean formalizations and exact computational checks. These verify parts of the argument and do not formalize the complete paper.

## Mathematical framework

The paper studies measurable encoders of Bernoulli configurations on free groups into finite-dimensional Euclidean unit balls. Encoders must preserve a prescribed separation between configurations with opposite signs at the identity. Each generator acts on configurations, and an affine map predicts the encoded result. The objective is to minimize the worst-generator prediction error under an operator-norm constraint.

## Paper

[Download the manuscript](spectral.pdf)

## Authors

- **Shashank Dev** — Syntheta AI · [ORCID 0009-0008-7568-4036](https://orcid.org/0009-0008-7568-4036) · ctoshashank@synthetaai.com
- **Jay Aditya** — University of Windsor, CEO of Syntheta AI · Adityaj@uwindsor.ca
- **Hardit Singh** — Purdue University, COO of Syntheta AI · Sing2850@purdue.edu

## Citation

~~~bibtex
@misc{dev2026affineprediction,
  author = {Dev, Shashank and Aditya, Jay and Singh, Hardit},
  title = {Phase Transitions in Affine Prediction on Free Groups},
  year = {2026},
  note = {Preprint}
}
~~~

## Build from source

The source directory contains the paper, included LaTeX sections, and three PDF figures.

~~~powershell
cd source
pdflatex main.tex
pdflatex main.tex
~~~

The paper's Methodology subsection gives the author contribution and OpenAI Codex disclosure. It covers manuscript preparation and reference checks, proof development and review, and computational work including Lean formalization.
