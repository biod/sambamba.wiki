### Uninitialized arrays
By default, D initializes elements of allocated array. In a lot of cases, this is not needed. For instance, if the chunk of memory is allocated just to be filled from some <code>Stream</code>. In order to avoid this extra overhead, use <code>std.array.uninitializedArray</code> function.

### Uninitialized variables
The same goes for variables. In this case, you can just use <code>= void</code> in variable declaration.

### Final methods and classes
By default, all methods are virtual. You can mark them as <code>final</code> to avoid extra indirection. Also, the whole class can be marked as <code>final</code>.

### Use structs instead of classes wherever possible
Structs are more lightweight. Of course you lose inheritance and interfaces in this case, but there're mixins and compile-time polymorphism, therefore flexible design is still possible.

### Allocate classes on stack if they're needed in current scope only.
If a class instance is needed only in the current scope, it can be allocated on stack to avoid <code>new</code> overhead. The preferred way to do it is to use <code>std.typecons.scoped</code> function.

### Fast output
Unfortunately, write/writef/etc. are slow. Use good old printf instead. To output not zero-terminated D string, use "%.*s" format string:
    <code>printf("%.*s", str.length, str.ptr);</code>

However, <code>printf</code> is also relatively slow because it parses format string each time you call it. Therefore, it's better to avoid it if you want maximum performance.

The best approach is to use <code>fwrite()</code> only, preparing the string in memory. In case your strings are short, you can use <code>alloca</code> to build them on stack, and then write to a stream. That allows to avoid any memory allocations.

BioD has bio.core.utils.format module, which wraps all of this into easy-to-use interface.

### std.traits.hasIndirections
Useful for making library with C-like interface, when you need to manually allocate/deallocate memory. Allows to eliminate unnecessary GC.addRange/GC.removeRange calls. Avoiding them manually is dangerous due to possible future changes which might break your code, while <code>static if</code> + <code>hasIndirections</code> makes your code safe.

(At the moment, shared libraries are not possible due to lack of support in druntime.)