# Available data
The database file `irbasis.h5` in the git repository contains data for Lambda=10, 10<sup>2</sup>, 10<sup>3</sup>, 10<sup>4</sup>, 10<sup>5</sup>, 10<sup>6</sup>, 10<sup>7</sup>.<br>

# File format
The format of the database file has been changed from v1.x to v2.x.
In v2.1, the basis functions are represented in the piecewise Legendre basis.
For the defition of the piecewise Legendre basis, please refer to (A.5) and (A.6) in PRB 98, 035104 (2018).

IR basis sets for different parameter sets are stored in different HDF5 groups.
Each group sets must have the structure as follows:


| Dataset         | Type and dimensions         | Description                                               |
|-----------------|-----------------------------|-----------------------------------------------------------|
| info/Lambda     | _double_                      | Dimensionless parameter <img src="http://mathurl.com/y95dpdzk.png" />.                             |
| info/dim        | _int_                         | Number of basis functions and singular values (_dim_).      |
| info/statistics | _int_                         | Statistics (1 for fermions and 0 for bosons).             |
| sl              | _double_  (_dim_)                | Singular values <img src="http://mathurl.com/y7sd9p8p.png" /> .                                     |
| ulx/np            | _int_                         | Degree of the piece-wise polynomials for <img src="http://mathurl.com/yc8dkmjl.png" /> (= <img src="http://mathurl.com/ybypbune.png" />). |
| ulx/ns            | _int_                         | Number of sections for x ∈ [0, 1] (= <img src="http://mathurl.com/yb3f254b.png" /> ).               |
| ulx/data          | _double_ (_dim_, _n_<sup>_u_</sup><sub>_s_</sub>, _n_<sup>_u_</sup><sub>_p_</sub>+1)  | Expansion coefficients in the piecewise Legendre basis   |
| ulx/section\_edges | _double_ (_n_<sup>_u_</sup><sub>_s_</sub>+1)  | Edges of the sections   |
| ulx/section\_edges\_corr | _double_ (_n_<sup>_u_</sup><sub>_s_</sub>+1)  | Corrections to ulx/section_edges (higher digits)   |
| vly/np          | _int_                         | Degree of the piece-wise polynomials for <img src="http://mathurl.com/y7ns342g.png" /> (= <img src="http://mathurl.com/y7whxk9u.png" />).  |
| vly/ns          | _int_                         | Number of sections for y ∈ [0, 1] (= <img src="http://mathurl.com/yalbclw8.png" /> ).               |
| vly/data        | <img src="http://mathurl.com/ycmm43vl.png" /> | Expansion coefficients in the piecewise Legendre basis    |
| vly/section\_edges | _double_ (_n_<sup>_v_</sup><sub>_s_</sub>+1)  | Edges of the sections   |
| vly/section\_edges\_corr | _double_ (_n_<sup>_v_</sup><sub>_s_</sub>+1)  | Corrections to vly/section_edges (higher digits)   |