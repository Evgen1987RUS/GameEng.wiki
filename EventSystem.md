Class for catching events, e. g. inputs.

## Constructor

`public EventSystem()`

## Methods

`public void Add(string name)` - adds a new event into the dictionary.

`public void Remove(string name)` - removes an event from the dictionary.

`public void Handle(string name, Action method)` - adds a new method to the specified event. 

`public void RemoveHandled(string name, Action method)` - removes a method from the specified event.

`public void Trigger(string name)` - activates all of the methods that are bound to the specified event.

`public List<Action> GetHandled(string name)` - returns the list of methods bound to the specified event.

## Overloads

`public List<Action> this[string name]` - overload for [ ], functions the same way as `GetHandled` method: returns all methods bound to the specified event.