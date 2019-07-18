Setup of any Dapper method, listed below.
Verification of any Dapper method, listed below.
No need to setup a Dapper call (no data will be returned from the call, but it will be executed)
All the power, and familiar syntax of Moq.

### Methods
- `Execute` & `ExecuteAsync`
- `Query<T>` & `QueryAsync<T>`
- `QuerySingle<T>` & `QuerySingleAsync<T>`

### Properties
- SQL (case insensitive, ignores empty lines & leading/trailing white-space)
- Parameters
- Transaction

### Known issues
- Running the same SQL but for different return types can cause a conflict, set `Dapper.MoqTests.Settings.ResetDapperCachePerCommand` to true to solve this. Note this is not thread safe, there is no other known solution to this circumstance.