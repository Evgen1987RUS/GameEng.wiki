# Description

Matrix class contains an array, which is represented as a matrix.

# Constructor
`public Matrix(int n, int m)`

Creates a matrix with n by m dimensions.


# Methods
`Matrix CreateMatrixWithoutColumn(int column)`

Returns a matrix that was inputed without the specified column.


`Matrix CreateMatrixWithoutRow(int row)`

Returns a matrix that was inputed without the specified row.


`float Determinant()`

Returns matrix's determinant.


`Matrix Inverse()`

Returns an inversed matrix.


`Matrix Transpose()`

Returns a transposed matrix.


`Matrix Identity(int n)`

Returns an identity matrix with dimensions of n by n.


`Matrix GramMatrix(params Vector[] args)`

Returns a gram matrix, created from the given vectors.


`dynamic Rotate(params float[] args)`

Returns a rotated matrix, vector.


`void Print(Matrix matrix)`

A utility function which prints out a matrix, a vector or a point.


# Operator overloads
`matrix1 + matrix2`

Sum of two matrices.


`matrix1 - matrix2`

Difference of two matrices.


`matrix1 * matrix2`

Multplication of two matrices.


`matrix * number` and `number * matrix`

Multiplication of a matrix and a number.


`matrix / number`

Division of a matrix by a number.