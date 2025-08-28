# aistate

### Type
* Object Function

### Usage
```lisp
(aistate)
```

### Returns
* An object's current aistate

### Description
Gets the current value of the aistate.  In Abuse, the aistate is
a pointer in the finite state machine used to control most object's
AI functions.  You'll almost always use `(aistate)` in a construct
similar to: `(select (aistate) (0 blah) (1 blah))`.  You can set
the aistate with the `(set_aistate)` function.
