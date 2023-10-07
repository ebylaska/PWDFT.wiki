## CCO-surface50 Timings - 10/06/2023

* This example is FFT dominant.

**Directory:** /home/bylaska/PWDFT3/QA/CCO-Cu_surface50

The table contains performance timings for the computational task on the given machine with varying numbers of CPU cores (ncpus). The timings are presented in seconds (cputime) and are broken down into different components:

* **non-local**: Timings for non-local operations.
* **ffm**: Timings for ffm operations.
* **fmf**: Timings for fmf operations.
* **fft**: Timings for FFT (Fast Fourier Transform) operations.
* **diagonalize**: Timings for diagonalize operations.


"In the SYCL binary, FFT operations are exclusively performed using MPI, while BLAS3 operations are executed on the GPU. Additionally, it's important to note that the GPUs become overloaded after reaching a threshold of ncpus=6."

Directory: /home/bylaska/PWDFT3/QA/CCO-Cu_surface50

| machine     | ncpus  |   cputime | non-local |       ffm |       fmf |       fft | diagonalize | 
| :----:      | :----: |       ---:|        --:|        --:|        --:|      ---: |          --:|
| SYCL        | 1      |  |  |  | 7.209e-02 | 1.291e+01 | 4.546e-02   |
| SYCL        | 2      |  |  |  | 4.063e-02 | 7.508e+00 | 7.711e-03   |
| SYCL        | 4      |  |  | 4.169e-02 | 2.210e-02 | 3.930e+00 | 3.337e-03 |
| SYCL        | 6      |  |  | 3.112e-02 | 1.453e-02 | 2.591e+00 | 3.330e-03 |
| SYCL        | 12     |  |  | **2.491e-02** | 9.346e-03 | 1.340e+00 | 3.280e-03 |
| SYCL        | 24     |  |  | 2.844e-02 | **8.030e-03** | 7.770e-01 | 3.534e-03 | 
| SYCL        | 48     |  |  | 4.026e-02 | 8.584e-03 | 5.168e-01 | 4.718e-03 | 
| SYCL        | 64     |  |  | 4.270e-02 | 1.512e-02 | 4.137e-01 | 5.813e-03 |
| SYCL        | 96     |  |  | 5.608e-02 | 8.433e-03 | **3.352e-01** | 4.620e-03 |

The table presents the total and component times for different numbers of CPU cores (ncpus). The optimal timings for each component are indicated by bold values.