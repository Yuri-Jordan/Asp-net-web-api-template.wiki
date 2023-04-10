Data access in ASP.NET Core API involves storing and retrieving data from a data source, such as a database. There are several approaches to data access in ASP.NET Core API, including Entity Framework Core, ADO.NET, and Dapper.

Entity Framework Core is a popular object-relational mapping (ORM) framework that provides a high-level way to interact with a database. It allows you to define a data model as a set of C# classes (known as entities) that map to database tables, and provides a set of APIs for querying and modifying the data in the database.

Here's an example of using Entity Framework Core to access a database in ASP.NET Core API.

# Dependencies
Run these commands in the project:
* ``dotnet add package Microsoft.EntityFrameworkCore``
* ``dotnet add package Microsoft.EntityFrameworkCore.Sqlite``
* ``dotnet add package Microsoft.EntityFrameworkCore.Sqlite.Design``
* ``dotnet add package Microsoft.EntityFrameworkCore.Tools``
* ``dotnet tool install --global dotnet-ef``

# Code
### Book.cs
``` csharp
public class Book
{
    public Guid Id { get; set; }
    public string Title { get; set; }
    public string Author { get; set; }
    public int Year { get; set; }

    public static Book GetNewBook()
    {
        return new Book()
        {
            Title = "new book",
            Author = "fuleinow",
            Year = 1990
        };
    }
}
```
### BooksContext.cs
``` csharp

using Microsoft.EntityFrameworkCore;

public class BooksContext : DbContext
{
    public DbSet<Book> Books { get; set; }

    public BooksContext(DbContextOptions<BooksContext> options) : base(options)
    {
    }

    protected override void OnModelCreating(ModelBuilder builder)
    {
        builder.Entity<Book>().HasKey(m => m.Id);
        base.OnModelCreating(builder);
    }
}
```

### BooksController.cs
``` csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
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

# Creating the database
If you run your API and try to get the books on Swagger, You'll see many errors in return. It's because we setup our app to use the EntityFramework but didn't create the database schema. Lest's do this:

Run:

* ``dotnet ef migrations add FirstMigration`` - to support migrations to create the initial tables schema based on our models (A Migrations folder will appear on the root directory of your app);

![image](https://user-images.githubusercontent.com/18727384/231003101-e025e7a6-e333-484d-ad5f-f56fd2f4775b.png)

* ``dotnet ef database update`` - to apply our migrations on the database (create the tables and initial data if configured).
In the case of SQLite database the file ``Books.db`` will appear on the root folder of the project.