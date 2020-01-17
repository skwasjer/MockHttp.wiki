In scenarios where it is impossible to mock the `HttpClient` use `MockHttpServer` in combination with `MockHttpHandler`.

Examples of such scenarios:
- `HttpClient` cannot be injected
- parts of a specific client library/implementation are private/abstracted away
- the client implementation uses other API's like `WebRequest`
etc.

Simply set up the requests as you would otherwise, but now provide the handler to the `MockHttpServer` and start the server. The server will bind to the specified host address and serve responses as a real server would.

## Example

```csharp
// Create the handler.
MockHttpHandler mockHttp = new MockHttpHandler();

// Configure setup(s).
mockHttp
    .When(matching => matching
        .Method("GET")
        .RequestUri("http://localhost/controller/*")
    )
    .RespondJson(HttpStatusCode.OK, new { id = 123, firstName = "John", lastName = "Doe" })
    .Verifiable();

// Create server.
// Specify port 0 to bind to a free port, or otherwise provide an unused/free port.
MockHttpServer server = new MockHttpServer(mockHttp, "http://127.0.0.1:0");
await server.StartAsync();

// Configure the subject under test to use the same host and port, and now 
// simply let it issue its requests. For sake of example, we're
// using WebRequest here.

// Act
var request = WebRequest.Create($"{server.HostUrl}/controller/action");
request.Method = "GET";

// Assert
HttpWebResponse response = (HttpWebResponse)await request.GetResponseAsync();
response.StatusCode.Should().Be(HttpStatusCode.OK);
response.ContentType.Should().Be("application/json; charset=utf-8");
// Omitted assertion of response content for simplified example.
mockHttp.Verify();

// Clean up
await server.StopAsync();
server.Dispose();
```

As you can see by the example it is not much dissimilar from just using `MockHttpHandler` alone. One framework for all your HTTP mocking/stubbing needs!