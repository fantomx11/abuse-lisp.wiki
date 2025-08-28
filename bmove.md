# bmove

### Type
* Object Function

### Usage
```lisp
(bmove obj_ptr)
```

### Returns
* 

### Description
Return:          The object hit
dunno. Move like a bullet.  As best as I can figure out, it
takes the values from a call to (set_course) and moves the
object 1 step.  If it hits anything in its path _besides_
[obj_ptr] it will return that object.  Otherwise, it will
return nil.  Updates both x and y of this object.
