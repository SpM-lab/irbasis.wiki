# Python
## Requirements
You need to install only a few standard scientific libraries (such as numpy, scipy, h5py) shown in [our PyPI project page](https://pypi.org/project/irbasis/).
If you install irbasis through pip, pip will take care of these dependencies properly.

## Installation
All what you need to do is to put [irbasis.py](https://github.com/SpM-lab/irbasis/blob/master/python/irbasis.py) and [irbasis.h5](https://github.com/SpM-lab/irbasis/blob/master/database/irbasis.h5) into your working directory.
You can load irbasis and use the full functionality.

Alternatively, you can install the irbasis library via pip like this. This package contains the data file (irbasis.h5) as well.

```
python -mpip install -U pip
python -mpip install -U irbasis
```

# C++

## Requirements
You need a C++03-compatible compiler.
The use of the C++ irbasis library requires only the HDF5 C library (not C++).

## Installation
The C++ library consists of a single header file.
All what you need to do is to include [irbasis.hpp](https://github.com/SpM-lab/irbasis/blob/master/c++/irbasis.hpp) in your C++ project.
The data file [irbasis.h5](https://github.com/SpM-lab/irbasis/blob/master/database/irbasis.h5) will be read at runtime.
Please do not forget to link your executable to the HDF5 C library.