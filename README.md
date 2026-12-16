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
   Arrange six copies of $\mathbb{C}[z]/(z^d)$ in the off-diagonal positions of a $3\times3$ array. Successive isometric embeddings preserve rows and dual columns while the extended shifts converge in norm to an operator $T$. Joining cyclic nilpotent blocks allows a single polynomial to approximate independently prescribed multipliers divisible by $z^2$. Two additional coordinates per block control the constant and linear coefficients. Polynomial orbit estimates ensure that the three limiting rows are precisely the nontrivial closed invariant subspaces of $T$, yielding a double triangle lattice. Four finite tests force commutativity, and strong polynomial approximation establishes

$$
\overline{\mathbb{C}[T]}^{\mathrm{WOT}}
=\operatorname{Alg}\operatorname{Lat}T,
$$
giving a singly generated abelian Kadison–Singer algebra.
