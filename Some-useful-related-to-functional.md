# Functional programing
## Side-Effects
`considered as side-effect that affects our program`

```java
int divide(int dividend, int divisor) {
    // throws if divisor is zero
    return dividend / divisor;
}
```
In a functional setting we are in the favorable situation to encapsulate the side-effect in a Try:

```java
// = Success(result) or Failure(exception)
Try<Integer> divide(Integer dividend, Integer divisor) {
    return Try.of(() -> dividend / divisor);
}
```
## Referential Transparency (Pure function)
```java
// not referentially transparent
Math.random();

// referentially transparent
Math.max(1, 2);
```
`A function is called pure if all expressions involved are referentially transparent. An application composed of pure functions will most probably just work if it compiles. We are able to reason about it. Unit tests are easy to write and debugging becomes a relict of the past.`

## The main reason is that immutable values

* are inherently `_thread-safe_` and hence do not need to be `synchronized`

* are `stable` regarding equals and hashCode and thus are reliable `hash keys`

* do not need to be **cloned**

behave type-safe when used in unchecked covariant casts (Java-specific)
The key to a better Java is to use immutable values paired with referentially transparent functions.


