In ASP.NET Core API, models are used to represent the data that is exchanged between the client and the API. A model is a C# class that contains properties that represent the data elements of the model. When a client sends data to the API, the data is deserialized into an instance of the model class, and when the API sends data to the client, the data is serialized from an instance of the model class.

Here's an example of a simple model that represents a book:

### Book.cs
``` csharp
public class Book
{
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

Let's break down this code:

* The Book class is defined with three properties: Title, Author, and Year. Each property represents a data element of the book model.

* The properties use the get and set keywords to define a getter and a setter method for each property. This allows the properties to be read and modified from other parts of the code.

* The GetNewBook() method return a new book. (It's for example purpose)

Now, change the BooksController class to instantiate a new Book intead of the hard coded strings:

``` csharp
    private static readonly List<Book> _books = new List<Book>
    {
        Book.GetNewBook()
    };
```

Let's run the following command and see what happens:
``
dotnet watch run
``
