# Virtual environment (`.venv`)

**In one line:** `.venv` is a private box of Python packages for this project only.

A **package** is code that someone else wrote. You install it to use it. Example: `requests` helps you download web pages.

---

## 1. Why do I need it?

Say you have two projects:

- WorkLens needs `requests` version 2.32
- Old project needs `requests` version 2.20

Without a box, both projects share one place, so only one version can be installed. One project will break.

With a box, each project has its own packages:

```
WorkLens/.venv/      → requests 2.32
OldProject/.venv/    → requests 2.20
```

---

## 2. How does it work?

`.venv` is just a folder. It holds:

- a Python you can run: `.venv/bin/python`
- the packages for this project only

When you use `uv run ...`, uv uses the Python and packages inside `.venv`.

---

## 3. Why can't I see the `.venv` folder?

The name starts with a dot. Mac hides files and folders whose names start with a dot.

| Where | How to see it |
|---|---|
| Terminal | `ls -a` |
| Finder | Press `Cmd + Shift + .` |

Git also ignores `.venv`. This is normal. Never commit `.venv` to git.

---

## 4. Do I have to activate it every time?

No. With uv you do not need to activate it. uv finds `.venv` by itself.

| What you want | Command |
|---|---|
| Run the WorkLens program | `uv run worklens` |
| Run any Python file | `uv run python hello.py` |
| Add a new package | `uv add requests` |
| Remove a package | `uv remove requests` |

`uv add` installs the package into `.venv`. It also writes the package name into `pyproject.toml`, so uv remembers it.

---

## 5. How do I start a new project?

```
cd ~/Projects
uv init my-project
cd my-project
uv run python --version
```

The new project gets its own `.venv`. It does not share packages with WorkLens.

---

## 6. What if `.venv` breaks or I delete it?

That is OK. Run:

```
uv sync
```

uv builds `.venv` again from these two files:

| File | What it holds |
|---|---|
| `pyproject.toml` | The list of packages you need |
| `uv.lock` | The exact version of each package |

Keep these two files in git. Do not keep `.venv` in git.
