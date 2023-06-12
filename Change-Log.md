# Change Log @ 11.06.2023
* Finished `GameConfiguration` class.
### New methods for `GameConfiguration` class:
`SetVariable(string name, dynamic value)` - sets new value for the specified property.

`GetVariable(string name)` - fetches the value of the specified property.

`ExecuteFile(string filePath)` - reassignes the values of the config in the internal buffer for these properties with the new values from the specified config file.

`Save(string filePath)` - reassignes the values of the specified config in the .config file itself. New values are taken from the internal buffer.

And a new overload `public dynamic this[string property]` which fetches the value from a property.
***
* Added a folder "config" with "default.config" file inside where most of the variable for the workings of the game are situated (e. g. fps, fovs, etc.)
* New exception `NoPathFound`. Raised when the inputted path is not found in the directory
* Added new field of EventSystem type to `Game` class.
* Changed all of the variables to their config counterparts (if they had them).
* New config property: "charmap". Contains symbols to visualise the game in the console.
* New method `public IEnumerator<Entity> GetEnumerator()` in `EntitiesList` class.
* New class `GameConsole` - used for visual representation of the game in the console.
* Game implementation




# Change Log @ 09.06.2023

* Fixed "fisheye effect" in `GetRays` method.
* Fixed potential bug when normalizing rays (length of a ray could have been equal to zero and return an error).
* New class `GameHyperEllipsoid` for actions with a hyper ellipsoid.
* New method `public override float? IntersectionDistance(Ray ray)` - calculates the distance to the intersaction point of a ray with the hyper ellipsoid.
* New method `Rotation_3D(float angleX, float angleY, float angleZ)` for `GameHyperEllipsoid`. Rotates the ellipsoid by set angles.
* New class `GameCanvas`. Used to draw the objects on the screen.
* New method `public void Draw()`. It is used to draw the object on the canvas.
* New method `public void Update(GameCamera gameCamera)`. It is used to update the camera.
* New class `EventSystem`. Handles all of the events and harbors all of the methods tied to the events to make them operational. 
### New methods for `EventSystem` class:

`public void Add(string name)` - adds a new event into the dictionary.

`public void Remove(string name)` - removes an event from the dictionary.

`public void Handle(string name, Action method)` - adds a new method to the specified event. 

`public void RemoveHandled(string name, Action method)` - removes a method from the specified event.

`public void Trigger(string name)` - activates all of the methods that are bound to the specified event.

`public List<Action> GetHandled(string name)` - returns the list of methods bound to the specified event.

# Change Log @ 07.06.2023

* New method `Normalize()` for `Ray` class. Normalizes the ray's direction vector. +Test
* New method `CrossProduct(Vector vector1, Vector vector2)` for `VectorSpace` class. Calculates cross product with the respect to the set basis.
* New method `Length()` for `VectorSpace` class. Returns the length of the vector with the respect to the set basis.
* New abstract method `IntersectionDistance(Ray ray)` for `GameObject` class. Calculates the distance from the starting point of a certain ray to it's intersection point with the object. The method need to be abstract since every object will have individual calculations.
* New method `GetRays(int horizontalBlocks, int verticalBlocks)` for `GameCamera` class. Writes down all of the rays that are sent to the screen in an array[,] of rays.
* New class `GameHyperPlane` for drawing the hyperplane for the game.
* `IntersectionDistance(Ray ray)` method override for the `GameHyperPlane` class.

# Change Log @ 05.06.2023

* Remake of `Generate()` method from `Identifier` class. Now generates an identifier by incrementing the previous identifier.
* Reorganization of all files.

# Change Log @ 01.06.2023

* New namespace: Engine, created for new classes.
* New class `Ray`: (currently a stub, with initialiser and fields);
* New class `Identifier`: a class to generate new identifiers and save old ones in the memory;
* New class `Entity`: a class which describes any entity that we wish to add to the game;
* New class `EntitiesList`: a class which contains ALL entitiess that were added to the game;
* New class `Game`: a class with the functionalities that are required to make the game operational (e. g. methods `Run()`, `Exit()`, `Update()`).
* New class `GameObject`: a class that inherits from the `Entity` class. Made for manipulating objects in the game.
* New class `GameCamera`: a class for the camera, contains different constructors for different cameras