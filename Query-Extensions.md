# Query Extensions
Extensions for Microsoft.Xrm.Sdk.Query types.

## Closing a gap between late and early bound types
> Introduced in version 1.2.0

> Reflection is used to get entity or attribute logical name since version 1.3.0.<br>
> Logical names are cached to provide better performance

> EntityReference<T>, KeyAttributeCollection<T> and OptionSetValue<T> are added in version 2.4.0<br>
> AliasedValue<T> is added in version 2.5.0<br>
> Relationship<T> and OptionSetValueCollection<T> are added in version 2.11.0<br>


A set of extension methods and classes to support some expression-style techniques while using QueryExpression/QueryByAttribute classes.
```C#
QueryExpression query = new QueryExpression<Account>()
{
    ColumnSet = new ColumnSet<Account>(a => a.AccountNumber, a => a.Name),
    Criteria = new FilterExpression()
    {
        Conditions =
        {
            new ConditionExpression<Account>(a=> a.Name, ConditionOperator.BeginsWith, "Demo")
        }
    },
    Orders =
    {
        new OrderExpression<Account>(a=> a.AccountNumber, OrderType.Ascending)
    }
};
```

See [blog post](https://fixrm.wordpress.com/2021/09/23/closing-a-gap-between-late-bound-and-early-bound/) for details.

## GetPageNumber
> Introduced in version 2.0.0

Universal method to get Query page number (FetchXML is supported).
```C#
public int GetPageNumber();
```

## NextPage
> Introduced in version 1.0.38

Universal method to set Query paging parameters to next page.
```C#
public void NextPage(string pagingCookie);
```

## SetTopCount
> Introduced in version 2.7.0

Universal method to set Query top count value
```C#
public void SetTopCount(int count)

```
