# ammo_total

### Type
* Object Function

### Usage
```lisp
(ammo_total weapon_type)
```

### Returns
* How much ammo the object has

### Description
Good for counting exactly how much ammo the object has in a
certain slot.  For example, in the ([[bg]])'s ai, you might do:
([[ammo_total]] ([[current_weapon_type]])).  I can't see why you'd want
to do this outside of the ([[bg]])...
