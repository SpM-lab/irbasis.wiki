# Python

You need to install only a few standard scientific libraries (such as numpy, h5py) shown in [our PyPI project page](https://pypi.org/project/irbasis/).
If you install irbasis through pip, pip will take care of these dependencies properly.

We strongly recommend to install the irbasis library using the standard Python package system.
This package contains the data file (irbasis.h5) as well.
```
python -mpip install -U pip
python -mpip install -U irbasis
```

Alternatively, we can put [irbasis.py](https://github.com/SpM-lab/irbasis/blob/master/python/irbasis.py) and [irbasis.h5](https://github.com/SpM-lab/irbasis/blob/master/database/irbasis.h5) into your working directory.
You can load irbasis and use the full functionality.

# C++

You need a C++03-compatible compiler.
The use of the C++ irbasis library requires only the HDF5 C library (not C++).

The C++ library consists of a single header file.
All what you need to do is to include [irbasis.hpp](https://github.com/SpM-lab/irbasis/blob/master/c++/irbasis.hpp) in your C++ project.
The data file [irbasis.h5](https://github.com/SpM-lab/irbasis/blob/master/database/irbasis.h5) will be read at runtime.
Please do not forget to link your executable to the HDF5 C library.

# Building unit tests [only for developers and advanced users]
You can build unit tests for C++ and Python using CMake.

First, you can configure your build using CMake as follows.

```
cmake \
    -DCMAKE_BUILD_TYPE=Debug \
    irbasis.src
```

irbasis.src is the source-file directory.
Then, you can build and run all tests.

```
make
make test
```

For more details, refer to [our configuration file for Travis CI](https://github.com/SpM-lab/irbasis/blob/master/.travis.yml).

# Building a wheel for Python [only for developers and advanced users]
Refer to [our configuration file for Travis CI](https://github.com/SpM-lab/irbasis/blob/master/.travis.yml).