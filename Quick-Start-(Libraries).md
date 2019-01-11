```csharp
PrismaSqlConnection conn = new PrismaSqlConnection(connectionString);
PrismaSqlCommand command = new PrismaSqlCommand("INSERT INTO table1 (col1, col2, col3) VALUES (1, 2, 'abc')", conn);
conn.Open();
int res = command.ExecuteNonQuery();
Console.WriteLine(res);
conn.Close();
conn.Dispose();
```