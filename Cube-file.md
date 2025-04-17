aaaaa



Directory: /home/bylaska/PWDFT3/QA/benzene
mpirun -np 1 ../../build_cuda/pwdft beznene.nw

### GPU Timings Table ### 

| machine     | nodes  | ngpus  |   cputime | non-local |       ffm |       fmf |       fft | diagonalize | 
| :----:      | :----: | :----: |       ---:|        --:|        --:|        --:|      ---: |          --:|
| Aurora      | 1      | 12      | 7.695e-01 | 2.798e-02 | 7.686e-03 | 1.898e-02 | 4.873e-01 | xxxxxxxxx   |
| Aurora      | 2      | 24      | 4.281e-01 | 1.267e-02 | 5.474e-03 | 1.165e-02 | 2.955e-01 | xxxxxxxxx   |
| Aurora      | 3      | 36      | 5.281e-01 | 1.891e-02 | 1.643e-02 | 1.188e-02 | 6.766e-01 | xxxxxxxxx   |
| Aurora      | 4      | 48      | 4.253e-01 | 1.085e-02 | 9.099e-03 | 7.906e-03 | 3.945e-01 | xxxxxxxxx   |
| hAurora     | 5      | 60      | 5.054e-01 | 1.179e-02 | 1.573e-02 | 7.999e-03 | 5.701e-01 | xxxxxxxxx   |
| Aurora      | 6      | 72      | 2.403e-01 | 6.199e-03 | 5.031e-03 | 7.052e-03 | 1.826e-01 | xxxxxxxxx   |
| Aurora      | 7      | 84      | 2.406e-01 | 6.280e-03 | 5.504e-03 | 7.886e-03 | 1.876e-01 | xxxxxxxxx   |
| Aurora      | 8      | 96      | 2.491e-01 | 6.597e-03 | 6.282e-03 | 9.582e-03 | 1.967e-01 | xxxxxxxxx   |

