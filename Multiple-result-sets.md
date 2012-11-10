**Support:** This is only supported on databases which can return multiple result sets, eg. `NextResult()` on `IDataReader` is implemented. Sql Server does support this.

```csharp
IDatabase db = new Database("connStringName");
Tuple<List<User>, List<Address>> data = db.FetchMultiple<User, Address>("select * from users;select * from addresses;");
```

