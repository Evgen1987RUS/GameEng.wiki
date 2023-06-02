Class for generating identifiers.

## Constructor

`public Identifier()` - important to note that on initializing we generate an identifier using the method `Generate()`

## Methods

`Generate()` - generates a random identifier:
```c# 
public void Generate() 
{
    string charsForGenerate = "abcdefghijkmnopqrstuvwxyzABCDEFGHJKLMNOPQRSTUVWXYZ0123456789";
    Random randomNumber = new();
    char[] chars = new char[16];

    for (int i = 0; i < 16; i++)
    {
        chars[i] = charsForGenerate[randomNumber.Next(59)];
    }

    _value++;
    _valueNumber++;
    Identifiers.Add(new string(chars));
}
```

`GetValue()` - returns the latest identifier