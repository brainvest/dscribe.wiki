All names are given in `PascalCase`. The actual naming should be altered according to the adopted casing strategy.

* `Metadata`: The bundle of information about the behavior of application
* `EntityType`: The information in `Metadata` about entities. any variable that refers to the name of an entity should be named `EntityTypeName`. Each `EntityType` refers to a `Table` in a relational database.
* `Property`: The information in `Metadata` about fields in `EntityType`s. Each `Property` refers to a `Column` in a relational database.
* `Facet`: The information in `Metadata` that alters the behavior of `EntityType`s and `Properties`. Examples of `Facet`s: HideInInsert
* `Entity`: The actual instances of `EntityType`s. Each `Entity` refers to a `Row` in a relational database.