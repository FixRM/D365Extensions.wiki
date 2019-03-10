## IOrganizationService Extensions
Set of extension methods for IOrganizationService base class. Basically these are simple overrides of existing methods which take EntityReference or Entity instead of separate `Id` and `LogicalName` parameters.

### Associate & Disassociate
Associate & Disassociate methods override. Take EntityReference (insted of separate Id + LogicalName) input parameter.
```C#
public void Associate(EntityReference primaryEntity, Relationship relationship, EntityReferenceCollection relatedEntities);
public void Associate(EntityReference primaryEntity, Relationship relationship, IList<EntityReference> relatedEntities);

public void Disassociate(EntityReference primaryEntity, Relationship relationship, EntityReferenceCollection relatedEntities);
public void Disassociate(EntityReference primaryEntity, Relationship relationship, IList<EntityReference> relatedEntities)
```

### Delete
Delete method override. Take EntityReference (insted of separate Id + LogicalName) input parameter.
```C#
public void Delete(EntityReference reference);
public void Delete(Entity entity);
```

### Retrieve
Retrieve method override.  Take EntityReference (insted of separate Id + LogicalName) input parameter.
```C#
public Entity Retrieve(EntityReference reference, ColumnSet columnSet);
public Entity Retrieve(EntityReference reference, params String[] columns);
```

### Retrieve\<T\>
Generic version of Retrieve.
```C#
public T Retrieve<T>(EntityReference reference, ColumnSet columnSet) where T : Entity;
public T Retrieve<T>(EntityReference reference, params String[] columns) where T : Entity;
```