# Query Extensions
Extensions for Microsoft.Xrm.Sdk.Query types.

## NextPage
> Introduced in version 1.0.38

Universal method to set Query paging parameters to next page.
```C#
public void NextPage(string pagingCookie);
```

## Closing a gap between late and early bound types
> Introduced in version 1.2.0

A set of extension methods and generic classes to support some expression-style techniques while using QueryExpression/QueryByAttribute classes.
```C#
QueryExpression query = new QueryExpression()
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