# 2.10 Lambda Functions

Okay for one-liners. Prefer generator expressions over `map()` or `filter()`
with a `lambda`.

## 2.10.1 Definition

Lambdas define anonymous functions in an expression, as opposed to a statement.

## 2.10.2 Pros

Convenient.

## 2.10.3 Cons

Harder to read and debug than local functions. The lack of names means stack
traces are more difficult to understand. Expressiveness is limited because the
function may only contain an expression.

## 2.10.4 Decision

Lambdas are allowed. If the code inside the lambda function spans multiple lines
or is longer than 60-80 chars, it might be better to define it as a regular
[nested function](16-lexical-scoping.md).

For common operations like multiplication, use the functions from the `operator`
module instead of lambda functions. For example, prefer `operator.mul` to
`lambda x, y: x * y`.

---

[이전 · 2.9 Generators](09-generators.md) | [전체 목차](../README.md) | [다음 · 2.11 Conditional Expressions](11-conditional-expressions.md)
