# can_see

### Type
* Function

### Usage
```lisp
(can_see sourcex sourcey destx desty obj_ptr)
```

### Returns
* 

### Description
Return:          T or nil
Returns whether or not there is a line of sight from
[source] to [dest].  I assume the things that block you from
moving are the same things that can block a line of sight.
I dunno what obj_ptr is (or even if it really is an obj_ptr)
because it's always nil.  I suppose it might be an objec that
can also block sight, but again, I dunno.
