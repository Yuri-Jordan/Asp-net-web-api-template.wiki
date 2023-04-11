After establishing a connection to the database and creating one, it's time to create a repository that will provide us with the CRUD methods. As a result, all the basic CRUD operations will be available an we can manage our data. Futhermore, creating a repository logic will increase ou code quality because with that, we separate the responsabilities in the application.

Let's create a repository class to manage our data:

# Code
### IBookRepository.cs
``` csharp
public interface IBookRepository
{
    IEnumerable<Book> GetAll();
    Book GetById(Guid id);
    void Add(Book item);
    void Update(Book item);
    void Delete(Guid id);
}
```

### BookRepository.cs
``` csharp
public class BookRepository : IBookRepository
{
    private readonly RepositoryContext _context;

    public BookRepository(RepositoryContext context)
    {
        _context = context;
    }

    public IEnumerable<Book> GetAll()
    {
        return _context.Books;
    }

    public Book GetById(Guid id)
    {
        return _context.Books.FirstOrDefault(x => x.Id == id);
    }

    public void Add(Book item)
    {
        _context.Books.Add(item);
        Save();
    }

    public void Update(Book item)
    {
        var existingItem = _context.Books.FirstOrDefault(x => x.Id == item.Id);
        if (existingItem != null)
        {
            existingItem.Title = item.Title;
            existingItem.Author = item.Author;
            existingItem.Year = item.Year;
        }
        Save();
    }

    public void Delete(Guid id)
    {
        var itemToRemove = _context.Books.FirstOrDefault(x => x.Id == id);
        if (itemToRemove != null)
        {
            _context.Books.Remove(itemToRemove);
        }
        Save();
    }

    private void Save()
    {
        _context.SaveChanges();
    }
}
```

### Program.cs
``` csharp
    builder.Services.AddControllers();

    // Register the BookRepository implementation of IBookRepository
    builder.Services.AddScoped<IBookRepository, BookRepository>();
```