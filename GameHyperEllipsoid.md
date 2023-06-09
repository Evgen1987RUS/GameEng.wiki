Class for creating the hyper ellipsoid for the game.

## Constructor

`public GameHyperEllipsoid(CoordinateSystem coordinateSystem, Point position, Vector direction, List<float> semiaxes) : base(coordinateSystem, position, direction)`

## Methods

`public override float? IntersectionDistance(Ray ray)` - calculates and returns the length of the ray. If there is no intersection between they ray and the ellipsoid returns "null".

`public override void Rotation_3D(float angleX, float angleY, float angleZ)` - rotates the ellipsoid by rotating the direction vector. 

