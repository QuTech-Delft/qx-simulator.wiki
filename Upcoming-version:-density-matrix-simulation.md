**This page is a work in progress about a not-yet-released version of QX-simulator.**

The new simulator has a lot of new features, and the API has changed.
The overall direction is the handling of mixed states in a efficient manner, so that having to iterate a simulation is useless and in fact this feature has been removed. The new output of the simulator consists in different things:
- the (sparse) state vector, in case the simulation ends on a pure state; this is returned as a Python dictionary;
- the density matrix, in case the simulation ends on a mixed state; this is returned as a numpy array, and is disabled when using more than 64 qubits because of memory constraints... In the future a sparse version could be available;
- the probabilities of obtaining each possible measurement register, as a Python dictionary mapping bitstrings to floating-point probabilities.