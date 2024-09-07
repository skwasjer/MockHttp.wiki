MockHttp provides a fluent API to make setting up request expectations and verifications easy.

## Example

Create the handler and then start configuring a request:

```csharp
var mockHttp = new MockHttpHandler();
mockHttp
    .When(matching => matching
        // Start chaining request expectations
        .Method(...)
        .RequestUri(...)
        // etc...
    )
    ...
```

Configure multiple requests on the same handler as needed.

## Fluent API methods

| Method | Description |
| -- | -- |
| <pre lang="csharp">matching.Method("POST")</pre><pre lang="csharp">matching.Method(HttpMethod.Post)</pre> | Matches the HTTP method. | 
| <pre lang="csharp">matching.RequestUri("http://localhost/exact/match?query=string")</pre><pre lang="csharp">matching.RequestUri("*/match\*")</pre> | Matches an url. Accepts wildcard `*`. | 
| <pre>.QueryString("key", "value")<br/>.QueryString("?key=value1&other=value&key=value2")<br/>.QueryString(new Dictionary<string, string><br/>{<br/>    { "key", "value" }<br/>}<br/>.QueryString(new NameValueCollection<br/>{<br/>    { "key", "value" }<br/>}</pre> | Matches a query string by one or more key/value pairs. Note: the overload that accepts a full query string must be URI data escaped. |
| <pre>.WithoutQueryString()</pre> | Matches a request without query string. |
| <pre>.Body("text content")<br/>.Body("text content", Encoding.UTF8)<br/>.Body(stream)<br/>.Body(byteArray)</pre> | Matches the request content body. |
| <pre>.JsonBody(new { name = "John" }) // Defaults to STJ.<br/>.JsonBody(<br/>  new { name = "John" },<br/>  new JsonSerializerOptions() // STJ<br/>)<br/>.JsonBody(<br/>  new { name = "John" },<br/>  new JsonSerializerSettings() // Newtonsoft<br/>)<br/></pre> | Matches the request content body as JSON.<br/>*Requires 'skwas.MockHttp.Json' package* |
| <pre>.WithoutBody()</pre> | Matches a request without content. |
| <pre>.PartialBody("text content")<br/>.PartialBody("text content", Encoding.UTF8)<br/>.PartialBody(byteArray)</pre> | Matches the content body partially. |
| <pre>.ContentType("application/json; charset=utf-8")<br/>.ContentType("text/plain", Encoding.ASCII)</pre> | Matches the request content type. | 
| <pre>.Header("Authorization", "Bearer 123")<br/>.Header("Content-Length", 123)<br/>.Header("Last-Modified", DateTime.UtcNow)<br/>.Header("Authorization")<br/>.Headers("Accept: text/html")<br/>.Headers(new Dictionary<string, string><br/>{<br/>    { "Authorization", "Bearer 123" }<br/>})</pre> | Matches request headers by one or more key/value pairs. | 
| <pre>.FormData("key", "value")<br/>.FormData("key=value1&other=value&key=value2")<br/>.FormData(new Dictionary<string, string><br/>{<br/>    { "key", "value" }<br/>}<br/>.FormData(new NameValueCollection<br/>{<br/>    { "key", "value" }<br/>}<br/></pre> | Matches form url encoded or multipart encoded form data by one or more key/value pairs. Note: the overload that accepts a string must be URI data escaped. |
| <pre>.Any(any => any<br/>    .Method("GET")<br/>    .Method("POST")<br/>)</pre> | Matches when at least one of the inner configured conditions is true. | 
| <pre>.Where(request => true\|false)</pre> | Matches the request using a custom predicate/expression. | 
| <pre>.Version("2.0")<br/>.Version(new Version(1, 1))</pre> | Matches the request by HTTP message version. | 

## Negating a match

Sometimes you have to just assert that something is NOT in the request. In such case use the `.Not` Fluent operator:

```csharp
var mockHttp = new MockHttpHandler();
mockHttp
    // Match all requests without Authorization header
    .When(m => m.Not.Header("Authorization"))
    .Respond(with => with.StatusCode(HttpStatusCode.Unauthorized));
```

> Note: this is new in v2.4.x