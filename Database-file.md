# Available data
The database file `irbasis.h5` in the git repository contains data for Lambda=10, 10<sup>2</sup>, 10<sup>3</sup>, 10<sup>4</sup>.<br>
You can download [an extended database file](https://shinaoka.sakura.ne.jp/data/irbasis.h5) containing data for Lambda = 10<sup>5</sup>, 10<sup>6</sup>, 10<sup>7</sup> additionally. 

# File format
The file format of the database is HDF5.
IR basis sets for different parameter sets are stored in different HDF5 groups.
Each group sets must have the structure as follows:


| Dataset         | Type and dimensions         | Description                                               |
|-----------------|-----------------------------|-----------------------------------------------------------|
| info/Lambda     | _double_                      | Dimensionless parameter <img src="http://mathurl.com/y95dpdzk.png" />.                             |
| info/dim        | _int_                         | Number of basis functions and singular values (_dim_).      |
| info/statistics | _int_                         | Statistics (1 for fermions and 0 for bosons).             |
| sl              | _double_  (_dim_)                | Singular values <img src="http://mathurl.com/y7sd9p8p.png" /> .                                     |
| ulx/np          | _int_                         | Degree of the piece-wise polynomials for <img src="http://mathurl.com/yc8dkmjl.png" /> (= <img src="http://mathurl.com/ybypbune.png" />). |
| ulx/ns          | _int_                         | Number of sections for x ∈ [0, 1] (= <img src="http://mathurl.com/yb3f254b.png" /> ).               |
| ulx/data        | <img src="http://mathurl.com/y6wssa38.png" />| Coefficients of the piece-wise polynomials for <img src="http://mathurl.com/yc8dkmjl.png" />.   |
| vly/np          | _int_                         | Degree of the piece-wise polynomials for <img src="http://mathurl.com/y7ns342g.png" /> (= <img src="http://mathurl.com/y7whxk9u.png" />).  |
| vly/ns          | _int_                         | Number of sections for y ∈ [0, 1] (= <img src="http://mathurl.com/yalbclw8.png" /> ).               |
| vly/data        | <img src="http://mathurl.com/ycmm43vl.png" /> | Coefficients of the piece-wise polynomials for <img src="http://mathurl.com/y7ns342g.png" />.    |

Please see the reference written by N. Chikano, K. Yoshimi, J. Otsuki, H. Shinaoka (in preparation) for details to reconstruct of IR basis functions.