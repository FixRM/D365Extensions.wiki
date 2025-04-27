## Entity Extensions
Set of extension methods for Microsoft.Xrm.Sdk.Entity base class.

### GetFormatedValue
Simplifies getting values from Entity.FormattedValues collection.
```C#
public String GetFormatedValue(String attributeLogicalName);
```

### GetFormatedValue with alias
> Introduced in version 1.0.37
Simplifies getting values from Entity.FormattedValues collection.
```C#
public String GetFormatedValue(string attributeLogicalName, string alias);
```

### GetAliasedValue
Simplifies getting values from linked entities attributes wraped in AliasedValue class. This kind of attributes can be queried by FetchExpression or QueryExpression using Linked Entities.
```C#
public T GetAliasedValue<T>(String attributeLogicalName, String alias);
```

### GetAliasedEntity
Simplifies getting multiple linked entitiy attrubutes by allocating them to separate Entity.
```C#
public Entity GetAliasedEntity(String entityLogicalName, String alias = null);
```

### GetAliasedEntity\<T\>
Generic version of GetAliasedEntity.
```C#
public T GetAliasedEntity<T>(String entityLogicalName, String alias = null) where T : Entity;
```

### MergeAttributes
Add attributes form source Entity if they don't exist in target Entity. Very convenient way to compose attribute values from plugin Target and PreImage to operate single Entity instance.
```C#
public void MergeAttributes(Entity source);
```
### SetAttributeValue
Safely sets attribute value.
```C#
public bool SetAttributeValue(String name, Object value);
```
### ToEntityReference
> Introduced in version 1.0.37

As it turns out, OOB ToEntityReference method is not copying KeyAttributes collection. New parameter has to be added to be valid override of ToEntityReference.
```C#
public EntityReference ToEntityReference(bool withKeys);
```

### RemoveUnchanged
> Introduced in version 2.2.0

Remove attributes form target Entity if they have the same value in source Entity

> Note that EntityCollection attributes are compared only by Entity Id's

```C#
public void RemoveUnchanged(this Entity target, Entity source)
```

### ApplyChanges
> Introduced in version 2.4.0

Update target entity attributes with values from source entity and REMOVE values that didn't change

> Note that EntityCollection attributes are compared only by Entity Id's

```C#
public void ApplyChanges(Entity source, bool removeUnchanged = true)
```

### Clone\<T\>
> Introduced in version 2.4.0

Creates a copy of given Entity

> Note that RowVersion, EntityState, ExtensionData and RelatedEntities are not copied

```C#
public T Clone<T>(this T entity) where T : Entity, new()
```

### ToColumnSet
> Introduced in version 2.4.0

Create ColumnSet based on entity attributes keys

```C#
public ColumnSet ToColumnSet();
```