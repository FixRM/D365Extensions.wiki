## OrganizationServiceFault Extensions
### GetErrorCode
> Introduced in version 2.2.0

Converts OrganizatioService fault`s ErrorCode to ErrorCodes enumeration value

```C#
public ErrorCodes? GetErrorCode();
```

ErrorCodes is generated from [original documentation](https://raw.githubusercontent.com/MicrosoftDocs/powerapps-docs/main/powerapps-docs/developer/data-platform/includes/data-service-error-codes.md) from Microsoft. You can also check PowerShell script if you want to generate your own code.

## ExecuteMultipleResponse Extensions
### GetFaultedResponses
> Introduced in version 2.2.0

Returns collection of faulted ExecuteMultipleResponseItems

```C#
public ExecuteMultipleResponseItemCollection GetFaultedResponses();
```

### ThrowIfFaulted
> Introduced in version 2.2.0

Throws AggregateException that contains faults from related ExecuteMultipleResponseItems

```C#
public void ThrowIfFaulted();
```

## ExecuteMultipleResponseItem Extensions

### IsFaulted
> Introduced in version 2.2.0

Checks if this ExecuteMultipleResponseItem if contains a fault

```C#
public bool IsFaulted();
```

### GetFaultException
> Introduced in version 2.2.0

Creates FaultException<OrganizationServiceFault> from this ExecuteMultipleResponseItem`s fault

```C#
public FaultException<OrganizationServiceFault> GetFaultException();
```

### ThrowIfFaulted
> Introduced in version 2.2.0

Throws a FaultException<OrganizationServiceFault> if this ExecuteMultipleResponseItem if contains a fault

```C#
public void ThrowIfFaulted();
```

## EntityImageCollection Extensions

### GetImage
> Introduced in version 2.2.0

Safely gets value from EntityImageCollection

```C#
public Entity GetImage(string name);
```

### GetImage\<T\>
> Introduced in version 2.2.0

Safely gets value from EntityImageCollection

```C#
public T GetImage<T>(string name) where T : Entity;
```

## EntityCollection Extensions
> Introduced in version 2.3.0
> Methods below supports only ActivityParty collections

### ContainsAddress
Checks if ActivityParty list contains email address
```C#
public bool ContainsAddress(string addressUsed)
```

### GetPartiesInDomain
Returns members of ActivityParty list whose email address refers to required domain
```C#
public EntityCollection GetPartiesInDomain(string addressUsedDomain)
```

### GetPartiesNotInDomain
Returns members of ActivityParty list whose email address refers DON'T to required domain
```C#
public EntityCollection GetPartiesNotInDomain(string addressUsedDomain)
```

## RelatedEntityCollection Extensions
> Introduced in version 2.11.0

### Get
Get collection of related entities. Don`t use it with EB classes, use code generated relationship properties instead.
```C#
public EntityCollection Get(string relationshipSchemaName, EntityRole? primaryEntityRole = null)
```

### AddTo
Add entity to related entity collection. If collection is not found, it will be created. Don`t use it with EB classes, use code generated relationship properties instead.
```C#
public void AddTo(string relationship, Entity entity)
public void AddTo(Relationship relationship, Entity entity)
public void AddTo(string relationship, IEnumerable<Entity> entities)
public void AddTo(Relationship relationship, IEnumerable<Entity> entities)
```

## RelationshipQueryCollection Extensions
> Introduced in version 2.11.0

### Add
Adds relationship-query pair
```C#
public void Add(string relationshipName, QueryBase query)
public void Add(string relationshipName, string entityLogicalName, ColumnSet columnSet)
```

### Add\<T\>
Adds relationship-query pair
```C#
public void Add<T>(Expression<Func<T, object>> relationshipName, QueryBase query) where T : Entity
public void Add<T>(Expression<Func<T, object>> relationshipName, ColumnSet columnSet) where T : Entity
```