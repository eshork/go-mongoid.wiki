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

The return value of these methods is `IDocumentBase`, but can be generally expected to easily typecast into the previously registered struct type.
```
document := result.First().(*MyDocument)
```
