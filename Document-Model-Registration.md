You must register your models with Mongoid for it to know about them. Model registration can technically occur either before or after [[Configuration|Configuration]] has occurred, but it seems easiest to let it occur naturally as a byproduct of module initialization.

For example, you could register as part of scope variable assignment

```go
import mongoid "https://github.com/eshork/go-mongoid"

type MyDocument struct {
	mongoid.Base        // add Mongoid functionality to this struct
	MyValue string      // some exported field you would like to store
	MyOtherValue []uint // some other exported field
}

var MyDocuments = mongoid.Register(&MyDocument{})
```

Alternatively, you can register within a module init function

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

Additional examples can be found in the [examples/](https://github.com/eshork/go-mongoid/tree/master/examples) directory.