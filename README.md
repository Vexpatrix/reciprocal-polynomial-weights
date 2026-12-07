# Schur stripping for reciprocal polynomial weights

**Daniel Duncan** · Independent Researcher · ORCID [0009-0007-4983-5980](https://orcid.org/0009-0007-4983-5980) · [Research website](https://danielduncanresearch.com/)

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24952390.svg)](https://doi.org/10.5281/zenodo.24952390) · [CC BY 4.0](LICENSE)

**Keywords** · Schur algorithm, Verblunsky coefficients, Fejér-Riesz factorization, snake polynomials, canonical moments, orthogonal polynomials on the unit circle (OPUC), Bernstein-Szegő measures, Chebyshev expansion, Gegenbauer polynomials, Jacobi polynomials, Bernstein ellipse

[Paper (PDF)](reciprocal-polynomial-weights.pdf) · [LaTeX source](reciprocal-polynomial-weights.tex)

## Abstract

Put u = (1 + cos θ)/2 and let P be a nonconstant polynomial with nonnegative coefficients and positive constant term. For the circle measure with density proportional to 1/P(u), one Schur step replaces P by a polynomial of degree one less whose coefficients are positive. The new coefficients are convolutions of moments of a positive measure on [0,1]. Iteration shows that the first deg P Verblunsky coefficients are negative and the outer spectral factor has positive coefficients. The formula extends to summable power series. Applications give Chebyshev expansions with nonnegative coefficients for exact snake polynomials and for orthogonal polynomials from reciprocal-polynomial modifications of Gegenbauer weights with parameter λ ≥ 0 and Jacobi weights with parameters (α, −1/2), α ≥ −1/2.

## Main results

**Theorem 1.** A Schur step preserves the reciprocal class with summable nonnegative power-series coefficients and positive constant term. For a polynomial denominator of degree m ≥ 1, the resulting denominator has degree m − 1 with every coefficient positive.

**Corollary 1.** For polynomial degree m, the first m Verblunsky coefficients are strictly negative and the normalized outer factor has positive coefficients through degree m. Summable series of infinite support give strict positivity at every index of the factor.

**Corollaries 2 and 3.** The theorem gives nonnegative Chebyshev coefficients for exact snakes of the indicated products of square-root polynomial majorants and for the stated reciprocal modifications of Gegenbauer and Jacobi weights.

## Building the paper

Run pdfLaTeX twice from the repository root. The release was checked with TeX Live 2025.

~~~sh
pdflatex -no-shell-escape -halt-on-error reciprocal-polynomial-weights.tex
pdflatex -no-shell-escape -halt-on-error reciprocal-polynomial-weights.tex
~~~

## Repository contents

| File | Contents |
| --- | --- |
| [reciprocal-polynomial-weights.pdf](reciprocal-polynomial-weights.pdf) | Approved manuscript |
| [reciprocal-polynomial-weights.tex](reciprocal-polynomial-weights.tex) | Main LaTeX source and bibliography |

## Citation

Cite the [Zenodo version of the manuscript](https://doi.org/10.5281/zenodo.24952390).

~~~bibtex
@misc{duncan2026reciprocalpolynomialweights,
  author    = {Duncan, Daniel},
  title     = {{Schur stripping for reciprocal polynomial weights}},
  year      = {2026},
  month     = dec,
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24952390},
  url       = {https://doi.org/10.5281/zenodo.24952390},
  keywords  = {Schur algorithm, Verblunsky coefficients, Fejér-Riesz factorization, snake polynomials, canonical moments, orthogonal polynomials on the unit circle (OPUC), Bernstein-Szegő measures, Chebyshev expansion, Gegenbauer polynomials, Jacobi polynomials, Bernstein ellipse},
  copyright = {Creative Commons Attribution 4.0 International}
}
~~~
