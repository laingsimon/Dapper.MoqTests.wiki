There are a number of issues that have not yet been resolved, they're listed below.

### Map functions cannot be executed - see the `QueryMultiple` sample
This is because the input/type arguments of the mapping Func<> cannot be determined.

### CommandDefinitions do not work in .net framework (Release build only)
This is because the compiler optimises the code to a level where the actual method being called is lost.
For example calling `QueryAsync<>()` in your code will resolve to a binding to the `QueryAsyncImpl<>` (internal) method in SqlMapper.cs. As this doesn't match the method that is actually being called the invocation fails.

For now CommandDefinitions aren't supported in the .net framework version of the package.

This was initially developed as part of #27. The dotnet Core package supports CommandDefinitions and consistently works in Release and Debug builds.