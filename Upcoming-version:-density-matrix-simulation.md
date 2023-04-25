**This page is a work in progress about a not-yet-released version of QX-simulator.**

The new simulator has a lot of new features, and the API has changed.
The overall direction is the handling of mixed states in a efficient manner, so that having to iterate a simulation is useless and in fact this feature has been removed.

The **new output** of the simulator consists in different things:
- the (sparse) state vector, in case the simulation ends on a pure state; this is returned as a Python dictionary;
- the density matrix, in case the simulation ends on a mixed state; this is returned as a numpy array, and is disabled when using more than 64 qubits because of memory constraints... In the future a sparse version could be available;
- the probabilities of obtaining each possible measurement register, as a Python dictionary mapping bitstrings to floating-point probabilities.

The **input** of the simulator is still a cQasm file or string, however, you can also specify your own quantum operations through (parametrized) Kraus operators. More details and examples below.

To raise some ambiguity and have an easier API for specifying quantum (and classical) operations, **classical bits are no longer implicit** when measuring a qubit. That is, in the new version, the usual `measure` operation of a qubit is written, for instance, `measure q[0], b[0]` to store the output in `b[0]`.

One reason for this, is that with the full generality offered by the new API, you can specify measurements that don't affect the measurement register. This would conflict with the previous measure operation which always sets the bit result.

In the future or just for compatibility, we could add a notation or even add syntactic sugar somehow to support the old way. This will need to be discussed with the users.

## Example output of a simple mixed state

```pycon
>>> import qxelarator
>>> qxelarator.execute_string("""
version 1.0
qubits 1

h q[0]
measure q[0], b[0]
""")
```

