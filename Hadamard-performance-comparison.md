After creating the `hadamardn.m` file, it turned out that Octave already offered the `hadamard()` function.

A performance comparison was made, and the native `hadamard` was astonishingly faster:

![Hadamard functions comparison](https://cloud.githubusercontent.com/assets/7356565/21955401/d3510bfc-da6a-11e6-9e17-d9ea82dc7064.png)

The `hadamardn` function has been included just for reference purposeses, and to offer an explanation on how *Hadamard to the n* matrices work.