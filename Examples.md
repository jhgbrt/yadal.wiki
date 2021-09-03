### Instantiating a db connection from configuration (.Net Framework only)

    using (var db = new Db.FromConfig())
    {
    }

### Running an inline parametrized SQL statement

     using (var db = new Db(connectionString, SqlClientFactory.Instance))
     {
         var query = db.Sql("INSERT INTO Products (Name) VALUES (@Name)")
                       .WithParameters(new {Name = "Nikon D60"});
         var result = query.AsNonQuery();
     }

### Querying a collection and projecting into an anonymous object

     using (var db = new Db(connectionString, SqlLiteFactory.Instance)) // uses SQLite
     {
         var query = db.Sql("SELECT Id, Name FROM Products WHERE Name LIKE @SearchString")
                       .WithParameters(new {SearchString = "Nikon%"});
         var list = query.AsEnumerable().Select(row => new {row.Id, row.Name}).ToList();
     }

# Running a stored procedure

Running a stored procedure is very similar to running an inline sql statement. One simply replaces the `.Sql()` call with `.StoredProcedure()`.

     using (var db = new Db(connectionString, SqlClientFactory.Instance)) // uses SQLite
     {
         var query = db.StoredProcedure("MyStoredProcedure")
                       .WithParameters(new {SearchString = "Nikon%"});
         var list = query.AsEnumerable().Select(row => new {row.Id, row.Name}).ToList();
     }

# .Net Core

In .Net Core, instantiating a Db instance is typically done in a totally different way, mainly because there is no more machine-wide DbProviderFactory registration system. You could manually register your db provider factory, but the more idiomatic way would be to 
instantiate the IDb interface through the DI system. See the samples for an example on how this can be done for the .Net Core Generic Host.