**Note**` p = (0 for sequential, 1 for <RNSModulus, grain>, 2 for <RNSModulus, threads>, 3 for ParSeqHelper::Compose<ParSeqHelper::Parallel<FFLAS::CuttingStrategy::RNSModulus, grain>, ParSeqHelper::Parallel<rec, StrategyParameter::TwoDAdaptive>>)`


# Benchmark using OpenMP
## OMP_NUM_THREADS=1
###  100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  2.21434  |   0   | 4000 | 4000 | 3 | -303297624 |

```TEXT
-------------------------------
FGEMM_MP: compute bit size of feasible prime for FFLAS 0ms
Thread(0) InfNorm: compute bound on the output: 632ms
Thread(0) InfNorm: compute bound on the output: 0ms
-------------------------------
FGEMM_MP: compute bound on the output 632ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
FGEMM_MP: allocate data for RNS representation: 0ms
-------------------------------
FGEMM_MP: nb prime: 12
FGEMM_MP:     init: 633ms
-------------------------------
rns_double::init  FOR1D loop: 203ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 436ms
-------------------------------
rns_double::init: 184ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
FGEMM_MP:   to RNS: 825ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
FGEMM_MP: compute alpha and beta in RNS: 0ms
==========================================
Pointwise fgemm : 0.732784 (12) moduli 
==========================================
FGEMM_MP:  RNS Mul: 732ms
FGEMM_MP: from RNS: 4ms
-------------------------------

```

# Benchmark using OpenMP
## OMP_NUM_THREADS=4
###  100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  2.05828  |   1   | 4000 | 4000 | 3 | -303297624 |

```text
-------------------------------
FGEMM_MP: compute bit size of feasible prime for FFLAS 0ms
Thread(1) InfNorm: compute bound on the output: 700ms
Thread(1) InfNorm: compute bound on the output: 0ms
-------------------------------
FGEMM_MP: compute bound on the output 700ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
FGEMM_MP: allocate data for RNS representation: 0ms
-------------------------------
FGEMM_MP: nb prime: 12
FGEMM_MP:     init: 701ms
-------------------------------
rns_double::init  FOR1D loop: 164ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 402ms
-------------------------------
rns_double::init: 181ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
FGEMM_MP:   to RNS: 748ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
rns_double::init  FOR1D loop: 0ms
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms
-------------------------------
rns_double::init: 0ms
-------------------------------
FGEMM_MP: compute alpha and beta in RNS: 0ms
==========================================
Pointwise fgemm : 0.731949 (12) moduli 
==========================================
FGEMM_MP:  RNS Mul: 731ms
FGEMM_MP: from RNS: 4ms
-------------------------------
```



