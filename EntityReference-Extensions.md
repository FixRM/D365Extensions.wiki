## EntityReference Extensions
Set of extension methods for Microsoft.Xrm.Sdk.EntityReference base class. At the moment just two simple but sometimes useful type conversion methods.

### ToEntity
Gets the entity based on the EntityReference.
```C#
public Entity ToEntity();
```

### ToEntity\<T\>
Gets the entity based on the EntityReference as the specified type.
```C#
public T ToEntity<T>() where T : Entity;
```