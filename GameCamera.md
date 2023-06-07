Inherited class from Entity class. Implements camera for the game.

## Constructors


`public GameCamera(CoordinateSystem coordinateSystem, float fov, float drawDistance) : base(coordinateSystem)` - camera constructed with just the fov and draw distance.

`public GameCamera(CoordinateSystem coordinateSystem, float fov, float vfov, float drawDistance) : base(coordinateSystem)` - camera constructed with the fov and vfov as well as draw distance.

`public GameCamera(CoordinateSystem coordinateSystem, float fov, Point lookAt, float drawDistance) : base(coordinateSystem)` - through fov, draw distance and a directional vector for where to look at for the camera.

`GameCamera(CoordinateSystem coordinateSystem, float fov, Point lookAt, float vfov, float drawDistance) : base(coordinateSystem)` - through fov, vfov, draw distance and a directional vector for where to look at for the camera.

## Methods

        