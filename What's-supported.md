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
- CommandType
- CommandTimeout

### Known issues
#### 1.1 Running the same SQL (and parameters) but for different return types can cause a conflict.

E.g. 
```
conn.Query<Car>("select * from vehicles where id = @id", new { id = 1});
conn.Query<Truck>("select * from vehicles where id = @id", new { id = 1});
```

Set `Dapper.MoqTests.Settings.ResetDapperCachePerCommand` to `true` to solve this. Note this is not thread safe, there is no other known solution to this circumstance at present.

#### 1.2 Buffered query argument isn't respected

The buffered argument to non-Async Query et.al. will not be set correctly when called via the library.

Currently there is no known way to maintain this value when executing the command. There is an issue to resolve this it possible.