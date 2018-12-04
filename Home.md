Welcome to the dynQLMU1 wiki! Since I decided to reorganize the folder, I will
add documentation for better understanding what's going on. The series of codes
is meant to study the dynamics of U(1) Quantum Link Models in (2+1)-d. 

### CODES1

We start with the case, where we diagonalize the whole Hamiltonian without
any regard for the symmetries. The set of codes in the folder CODES1/ are
written to perform this. The main features of this set of programs are
listed below. 

***

1. bit-wise representation of the basis states. This is absolutely essential
   in terms of memory.

2. Fast gauge-invariant state counting, which can avoid a single jam point. 
   This works easily for 6x6, but becomes slow for 8x6. More details about 
   this is written in the code "construct.cpp". 

   It is possible to improve the algorithm for state counting to larger 
   lattices, but I don't have the time.

3. Filters basis states which have no flippable plaquettes, a somewhat 
   historical construct in this case. 

4. The whole Hamiltonian matrix (for arbritrary lambda) is constructed without 
   regard to symmetry.

5. In terms of diagonalization, it can work fast till ~32 spins using the Intel FEAST 
   routine. 

   My initial intent of using the FEAST was it's trivial parallelization which
   I thought would be very useful for larger lattices. I quickly became disappointed,
   but the subsequent discussions (see the [link](https://software.intel.com/en-us/forums/intel-math-kernel-library/topic/763139)), it became clear that I had not fully utilized the potential of FEAST. 
     
f) It remains to be understood why the time evolution is independent of the sign of the 
   lambda. 

***
### Calculations
***
1. calc_Oflip = #-of-flippable plaquettes/VOL of the eigenstate k = (1/V) < k | \sum_l O_l | k >;
   where O_l = 1(0) if the l-th plaquette is flippable (non-flippable). 

2. Locschmidt Amplitude and the Locschmidt Echo as defined in eq(6+7) of this [paper](https://arxiv.org/pdf/1709.07461.pdf). 
   Interestingly, note that historically the term has been used to the time reversibility in unitary
   quantum evolution in [as defined in Scholarpedia](http://www.scholarpedia.org/article/Loschmidt_echo).

***

### CODES2

***
  In this section, the results from the previous case is improved by using the global Winding Number
  symmetry. We summarize the salient points as follows:

1. There is a class WindNo, which has the basis states in a given Winding Number (Wx,Wy) sector. 

2. Two crucial features are important for a speed-up: once the basis states are obtained, sort them.
   This enables a binary search while building up the Hamiltonian, especially since unlike in the spin
   models, no clear pattern exists in the gauge invariant states.

3. In this version, the LAPACK routines are used for diagonalization instead of FEAST. Options for both
   dsyev and dsyevr are provided. The latter (dsyevr) uses the Relatively Robust Representation algorithm,
   which is faster, and uses less workspace. On stations with big RAM, one can go up to matrices of 
   size N ~ 8x10^4 in a few hours. Times will be reported later. 

4. A crucial bit which often causes chaos in the code is the conversion of the matrix in a COLUMN_MAJOR 
   representation. As of today (Oct 19, 2018), I am making sure that this is completely consistent 
   in the set of routines in CODES2. There are many subroutines for printing out the eigenvectors to 
   check this point, all have been checked. For more documentation, refer to the notes in these
   subroutines.

5. Non-trivial checks of the eigenvalues and eigenvectors are implemented. They involve acting the 
   Hamiltonian on the eigenvector and subtracting the eigenvalue. But since this requires O(N^3) time,
   this should be wisely implemented. An option is to randomly select a few eigenvectors and check them.

***
### Calculations
***
 1. total number of flippable plaquettes as described in the CODES1.

 2. Calculation of entanglement entropy, as described [here](https://github.com/cygnus2/dynQLMU1/blob/master/EntE_calc.pdf).

 3. The largest lattice I have tried with this code is 12x2 system. This has a Hilbert space of dimension
    D = 147579. Since we do a full diagonalization, this needs the storage of ~ (1.5 E 5)^2 ~ 2.25 E 10
    elements. With every element being 64 bits, this amounts to 1.4 E 12 bits = 180 G storage. Taking into
    account the space for the matrix, as well as the eigenvalues and eigenvectors, this code needs about
    350 GB of RAM.

    The code takes about 56000 mins ~ 6 days of running time ( using intel optimizations which used more
    number of processors, this amounted to 6 days of actual running time). 

    This size implies that with translational invariance, we can reach 14x2 (=56 spins) in 1-d and 
    6x6 (=72 spins) in 2-d.  