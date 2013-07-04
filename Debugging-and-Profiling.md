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
```
Install-Package Glimpse.ADO
Install-Package Glimpse.Mvc4 (or your mvc version)
```

![Glimpse Screenshot](https://f.cloud.github.com/assets/202923/404879/f29cf570-a990-11e2-8f63-6e9647a38951.png)