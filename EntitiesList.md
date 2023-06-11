Class for storaging all entities that were defined.

## Constructor

`public EntitiesList(List<Entity> entities)`

## Methods

`public void Append(Entity entity)` - adds an entity to the list of entities.

`public void RemoveEntity(Entity entity)` - removes the entity by the given key. Also checks whether such an entity even exists.

`public Entity GetEntity(Identifier id)` - fetches the entity by the given key. Also checks whether such an entity even exists.

`public IEnumerator<Entity> GetEnumerator()` - Enumerator

## Overloads

`public Entity this[Identifier id]` - overload for [ ] brackets. Runs `GetEntity` method.