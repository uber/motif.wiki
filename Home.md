# Reference

## @Scope

A Motif *Scope* is the top-level container for all other Motif features.

```java
@motif.Scope
interface FooScope {
  ...
}
```

##### Spec

* Interface annotated with `@motif.Scope`
* Must be an interface

##### Dagger Notes

* Analogous to Dagger Component or Subcomponent

## Access Method

An *access method* allows access objects on the dependency graph defined by the [Scope](#scope).

```java
@motif.Scope
interface FooScope {
  Bar bar();
  ...
}
```

##### Spec

* Defined on top-level Scope interface
* Parameterless
* Returns any type that is not a Scope

##### Dagger Notes

* Analogous to Dagger Component provision method

## Child Methods

## @Objects

A `@motif.Objects`-annotated class nested in a Motif Scope interface defines Motif [factory methods](#factory-methods).

## Factory Methods

### Basic

### Constructor

### Binds

### @Expose

### @Spread

## Caching

## @Dependencies