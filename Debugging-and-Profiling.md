There are a few ways to debug/profile NPoco. They are listed below, and are commonly done by inheriting from Database and overriding a specific method. **Note:** Make sure you instantiate your new class (`MyDb` as below) when creating a Database from then on.

### Manual
```csharp
public class MyDb : Database 
{
    public MyDb(string connectionStringName) : base(connectionStringName) { }
    public override void OnExecutingCommand(IDbCommand cmd)
    {
        File.WriteAllText("log.txt", FormatCommand(cmd));
    }
}
```

### MiniProfiler
[http://miniprofiler.com/](http://miniprofiler.com/)
```csharp
public class MyDb : Database 
{
    public MyDb(string connectionStringName) : base(connectionStringName) { }
    public override IDbConnection OnConnectionOpened(IDbConnection conn)
    {
        return new ProfiledDbConnection((DbConnection)conn, MiniProfiler.Current);
    }
}
```

### Glimpse
[http://getglimpse.com/](http://getglimpse.com/)

Glimpse will usually hook itself up by installing the following packages.
```
Install-Package Glimpse.ADO
Install-Package Glimpse.Mvc4 (or your mvc version)
```

![Glimpse Screenshot](https://f.cloud.github.com/assets/202923/404879/f29cf570-a990-11e2-8f63-6e9647a38951.png)