You can use the SqlBuilder to build queries up with conditional wheres, columns, orderby's etc.

```csharp
var sqlBuilder = new SqlBuilder();
var template = sqlBuilder.AddTemplate("select * from users where age > @0 and /**where**/", 10);

// Here you can specify one of `Where`, `Select`, `Join`, `LeftJoin`, `OrderBy`, `OrderByCols`, `GroupBy` and `Having`
// The corresponding sql tokens eg. /**where**/ are in the VS info dialog when you choose the method
// The statements can be chained and the parameters start from 0 for each new statement.
sqlBuilder
    .Where("height >= @0", 176)
    .Where("weight > @0 and weight < @1", 30, 60);

var db = new Database("conn");
db.Fetch<User>(template);
```

The templates can be used anywhere the `Sql` class can be used.