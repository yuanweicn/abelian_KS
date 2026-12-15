# Abelian KS-Algebras

This repository documents ongoing research into the structure, and classification of **abelian KS-algebras** (Kadison–Singer algebras) in finite- and infinite-dimensional operator algebras.

## Current Progress

1. **Non-existence in Finite Dimensions ($n \geq 3$):**
   For $n \geq 3$, the full complex matrix algebra $M_n(\mathbb{C})$ contains **no abelian KS-algebras**.
   I will revised the proof.

3. **Existence in Infinite Dimensions:**
   For a separable infinite-dimensional Hilbert space $\mathcal{H}$, $\mathcal{B}(\mathcal{H})$ contains **non-trivial abelian KS-algebras**. These can be explicitly constructed via reflexive double triangle lattices.
   #### Construction Strategy
   We construct a reflexive double triangle through successive finite-dimensional enlargements. Four subspace tests, involving two coordinate axes and two graphs, enforce commutativity on a single atom, which suffices because every preserving operator is determined by its restriction to that atom. Simultaneously, we join cyclic nilpotent blocks and propagate lower bounds on matrix coefficients to ensure that no additional invariant subspaces arise in the limit. The resulting full preserving algebra is an abelian Kadison–Singer algebra with scalar diagonal. Finally, we realize the three atoms as graphs $G(0)$, $G(D)$, and $G(B)$, where $D$ is a fixed dyadic operator and $\|B\|$ is arbitrarily small.
