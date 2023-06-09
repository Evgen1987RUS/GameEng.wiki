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