**Note**` p = (0 for sequential, 1 for <RNSModulus, grain>, 2 for <RNSModulus, threads>, 3 for ParSeqHelper::Compose<ParSeqHelper::Parallel<FFLAS::CuttingStrategy::RNSModulus, grain>, ParSeqHelper::Parallel<rec, StrategyParameter::TwoDAdaptive>>)`

# Benchmark using OpenMP
## OMP_NUM_THREADS=1  for 4000x4000 and 100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | 
|---------|------|------|-------|-------|
|  3.76299 |   0   | 4000 | 4000 | 3 |
```
FGEMM_MP: InfNorm compute bound on the output 166ms
--------------------------------------------
rns_double::init  FOR1D loop: 661ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1154ms
--------------------------------------------
rns_double::init  RNS freduce : 278ms
==========================================
Pointwise fgemm : 1.41759 (12) moduli 
==========================================
```

## OMP_NUM_THREADS=8 for 4000x4000 and 100 bits
###  Using Parallel<Block,Threads> for rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T 
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) |  
|---------|------|------|-------|-------|
| 1.75352 |   1   | 4000 | 4000 | 3 |
| 1.82197 |   2   | 4000 | 4000 | 3 |
| 1.84784 |   3   | 4000 | 4000 | 3 |
####  Detailed timing for method 1
```
FGEMM_MP: InfNorm compute bound on the output 225ms
--------------------------------------------
rns_double::init  FOR1D loop: 142ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 354ms
--------------------------------------------
rns_double::init  RNS freduce : 382ms
==========================================
Pointwise fgemm : 1.47063 (12) moduli 
==========================================
```
####  Detailed timing for method 2
```
FGEMM_MP: InfNorm compute bound on the output 225ms
--------------------------------------------
rns_double::init  FOR1D loop: 144ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 514ms
--------------------------------------------
rns_double::init  RNS freduce : 419ms
==========================================
Pointwise fgemm : 1.53337 (12) moduli 
==========================================
```
####  Detailed timing for method 3
```
FGEMM_MP: InfNorm compute bound on the output 211ms
--------------------------------------------
rns_double::init  FOR1D loop: 129ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 542ms
--------------------------------------------
rns_double::init  RNS freduce : 379ms
==========================================
Pointwise fgemm : 1.46867 (12) moduli 
==========================================
```



###  Using Parallel<Recursive,ThreeDAdaptive>for rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T 
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) |  
|---------|------|------|-------|-------|
| 2.5914 |   1   | 4000 | 4000 | 3 |
| 2.61315 |   2   | 4000 | 4000 | 3 |
| 2.59683 |   3   | 4000 | 4000 | 3 |
####  Detailed timing for method 1
```
FGEMM_MP: InfNorm compute bound on the output 249ms
--------------------------------------------
rns_double::init  FOR1D loop: 149ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1351ms
--------------------------------------------
rns_double::init  RNS freduce : 287ms
==========================================
Pointwise fgemm : 1.40894 (12) moduli 
==========================================
Time: 2.5914 Gflops: 0.0123486 -q 131071 -b 100 -p 1 -m 4000 -k 4000 -t 8 -N 8 -i 3 -s -303297624 -g 1
```
####  Detailed timing for method 2
```
FGEMM_MP: InfNorm compute bound on the output 232ms
--------------------------------------------
rns_double::init  FOR1D loop: 148ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1498ms
--------------------------------------------
rns_double::init  RNS freduce : 285ms
==========================================
Pointwise fgemm : 1.43608 (12) moduli 
==========================================
```
####  Detailed timing for method 3
```
FGEMM_MP: InfNorm compute bound on the output 186ms
--------------------------------------------
rns_double::init  FOR1D loop: 162ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1344ms
--------------------------------------------
rns_double::init  RNS freduce : 325ms
==========================================
Pointwise fgemm : 1.43462 (12) moduli 
==========================================
```

###  Using Parallel<Recursive,TWoD>for rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T 
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) |  
|---------|------|------|-------|-------|
| 1.98691 |   1   | 4000 | 4000 | 3 |
| 1.75898 |   2   | 4000 | 4000 | 3 |
| 1.74864 |   3   | 4000 | 4000 | 3 |
####  Detailed timing for method 1
```
FGEMM_MP: InfNorm compute bound on the output 234ms
--------------------------------------------
rns_double::init  FOR1D loop: 174ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 451ms
--------------------------------------------
rns_double::init  RNS freduce : 504ms
==========================================
Pointwise fgemm : 1.5424 (12) moduli 
==========================================
```
####  Detailed timing for method 2
```
FGEMM_MP: InfNorm compute bound on the output 229ms
--------------------------------------------
rns_double::init  FOR1D loop: 175ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 427ms
--------------------------------------------
rns_double::init  RNS freduce : 480ms
==========================================
Pointwise fgemm : 1.55551 (12) moduli 
==========================================
```
####  Detailed timing for method 3
```
FGEMM_MP: InfNorm compute bound on the output 249ms
--------------------------------------------
rns_double::init  FOR1D loop: 156ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 450ms
--------------------------------------------
rns_double::init  RNS freduce : 515ms
==========================================
Pointwise fgemm : 1.5796 (12) moduli 
==========================================
```


###  Using ParallelParallel<Recursive,TwoDAdaptive>for rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T 
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) |  
|---------|------|------|-------|-------|
| 1.68973 |   1   | 4000 | 4000 | 3 |
| 1.85503 |   2   | 4000 | 4000 | 3 |
| 1.66372 |   3   | 4000 | 4000 | 3 |
####  Detailed timing for method 1
```
FGEMM_MP: InfNorm compute bound on the output 195ms
--------------------------------------------
rns_double::init  FOR1D loop: 124ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 408ms
--------------------------------------------
rns_double::init  RNS freduce : 448ms
==========================================
Pointwise fgemm : 1.51247 (12) moduli 
==========================================
```
####  Detailed timing for method 2
```
FGEMM_MP: InfNorm compute bound on the output 245ms
--------------------------------------------
rns_double::init  FOR1D loop: 167ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 485ms
--------------------------------------------
rns_double::init  RNS freduce : 360ms
==========================================
Pointwise fgemm : 1.5169 (12) moduli 
==========================================
```
####  Detailed timing for method 3
```
FGEMM_MP: InfNorm compute bound on the output 203ms
--------------------------------------------
rns_double::init  FOR1D loop: 161ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 368ms
--------------------------------------------
rns_double::init  RNS freduce : 453ms
==========================================
Pointwise fgemm : 1.43142 (12) moduli 
==========================================
```


###  Using Parallel<Recursive,ThreeDInPlace> for rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T 
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) |  
|---------|------|------|-------|-------|
| 2.4082 |   1   | 4000 | 4000 | 3 |
| 2.58037 |   2   | 4000 | 4000 | 3 |
| 2.53939 |   3   | 4000 | 4000 | 3 |
####  Detailed timing for method 1
```
FGEMM_MP: InfNorm compute bound on the output 205ms
--------------------------------------------
rns_double::init  FOR1D loop: 130ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1296ms
--------------------------------------------
rns_double::init  RNS freduce : 282ms
==========================================
Pointwise fgemm : 1.40764 (12) moduli 
==========================================
```
####  Detailed timing for method 2
```
FGEMM_MP: InfNorm compute bound on the output 231ms
--------------------------------------------
rns_double::init  FOR1D loop: 172ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1540ms
--------------------------------------------
rns_double::init  RNS freduce : 364ms
==========================================
Pointwise fgemm : 1.44445 (12) moduli 
==========================================
```
####  Detailed timing for method 3
```
FGEMM_MP: InfNorm compute bound on the output 228ms
--------------------------------------------
rns_double::init  FOR1D loop: 149ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1524ms
--------------------------------------------
rns_double::init  RNS freduce : 289ms
==========================================
Pointwise fgemm : 1.42489 (12) moduli 
==========================================
```


###  Using Parallel<Recursive,ThreeDInPlace> for rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T 
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) |  
|---------|------|------|-------|-------|
| 2.66199 |   1   | 4000 | 4000 | 3 |
| 2.65415 |   2   | 4000 | 4000 | 3 |
| 2.69702 |   3   | 4000 | 4000 | 3 |
####  Detailed timing for method 1
```
FGEMM_MP: InfNorm compute bound on the output 206ms
--------------------------------------------
rns_double::init  FOR1D loop: 149ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1344ms
--------------------------------------------
rns_double::init  RNS freduce : 286ms
==========================================
Pointwise fgemm : 1.42173 (12) moduli 
==========================================
```
####  Detailed timing for method 2
```
FGEMM_MP: InfNorm compute bound on the output 200ms
--------------------------------------------
rns_double::init  FOR1D loop: 173ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1583ms
--------------------------------------------
rns_double::init  RNS freduce : 284ms
==========================================
Pointwise fgemm : 1.44886 (12) moduli 
==========================================
```
####  Detailed timing for method 3
```
FGEMM_MP: InfNorm compute bound on the output 244ms
--------------------------------------------
rns_double::init  FOR1D loop: 186ms
--------------------------------------------
rns_double::init  Arns = _crt_in x A_beta^T or Arns =  A_beta x _crt_in^T : 1428ms
--------------------------------------------
rns_double::init  RNS freduce : 287ms
==========================================
Pointwise fgemm : 1.41089 (12) moduli 
==========================================
```
