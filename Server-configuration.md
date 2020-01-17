In scenarios where it is impossible to mock the `HttpClient` (f.ex. when it cannot be injected, or those parts of a specific client library/implementation is private, or another implementation is used like `WebRequest`) use `MockHttpServer` in combination with `MockHttpHandler`.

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

// Configure the subject under test to use the same host and port, and now simply let it issue its requests.
// The server will respond as a real server would.

// Act
...

// Assert
...

// Clean up
await server.StopAsync();
server.Dispose();
```