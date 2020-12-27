
When writing values to the database, the following conversion chart is followed to translate [Go builtin types](https://golang.org/pkg/builtin/) into supported [MongoDB data types](https://docs.mongodb.com/manual/reference/operator/query/type/#document-type-available-types).


CHART HERE


When reading values back from the database, struct fields are matched by name (also see field overrides) and will be cast as necessary to fit into the destination struct field type. If the same struct definition is used for both reading and writing, this should cause no issue or concern as the result will be deterministic and lossless.

However, reading a previously stored value from the database into a differently defined struct field may result in type conversions that could lose precision or data if you are not careful. If a potentially lossy conversion takes place, go-mongoid will report the event within the log output. 

You may also set a paranoid flag to make such events cause a panic instead of simply logging the event. (Maybe this needs to be the other way, where panic is the norm and set flag to make it simply log)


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