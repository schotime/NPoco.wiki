To create a `Database` instance targeting Postgres use
``` csharp
new Database("host=localhost;user id=postgres;password=password;database=mydb",
                            DatabaseType.PostgreSQL)
```

You need to install npgsql2.x (from nuget or manually) and add the following your app.config/web.config.

``` xml
<system.data>
    <DbProviderFactories>
      <add name="Npgsql Data Provider"
           invariant="Npgsql2"
           support="FF"
           description=".Net Framework Data Provider for Postgresql Server"
           type="Npgsql.NpgsqlFactory, Npgsql, Version=2.2.5.0, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7" />
    </DbProviderFactories>
  </system.data>
```