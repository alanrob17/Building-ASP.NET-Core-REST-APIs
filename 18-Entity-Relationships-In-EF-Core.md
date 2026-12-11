# Entity Relationships in EF Core

We are now going to add another level into our database, ``Book``. This will introduce relationships into our database.

## Relationships in relational databases

We are nwo going to see how various entities can relate to each other in our systems and databases. We will also learn what **one-to-many** and **many-to-many** relationships are.

We currently have the ``Category`` and ``Author`` entities in our project. They are completely standalone.

### Books and Categories

Next we want to add a ``Book`` entity to our system. It will have a couple of basic properties.

The ``Id`` property will be the primary key of this table and each ``Book`` will belong to a **single** ``Category``.

On a database level, this means that the ``Book's`` table will have an additional column called ``CategoryId``.

This column will hold the **foreign key**, pointing to a record in the ``Category's`` table.

So for example, if we have a ``Category`` named ``Biography`` with an id of 6, we simply set the value of this column to 3 for any book that is a Biography.

This creates a **one-to-many** relationship, because **one** category can cover **many** books in our system, and one book only has one category.

If we want to get all books belonging to a certain category, we simply query the book's table and filter by ``CategoryId``.

### Books and Authors

Next, we want to design the relationship between **books** and D:\Docker\LibraryManagementApi.

A book can have multiple authors, and one author can write multiple books. We call this kind of relationship **many-to-many**.

Since one book can have many authors, we cannot reflect this relationship the same way we

did for categories, by adding an ``AuthorId`` column to the book's table, as this would only allow adding a single author to the book.

In relational databases, we solve this by introducing a so-called **join table**. This is an additional table with two columns, ``BookId`` and ``AuthorId``. Each row in this table represents one **book-to-author** association.

This way, we can have multiple rows with the same book and different authors, for the case where a book has many authors and also, we can have multiple rows with the same author and different books, to reflect that one author may have written many books.

![Database relationships](assets/images/relationships.jpg "Database relationships")

By the way, such relationships is where the name **relational databases** comes from.

They are built around the idea of defining and querying various kinds of relationships between tables.

## One-to-Many relationships in Entity Framework Core

Let's now learn how to build **one-to-many** relationships between entities in C# code and how they are reflected in the database by Entity Framework Core.

We will also understand what foreign key properties and reference navigation properties are. We will also discuss naming conventions in Entity Framework Core.

Add a ``Book`` entity with some basic properties.

```bash
    public class Book
    {
        public int Id { get; set; }
        public required string Title { get; set; }
        public int AvailableCopies { get; set; }
        public required int TotalCopies  { get; set; }
        public required int CategoryId { get; set; }
        public Category Category { get; set; }
    }
```

Note that ``AvailableCopies`` is not marked as required. This is because when a new book is created via the post endpoint, the DTO with the number of total copies will be received. The entity will be created by the mapper based on that DTO and then we will set ``AvailableCopies`` to ``TotalCopies`` in the handler method.

But since that assignment happens after the mapper constructs the object, the compiler cannot verify it at construction time. Marking it as required would force us to set it inside the object initializer, which is not where we want that logic to live.

Now, we want to say that each ``Book`` belongs to a single ``Category``.

Entity Framework Core is smart enough to understand what needs to be done behind the scenes. It knows that a ``CategoryId`` column must be added to the book's table, and that it will be a *foreign key* pointing to the category's table.

Note that we have:

```bash
    public Category Category { get; set; }
```

This type of property pointing to another entity is called **reference navigation property**.

We can also add this **foreign key** explicitly to our C# entity:

```bash
    public required int CategoryId { get; set; }
```

Such property is called a **foreign key property**.

We should add it, and there are two practical reasons for that. 

First, when creating or updating a Book through our API, we will be working with ``CategoryId`` directly. For example, receiving it in a request body. Without this property, we would have to load the entire ``Category`` object just to set their relationship, which is unnecessary.

Second, this property may appear in our DTOs and mapping code, but having it explicitly on the entity makes that mapping straightforward.

Entity Framework Core is built around naming conventions. For example, it recognizes primary keys by the name ``Id`` or ``ClassName+Id``.

It names tables after the ``DbSet`` properties in our ``DbContext``, and it recognizes foreign keys by the pattern ``NavigationPropertyName+Id``. As long as we follow these conventions, Entity Framework Core figures out their relationships on its own, with no extra configuration needed.

The moment we deviate from them, we have to compensate with manual setup.

Now, we have a compiler warning on the ``Category`` property.

![Category warning](assets/images/category-warning.jpg "Category warning")

It is telling us that this may be **null**, yet we have not declared it as **nullable** and this is actually worth addressing.

Even though ``CategoryId`` is required, the ``Category`` object itself may or may not be loaded, depending on how we query the data. We will cover this in detail later in this section but for now, let me mark it as **nullable** to reflect that reality.

```bash
    public class Book
    {
        public int Id { get; set; }
        public required string Title { get; set; }
        public int AvailableCopies { get; set; }
        public required int TotalCopies  { get; set; }
        public required int CategoryId { get; set; }
        public Category? Category { get; set; }
    }
```

Let's open the ``Category`` class. We said that the relationship between categories and books is ``one-to-many``. One category covers many books.

So technically, we could add a collection of books to the Category entity like this:

```bash
public class Category
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public ICollection<Book> Books { get; set; }
}
```

This would work, but whether we should add it is worth thinking about.

Entity Framework Core **does not** require navigation properties on both sides of a relationship. We add them only when we actually intend to use them in our code. Since we have no plans to load books through a category, there is no reason for this property to exist at all.

In our system, there will be few categories, but each of them could have a large number of books.

You could end up loading thousands of books along with it.

If someone really needs all books belonging to a category, they should fetch them explicitly and that is exactly the kind of clarity we want in our code.

So remove this property.

## Many-to-Many relationships in Entity Framework Core

We want each ``Book`` to have a collection of ``Authors``, where a collection with just one ``Author`` is perfectly fine and we want each ``Author`` to be able to have many ``Books``.

Let's start with the Book class.

```bash
    public ICollection<Author>? Authors { get; set; } = [];
```

We use a collection of ``Authors`` rather than a concrete type like ``List``, which keeps things flexible. We also initialised it to an empty collection. The reason for that is practical. Without this initialisation, the property would be **null** until Entity Framework Core loads it, which could cause a ``nullReferenceException`` any time we try to iterate over it.

With an empty collection as the default, we get safer behavior out of the box.

We will add a collection of ``Books`` to the ``Author`` class.

```bash
    public ICollection<Book> Books { get; set; } = [];
```

Remember, ``BookAuthor`` is a many-to-many relationship.

A ``Book`` can have many ``Authors``, and each ``Author`` may have written many ``Books``.

There is one more thing we should do add the collection of ``Books`` to our ``dbContext``. 

```bash
    public DbSet<Book> Books => Set<Book>();
```

Compile to make sure everything is working properly and now we can create and run a new migration.

```bash
    dotnet ef migrations add AddBook
```

Then.

```bash
    dotnet ef database update
```

Let's take a look at the database. First the ``Books`` table. It has all the fields we defined, including ``CategoryId`` of course, the ``AuthorId`` is not here, because in a **many-to-many** relationship we need a join table to store the associations. There is a new table called ``AuthorBook``. Its columns are named ``AuthorsId`` and ``BooksId``.

Those names look a little unusual because of the plural form, but EF Core derives them from the navigation property names and ours are ``Authors`` and ``Books``. This is not a problem in practice as this is a low-level table that we should never touch manually. It is entirely EF's core's concern, so the column names do not really matter.

You could change them but that add complexity so we will leave them.

## Adding BooksController

Let's now start defining a controller for the Book's resource.

The first question we need to answer when adding endpoints for books is whether we should go with Minimal APIs or Controllers.  ``Book``, with its relationship to other entities, is going to be a bit more complex so we will go with a controller.

We could use an AI tool to build all the new files. The controller, the DTOs and the mapper. We will do it manually so we can see exactly what is happening step by step.

Copy the entire ``Author's`` controller. Manually fix all Author references to Book. Do this as case sensitive.

Once you have done this you will see a number of compilation errors. This shows us the code we need to address.

First, we need to add the new DTOs.

Add a ``Books`` subfolder inside our DTOs folder.

Create ``ReadBookDto``.

```bash
    public class ReadBookDto
    {
        public required int Id { get; init; }
        public required string Title { get; init; }
        public required int AvailableCopies { get; init; }
        public required int TotalCopies { get; init; }
    }
```

Create ``CreateBookDto``.

The ``CreateBookDto`` should not include the ``Id`` or ``AvailableCopies``.

```bash
    public class CreateBookDto
    {
        [Required]
        [MaxLength(200)]
        public required string Title { get; init; }

        [Required]
        [Range(0, int.MaxValue)]  // may have no copies available
        public required int TotalCopies { get; init; }
    }
```

When adding a new ``Book`` to the system, available copies should initially be set to ``TotalCopies``.

Next, create ``UpdateBookDto``.

```bash
    public class UpdateBookDto
    {
        [Required]
        [MaxLength(200)]
        public required string Title { get; init; }

        [Required]
        [Range(0, int.MaxValue)]  // may have no copies available
        public required int TotalCopies { get; init; }
    }
```

**Note:** that ``UpdateBookDto`` also intentionally skips ``AvailableCopies``.

## Adding BookMapper
