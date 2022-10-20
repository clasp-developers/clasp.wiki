x86_64 \#1 SMP PREEMPT_DYNAMIC Sat, 15 Oct 2022 14:00:49 +0000 groucho

| Benchmark               | clasp cclasp-boehmprecise-1.0.0-535-g99ed9868a-cst | clasp cclasp-boehmprecise-vclasp-290-gcc1991d70-cst |
|-------------------------|---------------------------------------------------:|----------------------------------------------------:|
| COMPILER                | 13.677716                                          | 15.182845                                           |
| LOAD-FASL               | 1.2507961                                          | 1.0149845                                           |
| SUM-PERMUTATIONS        | 1.0308247                                          | 0.9936384                                           |
| WALK-LIST/SEQ           | 0.014012266                                        | 0.014118932                                         |
| WALK-LIST/MESS          |                                                    |                                                     |
| BOYER                   | 0.3521625                                          | 0.3772912                                           |
| BROWSE                  | 0.29154283                                         | 0.25743046                                          |
| DDERIV                  | 0.64791244                                         | 0.6740609                                           |
| DERIV                   | 0.68917924                                         | 0.6958313                                           |
| DESTRUCTIVE             | 0.35853803                                         | 0.32772866                                          |
| DIV2-TEST-1             | 1.0293419                                          | 0.87320393                                          |
| DIV2-TEST-2             | 1.0776296                                          | 0.9443414                                           |
| FFT                     | 0.52538884                                         | 0.744795                                            |
| FRPOLY/FIXNUM           | 0.41739386                                         | 0.35167626                                          |
| FRPOLY/BIGNUM           | 0.17117219                                         | 0.14884411                                          |
| FRPOLY/FLOAT            | 0.41643456                                         | 0.360551                                            |
| PUZZLE                  | 74.7543                                            | 70.50249                                            |
| TAK                     | 0.4149983                                          | 0.87251776                                          |
| CTAK                    | 2.5704093                                          | 2.0501015                                           |
| TRTAK                   | 0.4183745                                          | 0.798776                                            |
| TAKL                    | 0.31899053                                         | 0.35104153                                          |
| STAK                    |                                                    |                                                     |
| FPRINT/UGLY             | 0.76889855                                         | 0.77732813                                          |
| FPRINT/PRETTY           | 6.7190404                                          | 4.293007                                            |
| TRAVERSE                | 3.180964                                           | 1.7686299                                           |
| TRIANGLE                | 2.1023164                                          | 2.1358488                                           |
| RICHARDS                | 5.190194                                           | 2.580775                                            |
| FACTORIAL               | 0.040305495                                        | 0.04520965                                          |
| FIB                     | 0.21410368                                         | 0.19719885                                          |
| FIB-RATIO               |                                                    |                                                     |
| ACKERMANN               | 3.6059954                                          | 3.389697                                            |
| MANDELBROT/COMPLEX      |                                                    |                                                     |
| MANDELBROT/DFLOAT       | 0.022360358                                        | 0.020079222                                         |
| MRG32K3A                | 2.4750307                                          | 2.329152                                            |
| CRC40                   | 0.74249375                                         | 0.6898473                                           |
| BIGNUM/ELEM-100-1000    | 0.008964964                                        | 0.009809061                                         |
| BIGNUM/ELEM-1000-100    | 0.007759538                                        | 0.007611671                                         |
| BIGNUM/ELEM-10000-1     | 0.008280444                                        | 0.007960678                                         |
| BIGNUM/PARI-100-10      | 0.00114072                                         | 0.001108309                                         |
| BIGNUM/PARI-200-5       | 0.003357554                                        | 0.00332317                                          |
| PI-DECIMAL/SMALL        |                                                    |                                                     |
| PI-DECIMAL/BIG          |                                                    |                                                     |
| PI-ATAN                 |                                                    |                                                     |
| PI-RATIOS               |                                                    |                                                     |
| HASH-STRINGS            | 0.17872058                                         | 0.1970027                                           |
| HASH-INTEGERS           | 0.15334131                                         | 0.14527623                                          |
| SLURP-LINES             | 4.8897e-4                                          | 1.86166e-4                                          |
| BOEHM-GC                | 5.014886                                           | 4.220671                                            |
| DEFLATE-FILE            |                                                    |                                                     |
| 1D-ARRAYS               | 0.13940634                                         | 0.06359898                                          |
| 2D-ARRAYS               | 2.8569872                                          | 4.47277                                             |
| 3D-ARRAYS               | 6.1253266                                          | 9.072569                                            |
| BITVECTORS              | 0.17449895                                         | 0.04459895                                          |
| BENCH-STRINGS           | 0.12456031                                         | 0.14188279                                          |
| fill-strings/adjustable  | 5.08215                                            | 6.772011                                            |
| STRING-CONCAT           | 15.56091                                           | 17.871235                                           |
| SEARCH-SEQUENCE         | 2.908555                                           | 2.4758623                                           |
| CLOS/defclass           | 0.80814874                                         | 0.7645803                                           |
| CLOS/defmethod          | 1.6866748                                          | 0.98359436                                          |
| CLOS/instantiate        | 1.4430606                                          | 1.2394624                                           |
| CLOS/simple-instantiate | 0.2110744                                          | 0.3958267                                           |
| CLOS/methodcalls        | 0.5398048                                          | 0.4390324                                           |
| CLOS/method+after       | 1.1777562                                          | 1.4467943                                           |
| CLOS/complex-methods    | 0.21797228                                         | 0.4097993                                           |
| EQL-SPECIALIZED-FIB     | 0.16029811                                         | 0.08662907                                          |
