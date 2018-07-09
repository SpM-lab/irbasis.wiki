| Dataset         | Type and dimensions         | Description                                               |
|-----------------|-----------------------------|-----------------------------------------------------------|
| info/Lambda     | _double_                      | Dimensionless parameter ![f1].                             |
| info/dim        | _int_                         | Number of basis functions and singular values (_dim_).      |
| info/statistics | _int_                         | Statistics (1 for fermions and 0 for bosons).             |
| sl              | _double_  (_dim_)                | Singular values sαl .                                     |
| ulx/np          | _int_                         | Degree of the piece-wise polynomials for uαl (x) (= nup). |
| ulx/ns          | _int_                         | Number of sections for x ∈ [0, 1] (= nus ).               |
| ulx/data        | _double_  (_dim_, nus , nup + 1) | Coefficients of the piece-wise polynomials for uαl (x).   |
| vly/np          | _int_                         | Degree of the piece-wise polynomials for vlα(y) (= nvp).  |
| vly/ns          | _int_                         | Number of sections for y ∈ [0, 1] (= nvs ).               |
| vly/data        | _double_  (_dim_, nvs , nvp + 1) | Coefficients of the piece-wise polynomials for vlα(y).    |

[f1]: http://mathurl.com/y95dpdzk