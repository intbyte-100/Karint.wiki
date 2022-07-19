This wiki page describes the main principles of Karint engine development. 

### Naming style
We are using Camel-Case and any other naming styles aren't preferred.

### Behavior of structures that using GPU resources 

Any GL structures that handling GPU resources, like VBO and VAO, must have 'dispose()' and 'create()' methods.
Destructors of such objects shouldn't call dispose method.