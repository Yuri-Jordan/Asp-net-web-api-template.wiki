After establishing a connection to the database and creating one, it's time to create a repository that will provide us with the CRUD methods. As a result, all the basic CRUD operations will be available an we can manage our data. Futhermore, creating a repository logic will increase ou code quality because with that, we separate the responsabilities in the application.

Let's create a repository class to manage our data:

# Code
### IBookRepository.cs
``` csharp
public interface IBookRepository
{
    IEnumerable<Book> GetAll();
    Book GetById(int id);
    void Add(Book item);
    void Update(Book item);
    void Delete(int id);
}
```

### BookRepository.cs
``` csharp
public class BookRepository : IBookRepository
{
    private readonly List<Book> _books = new List<Book>();

    public IEnumerable<Book> GetAll()
    {
        return _books;
    }

    public Book GetById(int id)
    {
        return _books.FirstOrDefault(x => x.Id == id);
    }

    public void Add(Book item)
    {
        item.Id = _books.Count + 1;
        _books.Add(item);
    }

    public void Update(Book item)
    {
        var existingItem = _books.FirstOrDefault(x => x.Id == item.Id);
        if (existingItem != null)
        {
            existingItem.Title = item.Title;
            existingItem.Author = item.Author;
            existingItem.Publisher = item.Publisher;
        }
    }

    public void Delete(int id)
    {
        var itemToRemove = _books.FirstOrDefault(x => x.Id == id);
        if (itemToRemove != null)
        {
            _books.Remove(itemToRemove);
        }
    }
}
```

### Program.cs
``` csharp
    builder.Services.AddControllers();

    // Register the BookRepository implementation of IBookRepository
    builder.Services.AddScoped<IBookRepository, BookRepository>();
```