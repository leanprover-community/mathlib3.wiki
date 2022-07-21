The purpose of this page is to list items from the [Missing undergraduate mathematics in mathlib](https://leanprover-community.github.io/undergrad_todo.html) that are expected to be rather easy to get. The structure of this file follows the undergrad list structure.

There is also another page listing [trivial targets](https://github.com/leanprover-community/mathlib/wiki/Undergrad-TODO-trivial-targets), and a page for [big missing theorems](https://github.com/leanprover-community/mathlib/wiki/Big-missing-undergraduate-theorems).

## Linear algebra

### Matrices

* [elementary row operations](https://en.wikipedia.org/wiki/Elementary_matrix#Operations)
* [elementary column operations](https://en.wikipedia.org/wiki/Elementary_matrix#Operations)
* [Gaussian elimination](https://en.wikipedia.org/wiki/Gaussian_elimination)
* [row-reduced matrices](https://en.wikipedia.org/wiki/Row_echelon_form#Reduced_row_echelon_form)


### Linear representations

* [irreducible representation](https://en.wikipedia.org/wiki/Irreducible_representation)
* [Schur's lemma](https://en.wikipedia.org/wiki/Schur%27s_lemma)
* examples: this is a bit vague, but it would be nice to have a couple of classical elementary examples of representation of finite groups. At least permutation representations and cyclic groups acting by rotations on a plane.


### Polynomial rings

* [relationship between the coefficients and the roots of a split polynomial](https://en.wikipedia.org/wiki/Vieta%27s_formulas) see [#14908](https://github.com/leanprover-community/mathlib/pull/14908), [#15008](https://github.com/leanprover-community/mathlib/pull/15008)
* [Newton's identities](https://en.wikipedia.org/wiki/Newton%27s_identities) see https://leanprover-community.github.io/mathlib_docs/ring_theory/polynomial/symmetric.html

### Field Theory

* [ℝ(X)-partial fraction decomposition](https://en.wikipedia.org/wiki/Partial_fraction_decomposition#General_result)   
* [ℂ(X)-partial fraction decomposition](https://en.wikipedia.org/wiki/Partial_fraction_decomposition#Statement)   

## Bilinear and Quadratic Forms Over a Vector Space

### Orthogonality

Note that we already have declaration whose docstring-pretend to be Sylvester's law of inertia, in
`linear_algebra.quadratic_form.real` but they do not prove that the number of 1 and -1 is independent of the basis.

* [Sylvester's law of inertia](https://en.wikipedia.org/wiki/Sylvester%27s_law_of_inertia)
* [real classification](https://en.wikipedia.org/wiki/Sylvester%27s_law_of_inertia)
* complex classification


### Endomorphisms

* [diagonalization of normal endomorphisms](https://en.wikipedia.org/wiki/Spectral_theorem#Normal_matrices)
* [simultaneous diagonalization of two real quadratic forms, with one positive-definite](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_spectral#Formalisation_alg%C3%A9brique)
* [polar decompositions in GL(n, ℝ)](https://en.wikipedia.org/wiki/Polar_decomposition)   
* [polar decompositions in GL(n, ℂ)](https://en.wikipedia.org/wiki/Polar_decomposition)   
                                                              
### Low dimensions

* classification of elements of $\mathrm{O}(3, \R)$


## Single Variable Real Analysis

### Numerical series

We've been postponing this for a long time because we have things about (unordered) infinite sums in topological groups, but
also because we couldn't decide whether series are necessarily index by ℕ or could use more general indexing sets.
Given that we only care about series for undergrad coverage, I think we should go with ℕ. Add a definition 
`convergent_series (u : ℕ → E) : Prop` where `E` is a real normed space, and prove everything in this context.

* [Convergence of real valued-series](https://en.wikipedia.org/wiki/Series_(mathematics)#Convergent_series)
* [summation of comparison relations](http://braise.univ-rennes1.fr/donnees/ParamHTML/S%E9ries%20num%E9riques/con/Sommation%20des%20relations%20de%20comparaison/cst.ps)
* [comparison of a series and an integral](https://en.wikipedia.org/wiki/Integral_test_for_convergence)
* [error estimation](https://en.wikipedia.org/wiki/Series_(mathematics)#Evaluation_of_truncation_errors)
* [absolute convergence](https://en.wikipedia.org/wiki/Absolute_convergence)
* [products of series](https://en.wikipedia.org/wiki/Cauchy_product)
* [alternating series](https://en.wikipedia.org/wiki/Alternating_series_test)

### Integration

* integral over a segment of piecewise continuous functions: we should probably state and prove that such function are (Lebesgue) integrable and their integral can be computed using Riemann sums.
* [antiderivatives](https://en.wikipedia.org/wiki/Antiderivative)
* [Riemann sums](https://en.wikipedia.org/wiki/Riemann_sum)
* [improper integrals](https://en.wikipedia.org/wiki/Improper_integral)
* [absolute vs conditional convergence of improper integrals](https://en.wikipedia.org/wiki/Conditional_convergence)
* [comparison test for improper integrals](https://mathbooks.unl.edu/Calculus/sec-5-11-comparison.html)

### Convexity

* [continuity and differentiability of convex functions](https://en.wikipedia.org/wiki/Convex_function#Functions_of_one_variable)

