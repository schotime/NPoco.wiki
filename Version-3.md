Version 3 is currently being worked on and it will be making some breaking changes.
Here is the current list of things to look forward to.

Please raise an issue if you have any suggestions/comments.

**Complex mapping.**  
The ability to map multiple columns into a class. By default this will be done using conventions.
```csharp
public class User {
    public string Name {get;set;}
    [ComplexMapping]
    public MyAddress Address {get;set;}
}

public class MyAddress {
    public string City {get;set;}
    public string Street {get;set;}
}

var sql = "select name, address__city, address__street";
var data = db.Fetch<User>(sql);
```
If you define a model with a class on it, it will be mapped in this fashion and the above sql will be generated automatically.

**Reference Types**  
The ability to map many-to-one (foreign key) relationships
Similar to the above however the sql generated would join to the address table. It's applied by using the `[Reference]` attribute. These are supported in the LINQ provider by using the `Include(x=>x.Address)` method, otherwise they will not be fetched. There is no lazy loading.

**One-to-many**  
By default lists/arrays will get serialized to JSON and inserted into a string type column. They will get de-serialized back to the list/array on query too. 
The ability to include a one-to-many relationship will use the `[Reference]` attribute by. The LINQ provider will support these using `IncludeMany(x=>x.List)`. Only one of these will be possible per query.  

**Multiple type overloads**  
There is no need to use the `Fetch<T1,T2>` etc overloads so these will be removed. Complex objects (classes) will be mapped to automatically based on the "__" convention. These can be nested. The performance of these multimaps are greatly improved.

**Async**  
There will be async versions of all the main query methods

**Better mappers**  
Ability to register mappers and to have multiple run.