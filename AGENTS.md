# AGENTS.md

This file is enough to build, change, and call `InfiniteRefactor.Infrastructure` without opening other docs. Prefer the snippets below over guessing ASP.NET, gRPC, or MediatR patterns. This is not those.

Mozilla Public License 2.0. Target framework is `net8.0` only.

## What this library is

One class library, root namespace `InfiniteRefactor.Infrastructure`. It ships:

- **DataService** — attribute-based RPC. One host, many transports. The typed client is a Castle DynamicProxy.
- **Serializer** — named serializers behind `SerializerFactory`. Default name is `json` (Newtonsoft.Json).
- **Net** — `Http` extends `HttpClient` and adds cookies, proxy, form posts.
- **Config, Session, Security, Reflection, Linq, Utilities** — helpers listed at the end. Airline ticket, PNR, and city-code calls go through `Utilities.AirHelper`.

There is no generic host builder, no `IServiceCollection` registration, and no dependency-injection container inside the library. You new up a `DataServiceHost`, register services, and start a server or middleware.

## Repository map

```
InfiniteRefactor.Infrastructure.sln          library only
src/InfiniteRefactor.Infrastructure/         all library code
  DataService/                               RPC framework
    Annotations/                             [DataService], [DataServiceMethod], [DataServiceParam]
    Abstractions/                            host server/client bases, context, processors
    Bindings/Http/                           self-hosted HTTP
    Bindings/AspNetCore/                     UseDataService, WebSocket
    Bindings/Stream/Tcp/                     tcp:// and tcps://
    Bindings/Stream/NP/                      np:// and nps://
    Bindings/RabbitMQ/                       amqp://
    Bindings/HttpWithEncryption/             encrypted HTTP client
    Bindings/AspNet/                         legacy System.Web-shaped context (not ASP.NET Core)
    Bindings/BatchQuery/                     server batch parser — throws NotImplementedException
    Common/Processor/                        built-in processors
    Common/Activator/                        how service instances are created
    Metadata/                                route info, Swagger, parameter readers
    Internal/                                Castle proxy (DataServiceProxy)
    Old/                                     dead code — do not extend
  Serializer/  Net/  Config/  Session/  Security/  Reflection/  Linq/  Utilities/  Extensions/
examples/InfiniteRefactor.Infrastructure.Examples.sln
  01 … 07                                    runnable samples (not part of the main solution)
.github/workflows/ci.yml                     restore, Release build, dotnet test
.github/workflows/release.yml                tag v*.*.* packs and pushes NuGet
```

`examples/08_ConfigEnvTest` has no source. Ignore it.

Package id `InfiniteRefactor.Infrastructure`. `<Version>$(VERSION)</Version>` in the csproj. A local build without `-p:Version` does not set a release version. NuGet trusted publishing is wired in `release.yml` for owner `dasudiy`.

Commented `PackageReference`s are not available: Dapper, CsQuery, BouncyCastle, StackExchange.Redis. Do not call them. Crypto is `System.Security.Cryptography` only.

## Commands

From the repo root:

```bash
dotnet build InfiniteRefactor.Infrastructure.sln -c Release
dotnet build examples/InfiniteRefactor.Infrastructure.Examples.sln -c Release
dotnet run --project examples/01_BasicHttpHostAndClient/01_BasicHttpHostAndClient.csproj
dotnet pack src/InfiniteRefactor.Infrastructure/InfiniteRefactor.Infrastructure.csproj -c Release -p:Version=1.0.0 -o ./nupkgs
```

CI runs `dotnet test`. There is no test project. Do not add one unless asked. Prove a DataService change by running the matching example under `examples/`.

Library project: `ImplicitUsings` disable, `Nullable` disable. Every library file needs its own `using`s. Do not turn nullable on for a drive-by. Examples use `ImplicitUsings` enable and still `Nullable` disable.

Match the file you are editing. Most library files use a block namespace. Do not reformat unrelated files. Public type names with typos are the API — keep them: `CacheMethodrAttribute`, `TimePeroidLimitAttribute`, `SingletonServiceInstanceRetriver`.

Logging is NLog: `LogManager.GetCurrentClassLogger()`. `DataServiceContext.Log` is that logger.

## DataService — the only RPC style

Contract and implementation are separate. Put `[DataService]` on the interface (or on a concrete class). Put `[DataServiceMethod]` on every method the client may call. Methods without that attribute are invisible.

```csharp
using InfiniteRefactor.Infrastructure.DataService.Annotations;

public class CalculateRequest { public int A { get; set; } public int B { get; set; } }
public class CalculateResponse { public int Result { get; set; } }

[DataService(Name = "CalculatorService")]
public interface ICalculatorService
{
    [DataServiceMethod]
    Task<CalculateResponse> AddAsync(CalculateRequest request);
}
```

Names:

- Service route name is `DataServiceAttribute.Name`, or the CLR type name when `Name` is null.
- Action route name is `DataServiceMethodAttribute.Name`, or the CLR method name when `Name` is null. The `Async` suffix is not stripped. `AddAsync` stays `AddAsync`.
- Optional format suffix: `/CalculatorService/AddAsync.json`. Empty format uses the host serializer.

`SessionRequireType` on `[DataService]` defaults to `ReadOnly`. Values: `None = 0`, `ReadOnly = 1`, `FullAccess = 2`.

### Register

```csharp
using InfiniteRefactor.Infrastructure.DataService;

var host = new DataServiceHost(); // or DataServiceHost.Instance
host.AddService(typeof(ICalculatorService), typeof(CalculatorService));
// or host.AddService(typeof(ICalculatorService), existingInstance);
// or host.AddService(typeof(ConcreteService)); // only when [DataService] is on that class
```

`AddService(contract, impl)` requires `impl` to implement `contract`. It stores a singleton (`InterfaceServiceInstanceCreator.Singleton = true`).

`FindDataservicesFromAssembly(assembly)` walks every type. If the type implements an interface that has `[DataService]`, it registers that pair. Otherwise it registers the type only when the type itself has `[DataService]`. Do not scan an assembly whose only `[DataService]` types are unimplemented interfaces: the interface itself gets registered and cannot be constructed. When the attribute is on the interface, call `AddService(typeof(TContract), typeof(TImplementation))`.

`DataServiceHost.Instance` is one object for the process. Middleware, `DataServiceServer.Create`, and clients all fall back to it. Anything you add to `Instance` stays for the process. A client that publishes its own services needs `new DataServiceHost()`, not `Instance`.

`RemoveService(string name)` drops a service by route name.

### Self-hosted server

```csharp
using InfiniteRefactor.Infrastructure.DataService.Abstractions;

using var server = DataServiceServer.Create("http://127.0.0.1:15001/", host: host);
server.Start();
// ...
server.Stop();
```

`Create(string prefix, X509Certificate2 certificate = null, bool validateCertificate = true, DataServiceHost host = null)` picks the transport from the scheme. Prefixes need a trailing slash for HTTP. Unknown schemes throw `NotImplementedException`.

| Prefix | Type |
|---|---|
| `http://` `https://` | `DataServiceHttpServer` |
| `tcp://` `tcps://` | `DataServiceTcpServer` |
| `np://` `nps://` | `NamedPipeServer` |
| `amqp://` | `RabbitMQServer` |
| `ws://` `wss://` | `WebSocketServer` in `Bindings.AspNetCore` |

`Create(string[] prefixes, ...)` starts one child server per prefix. `Start` / `Stop` / `Dispose` run them in parallel.

### ASP.NET Core

```csharp
using InfiniteRefactor.Infrastructure.DataService.Bindings.AspNetCore;

app.UseWebSockets(); // required when WebSocketPath is set
app.UseRouting();
app.UseDataService(new DataServiceOption
{
    RequestPath = "/api",
    WebSocketPath = "/ws",
    UseRestApi = false, // examples do this, then add ResultWrapperAttribute. true (the default) uses RestApiProcessor instead
    EnableMetadataService = false,
    InitFn = host =>
    {
        host.AddService(typeof(IGreetingService), typeof(GreetingService));
    }
}, host); // omit host to use DataServiceHost.Instance
```

`InitFn` is called unconditionally. Pass `host => { }` when you already registered services. `UseDataService` is `UseMiddleware<DataServiceMiddleware>`.

Routes are `{RequestPath}/{ServiceName}/{ActionName}`. With `RequestPath = "/api"` the call is `POST /api/CalculatorService/AddAsync`.

`UseRestApi` defaults to **true**. Before `InitFn`, true adds `RestApiProcessor` to the pre and post lists and sets `host.DefaultSerializer` to `SerializerFactory.Create("json2")` (System.Text.Json). That processor is the envelope. Do not also add `ResultWrapperAttribute`.

False adds neither processor. The middleware does not auto-add `ResultWrapperAttribute` (that code is commented out). Examples `02`, `06`, and `07` set false and then add the classic wrapper. A `Create<T>()` client on a false host needs that wrapper, or `[RawOutput]` on each method.

A request that has an `APPID` header is built as `EncryptionHttpContext` (`Bindings.AspNet.EncryptionContext`). The constructor throws until `EncryptionHttpContext.GetSerucityKey` is assigned. The property name is spelled `GetSerucityKey`.

`EnableMetadataService = true` registers `MetadataService` (`[DataService(Name = "Metadata")]`). Swagger document: `{RequestPath}/Metadata/Swagger` (example: `GET /api/Metadata/Swagger`). Set `host.Title` and `host.Version` first; they become Swagger `info`. The action is `[RawOutput]`, so the body is the document, not the success wrapper.

### Response envelope

The typed client unwraps a JSON object that has `success` and `result`. A bare return value will not deserialize.

**`UseRestApi = true`.** `RestApiProcessor` replaces `response.Result` with:

- `timestamp` — unix seconds
- `result` — the method return value (`IQueryable` is executed; `MaxResult` is 100)
- `code` — `0` when there is no exception, `-1` when there is
- `success` — true when `response.Exception` is null
- `message` — `DataServiceException.Message`, or the exception message when `context.IsDebug`. Otherwise `Server error, reference code: {guid}`
- `errors` — `DataServiceException` uses the dictionary below. Other exceptions are included only when `context.IsDebug`
- `output` — `out` parameters, when present

`DataServiceException` also sets the HTTP status from `StatusCode`. Any other exception sets 500. The exception is then cleared.

**`UseRestApi = false`.** Add the classic wrapper once, inside `InitFn`. Skip it when `UseRestApi` is true.

```csharp
using InfiniteRefactor.Infrastructure.DataService.Common.Processor;

if (!host.PostProcessors.Any(p => p is ResultWrapperAttribute))
{
    host.PostProcessors.Add(new ResultWrapperAttribute { DirectOutputParameterToResult = false });
}
```

`ResultWrapperAttribute` replaces `response.Result` with:

- `success` — true when `response.Exception` is null
- `result` — the method return value (`IQueryable` is executed; a limit of 100 applies to queryables)
- `message` — exception message, then the exception is cleared
- `errors` — for `DataServiceException`, a dictionary with `dataServiceException=true`, `type` (assembly-qualified name), and `ex` (exception JSON without stack). For other exceptions, source → message, walking `InnerException`
- `output` — `out` parameters, only when `DirectOutputParameterToResult` is false. The property defaults to **true**, which copies `out` values onto the top-level dictionary. Pass `false`.

`[RawOutput]` skips either envelope. `UseSerializer` defaults to true. `IsLast` defaults to true. `ContentType` is copied onto the response when `UseSerializer` is false. `Format` switches `request.Context.Serializer` before the method runs. With `UseSerializer = false`, a `string` is written as text, and a `byte[]` or `Stream` is copied to `response.OutputStream`. File downloads use that. `MetadataService.Swagger` uses `[RawOutput]`.

### JSON body binding

This path runs only when `UseRestApi` is true and `Content-Type` contains `application/json`. `RestApiProcessor` stores the whole `JsonDocument` at `ParameterCache["payload"]` and each top-level property under its own name. `ReadParameter` converts a `JsonDocument` or `JsonElement` through `TryConvertTo` (System.Text.Json). A missing cache entry falls through to the form or query field of the same name.

| Method | Body |
| --- | --- |
| `Save(Fare payload)` | the whole JSON object |
| `Delete(long id)` | `{ "id": 1 }` |
| `Batch(IdsRequest payload)` | `{ "Ids": [1, 2] }` |

Name a whole-body parameter `payload`. A parameter named `request` does not receive the body. A raw JSON array makes `EnumerateObject()` throw, so a batch is a DTO taken as `payload`, not `long[] ids`. A top-level property that is itself named `payload` collides with the document entry.

The typed client does not send this JSON body. It posts form fields named after the parameters. A method called both ways needs a parameter name that exists in both places.

### Typed client

```csharp
using InfiniteRefactor.Infrastructure.DataService.Abstractions;
using InfiniteRefactor.Infrastructure.DataService.Bindings.Http;

var client = DataServiceClientBase.CreateClient(
    "http://127.0.0.1:15001/",
    certificate: null,
    validateCertificate: true,
    host: new DataServiceHost(),
    timeout: TimeSpan.FromSeconds(120),
    proxy: null);
var api = client.Create<ICalculatorService>(); // formatter defaults to "json"
var sum = await api.AddAsync(new CalculateRequest { A = 10, B = 20 });
```

`CreateClient(string url, X509Certificate2 certificate = null, bool validateCertificate = true, DataServiceHost host = null, TimeSpan? timeout = null, string proxy = null)`. `new DataServiceHttpClient(url)` is the HTTP-only form. Pass `host: new DataServiceHost()` when this process also hosts services. The `host` argument defaults to `DataServiceHost.Instance`.

`Create<T>()` (`DataServiceClientBase`, implemented by `DataServiceProxy`) builds a Castle proxy. Interfaces use `CreateInterfaceProxyWithoutTarget`. Classes use `CreateClassProxy`, so class methods must be virtual. Prefer an interface.

`CreateClient` scheme map: `http`/`https` → `DataServiceHttpClient`, `tcp`/`tcps` → `DataServiceTcpClient`, `np`/`nps` → `NamedPipeClient`, `amqp` → `RabbitMQClient`, `ws`/`wss` → `WebSocketConnection`.

HTTP invoke is `POST` with `application/x-www-form-urlencoded`. The route is `/{ServiceName}/{ActionName}` plus `?timestamp={ticks}`. Each argument is a form field named after the parameter (or `DataServiceParamAttribute.Name`). Strings and value types are sent as text. Any other argument is serialized with `SerializerFactory.Create(formatter)` and sent as a string. The server reads the field by name and, if it is not already the target type, deserializes with `Context.Serializer`.

Formatter names that exist: `json` (Newtonsoft, default), `json2` (System.Text.Json), `yaml`, `xml`, `xml2` (Newtonsoft JSON converted to XML), `txt`. `bin` (`BinarySerializer`) is not registered in `SerializerFactory` — do not pass `"bin"` unless you `SerializerFactory.Add` it. `UseRestApi = true` deserializes those form fields with `json2` while `Create<T>()` still serializes them with `json`. That pairing is what a default host already runs. Pass `client.Create<T>("json2")` only when a DTO fails on one side. `Create<T>(formatter)` changes the client only. Do not set `UseRestApi = false` just to put both sides on `json`.

`client.DefaultHeaders` is copied onto every HTTP request. `client.ResultExtractor` unwraps `success` / `result`. A `DataServiceException` payload is deserialized and rethrown. Other failures throw `Exception` with the error text.

`DataServiceHttpClient.Init(url)` sets the static `DataServiceHttpClient.Instance`. Prefer a local client.

`BatchInvoke<T>(service, action, paramsDicts)` posts `DSBatch`, `DSBatchCount`, and `DSArgumentN`. The server type `BatchQueryRequest` throws `NotImplementedException`. Do not call `BatchInvoke`. Fan out with `Task.WhenAll` on the typed proxy.

Low-level escape hatches on the client: `Invoke(service, action, dictionary)` and `InvokeAsync`. You should not need them when `Create<T>()` works.

### Errors

```csharp
throw new DataServiceException("Item not found") { StatusCode = HttpStatusCode.NotFound };
```

`DataServiceException.Message` returns `ErrorMessage` (the string constructor sets both). `StatusCode` defaults to 500. The client recreates the exception only when the wrapper contains `errors.dataServiceException == true`.

### Processors

Order is `OrderByDescending(Priority)`. Higher `Priority` runs first.

Three ways to attach one:

1. Subclass `PreProcessorAttribute` or `PostProcessorAttribute` (`Abstractions.Processor`) and put it on the interface, class, or method. `PreProcessorAttribute` allows interface/class/method. `PostProcessorAttribute` allows class/method.
2. `new` it and `host.PreProcessors.Add` / `host.PostProcessors.Add` before `AddService`. Service registration copies the host lists.
3. Implement `IPreProcessor` or `IPostProcessor` plus `IHavePriority` and add that instance to the host lists.

```csharp
public class TokenAuthAttribute : PreProcessorAttribute
{
    public override ProcessResult Process(DataServiceRequest request)
    {
        if (request.RawRequestObject is HttpRequest http && http.Headers["Token"] == "secret")
            return ProcessResult.Default;
        return new ProcessResult { CancelProcess = true, Message = "Unauthorized", SourceName = nameof(TokenAuthAttribute) };
    }
}
```

`CancelProcess = true` stops the call. `ProcessResult.Default` continues. Also implement `ProcessAsync` if you do I/O; the attribute base calls `Process` from `ProcessAsync`.

Built-in types in `InfiniteRefactor.Infrastructure.DataService.Common.Processor` (use these names):

| Type | Role |
|---|---|
| `ResultWrapperAttribute` | Envelope above. Set `DirectOutputParameterToResult = false`. |
| `RawOutputAttribute` | Skip the envelope. `UseSerializer`, `ContentType`, `IsLast`, `Format`. |
| `SessionAuthorizationAttribute` | Cancels when `request.Context.Session.User` is null. Message is `请登录后再进行此操作！`. |
| `ParameterNotNullValidateAttribute` | Rejects null parameters named in the constructor. |
| `LogAttribute` / `HttpLoggerAttribute` | Request logging. |
| `Fail2BanAttribute` / `IPFilterAttribute` | IP throttling and allow/deny. |
| `PagableAttribute` / `FilterableAttribute` / `SortableAttribute` / `SelectAttribute` | Query shaping. `SelectAttribute` takes a `Selector` expression. |
| `StoreAttribute` | Takes a model `Type`. |
| `CacheMethodrAttribute` | Method cache. The type name is spelled `CacheMethodr`. |
| `TimePeroidLimitAttribute` / `EventLimitAttribute` | Rate limits. |
| `FriendlyErrorInfoProcessor` / `JsonWithPaddingProcessor` | Error text and JSONP. |

`CaptchaProcessorAttribute.cs` is commented out. Do not use it.

`[DataServiceParam(ValueReader = typeof(SomeReader), Parameters = ...)]` and `[DataServiceMethod(ParameterValueReader = ...)]` replace the default reader. Default reader is `DefaultValueReader`, which calls `request.ReadParameter`. `PostDataReader` / `PostDataReader<T>` deserialize the ASP.NET Core `HttpRequest.Body` and ignore form fields — only use them when the body is the raw object, not the form client. `UrlSegParameterReader<T>` reads a path segment. `PlainPostDataReader` reads the body as text. `DataServiceDefaultConfiguration.DefaultParameterReader` is the fallback; it starts as `DefaultValueReader`.

### Calling back into the client

Plain HTTP has no `DataServiceContext.Current.Client`. Reverse RPC needs WebSocket.

Server registers gateway services on its host, sets `WebSocketPath`, and calls `app.UseWebSockets()` before `UseDataService`. The gateway method does:

```csharp
var worker = DataServiceContext.Current.Client.Create<IWorkerService>();
return await worker.RunAsync(item);
```

Client side: `new DataServiceHost()` (not `Instance`), `AddService` for the worker, then `DataServiceClientBase.CreateClient("ws://host/ws", host: clientHost)`. Poll `IsConnected` before `Create<T>()`. Dispose the connection (`WebSocketConnection` is disposable). `DataServiceContext.Current` is `AsyncLocal` and is only set while that request is executing.

### Serializer

Namespace `InfiniteRefactor.Infrastructure.Serializer`.

```csharp
var json = SerializerFactory.Serialize("json", obj);
var obj = SerializerFactory.Deserialize<CalculateRequest>("json", json);
SF.JSON.Serialize(obj);   // same as "json"
SF.XML.Serialize(obj);    // same as "xml"
host.DefaultSerializer = new YamlSerializer(); // Name == "yaml"
SerializerFactory.LoadFromFile<T>("json", path);
SerializerFactory.SaveToFile("json", path, obj);
```

`GetDefault()` returns the serializer named `json` (`NewtonJsonSerializerAdapter.Instance`). `Create("json2")` is `SystemJsonSerializer`. `UseRestApi = true` switches the host to `json2` and leaves the typed client's default at `json`. `NewtonJsonSerializerAdapter` has `ChangeSettings` and `AddConverter`.

`ISerializer` has `Serialize` / `Deserialize` for `string` and `Stream`, plus async stream methods. `TextSerializer` and `StreamSerializer` are the bases.

Extension methods in `InfiniteRefactor.Infrastructure.Extensions`: `obj.ToJson()`, `json.FromJson<T>()`, `obj.ToXml()`, `xml.FromXml<T>()`. Those go through the `json` and `xml` serializers.

## Other entry points

Use these types directly. Namespaces match the folders.

**HTTP.** `InfiniteRefactor.Infrastructure.Net.Http` : `HttpClient`.

```csharp
var http = new Http();                              // or the shared Http.Instance
var http = new Http(cookieFile, ignoreCertificationError: false, proxy: null);
http.SetProxy(address, username, password);
http.CookieContainer.GetCookieHeader(url);
var text = await http.GetAsync(url).ReadAsStringAsync();
var dto = http.Get(url).ReadFromJson<MyDto>();      // Newtonsoft
var dto2 = http.Get(url).ReadFromJson2<MyDto>();    // System.Text.Json
await http.PostAsync(url, jsonBody);                // content type application/json
http.PostForm(url, formDictionary);
http.PostAsJson(url, value);
```

`new Http(string cookieFile, bool ignoreCertificationError = false, string proxy = null)`. An explicit `proxy: ""` is an empty proxy string, which is a different call from leaving `proxy` null. `Http.Instance` is one shared client for the process.

`HttpUtil.ToQueryString(IDictionary<string, object>)` builds the form body DataService uses. `CookieHelper` saves and loads `CustomContainer` (`container.Save(path)`, `CookieHelper.LoadCustomContainer(path)`). `ProxiedTcpClient.CreateTcpClient(proxy, address, port)`. `NetworkUtil.IsTcpPortOpen(address, port, waitSeconds: 5000)`.

**Config.** `InfiniteRefactor.Infrastructure.Config.ConfigHelper`. The static constructor calls `UseJsonConfig()`, so `ConfigHelper.Instance` is a `JsonConfigFileProvider` before you touch it. It loads `{base}/appsettings.json`, and in DEBUG also `appsettings.Development.json`, then environment variables, then command-line args. `base` defaults to `AppContext.BaseDirectory`. Missing files are ignored.

```csharp
ConfigHelper.UseJsonConfig("appsettings", "appsettings.Development", basePath);
var url = ConfigHelper.Instance.Value<string>("ApiGatewayUrl");
var dir = ConfigHelper.Instance.Value("Section:Key", "");
var v = ConfigHelper.Instance.AppSettings("Key", "default");
var n = ConfigHelper.Instance.AppSettings<int>("Port", 5000);
var cs = ConfigHelper.Instance.ConnectionStrings("Main");
var section = ConfigHelper.Instance.GetSection<MyOptions>("MySection");
ConfigHelper.UseClassicConfig(); // NameValue configuration instead of JSON
```

`Value<T>(key, default)` reads that key as written, including a colon path. `AppSettings` reads the key, then `AppSettings:{key}`. `ConnectionStrings(key)` reads `ConnectionStrings:{key}` or `ConnectionStrings:{key}:ConnectionString`. Calling `UseJsonConfig()` again is harmless. Release builds do not load `appsettings.Development.json`.

**Session.** `InfiniteRefactor.Infrastructure.Session`.

- `IUser` — `Username`, `Id`, `Realname`, `Email`.
- `ApplicationSession` — abstract. Indexer, `Add`, `Remove`, `Clear`, `Abandon`, `User`, `SessionId`.
- `CommonSession` — in-memory implementation. `new CommonSession(sessionId)`.
- `SessionManager.Instance.NewSession(session)`, `GetOrCreateSession(id, factory)`, `RemoveSession(id)`. Removing raises `SessionRemove`.

DataService reads `context.Session`. HTTP bindings supply the session; a bare `new DataServiceHost()` does not create users. `SessionAuthorizationAttribute` only checks `Session.User != null`.

**Snowflake ids.** `InfiniteRefactor.Infrastructure.Utilities.Snowflake.IdWorker`.

```csharp
var worker = new IdWorker(workerId: 1, datacenterId: 1); // sequence defaults to 0
var zero = new IdWorker(0, 0, 0); // 0 is a valid worker id and datacenter id
long id = worker.NextId();
```

`IdWorker(long workerId, long datacenterId, long sequence = 0)`. Each of `workerId` and `datacenterId` is `0..31`. Clock moving backwards throws `InvalidSystemClock`. One worker per process; `NextId` is locked.

**Crypto.** `InfiniteRefactor.Infrastructure.Security.Cryptography` (static).

- `MD5` / `SHA1` are string extensions and return hex text. `Hash(hashName, text, salt)`, `HMACSHA256(key, text)`, `KeyedHash(...)`.
- `Encrypt` / `Decrypt(algName, string key, string text, byte[] iv = null, CipherMode mode = CBC, PaddingMode padding = PKCS7)` — the key is the UTF-8 bytes of `key`, and the ciphertext is Base64. A separate overload takes a `byte[]` key and plaintext. A value stored with an IV only round-trips through the overload that receives that IV. `AesEncrypt` / `AesDecrypt` are a different pair (string key, CBC, PKCS7).
- `RSAEncrypt` / `RSADecrypt` / `RSASign` / `RSAVerify` take PEM or XML. `RSASign(pem, hashName, data)`.
- `TripleDESEncrypt` / `TripleDESDecrypt` throw `NotSupportedException`. Do not call them.
- `CreateRandomString(length)`, `NumberToString` / `StringToNumber` (base-36 style).

`Sm3Hash` is commented out. There is no BouncyCastle.

**Reflection.** `InfiniteRefactor.Infrastructure.Reflection`.

- `FastActivator.CreateInstance<T>()`, `CreateInstance(Type)`, `GetValue` / `SetValue`, `InvokeMethod`.
- `EmitHelper` — same idea, plus `CreateInstance(ConstructorInfo, args)`.
- `MethodHelper.InvokeMethod(name, target, args)`, `GetValue`, `SetValue` — reflection, not emit.

**LINQ.** `InfiniteRefactor.Infrastructure.Linq.Linqkit.PredicateBuilder`: `PredicateBuilder.True<T>()`, `False<T>()`, `expr.And(other)`, `expr.Or(other)`. `ExpandableQuery` / `ExpressionExpander` are the LinqKit `Invoke`/`Expand` pieces. Dynamic LINQ helpers are `Linq.Linqkit.Dynamic`. This is the embedded LinqKit source, not the NuGet package.

**Airline values.** `InfiniteRefactor.Infrastructure.Utilities.AirHelper`. Use these instead of a local copy.

| Method | Behavior |
| --- | --- |
| `IsValidTicketNo` | `^\d{3}-?\d{10}$` |
| `ParseTicketNo` | Inserts a hyphen when the string contains 13 consecutive digits. The match is not anchored. |
| `ParseTicketNoWithoutMinus` | `ParseTicketNo`, then strips hyphens |
| `IsValidFlightNo` | `^\w{2,}$` |
| `IsPNR` / `IsValidPNR` | Six letters or digits. `IsValidPNR` also rejects `ERROR` and `888888`. |
| `GetCityCode` | Metro-area map, otherwise the same string. `PEK` / `NAY` / `PKX` → `BJS`, `SHA` / `PVG` → `SHA`, `XIY` → `SIA`, `CTU` / `TFU` → `CTU`. A null argument throws. |
| `Ceiling` / `Floor` / `Round` | `position` is a power of ten. `Ceiling(737m, 1)` is `740`. Decimal and double overloads. |
| `IsPN` | True when the text contains two spaces followed by `+`. |
| `ToPNRDateString` | Extension on `DateTime`. `ddMMMyy`, en-US, upper case. |
| `FromPNRDateString` | `.` is today, `+` is tomorrow. Five-character `dMMM` rolls forward a year when the date is already past, unless `past` is true. |
| `TrimFlightNo` | Drops leading zeros in the numeric part (`QR017` → `QR17`). |
| `FixPageLayout` | Breaks rows at 80 columns on `\r`. |

**Small utilities.** `InfiniteRefactor.Infrastructure.Utilities`.

- `GzipCompressHelper.GZipCompress(text)` → base64; `GZipDecompress(base64)`.
- `ObjectDumper` — dump an object graph to text (Microsoft LINQ samples origin).
- `SimpleArgument<T>.Create(value)` — event payload used by `DataServiceHost.BeforeSendMessage`, `BeforeReceiveMessage`, `ClientConnected`, `ClientDisconnected`.
- `VersionHelper` — assembly version string.
- `MarshalHelper` — struct ↔ bytes.
- `CopyAttribute` / `CopyIgnoreAttribute` — mark members for the copy helpers in Extensions.
- `EventSystem` — Windows Event Log only (`SupportedOSPlatform("windows")`). Do not use it on Linux.

**Extensions worth calling** (`InfiniteRefactor.Infrastructure.Extensions`):

- `obj.To<T>()` and `obj.To<T>(defaultValue)` — `TryConvertTo`. It accepts `JsonDocument`, `JsonElement`, Newtonsoft `JObject` / `JArray`, enums, and `Nullable<T>`. Config `Value<T>` uses it. A failed conversion throws `NotImplementedException`.
- `item.In(a, b, c)` — `ObjectExtension.In<T>`. `AirHelper.GetCityCode` uses it.
- `SumOrDefault` / `MinOrDefault` / `MaxOrDefault` on `IEnumerable` and `IQueryable` — empty sequences return default instead of throwing.
- `exception.ToTrace()`, `exception.GetInnerMessage()`.
- `bytes.ToBase64String()`, `text.FromBase64String()`.
- `list.SplitList(size)`, `list.PageRun(size, action)`.

`AutoRetry`, `TaskExtension`, and `AsyncForeachExtension` are in the same namespace.

## Rules that prevent bad patches

- Do not invent `services.AddDataService()`, controllers, or minimal-API handlers for this RPC. The pipeline is `DataServiceHost` + a binding.
- Do not register an interface with `AddService(typeof(IContract))` alone. Pass the implementation type or instance.
- Do not share `DataServiceHost.Instance` between a server and a client-published worker.
- `UseRestApi` true is the default envelope (`RestApiProcessor` plus `json2`). Do not add `ResultWrapperAttribute` on that host. Set false only when you add `ResultWrapperAttribute` yourself, or every method is `[RawOutput]`.
- Do not return a bare DTO to `Create<T>()` when the call has neither `RestApiProcessor`, nor `ResultWrapperAttribute`, nor `[RawOutput]`.
- Name a whole JSON body parameter `payload`. Do not name it `request`, and do not take a raw JSON array as `long[]`.
- Do not reimplement `AirHelper` ticket, PNR, city-code, or power-of-ten rounding.
- Do not call `TripleDESEncrypt` or `TripleDESDecrypt`. They throw.
- Do not call `BatchInvoke`. The server parser throws.
- Do not add Dapper, Redis, BouncyCastle, or CsQuery. The references are commented out on purpose.
- Do not edit `DataService/Old/` or commented Captcha code unless the task is to delete them.
- Do not retarget off `net8.0`, and do not enable nullable or implicit usings on the library project.
- A behavior change belongs in the library and in the example that already covers it (`01` host/client, `02` ASP.NET Core, `03` processors and `DataServiceException`, `04` serializer, `05` parallel calls, `06` Swagger, `07` WebSocket callback). Run that example.
