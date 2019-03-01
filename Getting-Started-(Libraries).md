These quick start samples are only relevant if you are using Prisma/DB libraries instead of the Prisma/DB proxy.

### Non-Query Execution 
```csharp
PrismaSqlConnection conn = new PrismaSqlConnection(connectionString);
PrismaSqlCommand command = new PrismaSqlCommand("INSERT INTO table1 (col1, col2, col3) VALUES (1, 2, 'abc')", conn);
conn.Open();
int res = command.ExecuteNonQuery();
Console.WriteLine(res);
conn.Close();
conn.Dispose();
```

### Query Result Execution with `using`
```csharp
using (var conn = new PrismaSqlConnection(connectionString))
{
    conn.Open();

    using (var command = new PrismaSqlCommand("SELECT col1, col2, col3 FROM table1", conn))
    {
        var resultTable = command.ExecuteReader();

        Console.WriteLine($"{resultTable.Columns[0].ColumnName}, " +
                            $"{resultTable.Columns[0].ColumnName}, " +
                            $"{resultTable.Columns[0].ColumnName}");

        foreach (var row in resultTable.Rows)
        {
            Console.WriteLine($"{row[0]}, {row[1]}, {row[2]}");
        }
    }
}
```