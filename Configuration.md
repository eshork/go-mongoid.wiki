You must configure Mongoid prior to performing database operations.
Currently, you must provide your own mechanism to construct a valid `mongoid.Config{}`, which then needs to be provided by-reference in a subsequent call to `mongoid.Configure()`.

For example:

```go
import mongoid "https://github.com/eshork/go-mongoid"

gMongoidConfig := mongoid.Config{
  Clients: []mongoid.Client{
    {
      Name:     "default",
      Hosts:    []string{"localhost:27017"},
      Database: "yourDbNameHere",
    },
  },
}
mongoid.Configure(&gMongoidConfig)

```

Additional configuration methods (environment variables, yaml/json files) are on the todo list.
