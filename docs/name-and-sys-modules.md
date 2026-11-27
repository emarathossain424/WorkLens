# `__name__` and `sys.modules`

## Part 1: `__name__`

Python gives each file a name called `__name__`.
The file you run gets the name `"__main__"`.
A file you import gets its own file name.

### The code

`PLAYGROUND/a.py`:

```python
print("a.py is running, __name__ =", __name__)
x = 10
```

`PLAYGROUND/main.py`:

```python
import a
import a  # import again
print("x is", a.x)
print("main __name__ =", __name__)
```

### Run 1: `uv run python a.py`

```text
a.py is running, __name__ = __main__
```

You ran `a.py` directly, so `a.py` is the main file.
So inside `a.py`, `__name__` is `"__main__"`.

### Run 2: `uv run python main.py`

```text
a.py is running, __name__ = a
x is 10
main __name__ = __main__
```

| Output line | Why |
| --- | --- |
| `a.py is running, __name__ = a` | `import a` runs all the code in `a.py`. Here `a.py` was imported, not run directly, so its `__name__` is `"a"` (the file name). |
| `x is 10` | `a.x` reads the variable `x` from inside `a.py`. |
| `main __name__ = __main__` | Now `main.py` is the file you ran, so its `__name__` is `"__main__"`. |

### Why did `a.py` print only once?

`main.py` has `import a` two times.
Python runs a file only the first time you import it. It saves the result.
The second `import a` uses the saved copy, so nothing prints again.
(Part 2 shows where Python saves it.)

### The common pattern

```python
if __name__ == "__main__":
    print("only when I run this file directly")
```

The code under it runs when you run the file directly.
It does not run when another file imports it.

### What we learned

1. **`__name__` tells a file how it was started.**
   - Run directly → `"__main__"`.
   - Imported → the file name (for example, `"a"`).
2. **`import` runs the code in the file.**
   `import a` ran the `print` inside `a.py` and made `a.x` ready to use.
3. **Python runs a file only the first time you import it.**
   The second `import a` printed nothing.

---

## Part 2: `sys.modules`

`sys.modules` is the place where Python saves every file it has already imported.
This is why `a.py` printed only once in Part 1.

It is a **dict**. A dict is a list of key → value pairs.

- **Key:** the module name, for example `"a"`.
- **Value:** the module itself.

A **module** is one Python file that you import.

### The code

Run from `PLAYGROUND/`, so Python can find `a.py`:

```python
import sys

print("before:", "a" in sys.modules)
import a
print("after:", "a" in sys.modules)
print(sys.modules["a"].x)
import a          # second import
```

### The output

```text
before: False
a.py is running, __name__ = a
after: True
10
```

| Line | What happened |
| --- | --- |
| `before: False` | `a` is not imported yet, so it is not in `sys.modules`. |
| `a.py is running...` | The first `import a` runs `a.py` and saves it in `sys.modules`. |
| `after: True` | Now `"a"` is in `sys.modules`. |
| `10` | `sys.modules["a"]` is the same module as `a`, so `.x` gives `10`. |
| (nothing) | The second `import a` finds `"a"` in `sys.modules`. It uses the saved copy and does not run `a.py` again. |

### What we learned

Before Python imports a module, it checks `sys.modules`.
If the module is there, Python uses the saved copy. It does not run the file again.
