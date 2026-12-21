# 2.13 Properties

Properties may be used to control getting or setting attributes that require
trivial computations or logic. Property implementations must match the general
expectations of regular attribute access: that they are cheap, straightforward,
and unsurprising.

## 2.13.1 Definition

A way to wrap method calls for getting and setting an attribute as a standard
attribute access.

## 2.13.2 Pros

- Allows for an attribute access and assignment API rather than
  [getter and setter](../03-python-style-rules/15-getters-and-setters.md) method calls.
- Can be used to make an attribute read-only.
- Allows calculations to be lazy.
- Provides a way to maintain the public interface of a class when the
  internals evolve independently of class users.

## 2.13.3 Cons

- Can hide side-effects much like operator overloading.
- Can be confusing for subclasses.

## 2.13.4 Decision

Properties are allowed, but, like operator overloading, should only be used when
necessary and match the expectations of typical attribute access; follow the
[getters and setters](../03-python-style-rules/15-getters-and-setters.md) rules otherwise.

For example, using a property to simply both get and set an internal attribute
isn’t allowed: there is no computation occurring, so the property is unnecessary
([make the attribute public instead](../03-python-style-rules/15-getters-and-setters.md)). In comparison,
using a property to control attribute access or to calculate a *trivially*
derived value is allowed: the logic is simple and unsurprising.

Properties should be created with the `@property`
[decorator](17-function-and-method-decorators.md). Manually implementing a
property descriptor is considered a [power feature](19-power-features.md).

Inheritance with properties can be non-obvious. Do not use properties to
implement computations a subclass may ever want to override and extend.

---

[이전 · 2.12 Default Argument Values](12-default-argument-values.md) | [전체 목차](../README.md) | [다음 · 2.14 True/False Evaluations](14-true-false-evaluations.md)
