|Time |  Gflops | q(field characteristic ) | b(nbBits)| p(0 for sequential, 1 for <Recursive,Thread>, 2 for <Row,Thread>, 3 for <Row, Grain>)  | m(dimension m of the matrix) | k(dimension k of the matrix) | t(number of virtual threads to drive the partition) | N(number of numa blocks per dimension) | i(number of repetitions) | s(seed) |
|---------|------|------|-------|-------|-------|-------|-------|-------|-------|-------|
|0.000617051 | 0.0324122  | 101 | 50         | 0 | 100 | 100 | 1 | 1 | 10 | -1244234020|
|0.00432034 | 0.00462927 | 101 | 50         | 1 | 100 | 100 | 2 | 1 | 10 | -1244234020|
|0.00456946 | 0.00437689 | 101 | 50         | 1 | 100 | 100 | 4 | 1 | 10 | -1244234020|
| 0.00385916| 0.00518247 | 101 | 50         | 2 | 100 | 100 | 2 | 1 | 10 | -1244234020|
|0.00405414 | 0.00493323  | 101 | 50         | 2 | 100 | 100 | 4 | 1 | 10 | -1244234020|
