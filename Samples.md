In the following, we demonstrate how to use irbasis database.
The irbasis database is available in Python and C++.
irbasis can calculate the IR basis functions, its Fourier transform, the derivatives and corresponding singular values.

**In the following, we assume that you have installed the irbasis Python library via pip.**
If not, please modify the sample script files appropriately to specify the location of a database file (see a comment in api.py).

**Some of sample Python scripts depend on scipy and matplotlib.**

## Contents
* [Usage of interface (Python, C++)](#usage-of-interface-python-c)
* [Plotting the IR basis function (Python)](#plotting-the-ir-basis-function-python)
* [Step by step examples (Python)](https://nbviewer.jupyter.org/github/SpM-lab/irbasis/blob/master/sample/step_by_step_examples.ipynb)
* [Transformation between representations (Python)](#transformation-between-representations-python)
* [Sparse sampling](#sparse-sampling)
* [How to use from Julia](#How-to-use-from-Julia)

# Usage of interface (Python, C++)
## Python
You can download [api.py](https://github.com/SpM-lab/irbasis/blob/master/sample/api.py)
and save it to your working directory.
Then, please run the following command

```python
python api.py
```

You can study also our step-by-step examples in [a jupyter notebook](https://github.com/SpM-lab/irbasis/blob/master/sample/step_by_step_examples.ipynb).

## C++
You can download [api.cpp](https://github.com/SpM-lab/irbasis/blob/master/sample/api.cpp) and [step\_by\_step\_examples.cpp](https://github.com/SpM-lab/irbasis/blob/master/sample/step_by_step_examples.cpp) to your working directory.
After copying irbasis.hpp into the same directory,
you can build the sample program as follows (see [compile.sh](https://github.com/SpM-lab/irbasis/blob/master/sample/compile.sh)).

```c++
g++ api.cpp -o api -I /usr/local/include -L /usr/local/lib -lhdf5 -DNDEBUG -O3
g++ step_by_step_examples.cpp -o step_by_step_examples -I /usr/local/include -L /usr/local/lib -lhdf5 -DNDEBUG -O3
```

Here, we assume that the header file and the library file of the HDF5 C library are installed into "/usr/local/include" and  "/usr/local/lib", respectively.
When running the executable, irbasis.h5 must exist in your working directory.

# Plotting the IR basis function (Python)
This sample code [uv.py](https://github.com/SpM-lab/irbasis/blob/master/sample/uv.py) plots the IR basis functions u(x) and v(y) for Lambda = 1000 and fermions.

![Fig](./images/u.png)
![Fig](./images/v.png)

# Transformation between representations (Python)
In this sample, we demonstrate how to compute expansion coefficients of a given imaginary-time Green's function G_l and transform an imaginary-time Green function to one with the Matsubara frequency i\omega_n. We choose the insulator-like spectrum with the pole at \omega = 2 as the model. The technical details are given in Appendix B of N. Chikano et al. arXiv:*****. The parameters are beta = 100, Lambda = 1000 with fermions.
 
You can simply download [giwn.py](https://github.com/SpM-lab/irbasis/blob/master/sample/giwn.py)
and save it to your directory. Then, type

```python
python giwn.py 
```

This python file generates two figures as shown below. The upper figure plots the absolute value of expansion coefficients G_l with respect to l.
The lower plots the exact G(i\omega_n) and G(i\omega_n) converted from G_l.
The former is calculated by G(i\omega_n) = 1/(i\omega_n - pole). 

![Fig](./images/gl.png)
![Fig](./images/Giw.png)

# Sparse sampling
Here is a [jupyter notebook](https://colab.research.google.com/drive/1oYri7sz9dqleI3_P4x3OAEJZBUXnJzLx?hl=ja) which demonstrates the sparse sampling techniques proposed in [arXiv:1908.07575](https://arxiv.org/abs/1908.07575).

# How to use from Julia
irbasis can be used from Julia through PyCall.jl.
Here is [a jupyter notebook](https://nbviewer.jupyter.org/github/SpM-lab/irbasis/blob/master/sample/how_to_use_from_Julia.ipynb).