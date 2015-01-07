Module Services provides the ability to expose simple C# class as the endpoint on the internet. There are to main ideas in design of these classes. First, each class acts as single-action-controller, so every action needs one class. And second, such a class is simple tagged with interfaces to decorate it with functionality. 
Let start with examples...

At first, we need the execute method, so the Services module will know what to call on the class.

```C#
public class HelloHandler : IGet 
{
    public void Execute() 
    {
        // Process request and provide response...
    }
}
```

Implementing `IGet`, we also notify module to execute this method when HTTP GET request arrives. For other HTTP methods, there are interfaces `IPost`, `IPut` and `IDelete` (and others can be easily added).

So, we have the execute method, but we need to provide some output. This is realized using the `IWithOutput<T>` interface.

```C#
public class HelloHandler : IGet, IWithOutput<string> 
{
    public string Output { get; private set; }

    public void Execute() 
    {
        Output = "Hello, World!";
    }
}
```

The `Output` property can be of any type, but if the type is other than `string` or `Stream`, than special serializer is needed (based on the request Accept header value. JSON and XML is suported be default).

To process request input, there is interface `IForInput<T>`. This interface will process body of the HTTP request deserialize model of type `T`. NOTE: We are considering using `Sytem.Web.ModelBinding`, but for now, only HTTP request body is used.

```C#
public class HelloHandler : IGet, IWithOutput<string>, IForInput<string>
{
    public string Input { get; set; }
    public string Output { get; private set; }

    public void Execute() 
    {
        Output = String.Format("Hello, "{0}!", Input);
    }
}
```

This way we can have 'personalized' HelloHandler.

...

To bind the handler to some URL, use [[Routing module|Routing]].

...