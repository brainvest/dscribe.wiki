All names are given in `PascalCase`. The actual naming should be altered according to the adopted casing strategy.

* `Metadata`: The bundle of information about the behavior of application
* `EntityType`: The information in `Metadata` about entities. any variable that refers to the name of an entity should be named `EntityTypeName`. Each `EntityType` refers to a `Table` in a relational database.
* `Property`: The information in `Metadata` about fields in `EntityType`s. Each `Property` refers to a `Column` in a relational database.
* `Facet`: The information in `Metadata` that alters the behavior of `EntityType`s and `Properties`. Examples of `Facet`s: HideInInsert
* `Entity`: The actual instances of `EntityType`s. Each `Entity` refers to a `Row` in a relational database.

## No PascalCase -> camelCase conversion
A decision is made to avoid PascalCase to camelCase conversions when sending data from server to the client. This is in contrast with the common practice of creating rich client javascript applications with c# back-end.

The rational behind this decision is: in dscribe, the same name is send both as property name as well as in data.
For instance, property names are treated like data in metadata, so the usual conversion will not apply to them. A lot of hard-coded conversions will be necessary. So It might make sense to avoid conversions altogether and use the same property names in server and client. Also remember that property names are decided by the admin, and not the programmer and the admin might easily choose any casing, like kebab-case or anything else.