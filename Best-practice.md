Generally it is advised that repositories are as 'thin' as possible. This means there is little to no _logic_ within them.

You'd normally expect simple methods that relate to a SQL database call, whether that be to insert or select some data.

When this library can get involved is when multiple repositories or more complex requirements are involved. The ability to test these scenarios should not 'open the door' to doing more work in this logical layer.