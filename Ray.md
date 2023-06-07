Class for ray-casting

## Constructor

`public Ray(CoordinateSystem coordSystem, Point initalPoint, Vector direction)`

## Methods

`public void Normalize()` - normalizes the direction vector of the ray using the method `Length()` from the [VectorSpace](https://github.com/Evgen1987RUS/GameEng/wiki/VectorSpace) class.

`public Ray[,] GetRays(int horizontalBlocks, int verticalBlocks)` - returns an array of all rays that are sent from the camera.
