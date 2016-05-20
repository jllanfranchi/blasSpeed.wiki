# Timings

Compiling `main.cpp` with flags `-I /usr/include/openblas/ -lopenblas` gives me the following output:
```
Evaluated CPU time with Mosc3 (MxM): 2.26
Evaluated CPU time with OpenBLAS (MxM): 0.81
Evaluated CPU time with Mosc3 (MxV): 0.26
Evaluated CPU time with OpenBLAS (MxV): 0.31
```

I was suspicious about caching effects... So the routines I used below include stuffing the matrices with new random values once per iteration, and it performs one million loops. This is probably a poor way of reducing caching effects giving overly-optimistic results (alternately, if we could accurately time the cpu clocks for *just* the matrix part, then we could isolate that from the stuffing of random values part and the timings would actually reflect the matrix math part and not math+random number stuffing). Also by stuffing random values, I could try the -funroll[-all]-loops compiler flag to see if that helped things (where it does appear below, I got better timings using the flag than leaving it out).

Anyway, more timings are here, conclusion isn't really much different despite using Intel MKL and ICC in a couple of scenarios, and testing single vs. double precision. Of course due to my crude methods above, the percent changes are not necessarily indicative; however, I have decent confidence that the lower the timing shown below, the faster the underlying matrix routine.

Matrices **A** and **B** are 3×3 complex-valued; "fp64" means both real *and* imaginary parts of each matrix or vector element are 64 bits. `mosc_fpXX` and `mosc_icc_fpXX` are the same routine just compiled with g++ and icc, respectively. Otherwise, program names follow the convention `main_*.cpp`, where the `*` is what appears below.

| Routine       | A×B   | A×v | Archinfo              | Compiler | Flags | 
| ------------- | ----- | --- | --------------------- | -------- | ----- |
| [mosc_fp64](https://github.com/jllanfranchi/blasSpeed/blob/master/main_mosc_fp64.cpp)     | 0.52  |     | E5-2680 v2 @ 2.80GHz  | g++      | -m64 -Ofast -flto -march=native -funroll-loops  -std=c++11 |
| [mosc_fp32](https://github.com/jllanfranchi/blasSpeed/blob/master/main_mosc_fp32.cpp)     | 0.48  |     | E5-2680 v2 @ 2.80GHz  | g++      | -m64 -Ofast -flto -march=native -funroll-loops  -std=c++11 |
| [mosc_icc_fp64](https://github.com/jllanfranchi/blasSpeed/blob/master/main_mosc_fp64.cpp) | 0.57  |     | E5-2680 v2 @ 2.80GHz  | icc      |       |
| [mosc_icc_fp32](https://github.com/jllanfranchi/blasSpeed/blob/master/main_mosc_fp32.cpp) | 0.57  |     | E5-2680 v2 @ 2.80GHz  | icc      | -march=native -mkl |
| [openblas_fp64](https://github.com/jllanfranchi/blasSpeed/blob/master/main_openblas_fp64.cpp) | 0.64  |     | E5-2680 v2 @ 2.80GHz  | g++      | -I /usr/include/openblas/ -lopenblas -m64 -Ofast -flto  -march=native -funroll-loops  -std=c++11 |
| [openblas_fp32](https://github.com/jllanfranchi/blasSpeed/blob/master/main_openblas_fp32.cpp) | 0.71  |     | E5-2680 v2 @ 2.80GHz  | g++      | -I /usr/include/openblas/ -lopenblas -m64 -Ofast -flto -march=native -funroll-loops  -std=c++11 |
| [mkl_fp64](https://github.com/jllanfranchi/blasSpeed/blob/master/main_mkl_fp64.cpp)      | 0.70  |     | E5-2680 v2 @ 2.80GHz  | icc      | -mkl=sequential |
| [mkl_fp32](https://github.com/jllanfranchi/blasSpeed/blob/master/main_mkl_fp32.cpp)      | 0.69  |     | E5-2680 v2 @ 2.80GHz  | icc      | -mkl=sequential |