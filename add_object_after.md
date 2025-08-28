# add_object_after

### Type
* Function

### Usage
```lisp
(add_object_after obj_class x y)
```

### Returns
* The newly created object

### Description
Just like add_object as far as I can tell.  I'm guessing that this
puts the object at the end of some global list instead of at the
beginning so that other objects are drawn in front of it.  Just a
guess, though.  See add_object for more info.