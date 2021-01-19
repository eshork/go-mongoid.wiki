Despite Mongo being a schema-less database, Mongoid expects documents within a collection to conform to a pre-defined struct format.

The minimum Mongoid document simply inherits from the `mongoid.Base{}` struct type and is [[registered before use|Document Model Registration]].

```go
type MyDoc struct {
    mongoid.Base
}
```

Even this most basic object will still be storable and retrievable by ObjectID, because an `_id` field of ObjectID type is implicitly added
to all records by the database when the field is not explicitly defined. To have a bit more control over the `_id` field, you can explicitly
assign that field name to a native struct field.
_The recommended _id field type is ObjectID, but other types should theoretically be possible, perhaps with some additional work._

```go
type MyDocWithAnIdField struct {
    mongoid.Base
    ID mongoid.ObjectID `bson:"_id"`
}
```