# Description

VectorSpace contains the basis as well as all of the operations done with the basis.

# Constructor

`public VectorSpace(int dimension, params Vector[] args)` - creates the vector space with the specified dimensions and set basis.

# Methods

`public float ScalarProduct(Vector vector1, Vector vector2)` - returns the scalar product of two vectors calculated with the consideration of the set basis (done through a gram matrix).

`public Vector CrossProduct(Vector vector1, Vector vector2)` - returns the cross product of two vectors with respect to the set basis.

`public float Length(Vector vector)` - returns the length if the vector calculated with the respect to the set basis.

`public Vector PointToVector(Point point)` - returns the representation of a point in vector form with the consideration of the set basis. 