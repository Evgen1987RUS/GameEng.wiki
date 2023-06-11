Inherited class from GameObject class. Implements camera for the game.

## Constructors

`public GameCamera(CoordinateSystem coordinateSystem, Point point, Vector direction, GameConfiguration gameConfiguration, int placeholder) : base(coordinateSystem, point, direction)` - camera constructed with just the fov and draw distance.

`public GameCamera(CoordinateSystem coordinateSystem, Point point, Vector direction, GameConfiguration gameConfiguration) : base(coordinateSystem, point, direction)` - camera constructed with the fov and vfov as well as draw distance.

`public GameCamera(CoordinateSystem coordinateSystem, Point point, Vector direction, Point lookAt, GameConfiguration gameConfiguration) : base(coordinateSystem, point, direction)` - through fov, draw distance and a directional vector for where to look at for the camera.

`public GameCamera(CoordinateSystem coordinateSystem, Point point, Vector direction, Point lookAt, GameConfiguration gameConfiguration, int placeholder) : base(coordinateSystem, point, direction)` - through fov, vfov, draw distance and a directional vector for where to look at for the camera.

## Methods

`public Ray[,] GetRays(int horizontalBlocks, int verticalBlocks)` - returns an array of all rays that are sent from the camera.