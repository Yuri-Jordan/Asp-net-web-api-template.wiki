 Finally, here's an example of a fully functional CRUD (Create, Read, Update, Delete) API for managing books in ASP.NET Core:

# Code
### BooksController.cs
``` csharp
[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    private readonly IBookRepository _bookRepository;

    public BooksController(IBookRepository bookRepository)
    {
        _bookRepository = bookRepository;
    }

    [HttpGet]
    public IActionResult GetAll()
    {
        var books = _bookRepository.GetAll();
        return Ok(books);
    }

    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        var book = _bookRepository.GetById(id);
        if (book == null)
        {
            return NotFound();
        }
        return Ok(book);
    }

    [HttpPost]
    public IActionResult Create(Book book)
    {
        _bookRepository.Add(book);
        return CreatedAtAction(nameof(GetById), new { id = book.Id }, book);
    }

    [HttpPut("{id}")]
    public IActionResult Update(int id, Book book)
    {
        var existingBook = _bookRepository.GetById(id);
        if (existingBook == null)
        {
            return NotFound();
        }
        book.Id = id;
        _bookRepository.Update(book);
        return NoContent();
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var existingBook = _bookRepository.GetById(id);
        if (existingBook == null)
        {
            return NotFound();
        }
        _bookRepository.Delete(id);
        return NoContent();
    }
}

```

It's all folks!

This tutorial told you how to create a basic API structure in ASP .NET Core. To enchance you knowledge you could learn by "Standing on the shoulders of giants" like: [CodeMaze](https://code-maze.com/net-core-series/) and [Asp .Net Web Api Documentation](https://learn.microsoft.com/en-us/aspnet/web-api/). 

### Thank you!