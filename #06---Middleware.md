Middleware is a key feature of ASP.NET Core API that allows you to add functionality to the request pipeline. Middleware is software that sits between the client and the server, intercepting incoming requests and outgoing responses, and performing some action on them.

In ASP.NET Core API, middleware is added to the request pipeline using the Use extension method on the IApplicationBuilder interface. Middleware can perform a wide range of tasks, such as logging, authentication, authorization, routing, and more.

# Code
Here's an example of how you can use middleware to log incoming requests:

### LoggingMiddleware.cs
``` csharp
public class LoggingMiddleware
{
    private readonly ILogger<LoggingMiddleware> _logger;
    private readonly RequestDelegate _next;

    public LoggingMiddleware(ILogger<LoggingMiddleware> logger, RequestDelegate next)
    {
        _logger = logger;
        _next = next;
    }

    public async Task Invoke(HttpContext context)
    {
        _logger.LogInformation($"Request: {context.Request.Method} {context.Request.Path}");
        await _next(context);
    }
}
```
### Program.cs
``` csharp
// Configure the HTTP request pipeline.
app.UseMiddleware<LoggingMiddleware>();
```
Let's break down this code:

* The LoggingMiddleware class is a middleware component that logs incoming requests using an instance of the ILogger interface. It takes a RequestDelegate object as a parameter, which represents the next middleware component in the pipeline.

* The Invoke method of LoggingMiddleware is the method that is called when the middleware is invoked. It logs the incoming request using the ILogger object, and then passes the request on to the next middleware component in the pipeline by calling the next parameter.

* The Configure method of the Startup class adds the LoggingMiddleware to the request pipeline by calling the UseMiddleware extension method on the IApplicationBuilder object. This inserts the middleware component into the pipeline, and ensures that it will be executed for every incoming request.

To use this code, you would need to add the Microsoft.Extensions.Logging namespace to your project, and configure an instance of the ILogger interface using a logging provider, such as the ConsoleLoggerProvider. Once you have set up the logger, you can add the LoggingMiddleware component to the request pipeline, and it will log incoming requests as they are received.