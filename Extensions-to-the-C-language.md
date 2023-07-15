# Attributes
Attributes allow you to specify some special properties for a function or object.
GDCC supports both the GCC syntax:
`__attribute__((comma separated list of attributes))` and more concise C++ syntax `[[comma separated list of attributes]]`. Both are placed immediately before the declaration of the target objects.

## Function attributes

### call:

For functions, argument 1 is a string that specifies the call type, and can be any of the following:
* `StdCall` - The default, C calling convention.
* `StkCall` - The regular ACS calling convention. Does not pass the aut stack pointer and as such can't call `StdCall` functions.
* `ScriptI` - A numbered ACS script.
* `ScriptS` - A named ACS script.
* `SScriptI` - A synchronous numbered ACS script. When an ACS script-type function calls a function with this call type, it will delay until the called function finishes execution.
* `SScriptS` - A synchronous named ACS script. Same as SScriptI but with a named script.
* `LangASM` - ???

* `LangC` - alias to `StdCall`.
* `LangACS` - alias to `LangACS`.
* `Script` - alias to `ScriptI`.
* `SScript` - alias to `SScriptI`.

(The following are normally not useful in user code, and simply exist to declare native ACS functions, like p-code functions, ACS extension functions and line specials)
* `AsmFunc` - instructions (p-codes as per the ZDoom definition) that behave similarly to functions. Requires an address attribute specifying the instruction number.
* `Native` - ACS extension function (ACSF as per the ZDoom definition). Requires an address attribute specifying the function number.
* `Special` - Line special. Requires an address attribute specifying the line special number.

### script:

For functions (of `ScriptI`, `ScriptS`, `SScriptI` or `SScriptS` call type), argument 1 is a string that sets the script type or flags, and can be any of the following:
* `bluereturn`
* `death`
* `disconnect`
* `enter`
* `event`
* `lightning`
* `open`
* `pickup`
* `redreturn`
* `respawn`
* `return`
* `unloading`
* `whitereturn`

Along with the flags:
* `clientside`
* `net`

All of these affect the script the same as in ACC. Multiple script attributes can be specified to add the flags on top of one script type.

### optional_args:

For functions, argument 1 is a string that sets the amount of optional arguments (starting from the last one and counting until the first).
For call types that do not support optional arguments (`StdCall` and `StkCall`), optional arguments are replaced as if by static
initialization (numeric types are zero and pointers are NULL).

### alloc_Aut:

For functions (of `ScriptI`, `ScriptS`, `SScriptI` or `SScriptS` call type), argument 1 is an integer that sets the automatic storage stack size.
Default is 1000, and 0 effectively disables automatic storage for the function.

### no_init_delay:

For functions (of `ScriptI`, `ScriptS`, `SScriptI` or `SScriptS` call type) with an ENTER or OPEN script type, disables the implicit
1-tic delay to wait for the static initialization scripts to execute. Static storage objects may not be initialized at the
time of execution, however.

### delay:

Marks a function as potentially delaying execution when called.

## Object attributes
### no_init:

Prevents a static object from being initialized as normal, so it's contents will be indeterminate at startup.

## Common attributes

### address:

For objects, argument 1 is an integer specifying the address of the object in its address space (and enforces static storage for the object).
For `ScriptI` or `SScriptI` functions, arg 1 is an integer specifying the script number.
For `ScriptS` or `SScriptS` functions, arg 1 is a string specifying the script name.

### extern:

For objects and functions, argument 1 is a string that specifies the language linkage, and can be any of the following:
* `C` - The default linkage.
* `ACS` - Normally, GDCC does some name mangling that may prevent the function/object from being found outside of GDCC-compiled modules. This linkage disables that, and the identifier of the object will match it's linking name.
* `ASM` - ???

## Other attributes
### return:

For ASM statements, indicates that the statement contains a return.

# Types
* `_Accum` / `__fixed` - q16.16 fixed point number. Shorter aliases are defined in `stdfix.h`. Equivalent to the fixed point type in ZDACS.
* `__str_ent *` / `__str` - Pointer to the ACS string table. Equivalent to the string type in ACS.
* `__str_ent` - Abstract type that simply exists to represent ACS string table pointers as pointers.
* `__div_t` - return type of the `__div` expression, a struct type with two members corresponding to it's own type. As with the `int` type, it may be combined with `long`, `signed` and `unsigned` to alter the members' type.