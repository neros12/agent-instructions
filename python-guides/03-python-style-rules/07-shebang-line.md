# 3.7 Shebang Line

Most `.py` files do not need to start with a `#!` line. Start the main file of a
program with `#!/usr/bin/env python3` (to support virtualenvs) or
`#!/usr/bin/python3` per [PEP-394](https://peps.python.org/pep-0394/).

This line is used by the kernel to find the Python interpreter, but is ignored
by Python when importing modules. It is only necessary on a file intended to be
executed directly.

---

[이전 · 3.6 Whitespace](06-whitespace.md) | [전체 목차](../README.md) | [다음 · 3.8 Comments and Docstrings](08-comments-and-docstrings.md)
