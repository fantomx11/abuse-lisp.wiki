# aitype

### Type
* Object Function

### Usage
```lisp
(aitype)
```

### Returns
* An object's current aitype

### Description
It looks like aitypes are used to distinguish between several
different "flavors" of objects that all use the same AI function.
For example, you can use the aitype to select how many hitpoints
to give a mob or which palette to use to draw it.  The aitype
is usually accessible in the editor by use of the fields sub-
function in `([[def_char]])`.  You can set the aitype with the
`([[set_aitype]])` function.
