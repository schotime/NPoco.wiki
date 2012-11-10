Sometimes, you don't know the columns that will be returned from a query. This is where being able to map to a `Dictionary<string,object>` or `object[]` comes in handy.

```csharp
IDatabase db = new Database("connStringName");
var users = db.Fetch<Dictionary<string, object>>("select * from users");
```
or
```csharp
IDatabase db = new Database("connStringName");
var users = db.Fetch<object[]>("select * from users");
```

**Note:** From NPoco version > 1.0.3, all array types will be a valid generic parameter, however only `object[]` will currently work.