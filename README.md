<p align="center">
  <img src=".github/banner.png" alt="42_piscine: Shell and C basics, from the first putchar on" width="100%">
</p>

# 42 Piscine

My exercises from the Piscine, the entry course of the 42 school: the first steps in the shell, then C from a single `write` up to memory allocation and structures. The code is kept as it was at the time. It shows a learning path and is not meant as a library.

## Contents

| Module | Topic | Exercises |
| --- | --- | --- |
| [Shell00](42_piscine/Shell00) | Files and Git | `ls` options, the last five commits, ignored files, finding and deleting backup files |
| [Shell01](42_piscine/Shell01) | Pipes and filters | Groups of a user, finding scripts, counting files, MAC addresses, every second line |
| [C00](42_piscine/C00) | Output with `write` | `ft_putchar`, alphabet, digits, `ft_print_comb`, `ft_putnbr` |
| [C01](42_piscine/C01) | Pointers | `ft_swap`, `ft_div_mod`, `ft_strlen`, reversing and sorting an array |
| [C02](42_piscine/C02) | Strings | `ft_strcpy`, character checks, upper and lower case, `ft_strcapitalize`, `ft_strlcpy` |
| [C03](42_piscine/C03) | Comparing and joining | `ft_strcmp`, `ft_strncmp`, `ft_strcat`, `ft_strncat`, `ft_strstr` |
| [C04](42_piscine/C04) | Numbers and text | `ft_putstr`, `ft_putnbr`, `ft_atoi` |
| [C05](42_piscine/C05) | Recursion and loops | Factorial, power, Fibonacci, square root, prime numbers |
| [C06](42_piscine/C06) | Program arguments | Printing, reversing and sorting `argv` |
| [C07](42_piscine/C07) | `malloc` | `ft_strdup`, `ft_range`, `ft_ultimate_range`, `ft_strjoin` |
| [C08](42_piscine/C08) | Headers and structures | `ft.h`, macros, `t_point`, `ft_strs_to_tab`, `ft_show_tab` |
| [Rush00](42_piscine/Rush00) | Weekend project | Drawing a rectangle of any size |

## Try it

Rush00 is a complete program:

```sh
git clone https://github.com/ozkaancakir/42_piscine.git
cd 42_piscine/42_piscine/Rush00/ex00
cc *.c -o rush && ./rush
```

```text
ABBBBBBBBBBA
B          B
B          B
B          B
B          B
B          B
CBBBBBBBBBBC
```

The exercises in C06 are complete programs too. The other C files hold only the function, as the course asks for, so add a small `main` to run them. Many files have one at the end, in a comment.

## Good to know

- `C08/ex04` and `C08/ex05` include `ft_stock_str.h`, which is not in this repository. It has to define `struct s_stock_str` with the fields `int size`, `char *str` and `char *copy`.
- `Shell00/ex08/clean` deletes every file whose name ends in `~` or has the form `#…#`, in the current folder and below. Try it only in a test folder.

## My other 42 projects

[libft](https://github.com/ozkaancakir/libft) · [ft_printf](https://github.com/ozkaancakir/printf) · [get_next_line](https://github.com/ozkaancakir/get_next_line)
