## Refract
It is the root of all Elements. As API Elements is based on Refract, this node provides the core functionality of navigation.
Everything, with the sole exception of primitive types, are Refract items as well.

### Refract content()
Returns the content node of the Refract item. The content is a Refract item or a primitive type.

### each(Closure)
In a collection of other Refract items, it cycles though all the items, executing the provided callback.

### List<Refract> findAll(Closure)
Searches the content of the Refract item for items matching the provided criteria.

### List<Refract> deepFindAll(Closure)
Searches the hierarchy of the current item, looking for items matching the provided criteria.

### def get(String)
Returns the value of a property by its name

### def getAt(int)
In a collection of other Refract items, it returns the item at the given position

### def getAttribute(String)
Returns the value of an attribute by its name

### def getMeta(String)
Returns the value of a meta by its name

### Refract getParent()
Returns the parent Refract item