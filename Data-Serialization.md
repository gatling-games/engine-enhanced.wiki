Gatling contains a data serialization system to persist GameObjects and Components to disk and transfer them across networks.

## PropertyTable Format
A PropertyTable stores a list of named properties for a serialized object. 

All values are stored as text and default values are omitted.

Exactly one value is stored per line. A line contains the property name and the property value.

```
{
    IntValue1 = 109123126  
    IntValue2 = -231238  
    StringValue = A long serialized string  
    Gravity = 0 -9.8 0
    Texture = Resources\Textures\wood_planks.tga
}
``` 

All PropertyTable lists begin and end with a { and }. This allows multiple property tables to be nested inside each other:

```
{
    IntValue1 = 109123126
    ChildPropertyTable {
        ChildValue1 = 17
        ChildValue2 = Text goes here
    }
}
```

## How To Use
The serialization system works automatically for all objects inheriting from ISerializableComponent.

The serialization system will automatically call the serialize() virtual method when data needs to be written to or read from the object.

Pass each variable that should be serialized to the PropertyTable, specifying the property name and the default value. Fields that match their default value are not stored in the table, making PropertyTable files smaller and allowing unchanged settings to be globally updated easily.

The same *serialize()* method is used when both reading and writing properties from the component.
```cpp
void serialize(PropertyTable &table)
{
    table.serialize("IntValue1", intValue1, 578);
    table.serialize("IntValue2", intValue2, 578);
    table.serialize("StringValue", stringValue, "Hello World");
}
```

ISerializable objects can be nested inside each other without any issues, as shown below.

```cpp
void serialize(PropertyTable &table)
{
    table.serialize("NameOfField", fieldThatImplementsISerializable);
}
```
