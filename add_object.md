# add_object

### Type
* Function

### Usage
```lisp
(add_object obj_class x y ???optional)
```

### Returns
* The newly created object

### Description
Creates a new object specified by the [obj_class] and starts it off at
location [x] [y].  The object isn't linked to anything.  You might
say something like: `(add_object SMALL_DARK_CLOUD (x) (y))`.  If you
want to add a light, call add_light, not add_object.

### See also
* [[add_light]]
* [[add_object]]
