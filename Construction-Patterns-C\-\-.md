# Interface design

Interfaces can be seen on different levels with different criticality.

Interfaces that are internal to a component are the least critical, since modification inside the component does not impact external interface users and thus are easier to evolve and refactor.
External interfaces are critical since modficiations are not easily possible, impacting client components that have their o
independent release cycles.  Thus in this case special refactoring techniques are required, primarily to ensure backbards compatibility.

## Container types in interfaces
* Use std::map instead of std::vector.
...
