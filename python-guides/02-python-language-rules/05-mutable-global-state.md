# 2.5 Mutable Global State

Avoid mutable global state.

## 2.5.1 Definition

Module-level values or class attributes that can get mutated during program
execution.

## 2.5.2 Pros

Occasionally useful.

## 2.5.3 Cons

- Breaks encapsulation: Such design can make it hard to achieve valid
  objectives. For example, if global state is used to manage a database
  connection, then connecting to two different databases at the same time
  (such as for computing differences during a migration) becomes difficult.
  Similar problems easily arise with global registries.

- Has the potential to change module behavior during the import, because
  assignments to global variables are done when the module is first imported.

## 2.5.4 Decision

Avoid mutable global state.

In those rare cases where using global state is warranted, mutable global
entities should be declared at the module level or as a class attribute and made
internal by prepending an `_` to the name. If necessary, external access to
mutable global state must be done through public functions or class methods. See
[Naming](../03-python-style-rules/16-naming.md) below. Please explain the design reasons why mutable
global state is being used in a comment or a doc linked to from a comment.

Module-level constants are permitted and encouraged. For example:
`_MAX_HOLY_HANDGRENADE_COUNT = 3` for an internal use constant or
`SIR_LANCELOTS_FAVORITE_COLOR = "blue"` for a public API constant. Constants
must be named using all caps with underscores. See [Naming](../03-python-style-rules/16-naming.md)
below.

---

[이전 · 2.4 Exceptions](04-exceptions.md) | [전체 목차](../README.md) | [다음 · 2.6 Nested/Local/Inner Classes and Functions](06-nested-classes-and-functions.md)
