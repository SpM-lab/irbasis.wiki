# Calculation examples 
In this sample, we demonstrate how to use irbasis database. irbasis is available in Python and C++.
irbasis can calculate the IR basis functions, its Fourier transform, the derivation and corresponding singular values.



# Simple calculation samples(Python, C++)
Python
You can download Python file [api.py](https://github.com/SpM-lab/irbasis/blob/master/sample/api.py)
and save it to your working directory.
Then, type the following statement
```python
python api.py
```

C++
You can download Python file [api.cpp](https://github.com/SpM-lab/irbasis/blob/master/sample/api.py)
and save it to your working directory.
Note that the hdf5 file is required when you compile spi.cpp. so you should type the following statement(see [compile.sh](https://github.com/SpM-lab/irbasis/blob/master/sample/compile.sh))
```C++
g++ api.cpp -I /usr/local/include -L /usr/local/lib -lhdf5 -DNDEBUG -O3
```

# Plotting the IR basis function(Python)
A sample code [uv.py](https://github.com/SpM-lab/irbasis/blob/master/sample/uv.py) plots the IR basis function in x and y space u(x) and v(y).
![Fig](https://github.com/SpM-lab/irbasis/wiki/Samples/u.pdf)
![Fig](https://github.com/SpM-lab/irbasis/wiki/samples/v.pdf)

# Computing expansion coefficients by numerical integration(Python)
In this sample, we demonstrate how to compute expansion coefficients of a given imaginary-time Green's function.
The technical details are given in Appendix B of N. Chikano et al. arXiv:*****.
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