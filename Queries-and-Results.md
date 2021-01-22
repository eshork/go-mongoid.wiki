`Find()` operations return a pointer to a `mongoid.Result` object.

```go
var *mongoid.Result result
result = MyDocuments.Find("some_id")
```

The `mongoid.Result` struct type has methods that provide access to the documents within the query result set:
- `One() IDocumentBase`
- `First() IDocumentBase`
- `Last() IDocumentBase`
- `Count() uint`
- `At(index uint) IDocumentBase` - retrieve the document
- `ToAry() []IDocumentBase`
- `ForEach(fn func(IDocumentBase) error) error`

Within each of these methods, the `IDocumentBase` interface type provides a value that will type assert to a pointer to a new object of the originally registered struct type.

```
document := result.First().(*MyDocument)
```
