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

* Analogous to Dagger [Component](https://google.github.io/dagger/api/latest/dagger/Component.html) or [Subcomponent](https://google.github.io/dagger/api/latest/dagger/Subcomponent.html)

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

* Declared on top-level [Scope](#scope) interface
* Parameterless
* Returns any type that is not a [Scope](#scope)

##### Dagger Notes

* Analogous to Dagger Component [provision method](https://google.github.io/dagger/api/latest/dagger/Component.html#provision-methods)

## Child Methods

A *child method* allows the creation of child [Scopes](#scope).

```java
@motif.Scope
interface FooScope {
  ChildBScope childA();
  ChildAScope childB(Bar bar);
  ...
}
```

##### Spec

* Declared on top-level [Scope](#scope) interface
* Returns a type that is itself a [Scope](#scope)
* Child [Scopes](#scope) have access to dependencies provided by parent factory methods as long as they have been annotated with [@Expose](#expose).

##### Dagger Notes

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