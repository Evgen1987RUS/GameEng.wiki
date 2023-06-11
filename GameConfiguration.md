Class which accesses the config file and writes down all of the variables into a dictionary type variable which is accessed publically.

## Constructor

`public GameConfiguration()` - adds predetermined variable values since no file path is given.

`public GameConfiguration(string filePath)` - adds variable values from the file that was given. if file path is non-existant, was given with a spelling mistake or empty adds predetermined values to the configuration.

## Methods 

`SetVariable(string name, dynamic value)` - sets new value for the specified property.

`GetVariable(string name)` - fetches the value of the specified property.

`ExecuteFile(string filePath)` - reassignes the values of the config in the internal buffer for these properties with the new values from the specified config file.

`Save(string filePath)` - reassignes the values of the specified config in the .config file itself. New values are taken from the internal buffer.

## Overload

`public dynamic this[string property]` which fetches the value from a property.