### How does it work

Normally you'd mock a `IDbConnection` and `Setup`, `Verify` or both against that mock. _Moq_, however, cannot intercept extension methods, as is the case with _Dapper_ calls. So This method won't work.

_Dapper_ does leverage the standard .net DAO types for database access however. So invoking `Query()` at some point will call `DbCommand.ExecuteReader()`. Dapper effectively is a set of (very good and efficient) helper methods over `DbCommand`, etc. That's an over simplification, but not incorrect for the area of _Dapper_ this library is interested in.

#### Connecting the dots
**Dapper.MoqTests** effectively reverse engineers the `DbCommand` calls to what has been invoked in the _Dapper_ the extension method. 

So to summarise, your production code calls _Dapper_ methods on the `MockDbConnection`. _Dapper_ does it's normal thing, but on a `MockDbCommand`, as if it was a specialised command type. This command then finds the appropriate _Dapper_ method that would have been used to invoke it, that's the reverse engineering - and clever - bit.

#### How does _Moq_ know about the calls?
The next step is to allow for the _Dapper_ extension method call to be intercepted by _Moq_. We cannot call the extension method as this won't be monitored by _Moq_. So we've implemented 'mirrors' of the Dapper extension methods on the `IMockDatabase` type, which is a _Moq_'d instance under the `MockDbConnection`. The `MockDbCommand` can then call the appropriate instance method, such as `QueryAsync()`, and it will be seen/intercepted as appropriate by _Moq_. Even though these are defined as extension methods, .net will always prefer the implementation on the type rather than the extension method equivalent.

So as long as the implementations match the _Dapper_ extension method, everything will work fine.

### Difficulties with the approach
This approach is lossy however, it can be possible to loose information along the way, such as the generic type argument provided to `QueryAsync()`, or even whether `QuerySingle()` or `QuerySingleOrDefault()` was used. 

These are being investigated as they're identified.