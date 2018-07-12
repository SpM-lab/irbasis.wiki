In the following, we demonstrate how to use irbasis database.
The irbasis database is available in Python and C++.
irbasis can calculate the IR basis functions, its Fourier transform, the derivatives and corresponding singular values.


# Usage of interface (Python, C++)
## Python
You can download [api.py](https://github.com/SpM-lab/irbasis/blob/master/sample/api.py)
and save it to your working directory.
Then, type the following statement

```python
python api.py
```

## C++
You can download [api.cpp](https://github.com/SpM-lab/irbasis/blob/master/sample/api.py)
and save it to your working directory.
You can build the sample program as follows (see [compile.sh](https://github.com/SpM-lab/irbasis/blob/master/sample/compile.sh)).

```c++
g++ api.cpp -I /usr/local/include -L /usr/local/lib -lhdf5 -DNDEBUG -O3
```

When running the executable, irbasis.h5 must exist in your working directory.

# Plotting the IR basis function (Python)
This sample code [uv.py](https://github.com/SpM-lab/irbasis/blob/master/sample/uv.py) plots the IR basis functions u(x) and v(y) for Lambda = 1000 and fermions.
![Fig](./images/u.png)
![Fig](./images/v.png)

# Computing expansion coefficients by numerical integration(Python)
In this sample, we demonstrate how to compute expansion coefficients of a given imaginary-time Green's function G_l. We choose the insulator-like spectrum with the pole at \omega = 2 as the model.
The technical details are given in Appendix B of N. Chikano et al. arXiv:*****.

The parameters are beta = 100, Lambda = 1000 with fermions. You can simply download [gl.py](https://github.com/SpM-lab/irbasis/blob/master/sample/gl.py)
and save it to your directory. Then, type

"""python
python gl.py 
"""

This python file draws the figure which plots the absolute value of expansion coefficients G_l with respect to l.

# Converting IR to Matsubara representation(Python)
In this sample, we demonstrate how to transform an imaginary-time Green function to one with the Matsubara frequency i\omega_n. We choose the insulator-like spectrum with the pole at \omega = 2 as the model.
The parameters are beta = 100, Lambda = 1000 with fermions.
 
You can simply download [giwn.py](https://github.com/SpM-lab/irbasis/blob/master/sample/giwn.py)
and save it to your directory. Then, type

```python
python giwn.py 
```

This python file draws the figure which plots the exact G(i\omega_n) and converted G(I\omega_n) from IR.
The former is calculated from G(I\omega_n) = 1/(I\omega_n - pole). 

# A
In particular, we expand the second basis function for tau (i.e., l = 1).
The parameters are beta = 100, Lambda = 1000.

We can simply download [computing_gl.py](https://github.com/SpM-lab/irbasis/blob/master/sample/computing_gl.py) and save it to your working directory.
Then, type
```python
python irbasis.py
```

Then, you will see the following output messages. As expected, only the second component is non-zero (the value should be sqrt(beta/2)).
```
0 (-7.636464151128166e-16+0j)
1 (7.07106781186549+0j)
2 (6.421947331500091e-16+0j)
3 (3.098219788358316e-15+0j)
4 (1.5498547225421164e-15+0j)
```