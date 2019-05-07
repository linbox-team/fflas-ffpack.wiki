**Note**` p = (0 for sequential, 1 for <Recursive,Thread>, 2 for <Row,Thread>, 3 for <Row, Grain>)`
# Benchmark using OpenMP
## OMP_NUM_THREADS=1

Time: 11.5876 Gflops: 0.00276156 -q 0 -b 100 -m 4000 -k 4000 -i 10 -s 1020440166 -p 0 -g 64 -t 1 <br/>
Time: 22.4917 Gflops: 0.00142274 -q 0 -b 200 -m 4000 -k 4000 -i 10 -s 1020440166 -p 0 -g 64 -t 1 <br/>
Time: 47.4273 Gflops: 0.00269887 -q 0 -b 100 -m 8000 -k 8000 -i 10 -s 1020440166 -p 0 -g 64 -t 1 <br/>
Time: 91.1095 Gflops: 0.0014049 -q 0 -b 200 -m 8000 -k 8000 -i 10 -s 1020440166 -p 0 -g 64 -t 1 <br/>

## OMP_NUM_THREADS=8
###  4000x4000 and 100 bits
Time: 6.92164 Gflops: 0.00462318 -q 0 -b 100 -m 4000 -k 4000 -i 10 -s 1020440166 -p 1 -g 64 -t 1 <br/>
Time: 7.59293 Gflops: 0.00421445 -q 0 -b 100 -m 4000 -k 4000 -i 10 -s 1020440166 -p 2 -g 64 -t 1 <br/>
Time: 0.992505 Gflops: 0.0322417 -q 0 -b 100 -m 4000 -k 4000 -i 10 -s 1020440166 -p 3 -g 64 -t 1 <br/>



###  4000x4000 and 200 bits
Time: 16.0294 Gflops: 0.00199633 -q 0 -b 200 -m 4000 -k 4000 -i 10 -s 1020440166 -p 1 -g 64 -t 1 <br/>
Time: 18.3615 Gflops: 0.00174277 -q 0 -b 200 -m 4000 -k 4000 -i 10 -s 1020440166 -p 2 -g 64 -t 1 <br/>
Time: 2.71595 Gflops: 0.0117823 -q 0 -b 200 -m 4000 -k 4000 -i 10 -s 1020440166 -p 3 -g 64 -t 1 <br/>
