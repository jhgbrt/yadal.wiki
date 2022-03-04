In a nutshell, this library is
- a light-weight Fluent API for ADO.Net
- small enough
- designed to help you get rid of the DBNull.Value mess, as well as the overall ADO.Net cruft
- NOT an ORM

To use it, you can use nuget (install-package Net.Code.AdoNet), or just drop the Db.cs ([.Net Standard version](https://github.com/jhgbrt/yadal/blob/master/Net.Code.ADONet.SingleFile/netstandard/Db.cs) or [.Net Framework version](https://raw.githubusercontent.com/jhgbrt/yadal/master/Net.Code.ADONet.SingleFile/netfx/Db.cs)) file in your project. 

This tool aims to be a simple, light-weight helper library for making ADO.Net a little bit easier to work with in the most common scenarios, without attempting to completely abstracting away the underlying technology. Although YaDal embraces similar ideas as Massive (the light-weight ORM by @robconery), it is a little bit different in it's goals: it does not try to be an ORM at all. All you can do with it is execute some inline SQL statements against a database.

So please don't use this as the full-fledged ORM; use NHibernate or Entity Framework or <insert your favorite framework here> for that. YaDal is aimed for those situations where you simply want to quickly throw some SQL or DDL at the database through ADO.Net.

# Classic ADO.Net 

A simple example says it all - I hope.
 
In classic ADO.Net, we typically all write code like this:

      using (var connection = SqlClientFactory.Instance.CreateConnection())
      using (connection) 
      {
          connection.ConnectionString = "[connectionstring goes here]";
          connection.Open();
          using var cmd = connection.CreateCommand();
          cmd.CommandType = CommandType.StoredProcedure;
          IDbParameter p;
          p = new SqlParameter("myParameter1", myValue1);
          cmd.Parameters.Add(p);
          p = new SqlParameter("myParameter2", myValue2);
          cmd.Parameters.Add(p);
          // add more parameters as needed
          object dbReturnValue = cmd.ExecuteScalar();
          int? result = DBNull.Value == dbReturnValue ? (int?)null : (int) dbReturnValue;
      }

# YaDal

With YaDal, the same code looks like this:

      using (var db = new Db("[connectionstring goes here]", SqlClientFactory.Instance)) 
      {
         var sproc = db.StoredProcedure("MySproc")
           .WithParameter("myParameter1", myValue1)
           .WithParameter("myParameter2", myValue2);
         int? result = sproc.AsScalar<int?>();
      }

That's all there is to it really. There's some stuff to aid in mapping to objects, and doing some type conversions, but the API should be pretty self explanatory.

