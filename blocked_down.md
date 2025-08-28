# blocked_down

### Type
* Function

### Usage
```lisp
(blocked_down block_flags)
```

### Returns
* T or nil

### Description
Parses the block_flags (for example, the flags returned by the
move function) to see if the blocked_down bit is set or something.
You might say, (if (blocked_down (move 0 0 0)).
