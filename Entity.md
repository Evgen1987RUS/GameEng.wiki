Class for defining entites that are put into the game

## Constructor

`public Entity(CoordinateSystem coordinateSystem)`

## Methods

`SetProperty(string property)` - adds a property to the entity

`GetProperty(string property)` - fetches the property by the key. Also checks whether such a property even exists.

`RemoveProperty(string property)` - removes the property by the key. Also checks whether such a property even exists.

## Overloads

`public Entity this[string property]` - overload for [ ] brackets, runs `GetProperty` method.