### 2.2.40 Stable
- Handle error when nested object is null and nested nested object trying to be mapped to it
- Change Connection closing to only leave open if explicitly opened, otherise it will be closed for every command
- Remove ForceDateTimeToUtc from Database and moved to PocoColumn
- Make all On* methods protected
- Add Apache License V2
- Enable the SqlBulk helper to support glimpse connection and transactions
- Fix for where with empty list for in clause
- Fix bug with UpdateWhere doing a delete
- Fix underscore mapping and extensions
- Updated Update expression to use converter
- Added ability to update and delete with strong types
- Ensure DbColumnType is set with overrides
- Don't map to a property with only a getter
- Fix for mapping private properties on base types

### 2.1.30 Stable
- Allow mappings to be inherited
- Support new Oracle client (@smlynch)
- Fix closed connection when using bulk insert (@dustinhorne)
- Fix oracle paging (@smlynch)

### 2.1.27 Stable
- Insert, Update and Delete methods have been made virtual
- Conventions now use MemberInfo to support mapping to fields
- Fix OneToMany() bug when no many results returned
- Fix nullable enums
- Fix when mapping to a nullable

#### 2.1.24-beta
- Fix invalid cast when destination type is nullable

#### 2.1.21-beta
- Ability to map fields in addition to properties
- Don't map public readonly fields
- Fix bug with SqlBuilder and parameters
- Make paging more generic

### 2.0.18 Stable
- Only nested objects are mapped if at least one column is not null, otherwise null object is returned
- Fix null connection for SqlExpressions

### 2.0.15 Stable
- Allow dictionary to be passed as primary keys for composite keys
- Add FetchBy<> and FetchWhere<> so that basic Linq queries are possible
- DatabaseFactory is no longer static and must be set per instance of Database created.
- Added Insert/Update/Delete hooks