Gatling contains a data serialization system to persist GameObjects and Components to disk and transfer them across networks.

## How To Use
The serialization system works automatically for all GameObjects.

To serialize data in custom components, override the Component *serialize()* method. 

Pass each variable that should be serialized to the PropertyTable, specifying the property name and the default value. Default values are not stored in the table, allowing changes to affect all templates without needing their files to be modified.

The same *serialize()* method is used when both reading and writing properties from the component.
```cpp
void serialize(PropertyTable &table)
{
    table.serialize("IntValue1", intValue1, 578);
    table.serialize("IntValue2", intValue2, 578);
    table.serialize("StringValue", stringValue, "Hello World");
}
```

## PropertyTable Format
A PropertyTable stores a list of named properties for a serialized object. 

All values are stored as text and default values are omitted.

Exactly one value is stored per line. A line contains the property name, a space, and the property value.

```
IntValue1 109123126  
IntValue2 -231238  
StringValue A long serialized string  
Gravity 0 -9.8 0
Texture Resources/Textures/wood_planks.tga
``` 

## SerializedGameObject Format
A SerializedGameObject stores a list of components and their properties for a single GameObject.

The file starts with the name of the game object, followed by a list of components attached to it.

Each component is assigned a unique ID, used to reference it later in the file. 

After this, each component is given a property table. A property table in this file starts with a *PropertyTable componentID propertyCount* header and continues until the next property table starts.

```
SerializedGameObject Tank  
AddComponent Transform 71849  
AddComponent StaticMesh 12432  
PropertyTable 71849 2  
Position 16.26 0 0  
Rotation 0.692 0.0 0.111 0.43  
PropertyTable 12432 2  
Material Resources/Materials/tank.mat  
Mesh Resources/Meshes/tank.obj  
```
