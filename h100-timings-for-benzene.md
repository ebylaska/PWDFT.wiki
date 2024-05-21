aaa
## benzene Timings - 10/06/2023

* This example is FFT dominant.

**Directory:** /home/bylaska/PWDFT3/QA/CCO-Cu_surface30

The table contains performance timings for the computational task on the given machine with varying numbers of CPU cores (ncpus). The timings are presented in seconds (cputime) and are broken down into different components:

* **non-local**: Timings for non-local operations.
* **ffm**: Timings for ffm operations.
* **fmf**: Timings for fmf operations.
* **fft**: Timings for FFT (Fast Fourier Transform) operations.
* **diagonalize**: Timings for diagonalize operations.


"In the h100 binary, FFT operations use the CUDA FFTs, and the BLAS3 operations are also executed on the GPU. Additionally, it's important to note that the GPUs become overloaded after reaching a threshold of ncpus=8."

Directory: /home/bylaska/PWDFT3/QA/benzene
mpirun -np 1 ../../build_cuda/pwdft beznene.nw


| machine     | nodes  | ncpus  |   cputime | non-local |       ffm |       fmf |       fft | diagonalize | 
| :----:      | :----: | :----: |       ---:|        --:|        --:|        --:|      ---: |          --:|
| h100        | 1      | 1      | 7.695e-01 | 2.797756e-02 | 7.685813e-03 | 1.898261e-02 | 4.872879e-01 | 1.218559e-05   |
| h100        | 1      | 2      | 4.281e-01 | 1.267116e-02 | 5.474389e-03 | 1.164797e-02 | 2.954758e-01 | 1.498586e-05   |
| h100        | 1      | 3      | 1.519e+01 | 1.951e+00 | 8.861e-02 | 7.209e-02 | 1.291e+01 | 4.546e-02   |
| h100        | 1      | 4      | 1.519e+01 | 1.951e+00 | 8.861e-02 | 7.209e-02 | 1.291e+01 | 4.546e-02   |
| h100        | 1      | 5      | 1.519e+01 | 1.951e+00 | 8.861e-02 | 7.209e-02 | 1.291e+01 | 4.546e-02   |
| h100        | 1      | 6      | 1.519e+01 | 1.951e+00 | 8.861e-02 | 7.209e-02 | 1.291e+01 | 4.546e-02   |
| h100        | 1      | 7      | 1.519e+01 | 1.951e+00 | 8.861e-02 | 7.209e-02 | 1.291e+01 | 4.546e-02   |
| h100        | 1      | 8      | 1.519e+01 | 1.951e+00 | 8.861e-02 | 7.209e-02 | 1.291e+01 | 4.546e-02   |



