**Note**` p = (0 for sequential, 1 for <RNSModulus, grain>, 2 for <RNSModulus, threads>, 3 for ParSeqHelper::Compose<ParSeqHelper::Parallel<FFLAS::CuttingStrategy::RNSModulus, grain>, ParSeqHelper::Parallel<rec, StrategyParameter::TwoDAdaptive>>)`


# Benchmark using OpenMP
## OMP_NUM_THREADS=1
###  100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  2.21434  |   0   | 4000 | 4000 | 3 | -303297624 |

-------------------------------    <br/>
FGEMM_MP: compute bit size of feasible prime for FFLAS 0ms    <br/>
Thread(0) InfNorm: compute bound on the output: 636ms    <br/>
Thread(0) InfNorm: compute bound on the output: 0ms    <br/>
-------------------------------    <br/>
FGEMM_MP: compute bound on the output 637ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
FGEMM_MP: allocate data for RNS representation: 0ms    <br/>
-------------------------------    <br/>
FGEMM_MP: nb prime: 12    <br/>
FGEMM_MP:     init: 637ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 204ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 437ms    <br/>
-------------------------------    <br/>
rns_double::init: 181ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
FGEMM_MP:   to RNS: 823ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
FGEMM_MP: compute alpha and beta in RNS: 0ms    <br/>
==========================================    <br/>
Pointwise fgemm : 0.748757 (12) moduli     <br/>
==========================================    <br/>
FGEMM_MP:  RNS Mul: 748ms    <br/>
FGEMM_MP: from RNS: 4ms    <br/>


## OMP_NUM_THREADS=4
###  100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  2.05828  |   1   | 4000 | 4000 | 3 | -303297624 |



-------------------------------    <br/>
FGEMM_MP: compute bit size of feasible prime for FFLAS 0ms    <br/>
Thread(1) InfNorm: compute bound on the output: 700ms    <br/>
Thread(1) InfNorm: compute bound on the output: 0ms    <br/>
-------------------------------    <br/>
FGEMM_MP: compute bound on the output 700ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
FGEMM_MP: allocate data for RNS representation: 0ms    <br/>
-------------------------------    <br/>
FGEMM_MP: nb prime: 12    <br/>
FGEMM_MP:     init: 701ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 164ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 402ms    <br/>
-------------------------------    <br/>
rns_double::init: 181ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
FGEMM_MP:   to RNS: 748ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
rns_double::init  FOR1D loop: 0ms    <br/>
-------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 0ms    <br/>
-------------------------------    <br/>
rns_double::init: 0ms    <br/>
-------------------------------    <br/>
FGEMM_MP: compute alpha and beta in RNS: 0ms    <br/>
==========================================    <br/>
Pointwise fgemm : 0.731949 (12) moduli     <br/>
==========================================    <br/>
FGEMM_MP:  RNS Mul: 731ms    <br/>
FGEMM_MP: from RNS: 4ms    <br/>




