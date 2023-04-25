# Description

VectorSpace contains the basis as well as all of the operations done with the basis.

# Constructor

`public VectorSpace(int dimension, params Vector[] args)`

Creates the vector space with the specified dimensions and set basis.

# Methods

`float ScalarProduct(Vector vector1, Vector vector2)`

Returns the scalar product of two vectors calculated with the consideration of the set basis (done through a gram matrix).

`Vector PointToVector(Point point)`

Returns the representation of a point in vector form with the consideration of the set basis. 