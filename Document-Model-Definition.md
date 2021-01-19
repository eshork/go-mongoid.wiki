Despite Mongo being a schema-less database, Mongoid expects documents within a collection to conform to a pre-defined struct format.

The minimum Mongoid document simply inherits from the `mongoid.Base{}` struct type and is [[registered before use|Document Model Registration]].

```go
type MyDoc struct {
    mongoid.Base
}
```

Even this most basic object, which seems to have no fields, will still be individually storable and retrievable, because `_id` field of ObjectID type is implicitly added to all records by the database when the field is not explicitly defined. To have a bit more control over the `_id` field, you can explicitly assign that field name to a native struct field.

_The recommended field type is ObjectID, but other types should theoretically be possible, perhaps with some additional work._

```go
type MyDocWithAnIdField struct {
    mongoid.Base
    ID mongoid.ObjectID `bson:"_id"`
}
```

When such an ID field (mongoid.ObjectID type and _id bson field name) exists, its value will be automatically updated according to the document lifecycle. So a new document begins with an ID equal to the zero-value `ObjectID(000000000000000000000000)`. Upon first being persisted (ex, via the Save() operation), if the field contains a zero-value ID then it will be updated with a newly assigned ID value that can be used to retrieve that specific record. This only happens for the _id bson field and for the mongoid.ObjectID type.

_Note: The ID field can be set to any desired non-zero value prior to saving and that given value will be preserved._

