# bg

### Type
* Function

### Usage
```lisp
(bg)
```

### Returns
* A pointer to the player object

### Description
Use (bg) whenever you need to obtain a pointer to the player object.
For example, you might say (with_object (bg) (set_hp 100)) to
give the player 100% health.
