*This project has been created as part of the 42 curriculum by alcacere.*

<div align="center">

# ft_printf

**A re-implementation of libc's `printf`, built on variadic arguments.**

![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?style=flat-square&logo=42&logoColor=white)
![Language](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)

</div>

---

## Description

`ft_printf` is compiled into a static library, `libftprintf.a`. It reads the format string one character at a time: plain characters are written straight to standard output, and each `%` sends the next argument to a dedicated printer. Like the real `printf`, it returns the number of characters printed.

| Conversion | Prints |
| :---: | :--- |
| `%c` | a single character |
| `%s` | a string (`(null)` for a NULL pointer) |
| `%p` | a pointer address in hexadecimal (`(nil)` for NULL) |
| `%d` / `%i` | a signed decimal integer |
| `%u` | an unsigned decimal integer |
| `%x` / `%X` | a hexadecimal number, lowercase / uppercase |
| `%%` | a literal percent sign |

The key tool is `<stdarg.h>`: `va_start`, `va_arg` and `va_end` walk through an unknown number of arguments of different types.

> `ft_printf` now also lives inside my [libft](https://github.com/alcacere/libft), so later projects can use it directly.

## Instructions

```bash
git clone https://github.com/alcacere/ft_printf.git
cd ft_printf
make          # builds libftprintf.a
make fclean   # removes objects and the library
```

```c
#include "ft_printf.h"

int main(void)
{
    int n = ft_printf("%s turns %d today (0x%x)\n", "42", 42, 42);

    ft_printf("printed %d chars, pointer: %p\n", n, &n);
    return (0);
}
```

```bash
cc main.c -L. -lftprintf && ./a.out
```

## Project structure

```text
ft_printf/
├── Makefile
├── ft_printf.h
├── ft_printf.c               # format parsing and dispatch
├── ft_printf_utils.c         # char, string, decimal and hex printers
└── ft_printf_other_utils.c   # unsigned and pointer printers
```

## Resources

- `man 3 printf` and `man 3 stdarg`
- [Variadic functions in C — cppreference](https://en.cppreference.com/w/c/variadic)

**Use of AI:** this README was drafted with AI assistance from the repository's code and reviewed by the author. All library code was written by the author.
