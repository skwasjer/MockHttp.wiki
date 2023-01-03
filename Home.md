Mock HTTP responses for `HttpClient` and verify request expectations, with an experience inspired by Moq.

## Installation

Install MockHttp via the Nuget package manager or `dotnet` cli.

```powershell
dotnet add package skwas.MockHttp
```

For JSON (either STJ or Newtonsoft) integration:

```powershell
dotnet add package skwas.MockHttp.Json
```

---

[![Build status](https://ci.appveyor.com/api/projects/status/n3t7ny3j7cryt92t/branch/master?svg=true)](https://ci.appveyor.com/project/skwasjer/mockhttp)
[![Tests](https://img.shields.io/appveyor/tests/skwasjer/mockhttp/master.svg)](https://ci.appveyor.com/project/skwasjer/mockhttp/build/tests)
[![codecov](https://codecov.io/gh/skwasjer/MockHttp/branch/master/graph/badge.svg)](https://codecov.io/gh/skwasjer/MockHttp)

| | | |
|---|---|---|
| `skwas.MockHttp` | [![NuGet](https://img.shields.io/nuget/v/skwas.MockHttp.svg)](https://www.nuget.org/packages/skwas.MockHttp/) [![NuGet](https://img.shields.io/nuget/dt/skwas.MockHttp.svg)](https://www.nuget.org/packages/skwas.MockHttp/) | |
| `skwas.MockHttp.Json` | [![NuGet](https://img.shields.io/nuget/v/skwas.MockHttp.Json.svg)](https://www.nuget.org/packages/skwas.MockHttp.Json/) [![NuGet](https://img.shields.io/nuget/dt/skwas.MockHttp.Json.svg)](https://www.nuget.org/packages/skwas.MockHttp.Json/) | |
| `skwas.MockHttp.Server` | [![NuGet](https://img.shields.io/nuget/v/skwas.MockHttp.Server.svg)](https://www.nuget.org/packages/skwas.MockHttp.Server/) [![NuGet](https://img.shields.io/nuget/dt/skwas.MockHttp.Server.svg)](https://www.nuget.org/packages/skwas.MockHttp.Server/) | |

## Usage example ###

```csharp
MockHttpHandler mockHttp = new MockHttpHandler();

// Configure setup(s).
mockHttp
    .When(matching => matching
        .Method("GET")
        .RequestUri("http://localhost/controller/*")
    )
    .Respond(with => with
        .StatusCode(200)
        .JsonBody(new { id = 123, firstName = "John", lastName = "Doe" })
    )
    .Verifiable();

var client = new HttpClient(mockHttp);

// Act
var response = await client.GetAsync("http://localhost/controller/action?test=1");

// Assert
mockHttp.Verify();
response.StatusCode.Should().Be(HttpStatusCode.OK);
// ... etc ...
```