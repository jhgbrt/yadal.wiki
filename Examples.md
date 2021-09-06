You can copy most examples verbatim in a .net 6 Console app (Program.cs). 

Install packages 

* Microsof.Data.Sqlite
* Net.Code.ADONet 
* System.Linq.Async (for some of the async examples)

## Basic usage

```
using Microsoft.Data.Sqlite;
using Net.Code.ADONet;
using Net.Code.ADONet.Extensions.Mapping;

using Newtonsoft.Json;

using System;
using System.Linq;

// instanatiate database connection for SqLite
using var db = new Db("Data Source=:memory:", SqliteFactory.Instance);

// non query, async
await db.Sql("CREATE TABLE Student (Id int, Name nvarchar(100))").AsNonQueryAsync();

// non query, sync
db.Sql("INSERT INTO Student (Id, Name) VALUES (@Id, @Name)")
  .WithParameters(new { Id = 1, Name = "John Doe"})
  .AsNonQuery();

// select, enumerate async
await foreach (var student in db.Sql("SELECT * FROM Student")
    .AsEnumerableAsync<Student>())
{
    Console.WriteLine($"Id = {student.Id}; Name = {student.Name}");
}

// insert POCO using default mapping conventions
await db.InsertAsync(new[] 
    {
        new Student { Id = 2, Name = "Jane Doe" },
        new Student { Id = 3, Name = "Mark Johnson" },
        new Student { Id = 4, Name = "Frank Kennedy" }
    });

// scalar
var count1 = db.Sql("SELECT COUNT(*) FROM STUDENT").AsScalar<int>();
Console.WriteLine(count1);

// scalar, async
var count2 = await db.Sql("SELECT COUNT(*) FROM STUDENT").AsScalarAsync<int>();
Console.WriteLine(count2);

// select, dynamic, json serialization
var list = await db.Sql("SELECT * FROM Student").AsEnumerableAsync().ToListAsync();
Console.WriteLine(JsonConvert.SerializeObject(list));

// async select with where clause, parametrized query
await foreach (var student in db.Sql("SELECT Id, Name FROM Student WHERE Id >= @MinimumId")
    .WithParameters(new { MinimumId = 2 })
    .AsEnumerableAsync<Student>())
{
    Console.WriteLine($"Id = {student.Id}; Name = {student.Name}");
}

// update
db.Update(new[] { new Student { Id = 2, Name = "Jane Doh" } });

// delete (Id = key, by convention)
await db.DeleteAsync<Student>(new[] { new Student { Id = 1 } });

// async query, using data reader
await foreach (var student in db.Sql("SELECT * FROM Student")
    .AsEnumerableAsync<Student>())
{
    Console.WriteLine($"Id = {student.Id}; Name = {student.Name}");
}

class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

## Running an inline parametrized SQL statement

     using (var db = new Db(connectionString, SqlClientFactory.Instance))
     {
         var query = db.Sql("INSERT INTO Products (Name) VALUES (@Name)")
                       .WithParameters(new {Name = "Nikon D60"});
         var result = query.AsNonQuery();
     }

## Querying a collection and projecting into an anonymous object

```
using (var db = new Db(connectionString, SqlLiteFactory.Instance)) // uses SQLite
{
    var query = db.Sql("SELECT Id, Name FROM Products WHERE Name LIKE @SearchString")
                  .WithParameters(new {SearchString = "Nikon%"});
    var list = query.AsEnumerable().Select(row => new {row.Id, row.Name}).ToList();
}
```

## Async query collection, projecting to a strongly type object

```
using Microsoft.Data.Sqlite;
using Net.Code.ADONet;
using System;

using var db = new Db("Data Source=:memory:", SqliteFactory.Instance);

await db.Sql("CREATE TABLE Student (Id int, Name nvarchar(100))").AsNonQueryAsync();
await db.Sql("INSERT INTO Student (Id, Name) VALUES (@Id, @Name)")
        .WithParameters(new { Id = 1, Name = "John Doe"}).AsNonQueryAsync();

await foreach (var student in db.Sql("SELECT * FROM Student")
    .AsEnumerableAsync<Student>())
{
    Console.WriteLine($"Id = {student.Id}; Name = {student.Name}");
}

class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

## Running a stored procedure

Running a stored procedure is very similar to running an inline sql statement. One simply replaces the `.Sql()` call with `.StoredProcedure()`.

```
using (var db = new Db(connectionString, SqlClientFactory.Instance)) // SQLite does not support stored procedures
{
    var query = db.StoredProcedure("MyStoredProcedure")
                  .WithParameters(new {SearchString = "Nikon%"});
    var list = query.AsEnumerable().Select(row => new {row.Id, row.Name}).ToList();
}
```

## Async query using SqLite, serializing the result to JSON

```
using Microsoft.Data.Sqlite;
using Net.Code.ADONet;
using Newtonsoft.Json;
using System;
using System.Linq;

using var db = new Db("Data Source=:memory:", SqliteFactory.Instance);

await db.Sql("CREATE TABLE Student (Id int, Name nvarchar(100))").AsNonQueryAsync();
await db.Sql("INSERT INTO Student (Id, Name) VALUES (@Id, @Name)")
        .WithParameters(new { Id = 1, Name = "John Doe"}).AsNonQueryAsync();

var list = await db.Sql("SELECT * FROM Student")
    .AsEnumerableAsync()
    .ToListAsync();

Console.WriteLine(JsonConvert.SerializeObject(list));
```

## .Net Core

In .Net Core, instantiating a Db instance is typically done in a totally different way, mainly because there is no more machine-wide DbProviderFactory registration system. You could manually register your db provider factory, but the more idiomatic way would be to 
instantiate the IDb interface through the DI system. See the samples for an example on how this can be done for the .Net Core Generic Host.

## Instantiating a db connection from configuration (.Net Framework only)

```
    using (var db = new Db.FromConfig())
    {
    }
```
