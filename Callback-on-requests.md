When a callback is configured, it will be called before the request handler is called and a response is produced and returned. This can be useful to track custom state or manipulate the response further.

```csharp
mockHttp
    .When(...)
    .Callback(request => { /* Do something */ })
    .Respond(...)
```
