Despite MongoDB being schema-less, Mongoid uses native Go structs as the primary interface for working with database records.

The minimum Mongoid document simply inherits from the `mongoid.Base{}` struct type and is [[registered before use|Document Model Registration]].


```go
type MyDoc struct {
    mongoid.Base
}
```

This basic object will still be individually storable and retrievable, because an `_id` field of [ObjectID](https://github.com/eshork/go-mongoid/search?q=objectid) type is implicitly added to all records whenever a field by that name is not explicitly defined. To have a bit more control over the `_id` field, you can explicitly assign that bson field name to a native Go struct field.

```go
type MyDoc struct {
    mongoid.Base
    ID mongoid.ObjectID `bson:"_id"`
}
```

_The recommended field type is ObjectID, but other types should theoretically be possible - perhaps with some additional work._

When an ID field exists, its value will be updated according a basic document lifecycle. New documents begin with an ID equal to the zero-value (`ObjectID(000000000000000000000000)`). Upon first being persisted (ex, via the Save() operation), if the ID field contains a zero-value then it will be updated with a new unique ID value, which can later be used to recall that same document.

_Note: The ID field can be set to any desired non-zero value prior to saving and that given value will be preserved._

## Additional Fields

You can define additional struct fields as desired, using any concrete Go type (numbers, strings, etc). 
Fields that are exported (begin with a capital letter) will be written to the database when the document is saved. Go field types are converted into the most appropriate MongoDB field type according to the [[Data Types conversion chart|Data Types]].

```go
type MyDoc struct {
    mongoid.Base
    ID mongoid.ObjectID `bson:"_id"`
    SomeNumberField int
    MyStringField string
    AnOptionalField *string
}
```
