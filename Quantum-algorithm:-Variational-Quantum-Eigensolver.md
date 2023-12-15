![vqe(1)](https://github.com/TeamMduse/Quantum-Computing-in-Peptide-Folding-Targeting-Cellular-Membranes/assets/73825210/350a17ee-9fd5-4b46-8950-c1198f578cbe)



Given a Hamiltonian H, the main way to obtain the possible energy values ​​of the system is to obtain its eigenvalues:

$$
det(H-\lambda I) = 0
$$

However, for very large matrices H, this process can be very expensive, and generally we will only be interested in the eigenvalue that corresponds to the state of minimum energy, without being interested in the rest.



The Variational Quantum Eigensolver (VQE) is a hybrid algorithm that merges classical and quantum techniques. In its simplest form, it is capable of determining the ground state energy of various quantum systems. One of its most prominent applications is in the realm of quantum chemistry, where classical simulation of molecular wavefunctions demands resources that grow exponentially with the molecule's size. Although significant quantum computational advancements in chemistry, fully leveraging quantum computing, are still a distant goal and rely on the development of large, fault-tolerant quantum computers, VQEs are already capable of accurately calculating the ground state energy of smaller molecules.

The condition of a quantum system is depicted by a wavefunction that has complex values. The system's energy correlates with the Hamiltonian operator, denoted as H, which is a matrix. This matrix's eigenvalues symbolize the potential energy states of the system. The lowest energy state, or the ground state, of the system is the eigenstate of the Hamiltonian corresponding to the smallest eigenvalue. The expected energy value in this state is equivalent to the ground state energy. This concept can be formulated as an equation.

$$
H\ket{\psi_g} = E_g\ket{\psi_g} \qquad E_g = \frac{\bra{\psi_g}H\ket{\psi_g}}{\bra{\psi_g}\ket{\psi_g}}
$$

So, the anticipated value of the energy in any state other than the ground state is always greater than or equal to the energy of the ground state.

$$
E_g \leq \frac{\bra{\psi}H\ket{\psi}}{\bra{\psi}\ket{\psi}}
$$


VQE utilizes this principle by parameterizing the quantum state that is used for calculating the energy expectation. It then iteratively adjusts these parameters on a classical computer to establish a close upper limit to the ground state energy. The VQE algorithm operates in the following manner:

- A quantum circuit, which is parameterized, prepares a tentative ground state using initial parameter values.
- A quantum measurement circuit then measures the energy expectation in this trial state.
- A classical optimization algorithm is employed to modify the parameters in a way that aims to reduce the energy expectation for the subsequent trial state.
- This process is repeated until the energy expectation stabilizes at a certain value, which is then regarded as an approximation of the ground state energy.

