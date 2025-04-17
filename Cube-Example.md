



Directory: /home/bylaska/PWDFT/QA/Cube

mpirun -np 1 ../../build_cuda2/pwdft distort.nw

### GPU Timings Table ### 

| machine     | nodes  | ngpus  |   cputime | non-local |       ffm |       fmf |       fft | diagonalize | 
| :----:      | :----: | :----: |       ---:|        --:|        --:|        --:|      ---: |          --:|
| Aurora      | 1      | 12     |  2.850e+00| 7.563e-02 | 2.511e-02 | 4.039e-02 | 1.264e+00 | 5.293e-03 |
| Aurora      | 2      | 24     | 1.906e+00 | 4.293e-02 | 1.713e-02 | 2.209e-02 | 5.783e-01 | 4.617e-03 |
| Aurora      | 3      | 36     |  |  | | |  |  |
| Aurora      | 4      | 48     | 1.965e+00 | 3.587e-02 | 1.788e-02 | 1.870e-02 | 4.631e-01 | 5.932e-03 |
| Aurora      | 5      | 60     |  |  | |  |  |   |
| Aurora      | 6      | 72     | 4.330e-01 | 6.061e-02 | 1.605e-02 | 1.502e-02 | 4.460e-01 | 5.916e-03 |
| Aurora      | 7      | 84     |  | |  |  | |  |
| Aurora      | 8      | 96     | 3.700e-01 | 4.986e-02 | 1.871e-02 | 1.481e-02 | 4.893e-01 | 8.064e-03 |

![output](https://github.com/user-attachments/assets/9dfdf7f8-f736-40f9-bdb3-d8fa2cd06d24)
