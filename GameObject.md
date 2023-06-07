**Abstract** class that is responsible for manipulating the objects in the game.

## Constructor

`public GameObject(CoordinateSystem coordinateSystem, Point point, Vector direction) : base(coordinateSystem)`

## Methods

`public abstract void PlanarRotation(int axis1, int axis2, float angle);` - abstract method which is individual for every object type. Rotates an object in a plane.

`public abstract void Rotation_3D(float angleX, float angleY, float angleZ);` - abstract method which is individual for every object type. Rotates an object in a 3D space.

`public abstract void IntersectionDistance(Ray ray);` - abstract method whoch is individual for every object type. Calculates the distance between the start of the ray and the intersection point of the ray with an object.

`public void Move(Vector direction)` - moves an object along the direction vector.

`public void SetPosition(Point position)` - sets the position for an object at a certain point.

`public void SetDirection(Vector direction)` - sets the position vector for an object.
