Here are some of the ways to fetch multiple rows from the database.

### Eager

1: Fetch all

```csharp
List<User> users = db.Fetch<User>();
```

2: Fetch with criteria

```csharp
List<User> users = db.Fetch<User>("where isActive = 1");
```

3: Fetch with raw SQL

```csharp
List<User> users = db.Fetch<User>("select u.* from users where u.isActive = 1");
```

### Lazy

**Warning:** The following method ``Query<T>`` uses the yield keyword. It will only run the query when the results are being iterated over. Please use the ``Fetch<T>`` method if you don't fully understand this concept.

```csharp
List<User> users = db.Query<User>("select u.* from users where u.isActive = 1");
```


