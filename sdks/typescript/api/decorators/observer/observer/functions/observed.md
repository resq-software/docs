# Function: observed()

> **observed**\<`C`\>(`target`): `C`

Defined in: [observer/observer.ts:274](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/observer/observer.ts#L274)

Companion class decorator that makes [observe](./observe) work when class fields use
define semantics (`useDefineForClassFields`, or any ES2022+ target).

Under define semantics an initialised (or even bare) field is created as an own
data property on each instance, which shadows the accessor `@observe` installs
on the prototype, so assignments are never reported. `@observed` wraps the
class so that, right after construction, every `@observe`d own data property is
replaced by an own accessor (same enumerability, per-instance storage) that
reports each later assignment. It is a no-op for properties that assign
semantics already routed through the prototype accessor, so it is safe under
both settings.

Differences and limits:
- The field's initial value is stored, not reported: under define semantics an
  initialiser is not an assignment, and a bare field is indistinguishable from
  one initialised to `undefined`.
- Apply it to every class that declares `@observe`d fields; a subclass's own
  fields are defined after the base wrapper has run, so an observed subclass
  needs its own `@observed`.
- The returned subclass keeps the original `name`, prototype chain and static
  members. Static methods and accessors invoked on it run with the original
  class as `this`, so private static members stay reachable (a static method
  that returns `this` therefore returns the original class). Public static
  fields behave as on the undecorated class: assigning through the decorated
  class (including a property added after decoration) updates the original, so
  static methods see it, and a subclass assignment shadows on the subclass only.
  Limits: `delete Decorated.field` removes only the wrapper's view, and
  `Object.getOwnPropertyDescriptor` reports static fields as accessors. Inside the class
  body, TypeScript's legacy decorators rebind the class name to the wrapper, so
  write `this.#x` rather than `ClassName.#x` in static members.
- A property that is non-configurable or non-writable cannot be observed and
  makes construction throw a `TypeError` rather than silently not observing.

## Type Parameters

### C

`C` *extends* new (...`args`) =&gt; `object`

The decorated class constructor type.

## Parameters

### target

`C`

The class to wrap.

## Returns

`C`

A subclass of `target` that installs the observers after construction.

## Example

```ts
@observed
class Counter {
  @observe((v: number) => metrics.gauge("counter", v))
  value: number = 0; // Works even with useDefineForClassFields.
}

const counter = new Counter();
counter.value = 5; // Reports 5.
```
