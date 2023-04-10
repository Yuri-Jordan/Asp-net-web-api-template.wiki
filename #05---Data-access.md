Data access in ASP.NET Core API involves storing and retrieving data from a data source, such as a database. There are several approaches to data access in ASP.NET Core API, including Entity Framework Core, ADO.NET, and Dapper.

Entity Framework Core is a popular object-relational mapping (ORM) framework that provides a high-level way to interact with a database. It allows you to define a data model as a set of C# classes (known as entities) that map to database tables, and provides a set of APIs for querying and modifying the data in the database.

Here's an example of using Entity Framework Core to access a database in ASP.NET Core API:

```
using Microsoft.EntityFrameworkCore;

public class Book
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Author { get; set; }
    public int Year { get; set; }
}

public class BooksContext : DbContext
{
    public DbSet<Book> Books { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlServer(@"Server=localhost,1433;Initial Catalog=rentCarsApi;User ID=sa;Password=root@123; TrustServerCertificate=True");
    }
}

public class BooksController : ControllerBase
{
    private readonly BooksContext _context;

    public BooksController(BooksContext context)
    {
        _context = context;
    }

    [HttpGet]
    public IActionResult GetBooks()
    {
        var books = _context.Books.ToList();
        return Ok(books);
    }
}
```

Let's break down this code:

* The Book class is defined with four properties: Id, Title, Author, and Year. This class represents a book entity in the database.

* The BooksContext class is derived from the DbContext class, which is provided by Entity Framework Core. This class represents a database context that can be used to query and modify the data in the database.

* The BooksContext class defines a DbSet<Book> property that represents the set of books in the database.

* The BooksContext class overrides the OnConfiguring method to configure the database connection string. In this example, the database is a local SQL Server Express database called "Books".

* The BooksController class is defined with a constructor that takes a BooksContext parameter. This constructor is used by ASP.NET Core's dependency injection system to provide an instance of the BooksContext class to the controller.

* The GetBooks method is an action method that retrieves all the books from the database using the Books property of the BooksContext class. It returns an OkObjectResult containing the list of books.

To use Entity Framework Core in your ASP.NET Core API project, you'll need to add the appropriate NuGet packages, create a DbContext subclass to represent your database, define your entity classes, and configure your database connection string. Once you've done this, you can use LINQ queries and other Entity Framework Core APIs to interact with your database in your controllers.