**Note**` p = (0 for sequential, 1 for <RNSModulus, grain>, 2 for <RNSModulus, threads>, 3 for ParSeqHelper::Compose<ParSeqHelper::Parallel<FFLAS::CuttingStrategy::RNSModulus, grain>, ParSeqHelper::Parallel<rec, StrategyParameter::TwoDAdaptive>>)`

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```


# Benchmark using OpenMP
## OMP_NUM_THREADS=1
###  100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  4.70943 |   0   | 4000 | 4000 | 3 |   1526855394 |

FGEMM_MP: nb prime: 12  <br/>
FGEMM_MP:     init: 1091ms  <br/>
FGEMM_MP:   to RNS: 2100ms  <br/>
==========================================  <br/>
Pointwise fgemm : 1.40045 (12) moduli  <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 1400ms  <br/>
FGEMM_MP: from RNS: 69ms  <br/>


###  1000 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  47.763 |   0   | 4000 | 4000 | 3 |   1526855394 |

FGEMM_MP: nb prime: 109   <br/>
FGEMM_MP:     init: 1618ms   <br/>
FGEMM_MP:   to RNS: 31189ms   <br/>
==========================================   <br/>
Pointwise fgemm : 13.7958 (109) moduli    <br/>
==========================================   <br/>
FGEMM_MP:  RNS Mul: 13796ms   <br/>
FGEMM_MP: from RNS: 627ms   <br/>


## OMP_NUM_THREADS=8
###  100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  3.3133  |   1   | 4000 | 4000 | 3 |   1526855394 |
|  3.53367  |   2   | 4000 | 4000 | 3 |   1526855394 |
|  3.34736  |   3   | 4000 | 4000 | 3 |   1526855394 |


###  Method 1

FGEMM_MP: nb prime: 12  <br/>
FGEMM_MP:     init: 1164ms  <br/>
FGEMM_MP:   to RNS: 1574ms  <br/>
==========================================  <br/>
Pointwise fgemm : 0.457937 (12) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 458ms  <br/>
FGEMM_MP: from RNS: 113ms  <br/>
<br/>
<br/>
###  Method 2

FGEMM_MP: nb prime: 12  <br/>
FGEMM_MP:     init: 1175ms  <br/>
FGEMM_MP:   to RNS: 2056ms  <br/>
==========================================  <br/>
Pointwise fgemm : 0.532401 (12) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 532ms  <br/>
FGEMM_MP: from RNS: 80ms  <br/>
<br/>
<br/>
###  Method 3

FGEMM_MP: nb prime: 12  <br/>
FGEMM_MP:     init: 1133ms  <br/>
FGEMM_MP:   to RNS: 1584ms  <br/>
==========================================  <br/>
Pointwise fgemm : 0.532509 (12) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 532ms  <br/>
FGEMM_MP: from RNS: 81ms  <br/>
<br/>
<br/>

###  1000 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  27.5132   |   1   | 4000 | 4000 | 3 |   1526855394 |
|  27.2788   |   2   | 4000 | 4000 | 3 |   1526855394 |
|  28.7421  |   3   | 4000 | 4000 | 3 |   1526855394 |


###  Method 1

FGEMM_MP: nb prime: 109  <br/>
FGEMM_MP:     init: 4508ms  <br/>
FGEMM_MP:   to RNS: 17709ms  <br/>
==========================================  <br/>
Pointwise fgemm : 4.09299 (109) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 4093ms  <br/>
FGEMM_MP: from RNS: 682ms  <br/>
<br/>
<br/>

###  Method 2

FGEMM_MP: nb prime: 109  <br/>
FGEMM_MP:     init: 4810ms  <br/>
FGEMM_MP:   to RNS: 18192ms  <br/>
==========================================  <br/>
Pointwise fgemm : 3.6855 (109) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 3685ms  <br/>
FGEMM_MP: from RNS: 692ms  <br/>
<br/>
<br/>


###  Method 3

FGEMM_MP: nb prime: 109  <br/>
FGEMM_MP:     init: 4706ms  <br/>
FGEMM_MP:   to RNS: 20976ms  <br/>
==========================================  <br/>
Pointwise fgemm : 3.91202 (109) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 3912ms  <br/>
FGEMM_MP: from RNS: 715ms  <br/>
<br/>
<br/>



## OMP_NUM_THREADS=16
###  100 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  3.12621   |   1   | 4000 | 4000 | 3 |   1526855394 |
|  3.22379   |   2   | 4000 | 4000 | 3 |   1526855394 |
|  3.27937  |   3   | 4000 | 4000 | 3 |   1526855394 |


###  Method 1

FGEMM_MP: nb prime: 12  <br/>
FGEMM_MP:     init: 1135ms  <br/>
FGEMM_MP:   to RNS: 1575ms  <br/>
==========================================  <br/>
Pointwise fgemm : 0.42829 (12) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 428ms  <br/>
FGEMM_MP: from RNS: 87ms  <br/>
<br/>
<br/>

###  Method 2

FGEMM_MP: nb prime: 12  <br/>
FGEMM_MP:     init: 1175ms  <br/>
FGEMM_MP:   to RNS: 1649ms  <br/>
==========================================  <br/>
Pointwise fgemm : 0.398379 (12) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 398ms  <br/>
FGEMM_MP: from RNS: 86ms  <br/>
<br/>
<br/>

###  Method 3

FGEMM_MP: nb prime: 12  <br/>
FGEMM_MP:     init: 1177ms  <br/>
FGEMM_MP:   to RNS: 1626ms  <br/>
==========================================  <br/>
Pointwise fgemm : 0.41382 (12) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 414ms  <br/>
FGEMM_MP: from RNS: 90ms  <br/>
<br/>
<br/>



## OMP_NUM_THREADS=16
###  1000 bits
|Time |   method | m(dimension m of the matrix) | k(dimension k of the matrix) | i(number of repetitions) | s(seed) | 
|---------|------|------|-------|-------|-------|
|  26.1346  |   1   | 4000 | 4000 | 3 |   1526855394 |
|  27.8272   |   2   | 4000 | 4000 | 3 |   1526855394 |
|  26.5143  |   3   | 4000 | 4000 | 3 |   1526855394 |


###  Method 1

FGEMM_MP: nb prime: 109  <br/>
FGEMM_MP:     init: 5014ms  <br/>
FGEMM_MP:   to RNS: 17740ms  <br/>
==========================================  <br/>
Pointwise fgemm : 3.10184 (109) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 3102ms  <br/>
FGEMM_MP: from RNS: 723ms  <br/>
<br/>
<br/>

###  Method 2

FGEMM_MP: nb prime: 109  <br/>
FGEMM_MP:     init: 5346ms  <br/>
FGEMM_MP:   to RNS: 19011ms  <br/>
==========================================  <br/>
Pointwise fgemm : 3.44793 (109) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 3448ms  <br/>
FGEMM_MP: from RNS: 722ms  <br/>
<br/>
<br/>

###  Method 3

FGEMM_MP: nb prime: 109  <br/>
FGEMM_MP:     init: 4732ms  <br/>
FGEMM_MP:   to RNS: 17915ms  <br/>
==========================================  <br/>
Pointwise fgemm : 3.15413 (109) moduli   <br/>
==========================================  <br/>
FGEMM_MP:  RNS Mul: 3154ms  <br/>
FGEMM_MP: from RNS: 741ms  <br/>
<br/>
<br/>

