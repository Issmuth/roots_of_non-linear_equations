# Roots of non-linear equations

A small Python program that finds a root of a non-linear equation with either the bisection method or the Newton-Raphson method.

## Run it

```bash
pip install sympy
python3 Root_finder.py
```

Pick a method, type the function in SymPy syntax, then give what the method needs:

- **Bisection:** an interval that contains a root
- **Newton-Raphson:** a first guess and the maximum number of iterations

## Examples

| Function | Bisection interval | Newton-Raphson guess |
| --- | --- | --- |
| `x**2 - 4` | 1 to 3 | 3 |
| `log(x, 10) - 2` | 1 to 200 | 3 |
| `4*sin(x) - 3` | 58 to 60 | 60 |
| `cosh(x) - 2` | 0 to 2 | 2 |

More detail is in `Manual.txt`.
