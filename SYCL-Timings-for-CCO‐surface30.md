## CCO-surface30 Timings - 10/06/2023

**This example is FFT dominant.**

"In the SYCL binary, the FFTs are performed using MPI only, while the BLAS3 operations are executed on the GPU."

Directory: /home/bylaska/PWDFT3/QA/CCO-Cu_surface30

| machine     | ncpus  |   cputime | non-local |       ffm |       fmf |       fft | diagonalize | 
| :----:      | :----: |       ---:|        --:|        --:|        --:|      ---: |          --:|
| SYCL        | 1      |
| SYCL        | 6      | 3.156e+00 | 2.836e-01 | 3.112e-02 | 1.453e-02 | 2.591e+00 | 3.330e-03 |
| SYCL        | 12     | 1.731e+00 | 2.260e-01 | 2.491e-02 | 9.346e-03 | 1.340e+00 | 3.280e-03 |
| SYCL        | 24     | 1.162e+00 | 2.552e-01 | 2.844e-02 | 8.030e-03 | 7.770e-01 | 3.534e-03 | 
| SYCL        | 48     | 9.357e-01 | 2.749e-01 | 4.026e-02 | 8.584e-03 | 5.168e-01 | 4.718e-03 | 
| SYCL        | 64     | 8.649e-01 | 3.305e-01 | 4.270e-02 | 1.512e-02 | 4.137e-01 | 5.813e-03 |
| SYCL        | 96     | 9.893e-01 | 4.708e-01 | 5.608e-02 | 8.433e-03 | 3.352e-01 | 4.620e-03 |




