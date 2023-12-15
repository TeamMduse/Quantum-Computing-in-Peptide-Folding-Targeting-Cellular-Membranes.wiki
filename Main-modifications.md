
# Methodology:

As in the work we will use as a reference [[7](https://iopscience.iop.org/article/10.1088/2058-9565/ace54a/meta), [8](https://www.nature.com/articles/s41534-021-00368-4)], we have approached the peptide folding problem at interfaces through a classical Hamiltonian approximation combined with a quantum variational algorithm. In our approach, amino acid chains are modelled as a polymer of N monomers in a tetrahedral lattice. We use a coarse-grained model to represent the amino acids through spheres interacting with each other through a Miyazawa Jernigan (MJ) potential [[9](https://pubs.acs.org/doi/pdf/10.1021/ma00145a039), [10](https://www.sciencedirect.com/science/article/pii/S002228369690114X)]. The main difference between our work and other recently published work addressing the folding of amino acid chains by quantum computation [[7](https://iopscience.iop.org/article/10.1088/2058-9565/ace54a/meta), [8](https://www.nature.com/articles/s41534-021-00368-4)] is that we have introduced an interface model in our calculations, considering the impact of the difference in polarity of the two media on the final structure of the molecule. For this we start from the code recently made public by IBM [[12](https://github.com/qiskit-community/qiskit-research/blob/main/docs/protein_folding/protein_folding.ipynb)], which we will modify to suit our objectives. to suit our objectives.


# Main modifications made to the IBM code:

## Defining the degree of hydrophobicity of natural amino acids:

The interaction between the amino acids and each of the phases will be approximated by a contribution to the Hamiltonian proportional to the degree of hydrophobicity of the different amino acids. There are different alternatives for these parameters, but in this work we opt for the proposal of Fauchere and Pliska [[11](https://pascal-francis.inist.fr/vibad/index.php?action=getRecordDetail&idt=PASCAL83X0474336)], which we have already used in previous works with good results [[13](https://www.sciencedirect.com/science/article/pii/S2001037022000320)]. Thus, the first important modification in the code is the definition of a dictionary with the parameters of table 1, as well as the modification of the total Hamiltonian, which contains both the interaction between the spheres representing the amino acids and the interaction of these with the medium and the conformational restrictions due to considerations of the tetrahedral model, chirality and particle superposition. To this Hamiltonian we add an interaction term with the medium proportional to its degree of hydrophobicity and other terms that we will describe in the following sections.




| 3-letter code | 1-letter code | Hydrophob.    |  Behaviour    |
| ------------- | ------------- | ------------- | ------------- |
| ASP           |      D        |   -0.77       |  Neg. charged |
| GLU           |      E        |   -0.64       |  Neg. charged |
| LYS           | K             | -0.99         | Pos. charged  | 
| ARG           | R             | -1.01         | Pos. charged | 
| HIS           |  H            |  0.13         | Pos. charged | 
| GLY           |   G           | 0.00          | Nonpolar      | 
| ALA           |  A            | 0.31          | Nonpolar      | 
| VAL           |  V            | 1.22          | Nonpolar      | 
| LEU            | L             | 1.70          | Nonpolar      | 
| ILE            | I             | 1.80          | Nonpolar      | 
| PRO            |  P          |  0.72           | Nonpolar     | 
| MET | M | 1.23 |  Nonpolar | 
| PHE | F | 1.79 | Aromatic | 
| TRP | W | 2.25 | Aromatic |
| TYR | Y | 0.96 |  Aromatic (polar) | 
| THR | T | -0.04 | Polar | 
| SER | S | 0.26 | Polar  | 
| CYS | C | 1.54 | Polar  | 
| ASN | N | -0.60 | Polar | 
| GLN | Q | -0.22 | Polar | 

   





## Definition of the displacement vector along a specific axis:

To assess how the two different phases affect peptide folding, we need to establish the specific location of each amino acid with respect to the plane that separates them. To this end, we have adapted the code to generate a set of relative displacements, using as a reference the position of the first amino acid, which is kept constant. This adjustment gives us the flexibility to modify both the initial position of the reference amino acid and the orientation of the second amino acid with respect to the plane between the two phases in each simulation, thus facilitating a detailed exploration of how these variations influence the three-dimensional structure of the peptide. With this strategy, we can discern which phase each amino acid is in based on the sign of its in-plane displacement, allowing for a more accurate and efficient representation of its behaviour in different interfacial contexts. interfacial contexts.

## Definition of the interface separation plane:

To facilitate a more accurate simulation of the interaction between two media of different polarity without significantly increasing the computational demand, especially without requiring more qubits in the formulation of the Hamiltonian, we have established a finite interface.

The energy associated with this interface is calculated using the following strategy: we multiply the phase-specific interaction (according to the parameters given in table 1) by a seventh-degree polynomial approximation (Chebyshev approximation) of the sign function (eq. 1), which reasonably describes the sign function in the interval [-9,9] and is directly applicable to the operators in which the Hamiltonian is expressed (see figure 2). The sign of the displacement identifies each of the phases and by multiplying this sign by the degree of hydrophobicity, we obtain positive or negative energy values depending on which side of the interface plane we are on. of the interface plane.


   $f(x) = 0.48175 x − 0.0182 x^{3} + (2.95· 10^{−4})x^{5} − (1.56 · 10^{-6}) x^{7}$

The Chebyshev polynomial approximation to the sign function gives us an almost linear transition in a zone of approximately 4 Ångströms (Å) between the two phases, specifically in the interval [-2,2]. Beyond this point, the value remains almost constant. We chose this approach because of the impracticality of directly applying a step function or a discontinuous sign function to the operators that determine the displacement of each amino acid with respect to the interface plane, prior to the measurement of the qubit state. On the other hand, an abrupt transition would be unrealistic, considering that interfaces in aqueous solutions have a considerable roughness, which has been estimated to be between 3 and 5 Å by neutron reflectometry measurements. This value is slightly larger than the diameter of a water molecule. Therefore, our approach to the interface is not only realistic, but also computationally efficient.

![sign_function(1)](https://github.com/DanielCondeTorres/Quantum-Quirks-Unraveling-Protein-Folding-Through-an-Advanced-Interface./assets/117435891/f001a9ed-385e-44e6-8f1a-67e22b46cb5a)
Figure 2: Chebyshev polynomial approximation of degree 7 to the sign function.

## Definition of the axis perpendicular to the interface and the hydrophobicity gradient between the two phases:

To implement the adaptations proposed in the previous points effectively, two key elements need to be specified in the code: the hydrophobicity gradient and the axis representing the transition in amino acid affinity towards each medium. These elements not only characterise the divergence between the two environments under consideration, but also establish the orientation of the plane along which this change in properties materialises. We have incorporated these two dimensions into the code, making it more versatile and adjusting it to the objectives initially proposed for this project. These changes allow us, on the one hand, to simulate a homogeneous environment, observable when the hydrophobicity gradient is zero; and on the other hand, it facilitates the analysis of an interface where the media exhibit different degrees of similarity. The conscious choice of the transition axis is critical in this process, dictating the initial orientation of the first two amino acids with respect to the plane of the interface, which remain constant throughout each simulation.
