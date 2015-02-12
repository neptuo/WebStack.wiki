Every hosting must provide `IRawHttpRequest` which contains:
* **Method**:`string` HTTP method (eg. GET, POST, PUT, etc).
* **Url**:`string` Absolute URL with scheme, domain, path and query string.
* **Protocol**:`string` Typically HTTP/1.1.
* **Headers**:`IDicionary<string, string>` Collection of header name and its value.
* **Input**:`Stream` HTTP request body content.

These raw (text) values are wrapped into `IHttpRequest`. Beside raw values, this interface defines collection of custom values where parsed values of higher level can be stored/cached. For eg, raw URL string is parsed using extension method `Url` into instance of `IReadonlyUrl`, where URL segments are parsed and query string is parsed into `IDictionary<string, string>`.