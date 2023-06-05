# Change Log @ 01.06.2023

* New namespace: Engine, created for new classes.
* New class `Ray`: (currently a stub, with initialiser and fields);
* New class `Identifier`: a class to generate new identifiers and save old ones in the memory;
* New class `Entity`: a class which describes any entity that we wish to add to the game;
* New class `EntitiesList`: a class which contains ALL entitiess that were added to the game;
* New class `Game`: a class with the functionalities that are required to make the game operational (e. g. methods `Run()`, `Exit()`, `Update()`).
* New class `GameObject`: a class that inherits from the `Entity` class. Made for manipulating objects in the game.
* New class `GameCamera`: a class for the camera, contains different constructors for different cameras

# Change Log @ 05.06.2023

* Remake of `Generate()` method from `Identifier` class. Now generates an identifier by incrementing the previous identifier.