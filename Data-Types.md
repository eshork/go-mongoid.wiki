
When writing document values to the database, the following conversion chart is followed to translate [Go builtin types](https://golang.org/pkg/builtin/) into supported [MongoDB data types](https://docs.mongodb.com/manual/reference/operator/query/type/#document-type-available-types).

| Go type  | MongoDB type | Note                                                                                 |
|----------|--------------|--------------------------------------------------------------------------------------|
| objectId | objectId     | [BSON ObjectId](https://docs.mongodb.com/manual/reference/bson-types/#objectid)      |
| string   | string       | UTF-8 string                                                                         |
| bool     | bool         |                                                                                      |
| int      | int/long     | 32 or 64 bit depending on Go environment; recommend using more explicit integer type |
| int32    | int          | 32-bit signed integer                                                                |
| int64    | long         | 64-bit signed integer                                                                |
| int16    | int          | 'int' (32-bit signed integer)                                                        |
| int8     | int          | 'int' (32-bit signed integer)                                                        |
| float32  | double       | 'double' (64-bit floating point)                                                     |
| float64  | double       | 'double' (64-bit floating point)                                                     |
| rune     | int          | 'int' (32-bit signed integer)                                                        |
| uint     | long         | 64-bit signed integer                                                                |
| uint16   | int          | 32-bit signed integer                                                                |
| uint32   | long         | 64-bit signed integer                                                                |
| uint64   | string       | UTF-8 string (otherwise the value is unstorable without loss)                        |
| uint8    | int          | 32-bit signed integer                                                                |
| error    | string       | UTF-8 string                                                                         |
| byte     | int          | 'int' (32-bit signed integer)                                                        |

When reading values back from the database, Go struct fields are matched to MongoDB document fields by name ([also refer to field overrides]()) and will be cast as necessary to fit into the destination struct field type. If the same struct definition is used for both reading and writing, this should cause no issue or concern as the result will be deterministic and lossless.

However, reading a previously stored document from the database into a differently defined struct may result in type conversions that could lose precision or data if you are not careful. If a potentially lossy conversion takes place, go-mongoid will report the event within the log output. 

You may also set a paranoid flag to make such events cause a panic instead of simply logging the event. (Maybe this needs to be the other way, where panic is the norm and set flag to make it simply log)


Fields of existing documents stored within MongoDB that do not have a corresponding struct field within Go are ignored, but are otherwise preserved for the lifetime of the document during change operations. _You may still read and write these fields independent of the struct definition via dynamic field access methods.(coming soon, [see dynamic field access]())_