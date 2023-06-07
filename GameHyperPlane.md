Class for creating a hyper plane object. Inherits from `GameObject` class.

## Constructor

`public GameHyperPlane(CoordinateSystem coordinateSystem, Point position, Vector direction, Vector normal) : base(coordinateSystem, position, direction)`

## Method

`public override float? IntersectionDistance(Ray ray)` - calculates the distance between the start of a ray and it's surface.

```c#
public override float? IntersectionDistance(Ray ray)
        {
            if (CoordinateSyst.VectorSpace.ScalarProduct(Normal, Direction) < 0.001)
            {
                if (CoordinateSyst.VectorSpace.ScalarProduct(Normal, ray.InitialPoint - Position) < 0.001)
                {
                    return 0;
                }
                else
                {
                    return null;
                }
            } 
            else
            {
                Point intersectionPoint = ray.InitialPoint + Direction * (-(CoordinateSyst.VectorSpace.ScalarProduct(Normal, ray.InitialPoint - Position)) / (CoordinateSyst.VectorSpace.ScalarProduct(Normal, Direction)));
                return CoordinateSyst.VectorSpace.Length(intersectionPoint - ray.InitialPoint);
            }
        }
```

`public override void PlanarRotation(int axis1, int axis2, float angle)` - TODO :

`public override void Rotation_3D(float angleX, float angleY, float angleZ)` - TODO :