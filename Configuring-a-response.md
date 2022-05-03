There are several overloads to configure a response. Here are just a few:

```csharp
mockHttp
    .When(...)
    .Respond(HttpStatusCode.OK, "text data", "text/plain");

mockHttp
    .When(...)
    .Respond(request => new HttpResponseMessage(HttpStatusCode.BadRequest));

mockHttp
    .When(...)
    .Respond(async request => await ...);

mockHttp
    .When(...)    
    .RespondJson(new Person { FullName = "John Doe" })  // Requires 'skwas.MockHttp.Json' package
```

## Throwing an exception

To throw an exception in response to a request:

```csharp
mockHttp
    .When(...)
    .Throws<InvalidOperationException>();
```

## Configuring response with custom strategy

For more complex response configurations and/or reusability implement `IResponseStrategy`.

```csharp
public class MyResponseStrategy : IResponseStrategy
{
    public Task<HttpResponseMessage> ProduceResponseAsync(MockHttpRequestContext requestContext, CancellationToken cancellationToken)
    {
        // Custom response logic.        
    }
}

mockHttp
    .When(...)
    .RespondUsing(new MyResponseStrategy());
```

An added benefit is it helps to keep the unit tests themselves clean.


## Setting up a response sequence

Multiple responses can be configured to form a sequence. This is useful when a request is expected to happen multiple times, but with different responses.


Use cases are for example:
- test resilience by tripping a circuit breaker/retry logic and only succeed after nth request.
- scroll/paginating API's which return a subset of a larger list of data

The `Respond`, `RespondUsing`, `RespondJson`, `Throws`, `TimesOut`, `TimesOutAfter` response configuration extensions can be chained to form a sequence.

```csharp
mockHttp
    .When(...)
    .Respond(HttpStatusCode.BadGateway)
    .TimesOutAfter(500) // TaskCancelledException after 500 milliseconds
    .Respond(HttpStatusCode.Ok)
    .Throws<HttpRequestException>()
    .Respond(HttpStatusCode.Ok)
    .RespondUsing(new MyResponseStrategy())
    .Respond(HttpStatusCode.Ok)
```

> The last configured response will be repeated if more requests are executed.
