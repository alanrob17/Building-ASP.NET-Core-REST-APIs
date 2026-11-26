# Endpoint filters and action filters

## Introduction to endpoint filters and action filters

We will take a close look at the last step in the ``Request Pipeline`` – **Handler Invocation**.

We will see how it differs for minimal APIs and controllers, and how we can extend it with **action filters** and **endpoint filters**.

We will also understand what the **Filter Pipeline** is.

In the previous section, we discussed the Request Pipeline – a series of middleware components executed for every incoming request.

An important thing to understand is that the Request Pipeline works the same way for both **minimal APIs** and **controllers**.

We can register our own custom middleware at different points in that pipeline. However, no matter where we place it, our middleware always runs before the last step – **Handler Invocation**, which is where our handler method is actually called.

![Handler Invocation](assets/images/request-pipeline-with-handler-invocation.jpg "Handler Invocation")

**Handler invocation** is itself composed of multiple sub steps, one of the first being **Model Binding**.

Since Model Binding happens inside this last step, the earlier middleware components **do not have access** to bound DTOs or typed parameters.

They work with the row requests, HTTP context, headers, the URL, the body as a stream. This makes middleware well-suited for broad tasks like authentication or HTTPS redirection, but not for anything that requires access to already bound request data and there are many operations that do need that.

![Action filters](assets/images/handler-invocation steps.jpg "Handler Invocation")

For example, to validate a request before the handler method runs, we need the DTO. This means DTO validation cannot be performed in any of the earlier middleware components.

It can only happen at the ``Handler Invocation`` step because that is where the Model Binding occurs and where we first get access to the DTO.

There is an **important difference** in how this last step looks for controllers versus minimal APIs.

For controllers, it contains an additional sub-pipeline called the filter pipeline. It is composed of multiple steps called filters, each of which can do something with the request or the response.

![Action filters](assets/images/action-filters.jpg "Action filters")

Once these steps run after **Model Binding** has completed, they have access to the bound DTOs, the action arguments, and eventually the result.

This makes the **filter pipeline** the right place for logic that needs that specific context. Something earlier middleware components simply cannot provide.

The filter pipeline is not something we built from scratch. It is already partially set up for us.

The API controller attribute, for example, automatically adds a validation step to the filter pipeline.

This is why Data Annotations validation just works in controllers, without any extra configuration.

The **filter pipeline** is not fixed and we can add our own steps to it by writing **custom filters**.

There are similar types, such as ``authorization filters``, ``exception filters``, and ``resource filters`` but the one we will focus on in this section is the ``action filter``.

An ``action filter`` can run code before the **action method** executes, or after it has finished, with full access to the action's context.

**Note:** the **filter pipeline** is **not available** for minimal APIs.

By default, **handler invocation** for minimal APIs simply performs model binding and then calls the handler method, with no extra steps in between.

``DTO validation`` does not happen automatically for minimal APIs, the way it does for controllers.

Fortunately, minimal APIs have their own dedicated mechanism for adding extra steps around handler invocation. It's called ``endpoint filters``. They work similar to action filters. They allow us to run code before the request is passed to the handler method, or do something with the response after it has been produced.

![Endpoint filters](assets/images/endpoint-filters.jpg "Endpoint filters")

## The need for Endpoint filters

We have a **problem** in our minimal APIs endpoints. Repeated validation code in every handler.

In our ``Categories`` endpoints the ``Create`` and ``Update`` handlers have the same **validation code**.

```bash
    var validationResult = await validator.ValidateAsync(createDto);
    if (!validationResult.IsValid)
    {
        return validationResult.ToProblem();
    }
```

The **logic is identical**, only the **DTO changes**.

Earlier in the course, we saw that minimal APIs don't run validation automatically, regardless of which validation approach we use.

We would like to extract it somewhere. Ideally, run validation automatically before the handler and only let the request run if the data is valid exactly the way that it happens in our controllers.

In the controller, we don't have any validation code at all. We use data annotations on the DTO and when we get invalid data, the controller automatically returns a 400 response with the validation errors, without us writing a single line of validation logic in the action method. The request is rejected before our method even runs.

So why does this happen in controllers, but not in minimal APIs?

The answer is in how the two worlds process requests differently.

When a request reaches a controller, it doesn't go straight to our handler method.

It first passes to an internal pipeline specific to controllers, called the filter pipeline.

![Filter pipeline](assets/images/filter-pipeline.jpg "Filter pipeline")

This is not the same as the **request pipeline** we talked about in the previous section. The request pipeline is made of middleware components and handles every request to the application. The filter pipeline is a smaller, separate pipeline that only runs for controller actions, after the request has already passed through all the middleware.

It sits inside the endpoint execution step of the main pipeline. One of the steps in this internal pipeline is **automatic model validation**.

After the framework binds the request body to a DTO, it checks all the data annotations on that DTO. Things like required, max length, and so on. If any of them fail, the framework automatically returns a 400-problem details response. Our handler method is never called.

Minimal APIs **don't have** this internal pipeline. They have a simpler execution model.

Model binding happens, and then the handler method runs.

As a quick reminder, **model binding** is the step where the framework takes the raw request data, the JSON body, the root parameters, the query string, and converts it into the C# objects our handler expects, like a createCategoryDTO or an int ID. After model binding, in minimal APIs, there is **no automatic validation** step.

The handler method runs immediately. That's why we have to call the validator manually in every handler.

But this doesn't mean we are stuck with the duplication.

Minimal APIs have their own mechanism for running code before the handler. It's called an endpoint filter. It works differently from middleware.

![Minimal API filter endpoints](assets/images/minimal-api--endpoint-filters.jpg "Minimal API filter endpoints")

While middleware operates on the raw HTTP context and runs before routing even decides which endpoint to call, an endpoint filter runs **after model binding**, which means it has access to the already bound arguments. The DTOs, the root parameters, everything.

This makes it the right tool for validation, because to validate a CreateCategoryDto, we first need to have a  ``CreateCategoryDto``. 

We will write an endpoint filter that automatically validates the incoming DTO before the handler runs, just like controllers do it for us automatically.

## Custom endpoint filter

We will write our first endpoint filter, an inline function that validates the incoming DTO before the handler runs.

Minimal APIs don't have a built-in validation step but they have endpoint filters, which let us build it ourselves. An endpoint filter is a piece of code that wraps a specific endpoint or a group of endpoints. It runs after model binding, which means it has access to the already bound arguments like our DTOs and root parameters.

An endpoint filter runs later, when the arguments are already available and it can either pass the request through to the handler, or stop it and return a response directly.

We will build an **inline filter** written directly in the endpoint definition. Let's add it to our ``Create`` endpoint. We do it by chaining ``AddEndpointFilter`` after map post.

```bash
group.MapPost("/", Create)
    .AddEndpointFilter(async, (context, next) =>
    {
        var dto = context.Arguments.OfType<CreateCategoryDto>().FirstOrDefault();
        var validator = context.HttpContext.RequestServices
            .GetRequiredService<IValidator<CreateCategoryDto>>();

        var validationResult = await validator.ValidateAsync(dto);

        if (!validationResult.IsValid)
        {
            return Results.ValidationProblem(validationResult.ToDictionary());
        }

        return await next(context);
    })
    .ProducesProblem(StatusCodes.Status400BadRequest)
    .ProducesProblem(StatusCodes.Status409Conflict);
```

This looks similar to inline middleware. We get two parameters. ``context`` which is an endpoint filter invocation context that gives us access to the handler's arguments and the ``HTTPContext`` and next, which calls the ``next`` filter in the pipeline.

Remove the validator code and the validator parameter in ``Create``.

This all works but there is a problem. This inline filter is hardcoded to ``CreateCategoryDto`` and we need the same for ``UpdateCategoryDto`` so we haven't really solved the duplication.

## Extracting the endpoint filter into a reusable generic class

Let's create a reusable class that works with any DTO type. We will also learn how to implement the ``IEndpointFilter`` interface.

Add the **Filters** folder and create a ``ValidationFilter`` class.

```bash
public class ValidationFilter<T> : IEndpointFilter where T : class
{
    private readonly IServiceProvider _serviceProvider;
    public ValidationFilter(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }

    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var dto = context.Arguments.OfType<T>().FirstOrDefault();
        var validator = context.HttpContext.RequestServices.GetRequiredService<IValidator<T>>();

        var validationResult = await validator.ValidateAsync(dto!);

        if (!validationResult.IsValid)
        {
            return Results.ValidationProblem(validationResult.ToDictionary());
        }

        return await next(context);
    }
}
```

It should implement the ``IEndpointFilter`` interface, which is an ASP.NET Core type representing ``IEndpointFilters``.

Add the class constraint because all our DTOs are **class types**. This prevents the filter from being used with value types like, for example, integers, which would never make sense here.

The ``IEndpointFilter`` interface requires one method, ``InvokeAsync`` it takes the same parameters as the Inline version, an ``EndpointFilterInvocation`` context and an ``EndpointFilterDelegate``, and returns a value task of **object**.

The return type might look unusual. The reason it returns object and not a specific type is that an **EndpointFilter** needs to be able to return anything. It might return the result of the handler, which could be any type, or it might return its own result, like a validation problem response. Using object gives us that flexibility.

In the ``Categories`` endpoint replace the Inline filter with our class-based version.

```bash
group.MapPost("/", Create)
    .AddEndpointFilter<ValidationFilter<CreateCategoryDto>>()
    .ProducesProblem(StatusCodes.Status400BadRequest)
    .ProducesProblem(StatusCodes.Status409Conflict);
```

Do the same for ``Update``.

Remove the manual validation from the update handler and remove the parameter, which is no longer needed. 

Test both endpoints to make sure everything still works.

## Custom action filter

Let's now learn how to implement a custom action filter.

For example, imagine we need to log information about each action call, what action was invoked, what arguments it received, and what status code it returned.

Controllers have their own equivalent of endpoint filters. Action filters. The idea is the same.

Run code before the action method executes, and optionally, run code after it finishes.

In controllers, action filters are part of the filter pipeline, which is not supported at all for minimal APIs.

Unlike endpoint filters, action filters don't have an inline option we always write them as a class. We will put it in our ``Filters`` folder, next to the validation filter we already have.

An action filter implements the ``IActionFilter`` interface.

This interface has two methods.

``OnActionExecuting``, which runs before the action, and ``OnActionExecuted``, which runs after.

```bash
    public class LogActionFilter : IActionFilter
    {
        public void OnActionExecuting(ActionExecutingContext context)
        {
            throw new NotImplementedException();
        }

        public void OnActionExecuted(ActionExecutedContext context)
        {
            throw new NotImplementedException();
        }
    }
```

The framework calls ``OnActionExecuting`` before the action and then executes the action. After this it calls ``OnActionExecuted``.

Let's add a ``LoggerActionFilter`` constructor.

```bash
    private readonly ILogger<LogActionFilter> _logger;

    public LogActionFilter(ILogger<LogActionFilter> logger)
    {
        _logger = logger;
    }
```

Now, let's implement ``OnActionExecuting``.

```bash
public void OnActionExecuting(ActionExecutingContext context)
{
    var actionName = context.ActionDescriptor.DisplayName;
    
    _logger.LogInformation("Executing action: {actionName}", actionName);

    foreach (var argument in context.ActionArguments)
    {
        _logger.LogInformation("Argument: {key} = {value}", argument.Key, argument.Value);
    }
}
```

**Note:** we are **not** using string interpolation here. We are passing the message template and the arguments separately. The reason is that with interpolation, the string is always built before being passed 
to the logger, even if that log level is disabled, which means unnecessary work. With the template approach, the logger receives the raw template and the values separately and only builds the final string if it actually needs to.

Now let's implement ``OnActionExecuted``.

The ``OnActionExecuted`` context gives us access to the response after the action has run.

I want to log the action name and the status code.

```bash
public void OnActionExecuted(ActionExecutedContext context)
{
    var actionName = context.ActionDescriptor.DisplayName;
    var statusCode = context.HttpContext.Response.StatusCode;

    _logger.LogInformation("Executed action: {ActionName} with status code: {StatusCode}", 
        actionName, statusCode);
}
```

Register the filter in ``Program.cs`` as a service.

```bash
    ...
    builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
    builder.Services.AddScoped<LogActionFilter>();
    ...
```

Now let's apply the filter to our controller using the ``ServiceFilter`` attribute.

```bash
[ServiceFilter(typeof(LogActionFilter))]
[ApiController]
[Route("api/[controller]")]
public class AuthorsController(LibraryDbContext dbContext, AuthorMapper mapper) : ControllerBase
```

By placing it on the ``Controller`` class, the filter will run for every action in this controller.

We could also place it on specific action methods if we only wanted it on some of them.

Let's test it.

Update an existing ``Author`` and then take a look at the Console.

```bash
info: LibraryManagement.Api.Filters.LogActionFilter[0]
      Executing action: LibraryManagement.Api.Controllers.AuthorsController.Update (LibraryManagement.Api)
info: LibraryManagement.Api.Filters.LogActionFilter[0]
      Argument: id = 5
info: LibraryManagement.Api.Filters.LogActionFilter[0]
      Argument: updateDto = UpdateAuthorDto { FirstName = George, LastName = Orwell, YearOfBirth = 1903 }
info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (1ms) [Parameters=[@p='?' (DbType = Int32)], CommandType='Text', CommandTimeout='30']
      SELECT a."Id", a."FirstName", a."LastName", a."YearOfBirth"
      FROM "Authors" AS a
      WHERE a."Id" = @p
      LIMIT 1
info: LibraryManagement.Api.Filters.LogActionFilter[0]
      Executed action: LibraryManagement.Api.Controllers.AuthorsController.Update (LibraryManagement.Api) with status code: 200
```

It is logging the information we asked for.

Let's summarize the tools available to us for plugging into the request processing in ASP.NET Core.

Middleware runs globally for every request at the HTTP context level.

Endpoint filters and action filters run for specific endpoints or actions after model binding with access to the bound arguments.

Endpoint filters are specific for minimal APIs, and action filters for controllers.
