In ASP.NET Core API, controllers are used to define the endpoints that clients can use to interact with the API. A controller is a C# class that inherits from the ControllerBase class, and it typically contains a set of action methods that handle incoming HTTP requests.

Here's an example of a simple controller that returns a list of books:

``` csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    private static readonly List<string> _books = new List<string>
    {
        "The Missing Readme",
        "1948",
        "The Age of Spiritual Machines"
    };

    [HttpGet]
    public IActionResult GetBooks()
    {
        return Ok(_books);
    }
}
```

Let's break down this code:

* The BooksController class is defined with the [ApiController] and [Route] attributes. The [ApiController] attribute indicates that this class is an API controller, and the [Route] attribute specifies the base URL for all the routes in this controller.

* The GetBooks method is an action method that handles HTTP GET requests to the api/books endpoint. It returns an IActionResult object, which is a generic interface that can represent any type of HTTP response. In this case, it returns an OkObjectResult, which is a type of IActionResult that indicates the request was successful and returns the list of books.

* The private static readonly List<string> _books field is a static list of books that is used by the GetBooks method to return the list of books.

Now you new controller is visible by ``{{localhost}}/api/books`` url.

(Good practice!) Controllers should only be responsible for handling requests, model validation, and returning responses to the frontend or some HTTP client. Keeping business logic away from controllers is a good way to keep them lightweight, and our code more readable and maintainable.