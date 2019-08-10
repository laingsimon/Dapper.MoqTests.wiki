Setup of any Dapper method, listed below.
Verification of any Dapper method, listed below.
No need to setup a Dapper call (no data will be returned from the call, but it will be executed)
All the power, and familiar syntax of Moq.

### Methods
- `Execute` & `ExecuteAsync`
- `Query<T>` & `QueryAsync<T>`
- `QuerySingle<T>` & `QuerySingleAsync<T>`
- `QuerySingleOrDefault<T>` & `QuerySingleOrDefaultAsync<T>`
- `QueryFirst<T>` & `QueryFirstAsync<T>`
- `QueryFirstOrDefault<T>` & `QueryFirstOrDefaultAsync<T>`

### Properties
- SQL (case insensitive, ignores empty lines & leading/trailing white-space)
- Parameters
- Transaction

### Known issues
- Running the same SQL (and parameters) but for different return types can cause a conflict.

E.g. 
```
conn.Query<Car>("select * from vehicles where id = @id", new { id = 1});
conn.Query<Truck>("select * from vehicles where id = @id", new { id = 1});
```

Set `Dapper.MoqTests.Settings.ResetDapperCachePerCommand` to `true` to solve this. Note this is not thread safe, there is no other known solution to this circumstance.