# Timings

Matrices **A** and **B** are 3×3 complex-valued; "fp64" means both real *and* imaginary parts of each matrix or vector element are 64 bits. `mosc_fpXX` and `mosc_icc_fpXX` are the same routine just compiled with g++ and icc, respectively. Otherwise, program names follow the convention `main_*.cpp`, where the `*` is what appears below.

| Routine       | A×B   | A×v | Archinfo              | Compiler | Flags | 
| ------------- | ----- | --- | --------------------- | -------- | ----- |
| mosc_fp64     | 0.52  |     | E5-2680 v2 @ 2.80GHz  | g++      | -m64 -Ofast -flto -march=native -funroll-loops  -std=c++11 |
| mosc_fp32     | 0.48  |     | E5-2680 v2 @ 2.80GHz  | g++      | -m64 -Ofast -flto -march=native -funroll-loops  -std=c++11 |
| mosc_icc_fp64 | 0.57  |     | E5-2680 v2 @ 2.80GHz  | icc      |       |
| mosc_icc_fp32 | 0.57  |     | E5-2680 v2 @ 2.80GHz  | icc      | -march=native -mkl |
| openblas_fp64 | 0.64  |     | E5-2680 v2 @ 2.80GHz  | g++      | -I /usr/include/openblas/ -lopenblas -m64 -Ofast -flto  -march=native -funroll-loops  -std=c++11 |
| openblas_fp32 | 0.71  |     | E5-2680 v2 @ 2.80GHz  | g++      | -I /usr/include/openblas/ -lopenblas -m64 -Ofast -flto -march=native -funroll-loops  -std=c++11 |
| mkl_fp64      | 0.70  |     | E5-2680 v2 @ 2.80GHz  | icc      | -mkl=sequential |
| mkl_fp32      | 0.69  |     | E5-2680 v2 @ 2.80GHz  | icc      | -mkl=sequential |