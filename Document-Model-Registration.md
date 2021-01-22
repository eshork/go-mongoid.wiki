You must register your models with Mongoid for it to know about them. Model registration can technically occur either before or after [[Configuration|Configuration]] has occurred, but it seems easiest to let it occur naturally as a byproduct of module initialization.

For example, you could register by way of global scope variable assignment

```go
import mongoid "https://github.com/eshork/go-mongoid"

type MyDocument struct {
	mongoid.Base        // add Mongoid functionality to this struct
	MyValue string      // some exported field you would like to store
	MyOtherValue []uint // some other exported field
}

var MyDocuments = mongoid.Register(&MyDocument{})
```

Alternatively, you could register within a module init function

```go
import mongoid "https://github.com/eshork/go-mongoid"

type MyDocument struct {
	mongoid.Base        // add Mongoid functionality to this struct
	MyValue string      // some exported field you would like to store
	MyOtherValue []uint // some other exported field
}

var MyDocuments *mongoid.ModelType

func init() {
	MyDocuments = mongoid.Register(&MyDocument{})
}

```

The value returned by `mongoid.Register()` is a struct handle with methods that begin new basic operations, such as Find() and New(). If you prefer not to export this document model handle from your Go module, other Go modules can retrieve it again by struct type name via `mongoid.Model("YourModelName")`, as well as the shortened alias `mongoid.M("YourModelName")`. Be aware that the lookup behavior is undefined when multiple document models across different Go modules are registered under what is otherwise the same type name.

Additional examples can be found in the [examples/](https://github.com/eshork/go-mongoid/tree/master/examples) directory.