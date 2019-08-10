The goal of this library is to support testing of all Dapper extension methods and their parameters. 

The goal is also to achieve this in a suitably performant fashion. In order to achieve accuracy, however, some approaches have been adopted which have a performance overhead.

There are a few choices, but consistency and accuracy is by far the most important, bearing in mind that this is a library for use with tests - not production code.

Where performance issues are identified and can be resolved, they should be - so long as they do not impact the accuracy and stability of the library. 