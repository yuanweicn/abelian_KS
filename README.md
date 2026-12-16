# Abelian KS-Algebras

This repository documents ongoing research into the structure, and classification of **abelian KS-algebras** (Kadison–Singer algebras) in finite- and infinite-dimensional operator algebras.

## Current Progress

1. **Non-existence in Finite Dimensions ($n \geq 3$):**
   For $n \geq 3$, the full complex matrix algebra $M_n(\mathbb{C})$ contains **no abelian KS-algebras**.
   I will revised the proof.

2. **Existence in Infinite Dimensions:**
   For a separable infinite-dimensional Hilbert space $\mathcal{H}$, $\mathcal{B}(\mathcal{H})$ contains **non-trivial abelian KS-algebras**. These can be explicitly constructed via reflexive double triangle lattices.
   
   2.1 The abelian KS-algebra can be shown to be singly generated.
   #### Construction Strategy
Six copies of $\mathbb{C}[z]/(z^d)$ are arranged in the off-diagonal positions of a $3 \times 3$ block array. Successive isometric embeddings preserve the row subspaces and dual column subspaces, while the extended shift operators converge in norm to a bounded operator $T$. Coupling cyclic nilpotent blocks enables a single polynomial to approximate independently prescribed multipliers divisible by $z^2$, while two additional coordinates per block govern the constant and linear coefficients. Polynomial orbit estimates ensure that the three limiting row subspaces are precisely the nontrivial closed invariant subspaces of $T$, realizing a reflexive double triangle lattice. Finally, four finite-dimensional tests force commutativity, and strong polynomial approximation establishes
$$
\overline{\mathbb{C}[T]}^{\mathrm{WOT}} = \operatorname{Alg}\operatorname{Lat} T,
$$
yielding a singly generated abelian Kadison–Singer algebra.
