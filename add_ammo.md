# add_ammo

### Type
* Object Function

### Usage
```lisp
(add_ammo weapon_type amount)
```

### Returns
* dunno

### Description
Adds [amount] ammo to the weapon [weapon_type].  Amount can be
negative to subract ammo.  Make sure to call ([[has_weapon]]) to see
if the player has that weapon or not.  If they don't you can call
([[give_weapon]]) to give it to them.
