## How to call

Put function ID in `a5` registry. Registers `a0` to `a4` are for function arguments. 
Then you can invoke the function either with `ecall` operation or (recommended)
with the `syscall` macro. 

The result is returned in `a0` registry (sometimes there is an extra information in `a1`).
Error code are returned in `a5`.

Examples:

```assembly
.include "consts.s"                # include constants with function names
li a0, '!'                         # load function argument
li a5, SYS_FN_PRINT_CHAR           # set function ID
ecall                              # call the function
bnez a5, handle_error              # handle error
```

```asm
.include "consts.s"                # include constants with function names
.include "consts.s"                # include macros
li a0, '!'                         # load function argument
syscall SYS_FN_PRINT_CHAR          # call the function with macro
bnez a5, handle_error              # handle error
```

## List of system functions

| ID | Name | Description | Status | Ticket |
|----|------|-------------|-------------|--------|
| 1 | `sleep` | Sleep for n milliseconds | ✖ | |
| 2 | `idle` | wait until next event or irq | ✖ | |
| 10 | `get_secs_from_epoch` | Returns number of seconds from 1970/01/01 | ✅ | [#8](../issues/8) |
| 11 | `get_date` | Returns current date | ✅ | [#8](../issues/8) |
| 12 | `set_date` | Sets current date | ✖ |   |
| 13 | `get_time` | Returns current time | ✅ |   |
| 14 | `set_time` | Sets current time | ✖ | [#8](../issues/8) |
| 20 | `get_char` | Get's character from the standard input | ✅ |   |
| 21 | `print_char` | Sends character to a standard output | ✅ |   |
| 22 | `print_str` | Sends a string to a standard output | ✅ |   |