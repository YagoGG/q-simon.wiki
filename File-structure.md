| File name | Description |
| --------- | ----------- |
| `collapse.m` | Collapses a state vector, using pseudo-random number generation |
| `hadamardn.m` | Generates a *Hadamard to the n* matrix. Better use the native `hadamard()` function (see [[this comparison | Hadamard-performance-comparison ]]) |
| `kernel.m` | Find both the nullspace (AKA kernel) and the range of a matrix in *GF(2)* (binary coefficients) |
| `routine.m` | Finds a random value *y* such that *y · s = 0 (mod 2)* |
| `sinFuncGen.m` | Create tables of truth for functions compatible with Simon's problem |
| `simon.m` | Main wrapper. Runs Simon's algorithm for random functions of the given size |
| `simonPlot.n` | Wrapper that makes different plots of the simulations' performance |

# Deprecated

These files don't exist anymore, but may appear in previous revisions:

| File name | Description |
| --------- | ----------- |
| `modrank.m` | Find the rank of a matrix in the specified Galois field. Taken from John D'Errico's [VPI package](https://es.mathworks.com/matlabcentral/fileexchange/22725-variable-precision-integer-arithmetic/) |