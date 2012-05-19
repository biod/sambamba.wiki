### Uninitialized arrays
By default, D initializes elements of allocated array. In a lot of cases, this is not needed. For instance, if the chunk of memory is allocated just to be filled from some Stream. In order to avoid this extra overhead, use std.array.uninitializedArray function.

### Uninitialized variables
The same goes for variables. In this case, you can just use "= void" in variable declaration.

### Final methods and classes
By default, all methods are virtual. You can mark them as final to avoid extra indirection. Also, the whole class can be marked as final.

### Use structs instead of classes wherever possible
Structs are more lightweight. Of course you lose inheritance and interfaces in this case, but there're mixins and compile-time polymorphism, therefore flexible design is still possible.

### Allocate classes on stack if they're needed in current scope only.
If a class instance is needed only in the current scope, it can be allocated on stack to avoid 'new' overhead. The preferred way to do it is to use std.typecons.scoped function.