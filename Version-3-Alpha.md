##Breaking Changes and Migrating path

### Mappers

Removed the following methods as they didn't really relate mapping data from or to the database.  
- `GetTableInfo(Type t, TableInfo ti)`  
  Things in GetTableInfo can usually be done with fluent mappings or attributes.  
- `MapMemberToColumn(MemberInfo pi, ref string columnName, ref bool resultColumn)`  
  Use the attributes `Column` or `ResultColumn`  

The Mapper property on `Database` is now a `MapperCollection` and multiple mappers can be added and they will be processed in the order they are added. If a mapper returns null it will continue on to the next one.

### Nested object mapping

Currently there are overloads to `Fetch` which you can provide extra generic parameters to, that enable you to map to nested classes. In V3 this is enabled by default if a few different ways.

1. By Naming convention (the double underscore "__")


##New Features

