# ASP.Net-Core request pipeline

## Request pipeline and middleware

There is a mechanism in ASP.NET Core that most beginners don't even know exists but it quietly processes every single request and response that flows through an API. It's called the **request pipeline**.

![Request pipeline](assets/images/request-pipeline.jpg "Request pipeline")

And once we understand how it works, it gives us a powerful way to control what happens with our requests and responses.

On the surface, client-server communication may seem simple.

![Request response](assets/images/request-response.jpg "Request response")

The client sends a **request**, the server receives it, processes it, and sends a request-response back.

This isn't wrong, but there is much more going on between those steps. As it turns out, each *request* and **response** goes through something called the **request pipeline**.

![Request pipeline](assets/images/request-pipeline-2.jpg "Request pipeline")

It is a series of steps that process the request, do something with it, and either pass it on to the next step, or stop the pipeline entirely and send back a response right there. A behavior known as **short-circuiting the pipeline**.

![Short circuiting the request pipeline](assets/images/short-circuiting.jpg "Short circuiting the request pipeline")

Each of those steps is called **middleware**.

It's a software that sits in the middle, between the incoming requests and the final request handler and also on the way back when the response is being sent to the client.

Let's look at an example. Imagine a request pipeline composed of the following steps.

``Authentication``, ``authorization``, ``logging``, and finally, our **endpoint**.

![Request example](assets/images/request-example.jpg "Request pipeline")

When a request arrives, it first reaches the ``authentication`` middleware. This component is responsible for identifying who is making the request. If authentication fails, the middleware stops the pipeline and sends back a response, typically a **401 Unauthorized**.

The request never reaches authorization, logging, or our endpoint.

If authentication succeeds, the request moves on to the next step. This middleware answers a different question. Not who the user is, but what they are allowed to do.

It checks whether the authenticated user has permission to access the requested resource. If the user is not allowed to access it, the middleware stops the pipeline and returns a **403 Forbidden** response.

The request never reaches logging or our endpoint. If both authentication and authorization succeed, the request reaches the logging middleware. This component logs information about the incoming request and then passes it on. 

Only then does the request reach the final step, our endpoint. Our code runs, performs the actual work, and produces a response.

As the response travels back, it goes through the same middleware components in reverse order. The logging middleware might log information about the response. The authorization and authentication middleware also see the response on the way back, but in this example, they don't modify it, because their main responsibility was handling the incoming request.

Each middleware operates on something called **HTTP context**, which contains both the ``Request`` and the ``Response``. This is the object that flows through the entire pipeline.

![HTTP context](assets/images/http-context.jpg "HTTP context")

The HTTP context moves through each part of the middleware - through the ``Request`` and then the ``Response``.

This is how middleware works in ASP.NET Core.

Each component does one focused job and decides whether to pass the request along or stop it. The framework runs them in sequence, and we control what that sequence looks like.

Now, how do we actually add middleware to the pipeline?

In ASP.NET Core, the low-level way to do this is an extension method called ``Use``.

![Use calls](assets/images/use-extension.jpg "Use calls")

It adds a middleware that receives the request, can do something with it, calls the next middleware in line, and can also do something with the response on the way back. In practice, we rarely ``Use`` raw use calls ourselves.

Instead, we use higher-level extension methods that wrap it for us. For example, when we write:

```bash
    app.UseHttpsRedirection();
```

That line internally registers a middleware component using ``Use``.

Most of the ``Use-something`` methods we see in ASP.NET Core work this way. They are convenience wrappers around the low-level use method.

In a typical ASP.NET Core application, we configure the pipeline in ``Program.cs``.

### Middleware example

```bash
	app.UseHttpsRedirection();
	
    app.UseRouting();

    app.UseAuthentication();

	app.UseAuthorization();
```

After the line where we build our app, we add calls like ``app.UseHttpsRedirection()``, which is an example of a higher-level wrapper we just talked about.

And here is **something critical**.

The order in which we register middleware matters.

Middleware runs in the exact order it is written in the code.

If we put ``authentication`` before ``authorization``, ``authentication`` runs first. If we swap them, ``authorization`` runs first.

A wrong order can lead to serious problems.


For example, if we accidentally place authorization before authentication, the framework would

try to check permissions before it even knows who the user is.

ASP.NET Core comes with many built-in middleware components that we can add to the pipeline.

Here are some of the most commonly used ones.

![built-in middleware examples](assets/images/built-in-midleware-examples.jpg "built-in middleware examples")

This is a good example of why order matters. You need to ``Authenticate`` a user before you can ``Authorize`` them.

These are just some of the available options.

``UseRouting`` matches incoming requests to the right endpoint based on the URL and HTTP method.

The point is that ASP.NET Core gives us a large set of ready-made middleware components. And our job is to pick the ones we need and register them in the right order.

This is one of the most powerful mechanisms that ASP.NET Core has to offer.

## Configuring the request pipeline from Program.cs

We will see how the request pipeline is configured in the program file.

![Program.cs setup](assets/images/program-cs.jpg "Program.cs setup")

The yellow line divides it into two separate parts. Everything before this line is **Service Registration**.

This is where we configure the **Dependency Injection container**. We define what services are available in the application. This code has nothing to do with the **Request Pipeline**, it just sets things up.

Everything after building the app is where we configure what happens at **runtime**, including the **Request Pipeline**.

There are two kinds of **calls**, and it's important to understand the difference between them.

The first kind is calling the **UseSomething** methods on the ``App`` object, like ``UseHttpsRedirection``.

These calls register middleware, so they define the **Request Pipeline**.

What is crucial to understand is that the order in which they appear in the code is the order in which the middleware runs.

Currently, we only have one middleware registered, but once we have at least two, this will become critical.

If we place ``Authentication`` before ``Authorization``, ``Authentication`` will run first. Swap them and ``Authorization`` will run first, which would be a bug because we'd be checking permissions before we know who the user is.

And here we see the second kind of calls. They don't register middleware they register endpoints with the routing system. For them, the order doesn't matter.

Endpoints always execute at the very end of the pipeline, after all middleware has run. That's why typically we group all **UseSomething** calls together and place them before the **MapSomething** calls.

Let's rearrange our middleware to follow this convention.

```bash
    ...
    var app = builder.Build();

    // Configure the HTTP request pipeline.
    app.UseHttpsRedirection();
    
    if (app.Environment.IsDevelopment())
    {
        ...
```

We configure the **Services**, we build the **App**, then we configure **middleware**, and then we **register endpoints**.

![Program.cs setup](assets/images/program-cs.jpg "Program.cs setup")

Then at the very last line, **App.Run** starts the application and begins listening for requests.

## HTTP Context

Let's now learn what **HttpContext** is and explore its most important properties.

We know that at the heart of every working API we have requests and responses going between the client and the server. But how can we access them in our code?

The answer is an object called **HttpContext**.

Every time a request arrives at our application, ASP.NET Core creates **one HttpContext** instance for that request.

![HttpContext](assets/images/http-context.jpg "HttpContext")

This object contains everything about the current HTTP interaction, the incoming request, the outgoing response, and some additional information.

It is the object that flows through the entire pipeline, passed from one middleware to the next.

Let's take a look at this object at the moment of receiving a request.
 
Here I'm referring to the ``HttpContext`` property, which is accessible through the **base class** of every controller.

In the ``AuthorsController`` and ``Create`` handler add:

```bash
    public async Task<ActionResult<ReadAuthorDto>> Create(CreateAuthorDto createDto)
    {
        var httpContext = HttpContext;

        var author = mapper.ToEntity(createDto);
        ...
```

In minimal APIs, we would need to add ``HttpContext`` as a parameter to the handler method in order to access it.

Set a breakpoint here on the ``var author`` statement and send a request to this endpoint. Let's look at what's inside.

We'll start with the ``request`` property.

![Request object](assets/images/request-object.jpg "Request object")

It gives us access to everything about the incoming request. The **method**, **the path**, and the **headers**.

The **body** is also there, but it is only accessible as a raw stream, so we won't be able to see its contents while debugging.

There is also the ``response`` property, which gives us access to the outgoing HTTP response, the status code, the response headers, and the response body. The **status code** is already set to 200 OK, but this is just the default value.

It can be modified by our code or by any middleware along the way.

There is also a ``User`` property, which contains the information about the authenticated user.

Now, here is something worth noting. We have actually been working with HTTP context this entire time. We just haven't seen it directly.

For example, when our ``CreateAuthor`` endpoint is called, the framework reads the request body from ``HttpContext.Request`` and **deserializes** it into a ``CreateAuthor`` DTO for us.

When we return with ``CreatedAtAction``, the framework writes the status code and the body to ``HttpContext.Response``.

**Model binding**, is essentially the process of extracting data from ``HttpContext`` and turning it into  **parameters** our handler expects.

So HttpContext has been there from the start. The framework has just been handling it for us.

As we start writing our own middleware, we will work with it directly.

## Custom middleware

Noe we will write our first custom middleware. We will also learn how to use the ``Use`` method on the ``App`` object.

We are going to build a simple but practical feature, measuring how long each request takes to process.

Let's start with the simplest possible approach, writing the middleware directly in ``Program.cs`` as an 
inline function.

```bash
	// Configure the HTTP request pipeline.
	app.UseHttpsRedirection();
	app.Use(async (context, next) =>
	{
	
	});
```

This **lambda** receives two parameters.

The first one is ``context``. The HTTPContext object we just learned about, carrying the ``request`` and the ``response``.

The second parameter is ``next``, a ``delegate`` that represents the next middleware in the pipeline. Calling ``next`` passes the ``request`` forward.

If we don't call it, the pipeline stops here. The request never reaches any middleware registered after this one and it never reaches our endpoints.

Now we will start our **timer**. We will use the ``Stopwatch`` class from System Diagnostics.

Now we need to call ``next`` to let the rest of the pipeline run, including our endpoint.

Everything that happens after this line runs after the response has been produced.

This is a key moment. **Everything above** ``await next`` runs on the way in, when the ``request`` is travelling through the pipeline toward our endpoint.

**Everything below** runs on the way out, when the ``response`` is traveling back to the client. This is the pattern we talked about earlier.

Middleware can do work both before and after the rest of the pipeline executes.

But what if we don't want to call next? What if our middleware decides that the request should now go further?

We can do that. We simply don't call ``next`` and instead set the ``response`` ourselves.

For example, imagine we want to reject all ``requests`` that don't carry a certain header. In this case, if the header is missing, the middleware sets a **401** status code, writes a ``response`` and returns, without ever calling next.

The ``request`` never reaches any middleware further down the pipeline, and it never reaches our endpoints.

This is exactly what ``authentication`` middleware does.

If the user is not ``authenticated``, the middleware stops the pipeline and sends back a ``response`` immediately.

We are not going to use this pattern in our **timing** middleware, because we want every ``request`` to go through, regardless.

But it is important to understand that ``next`` is not something that has to be called. It is a choice and not calling it is a perfectly valid way to stop the ``request`` from going any further.

Now let's stop the ``timer`` and add the **header**. There is one problem with this code, though. When ASP.NET Core starts writing the ``response`` body, the response headers are locked. They can no longer be modified.

By the time we reach the code after ``await next``, the framework may have already started writing the ``body``, which means our attempt to add a header could fail.

In our simple API this would probably work fine, but it's not safe in general. The proper way to handle this is to use the context ``response`` on starting method.

This method lets us register a callback that runs right before the headers are sent, guaranteed to execute at a point where we can still modify them. Let's add the ``OnStarting`` call first, right after we start the stopwatch.

```bash
// Configure the HTTP request pipeline.
app.UseHttpsRedirection();
app.Use(async (context, next) =>
{
    var stopwatch = Stopwatch.StartNew();
    context.Response.OnStarting(() =>
    {

    }
    );

    await next(context);

    stopwatch.Stop();
    context.Response.Headers["X-Response-Time-Ms"] = stopwatch.Elapsed.ToString();
});
```

It takes a lambda that will be called right before the response headers are sent to the client. Let's move our timing logic into the lambda. The lambda is expected to return a Task, so we will need one more line. 

```bash
// Configure the HTTP request pipeline.
app.UseHttpsRedirection();
app.Use(async (context, next) =>
{
    var stopwatch = Stopwatch.StartNew();
    context.Response.OnStarting(() =>
    {
        stopwatch.Stop();
        context.Response.Headers["X-Response-Time-Ms"] = stopwatch.Elapsed.ToString();
        return Task.CompletedTask;
    }
    );

    await next(context);
});
```

Now the flow is this. We *start* the stopwatch, we **register a callback** that will fire right before the response headers are sent, and then we call **next** to let the rest of the pipeline run.

When the framework is ready to send the response, our **callback** fires. It stops the timer and adds the header.

This way the timing is accurate and we're guaranteed the headers haven't been sent yet.

Let's test it. Run the application and send a request.

![Test our timer](assets/images/x-response-time-ms.jpg "Test our timer")

The header with the number of milliseconds it took to process the request.

Every request to our API now carries this information in its response headers. We just wrote our first custom middleware.

It's only a few lines of code, but it already demonstrates the core pattern. Start doing something before **next**, call **next** to pass the request through, and finish doing something after. Or as we did here, register a callback for when the response is about to be sent.

This inline approach works well for something small like this but as our middleware grows or needs access to services, like for example logging, keeping it as a lambda in Program.cs becomes problematic.

We can't easily use dependency injection, we can't reuse the middleware in another project, and our Program class gets cluttered with logic that doesn't belong there.

## Extracting middleware into a class

Let's now extract the inline middleware we wrote into a proper reusable middleware class.

We will also learn the convention ASP.NET Core expects from a middleware class and also how to register such a class in the pipeline.

The previous approach has some drawbacks.

1. ``Program.cs`` is getting longer with logic that isn't really about configuring the application.

2. We can't reuse this middleware in another project. Now it's a lambda trapped inside program.cs.

3. We can't use dependency injection. If we wanted our middleware to depend on a service, the same way our controllers and endpoints do, we have no good way to get one inside a lambda.

All of these problems are solved by extracting the middleware into its own class.

Add a middleware folder:

> Middleware

Add a new class:

> RequestTimingMiddleware

A middleware class in ASP.NET Core follows a simple convention. It needs two things. A **constructor** that accepts a request delegate parameter and a public method called **InvokeAsync** that takes an **HTTP context** and returns a **Task**.

Start with the constructor:

```bash
    public class RequestTimingMiddleware
    {
        private readonly RequestDelegate _next;

        public RequestTimingMiddleware(RequestDelegate next)
        {
            _next = next;
        }
    }
```

The request delegate here is the same **next** we used in our inline middleware. It represents the *next* middleware in the pipeline. We store it in a field because we will need to call it from the ``InvokeAsync`` method.

Now add the ``InvokeAsync`` method.

```bash
    public async Task InvokeAsync(HttpContext context)
    {

    }
```

This is the method that ASP.NET Core will call for **every request** that reaches this middleware.

It is the equivalent of the lambda we passed to the use method. The ``HTTPContext`` parameter is the same context we had in our inline lambda.

Move our timing logic here:

```bash
public async Task InvokeAsync(HttpContext context)
{
    var stopwatch = Stopwatch.StartNew();
    context.Response.OnStarting(() =>
    {
        stopwatch.Stop();
        context.Response.Headers["X-Response-Time-Ms"] = stopwatch.Elapsed.ToString();
        return Task.CompletedTask;
    }
    );

    await _next(context);
}
```

This is exactly the same logic as in the inline version.

**Note:** the **next** delegate is a private field in this class, not the method parameter.

In ``Program.cs`` replace your inline middleware with the class-based version.

```bash
    // Configure the HTTP request pipeline.
    app.UseHttpsRedirection();
    app.UseMiddleware<RequestTimingMiddleware>();
```

``UseMiddleware`` tells ASP.NET Core to create an instance of this class and add it to the pipeline.

We don't need to register ``RequestTimingMiddleware`` in the DI container ourselves. ``UseMiddleware`` handles the instantiation.

Test the application to see if it is working.

The header is still there, just like before nut now the code is clean, reusable and lives in its own file instead of cluttering the ``Program`` class.

## Global exception handling

We need set up global exception handling for our API.

Right now, if something unexpected goes wrong inside one of our handlers, a null reference, a database connection failure, a bug we didn't anticipate, the client gets a response that isn't helpful.

Explicitly throw an exception in one of our handlers, and then run the app without debugging.

```bash
    public async Task<ActionResult<ReadAuthorDto>> GetById(int id)
    {

        throw new Exception("Something went wrong!");
        var author = await dbContext.Authors.FindAsync(id);
        ...
```

In development, we get a detailed error page with the stack trace. In production, the client would get a blank **500** response with no useful information. Neither of this is acceptable for a professional API.

ASP.NET Core gives us a built-in way to handle this.

It comes in two parts. Registering the service and adding the middleware.

In ``Program.cs``:

```bash
    ...
    builder.Services.AddScoped<IValidator<UpdateCategoryDto>, UpdateCategoryDtoValidator>();

    builder.Services.AddProblemDetails();

    builder.Services.AddRouting(options =>
        ...
```

First, we register the ``ProblemDetails`` service.

This registers ``IProblemDetails`` service, which knows how to produce responses in the standard ``ProblemDetails`` format. We need this so that our exception handler can use it.

Now let's add the ``UseExceptionHandler`` middleware to the pipeline.

```bash
    // Configure the HTTP request pipeline.
    app.UseExceptionHandler();

    app.UseHttpsRedirection();
```

This needs to go at the **very beginning**, before all other middleware. If an exception is thrown anywhere in the pipeline, this middleware catches it.

With just these two lines, ``AddProblemDetails`` and ``UseExceptionHandler``, our API already behaves better.

Send the request again.

Now the client gets a proper ``ProblemDetails`` response with a **500** status code. This is the default behavior.

```bash
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.6.1",
  "title": "An error occurred while processing your request.",
  "status": 500,
  "traceId": "00-64667eddd0ef68413ced4edd21afceaa-2371b348928b6e58-00"
}
```

When ``AddProblemDetails`` is registered and no custom handler is provided, ``UseExceptionHandler`` 
automatically produces a **generic** ``ProblemDetails`` response.

This is already a big improvement, but we have no control over what gets logged, what the response contains, or how different types of exceptions are handled.

For that, we need to write our own exception handler.

## Custom global exception handler

Let's now define a custom global exception handler. ASP.NET Core provides an interface called ``IExceptionHandler``. Let's create a class that implements it.

It will be a middleware component, so we will put it in the middleware folder. This interface has only one method we need to implement. Try ``HandleAsync``.

### GlobalExceptionHandler

```bash
    public ValueTask<bool> TryHandleAsync(HttpContext httpContext,
                    Exception exception,
                    CancellationToken cancellationToken)
    {
        throw new NotImplementedException();
    }
```

It receives three parameters.

The ``HTTPContext``, the ``Exception`` that was thrown, and a ``CancellationToken``.

This token is an object that signals when a request has been canceled.

For example, when the client closes the connection before the server finishes processing.

We'll work with cancellation tokens more later in the course.

So for now, we just pass it along where the framework expects it.

``TryHandleAsync`` returns true if it handled the exception or false if it didn't, and the framework should try the next handler.

We'll also need a logger so we can log every unhandled exception on the server side.

The client should get a clean error response, but we need the details in our logs for debugging.

```bash
    private readonly ILogger<GlobalExceptionHandler> _logger;

    public GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    {
        _logger = logger;
    }
```

We log the exception. The message is pretty generic, but that is intentional for two reasons.

First, the exception itself carries more specific details.  Second, this middleware is the global exception handler, which is the last line of defense against exceptions. It catches anything that was not handled elsewhere.

```bash
public async ValueTask<bool> TryHandleAsync(HttpContext httpContext,
                Exception exception,
                CancellationToken cancellationToken)
{
    _logger.LogError(exception, "An unhandled exception has occurred.");
    httpContext.Response.StatusCode = StatusCodes.Status500InternalServerError;

    await httpContext.Response.WriteAsJsonAsync(new ProblemDetails
    {
        Status = StatusCodes.Status500InternalServerError,
        Title = "Internal server error occurred.",
        Detail = "An unexpected error occurred. Please try again later."
    }, cancellationToken);

    return true;
} 
```

So handling this exception in a generic way is exactly what we expect here.

Now, let's register this middleware in ``Program.cs``.

```bash
    ...
    builder.Services.AddProblemDetails();
    builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
    ...
```

``AddExceptionHandler`` registers our class in the DI container. The ``UseExceptionHandler`` middleware we already added will automatically find it and use it.

Let's test it.

```bash
{
  "title": "Internal server error occurred.",
  "status": 500,
  "detail": "An unexpected error occurred. Please try again later."
}
```

Now we have a clean problem details response going to the client.

Let's also look into the console.

![Detailed console execption message](assets/images/detailed-exception-message.jpg "Detailed console execption message")

This is where all logs are currently written. And here we can see the exception details. In Scalar, the client sees a safe informative error. And in the console, we, the developers, see everything we need for debugging.

It is also possible to register multiple exception handlers. They are called in the order they are registered. And the first one that returns true wins.

This means we could have a handler for a specific exception type. For example, a database timeout. And after it, a general fallback handler for everything else.

One important thing to keep in mind. This mechanism is for **unexpected exceptions**. Things that went wrong in a way we didn't anticipate. When a Category with a given ID doesn't exist, that's not an exception. That's a normal, accepted outcome. And we handle it in the way we always have.

The global exception handler is a safety net for everything else.
