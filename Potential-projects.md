This is a rough list (initially inspired by the Orsay meeting) of mathematics that we'd like to see in Lean, and that should be not-too-hard from where we are now.

Maybe a good workflow is something like: idea -> this list -> coding -> write documentation -> PR to mathlib?

# Analysis
* ~~trigonometric functions, `π` ([see also](https://github.com/leanprover/mathlib/pull/41)) ([major progress by Chris](https://github.com/leanprover/mathlib/pull/386))~~
* ~~integrals on measure spaces~~
* ~~Bochner integrals~~
* ~~Fréchet derivatives~~
* Stone-Weierstrass
* ~~smooth manifolds~~

# Linear algebra
* ~~finite dimensional vector spaces ([UROP](https://github.com/ImperialCollegeLondon/xena-UROP-2018/tree/master/src/finite_dimensional_vector_spaces))~~
* ~~matrices (work done by Ellen Arlt [here](https://github.com/ImperialCollegeLondon/xena-UROP-2018/blob/master/src/xenalib/Ellen_Arlt_matrix_rings.lean))~~
  * links to linear maps (work done by Blair Shi and Keji Neri [here](https://github.com/ImperialCollegeLondon/xena-UROP-2018/blob/master/src/finite_dimensional_vector_spaces/linear_map.lean))
  * ~~determinant and trace (work done by Keji Neri [here](https://github.com/ImperialCollegeLondon/xena-UROP-2018/blob/master/src/xenalib/Keji_further_matrix_things.lean))~~
  * ~~Cayley--Hamilton~~
  * Gaussian elimination
* tensor and exterior algebra (note [Kenny Lau's work on tensor products](https://github.com/kckennylau/Lean/blob/master/constructive_tensor_product.lean))
* classification of quadratic forms by signature
* ~~[Ellenberg-Gĳswĳt](https://arxiv.org/abs/1605.09223) ([Johannes](https://github.com/johoelzl))~~

# Galois theory
* ~~field homomorphisms are injective~~
* splitting fields ([community](https://github.com/leanprover-community/mathlib/tree/splitting_fields))
* finite fields
  * e.g. as splitting fields for `x^(p^k) - x`
* finite extensions

# Number theory
* ~~Quadratic reciprocity ([Chris](https://github.com/dorhinj)) (this has been PR'ed!)~~
* Number fields (waiting for module refactoring)
* Adeles (see [former issue](https://github.com/leanprover/mathlib/issues/40))

# Commutative algebra
* PIDs (definition is in mathlib, by Chris)
* Smith normal form (do Gaussian elimination first!) and the structure theorem for modules over a PID
* Noetherian rings
  * ~~Noetherian modules over Noetherian rings ([community](https://github.com/leanprover-community/mathlib/tree/noetherian))~~
  * ~~Hilbert basis theorem ([Kevin](https://github.com/leanprover-community/mathlib/tree/kmb_hilbert2/data); waiting for module refactoring)~~
* ~~Perfectoid spaces (needs Noetherian rings plus Patrick/Johannes's work on completions and plenty more).~~

# Category theory
* ~~limits/colimits ([Scott](https://github.com/semorrison))~~
* sheaves (being [actively worked on by Bhavik](https://github.com/b-mehta/topos))
* enriched categories
* ~~'concrete' categories~~
* ~~adjunctions~~

# Algebraic topology
* connectedness ([UROP](https://github.com/ImperialCollegeLondon/xena-UROP-2018/tree/master/src/Topology/Material) -- see connected_spaces, path_connectedness and local_connectedness files)
* fundamental groups (higher homotopy groups?) ([UROP](https://github.com/ImperialCollegeLondon/xena-UROP-2018/blob/master/src/Topology/Material/fundamental_group.lean), [Reid](https://github.com/rwbarton/lean-homotopy-theory))
* singular/cellular/... homology ([Johan](https://github.com/leanprover/mathlib/pull/144))
* Brouwer fixed point theorem
* Eilenberg–Steenrod axioms
* suspensions, mapping spaces, loop spaces
* `O(n)` is homotopy equivalent to `GL(n)`

# Longer term
* some representation theory?
* some Lie theory?
* simplicial sets are a model category
* Bott periodicity
* https://mathoverflow.net/questions/311071/which-mathematical-definitions-should-be-formalised-in-lean
