Welcome to the NPoco wiki! NPoco is a fork of PetaPoco with a handful of extra features including: 

1. Fluent Mappings including Conventional based mappings
2. Multiple primary key support
3. Version column support
4. One-to-Many and Many-to-One query helpers
5. Change tracking for updates
6. Dictionary<string, object> and object[] queries for dynamic results
7. Query onto an existing object
8. Queries that returns Multiple Result Sets

Each of these features will be explained in there own page.


### Getting Started: Your first query

```csharp
public class User 
{
    public int UserId { get;set; }
    public string Email { get;set; }
}

IDatabase db = new Database("connStringName");
List<User> users = db.Fetch<User>("select userId, email from users");
```

This works by mapping the column names to the property names on the ``User`` object. This is a case-insensitive match.  
There is no mapping setup needed for this (query only) scenario. 

