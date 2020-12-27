
When writing document values to the database, the following conversion chart is followed to translate [Go builtin types](https://golang.org/pkg/builtin/) into supported [MongoDB data types](https://docs.mongodb.com/manual/reference/operator/query/type/#document-type-available-types).

| Go type                                            | MongoDB type                                                                                                                                                           | Note                                                                                                  |
|----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [mongoid.ObjectID]()                               | [objectId](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#objectid)                                                                             | [BSON ObjectId](https://docs.mongodb.com/manual/reference/bson-types/#objectid)                       |
| [string](https://golang.org/pkg/builtin/#string)   | [string](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#string)                                                                                 |                                                                                                       |
| [bool](https://golang.org/pkg/builtin/#bool)       | [bool](https://docs.mongodb.com/manual/reference/bson-types/)                                                                                                          |                                                                                                       |
| [int](https://golang.org/pkg/builtin/#int)         | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)/[long](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int64) | 32 or 64 bit depending on Go environment; recommend using more a explicit integer type if possible    |
| [int32](https://golang.org/pkg/builtin/#int32)     | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)                                                                                     |                                                                                                       |
| [int64](https://golang.org/pkg/builtin/#int64)     | [long](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int64)                                                                                    |                                                                                                       |
| [int16](https://golang.org/pkg/builtin/#int16)     | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)                                                                                     |                                                                                                       |
| [int8](https://golang.org/pkg/builtin/#int8)       | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)                                                                                     |                                                                                                       |
| [float32](https://golang.org/pkg/builtin/#float32) | [double](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Double)                                                                                 |                                                                                                       |
| [float64](https://golang.org/pkg/builtin/#float64) | [double](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Double)                                                                                 |                                                                                                       |
| [rune](https://golang.org/pkg/builtin/#rune)       | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)                                                                                     |                                                                                                       |
| [uint](https://golang.org/pkg/builtin/#uint)       | [long](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int64)                                                                                    |                                                                                                       |
| [uint16](https://golang.org/pkg/builtin/#uint16)   | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)                                                                                     |                                                                                                       |
| [uint32](https://golang.org/pkg/builtin/#uint32)   | [long](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int64)                                                                                    |                                                                                                       |
| [uint64](https://golang.org/pkg/builtin/#uint64)   | [string](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#string)                                                                                 | stored as UTF-8 string, otherwise the value is unstorable without value loss potential on the DB side |
| [uint8](https://golang.org/pkg/builtin/#uint8)     | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)                                                                                     |                                                                                                       |
| [error](https://golang.org/pkg/builtin/#error)     | [string](https://docs.mongodb.com/manual/reference/bson-type-comparison-order/#string)                                                                                 |                                                                                                       |
| [byte](https://golang.org/pkg/builtin/#byte)       | [int](https://docs.mongodb.com/manual/reference/mongodb-extended-json/#bson.Int32)                                                                                     |                                                                                                       |

When reading values back from the database, Go struct fields are matched to MongoDB document fields by name ([also refer to field overrides]()) and will be cast as necessary to fit into the destination struct field type. If the same struct definition is used for both reading and writing, this should cause no issue or concern as the result will be deterministic and lossless.

However, reading a previously stored document from the database into a differently defined struct may result in type conversions that could lose precision or data if you are not careful. If a potentially lossy conversion takes place, go-mongoid will report the event within the log output. 

You may also set a paranoid flag to make such events cause a panic instead of simply logging the event. (Maybe this needs to be the other way, where panic is the norm and set flag to make it simply log)


Fields of existing documents stored within MongoDB that do not have a corresponding struct field within Go are ignored, but are otherwise preserved for the lifetime of the document during change operations. _You may still read and write these fields independent of the struct definition via dynamic field access methods.(coming soon, [see dynamic field access]())_

---


go-mongoid stores struct fields within the database using

supports (or will support) the following [MongoDB data types] according to the following conversion chart.





uint8       the set of all unsigned  8-bit integers (0 to 255)
uint16      the set of all unsigned 16-bit integers (0 to 65535)
uint32      the set of all unsigned 32-bit integers (0 to 4294967295)
uint64      the set of all unsigned 64-bit integers (0 to 18446744073709551615)

int8        the set of all signed  8-bit integers (-128 to 127)
int16       the set of all signed 16-bit integers (-32768 to 32767)
int32       the set of all signed 32-bit integers (-2147483648 to 2147483647)
int64       the set of all signed 64-bit integers (-9223372036854775808 to 9223372036854775807)

float32     the set of all IEEE-754 32-bit floating-point numbers
float64     the set of all IEEE-754 64-bit floating-point numbers

complex64   the set of all complex numbers with float32 real and imaginary parts
complex128  the set of all complex numbers with float64 real and imaginary parts

byte        alias for uint8
rune        alias for int32