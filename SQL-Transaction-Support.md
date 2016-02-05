This wiki page refers to NPoco transaction support.

## Example 1

```cs
using (IDatabase db = new Database("connStringName")) 
{
    db.BeginTransaction();
    //Your CRUD operation here
    db.CompleteTransaction();
}
```

## Example 2

```cs
using (IDatabase db = new Database("connStringName")) 
{
    using (var transaction = db.GetTransaction())
    {
        //Your CRUD operation here
        transaction.Complete();
    }
}
```
