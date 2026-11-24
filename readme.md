# Geometric Approach to Quantum Complexity

This folder contains the research work inspired by Nielsen's Work.

The idea  is to connect quantum complexity to geodesic on $SU(2^n)$.

## Ideas 

(From Claude)
Permuting qubits preserves body count (number of interacting qubits), so conjugation $U \mapsto PUP^{-1}$ is an isometry of Nielsen's metric, which is not true for Clifford conjugation. 
The fixed-point set of a group of isometries is a totally geodesic submanifold. 
So the permutation-invariant unitaries, the subgroup Mansky et al. 
study, with its $O(n^3)$ dimension, form a totally geodesic submanifold: geodesics inside it are geodesics of the full space. 
By the same argument Nielsen uses for Pauli geodesics, if the minimal geodesic between two permutation-invariant unitaries is unique, the symmetry maps it to itself, so it must lie inside the submanifold. 
That is a genuine dimensional reduction, from exponential to polynomial, with a rigorous bridge back to full circuit complexity. 
Framed as "restrict to the symmetric submanifold" rather than "quotient by the permutation group", this could be the core of the proposa

Some concrete things to anchor it. 
Two qubits is a good testbed, because optimal two-qubit circuits are fully understood through the KAK/Cartan decomposition, so numerical geodesics can be checked against known answers. 
The QFT is also a good benchmark: it has an $O(n^2)$-gate circuit, so its geodesic distance must be polynomial, and seeing how the geometry reflects that would be informative. 
For fault tolerance, the honest framing is that Solovay–Kitaev converts any continuous construction into a discrete gate set at polylogarithmic cost. 
The open question is whether geometry can say anything finer than that, such as about T-count specifically.
