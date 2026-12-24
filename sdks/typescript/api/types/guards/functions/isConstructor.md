# Function: isConstructor()

> **isConstructor**(`value`): `value is (args: never[]) => unknown`

Defined in: [packages/types/src/guards.ts:1394](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1394)

Narrow `unknown` to something that can appear after `new`.

**When to use**

Use in a DI container, a plugin registry, or a decorator, before binding a
token to something you intend to `new`.

**Details**

Implemented with the `Reflect.construct(String, [], value)` probe, which asks
the engine whether `value` is a valid `new.target` **without running its
body** — no side effects, no allocation of the real instance. Arrow functions,
object-literal methods, `async` functions, and generators are all correctly
rejected. Classes and ordinary `function` declarations are both accepted,
because an ordinary function genuinely *is* constructible; if you need "is it
specifically a `class`", sniff `Function.prototype.toString` instead — and be
aware that a transpiled class is an ES5 function and will not match.

The parameters are `never[]` (unlike [isFunction](./isFunction)) because there is no
legacy caller to preserve, and forcing an explicit cast before construction is
the right friction for a DI container.

**Example** (Arrows have no `[[Construct]]`)

```ts doctest
import { isConstructor } from "@resq-systems/types/guards";

class Service {}

isConstructor(Service); // => true
isConstructor(() => {}); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is (args: never[]) => unknown`

`true` when `value` has a `[[Construct]]` slot.

## See

 - [isFunction](./isFunction)
 - [isInstanceOf](./isInstanceOf)

## Since

0.2.0
