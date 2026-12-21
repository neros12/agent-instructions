# 2.21 Type Annotated Code

You can annotate Python code with
[type hints](https://docs.python.org/3/library/typing.html). Type-check the code
at build time with a type checking tool like [pyrefly](https://pyrefly.org/). In
most cases, when feasible, type annotations are in source files. For third-party
or extension modules, annotations can be in
[stub `.pyi` files](https://peps.python.org/pep-0484/#stub-files).

## 2.21.1 Definition

Type annotations (or “type hints”) are for function or method arguments and
return values:

**Yes**

```python
def func(a: int) -> list[int]:
```

You can also declare the type of a variable using similar syntax:

**Yes**

```python
a: SomeType = some_func()
```

## 2.21.2 Pros

Type annotations improve the readability and maintainability of your code. The
type checker will convert many runtime errors to build-time errors, and reduce
your ability to use [Power Features](19-power-features.md).

## 2.21.3 Cons

You will have to keep the type declarations up to date. You might see type
errors that you think are valid code. Use of a type checker may reduce your
ability to use [Power Features](19-power-features.md).

## 2.21.4 Decision

You are strongly encouraged to enable Python type analysis when updating code.
When adding or modifying public APIs, include type annotations and enable
type-checking in the build system. As static analysis is relatively new to
Python, we acknowledge that undesired side-effects (such as wrongly inferred
types) may prevent adoption by some projects. In those situations, authors are
encouraged to add a comment with a TODO or link to a bug describing the issue(s)
currently preventing type annotation adoption in the BUILD file or in the code
itself as appropriate.

---

[이전 · 2.20 Modern Python: from `__future__` imports](20-future-imports.md) | [전체 목차](../README.md) | [다음 · 3.1 Semicolons](../03-python-style-rules/01-semicolons.md)
