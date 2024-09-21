*This is primarily for my remembrance when I need to refer back to it later for one reason or another.*

***

To start, the `FOR` directive uses a `[modname]` and is not checked within [Module Manager](https://github.com/sarbian/ModuleManager) whether that `modname` is an actual existing mod. This can potentially cause some problems if `FOR` is used frivolously.

### Safe uses of the `FOR` directive in patches are as follows:
- When the patches are distributed with the `modname`, so the mod and patch are both included together.
- When `modname` is a dependency of a different `modname` the patches are being distributed with, so both mods are required to be used.

If neither of these is the case, use a different directive like `AFTER` instead.  
  
***
  
## Test Cases

### While _neither_ using `modname1` or `modname2`:

`@PART[somePart]:FOR[modname1]:NEEDS[modname1]`            — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:FOR[modname1]:NEEDS[modname1|modname2]`   — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:FOR[modname1]:NEEDS[modname1&modname2]`   — will return **FALSE** and **WILL NOT EDIT** `somePart` 
 
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1]`          — will return **FALSE** and **WILL NOT EDIT** `somePart`  
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1|modname2]` — will return **FALSE** and **WILL NOT EDIT** `somePart`  
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1&modname2]` — will return **FALSE** and **WILL NOT EDIT** `somePart`  

### While using _both_ `modname1` and `modname2`:

`@PART[somePart]:FOR[modname1]:NEEDS[modname1]`            — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:FOR[modname1]:NEEDS[modname1|modname2]`   — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:FOR[modname1]:NEEDS[modname1&modname2]`   — will return **TRUE** and **WILL EDIT** `somePart`  
 
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1]`          — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1|modname2]` — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1&modname2]` — will return **TRUE** and **WILL EDIT** `somePart`  

### While using `modname1` and _not_ using `modname2`:

`@PART[somePart]:FOR[modname1]:NEEDS[modname1]`            — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:FOR[modname1]:NEEDS[modname1|modname2]`   — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:FOR[modname1]:NEEDS[modname1&modname2]`   — will return **FALSE** and **WILL NOT EDIT** `somePart` 
 
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1]`          — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1|modname2]` — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1&modname2]` — will return **FALSE** and **WILL NOT EDIT** `somePart`   

### While _not_ using `modname1` and using `modname2`:

`@PART[somePart]:FOR[modname1]:NEEDS[modname1]`            — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:FOR[modname1]:NEEDS[modname1|modname2]`   — will return **TRUE** and **WILL EDIT** `somePart`  
`@PART[somePart]:FOR[modname1]:NEEDS[modname1&modname2]`   — will return **TRUE** and **WILL EDIT** `somePart`  
 
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1]`          — will return **FALSE** and **WILL NOT EDIT** `somePart`  
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1|modname2]` — will return **FALSE** and **WILL NOT EDIT** `somePart`  
`@PART[somePart]:AFTER[modname1]:NEEDS[modname1&modname2]` — will return **FALSE** and **WILL NOT EDIT** `somePart`  
  

***
