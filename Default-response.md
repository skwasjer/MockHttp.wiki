Configure a default response using the `Fallback` property, which will be used to return a response when the request does not match any setup.

```csharp
mockHttp.Fallback.Respond(with => with.StatusCode(HttpStatusCode.BadRequest));
```

> You can use all the respond extension methods, not just return a status code as per example.

By default, `HttpStatusCode.NotFound` is returned.