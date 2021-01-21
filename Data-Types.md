When writing documents to the database, the following conversion chart is followed to translate struct fields from [Go builtin types](https://golang.org/pkg/builtin/) into supported [MongoDB data types](https://docs.mongodb.com/manual/reference/operator/query/type/#document-type-available-types). This type conversion happens every time the field is written, regardless of the format of the previous entry, should one exist.

| Go type | MongoDB storage type | Note |
|-|-|-|
| [string](https://golang.org/pkg/builtin/#string) | [string](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#string) |  |
| [bool](https://golang.org/pkg/builtin/#bool) | [bool](https://docs.mongodb.com/manual/reference/bson-types/) |  |
| [int](https://golang.org/pkg/builtin/#int) | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)/[long](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int64) | 32 or 64 bit depending on Go environment; recommend using a more explicit integer type if possible |
| [int8](https://golang.org/pkg/builtin/#int8) | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32) |  |
| [int16](https://golang.org/pkg/builtin/#int16) | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32) |  |
| [int32](https://golang.org/pkg/builtin/#int32) | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32) |  |
| [int64](https://golang.org/pkg/builtin/#int64) | [long](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int64) |  |
| [uint](https://golang.org/pkg/builtin/#uint) | [long](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int64) |  |
| [uint8](https://golang.org/pkg/builtin/#uint8) | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32) |  |
| [uint16](https://golang.org/pkg/builtin/#uint16) | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32) |  |
| [uint32](https://golang.org/pkg/builtin/#uint32) | [long](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int64) |  |
| [uint64](https://golang.org/pkg/builtin/#uint64) | [string](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#string) | stored as UTF-8 string; Mongo DB doesn't have a 64-bit unsigned integer field type |
| [float32](https://golang.org/pkg/builtin/#float32) | [double](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Double) |  |
| [float64](https://golang.org/pkg/builtin/#float64) | [double](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Double) |  |
| [complex64](https://golang.org/pkg/builtin/#complex64) | [string](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#string) |  |
| [complex128](https://golang.org/pkg/builtin/#complex128) | [string](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#string) |  |
| [byte](https://golang.org/pkg/builtin/#byte) | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32) |  |
| [rune](https://golang.org/pkg/builtin/#rune) | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32) |  |
| [mongoid.ObjectID](https://github.com/eshork/go-mongoid/blob/master/objectid.go) | [objectId](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#objectid) | See the MongoDB documentation on [BSON ObjectId](https://docs.mongodb.com/manual/reference/bson-types/#objectid) for more information about this database field type |


When reading documents back from the database, MongoDB fields are matched to Go struct fields by name ([also refer to field overrides]()) and will be cast as necessary to fit into the destination struct field type. If the same struct definition is used for both reading and writing, this behaviour is deterministic and lossless.

However, reading a previously stored document from the database into a differently defined struct may result in type conversions that could lose precision or data if you are not careful. If a potentially lossy conversion takes place (for example, reading a large 64-bit integer value into a 32-bit integer struct field), go-mongoid will report the event within the [log output](Logging) as a warning. _This behaviour may be changed in the future to cause a panic, instead of only logging the event._

Document fields stored within MongoDB that do not have a corresponding struct field within Go are ignored, but since updates are performed atomically per-field, they will be otherwise preserved for the lifetime of the document.

_**coming soon:** - You may still read and write these hidden fields independent of the struct definition via dynamic field access methods - [see dynamic field access]()_

## Pointers (Optional Fields)
Pointer field types represent optional fields of their element type. When a pointer field is set to `nil`, the field is considered unset, and the next document save or update will set the field to `null` within the database. When a pointer field points to a value, the concrete value pointed to is the value stored in the database upon persist operations. Conversely, when a pointer field is read from the database, an object of the appropriate type will be created as needed to represent the read value.
