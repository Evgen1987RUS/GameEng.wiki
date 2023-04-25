# Description

Vector is inherited from the Matrix class. It is used to represent a vector.

# Constructor

`public Vector(int N, int M) : base(N, M)`

Creates a vector with n by m dimensions, where m is ignored and is considered to be equal zero.

# Methods

`float ScalarProduct(Vector vector)`

Returns the scalar product of two vectors.

`Vector CrossProduct(Vector vector)`

Returns the cross product of two vectors.

`float Length()`

Returns the length of a vector.

# Operators

`vector1 % vector2`

Scalar product of two vectors.

`vector1 ^ vector2`

Cross product of two vectors.