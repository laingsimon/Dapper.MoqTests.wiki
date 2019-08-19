Generally it is advised that repositories are as 'thin' as possible. This means there is little to no _logic_ within them. You'd normally expect simple methods that relate to a SQL database call, whether that be to insert or select some data.

When this library can get involved is when multiple repositories are involved or more complex behaviour is required. This library and the ability to perform more testing in this layer should allow for.more testing in this logical later. 

Please don't use this library as an opportunity to implement more logic in this layer, it's not good design practice for a reason.