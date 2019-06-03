**Note**` p = (0 for sequential, 1 for <RNSModulus, grain>, 2 for <RNSModulus, threads>, 3 for ParSeqHelper::Compose<ParSeqHelper::Parallel<FFLAS::CuttingStrategy::RNSModulus, grain>, ParSeqHelper::Parallel<rec, StrategyParameter::TwoDAdaptive>>)`

# Benchmark using OpenMP
## OMP_NUM_THREADS=1
###  100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  4.70943 |   0   | 4000 | 4000 | 3 |   1020440166 |
| 18.9155 |   0   | 8000 | 8000 | 3 |   1020440166 |

FGEMM_MP: nb prime: 12  <\br>
FGEMM_MP:     init: 1091ms  <\br>
FGEMM_MP:   to RNS: 2100ms  <\br>
==========================================  <\br>
Pointwise fgemm : 1.40045 (12) moduli  <\br>
==========================================  <\br>
FGEMM_MP:  RNS Mul: 1400ms  <\br>
FGEMM_MP: from RNS: 69ms  <\br>


###  1000 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  4.70943 |   0   | 4000 | 4000 | 3 |   1020440166 |
| 18.9155 |   0   | 8000 | 8000 | 3 |   1020440166 |

