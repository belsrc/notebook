---
tags:
  - functional
  - category-theory
gardening: 🌱
date: 2026-12-10
reference:
  - https://lean-lang.org/functional_programming_in_lean/Monads/
  - https://lean-lang.org/functional_programming_in_lean/Monads/One-API___-Many-Applications/
  - https://lean-lang.org/functional_programming_in_lean/Monads/The-Monad-Type-Class/
---
> Mathematics is the art of giving the same name to different things.
>
> _Henri Poincaré - via The Mathematician's Weapon_

Optional chaining (`a?.b?.c`) is the `Option` monad with the plumbing hidden behind syntax. The Monads chapter of _Functional Programming in Lean_ opens with this comparison: the `?.` operator in C# and Kotlin stops a lookup early when the receiver is null, and monads generalize that behavior. Seen this way, missing values, errors, logging, and state turn out to be one pattern.

## Check Everything, Every Time: The Problem

Take a list lookup that can fail (adapted from the book's example). First, the data type. `Option` is a [sum type](../../computer%20science/paradigms/functional%20programming/Algebraic%20Data%20Types.md): a value is either `none` or `some`, never both and never neither.

```ts
type Option<T> =
  | { readonly tag: "none" }
  | { readonly tag: "some"; readonly value: T };

const none: Option<never> = { tag: "none" };
const some = <T>(value: T): Option<T> => ({ tag: "some", value });

const at = <T>(xs: readonly T[], i: number): Option<T> =>
  i >= 0 && i < xs.length ? some(xs[i] as T) : none; // bounds checked above
```

> [!NOTE]
> `Option` or `Maybe`? These are the same type under two naming traditions. Haskell and its relatives call it `Maybe` (`Just` / `Nothing`). The ML family, Rust, Scala, and Lean call it `Option` (`Some` / `None`). This note uses `Option`, but everything here applies equally to `Maybe`. Poincaré's quote above gives one name to different things. Programmers just as often do the reverse and give different names to the same thing.

Now grab the first, third, and fifth items. Every lookup might be `none`, so every lookup needs a check.

```ts
const firstThirdFifth = <T>(xs: readonly T[]): Option<readonly [T, T, T]> => {
  const a = at(xs, 0);
  if (a.tag === "none") return none;
  const b = at(xs, 2);
  if (b.tag === "none") return none;
  const c = at(xs, 4);
  if (c.tag === "none") return none;
  return some([a.value, b.value, c.value] as const);
};
```

Languages with pattern matching nest `match` expressions instead, but the problem is identical. Each function mixes two jobs: pulling out the values and making sure each one exists. Add a seventh lookup and you paste the same check a seventh time. Think of an assembly line where every station has its own inspector and its own reject chute, and every inspector is a copy of the same person.

## Write the Check Once: andThen

The fix is to move the inspection into one helper, usually called `andThen`. If `opt` is `none`, the result is `none` and `next` is never called. If it is `some x`, `x` is handed to `next`. In TypeScript:

```ts
const andThen = <A, B>(opt: Option<A>, next: (a: A) => Option<B>): Option<B> =>
  opt.tag === "none" ? none : next(opt.value);

const firstThirdFifth = <T>(xs: readonly T[]): Option<readonly [T, T, T]> =>
  andThen(at(xs, 0), (a) =>
    andThen(at(xs, 2), (b) =>
      andThen(at(xs, 4), (c) => some([a, b, c] as const))));

firstThirdFifth([1, 2, 3, 4, 5]); // → some([1, 3, 5])
firstThirdFifth([1, 2, 3]);       // → none
```

The callbacks only describe the happy path. The failure path lives in exactly one place. Languages with custom operators can make `andThen` infix (Haskell uses `>>=`), so the chain reads like a flat list of steps, one per line. TypeScript has no custom operators, so nested callbacks are as close as it gets.

```
 at(xs,0) ──some a──▶ at(xs,2) ──some b──▶ at(xs,4) ──some c──▶ some([a,b,c])
    │                    │                    │
   none                 none                 none
    │                    │                    │
    └────────────────────┴────────────────────┴──────────────▶ none
```

A `some` rides the line to the next station. A `none` drops into the chute and skips every station after it.

## Dressed-Up Monad: Optional Chaining

Now look at the same idea in syntax:

```ts
type User = { readonly address?: { readonly city?: string } };

const shout = (u: User | undefined): string | undefined =>
  u?.address?.city?.toUpperCase();
```

Each `?.` is one station. Written out with `andThen` it becomes:

```ts
const fromNullable = <T>(x: T | null | undefined): Option<T> =>
  x == null ? none : some(x);

const shoutExplicit = (u: Option<User>): Option<string> =>
  andThen(u, (user) =>
    andThen(fromNullable(user.address), (addr) =>
      andThen(fromNullable(addr.city), (city) =>
        some(city.toUpperCase()))));
```

That is all `?.` is. A language designer baked the `none` check into syntax. Chained null checks and exceptions usually need a designer to anticipate them. A monad is the general mechanism, so you don't wait for a new operator for each new kind of effect.

Rust's `?` operator is the same idea for `Option`. Each `?` is an implicit `and_then`, and everything after it is the continuation:

```rust
fn first_third_fifth<T: Copy>(xs: &[T]) -> Option<(T, T, T)> {
    let a = *xs.get(0)?;
    let b = *xs.get(2)?;
    let c = *xs.get(4)?;
    Some((a, b, c))
}
```

## Same Rules, Different Name: pure and bind

`Option` is not special. Error handling (`Except`), logging, and threaded state (`State`) each have the same four parts: a polymorphic type, an `andThen`, an `ok` that wraps a plain value, and a few effect-specific operations. That design pattern is a **monad**. Languages with higher-kinded types can capture it as a type class. Here it is in Lean, simplified:

```lean
class Monad (m : Type → Type) where
  pure : α → m α
  bind : m α → (α → m β) → m β
```

| Concrete Concept         | Abstract Name |
| ------------------------ | ------------- |
| `ok` / `some`            | **pure**      |
| `andThen`                | **bind**      |
| `andThen` as an infix operator | **>>=** |
| `Option`, `Except ε`, `State σ` | **a monad `m`** |

For `Option`, `bind` is the `andThen` from earlier and `pure` is `some`. Because the class abstracts over `m`, a function like `firstThirdFifth` can be written once against `Monad` and reused with both `Option` and `Except`, with the lookup function passed in as an argument.

## Arrows That Can Fail: The Laws Are a Category

This is the part that ties back to [The Language of Categories](../../mathematics/category/Category%20Theory%20and%20Why%20We%20Care%20Series/2%20The%20Language%20of%20Categories.md). The monad laws are exactly the category axioms, but for a different kind of arrow.

In the category of types and functions, composition only works when the codomain of one arrow equals the domain of the next. A function that can fail has type `A → Option B`, so you can't compose it with `B → C` directly. The types don't line up: it returns an `Option B` but the next function wants a `B`. That is the "composition is not defined when domains and codomains don't align" rule from the category definition.

`bind` is the glue that restores composition. Define the composition of two failable arrows, usually called **Kleisli composition**:

$$
g \circ_K f = \lambda x.\ \text{bind}(f\ x,\ g)
$$

```ts
type Arrow<A, B> = (a: A) => Option<B>;

const kleisli =
  <A, B, C>(f: Arrow<A, B>, g: Arrow<B, C>): Arrow<A, C> =>
  (a) => andThen(f(a), g);

const id = <A>(a: A): Option<A> => some(a); // pure

const parse: Arrow<string, number> = (s) => {
  const n = Number(s);
  return Number.isFinite(n) ? some(n) : none;
};
const half: Arrow<number, number> = (n) => (n % 2 === 0 ? some(n / 2) : none);
const small: Arrow<number, number> = (n) => (n < 100 ? some(n) : none);

const pipeline = kleisli(kleisli(parse, half), small);
pipeline("42");  // → some(21)
pipeline("7");   // → none (odd)
pipeline("abc"); // → none (not a number)
pipeline("400"); // → none (half is 200, too big)
```

Now the table from the category notes maps over directly:

| Component       | In the Kleisli category of `Option`      |
| --------------- | ---------------------------------------- |
| **Objects**     | Types                                    |
| **Arrows**      | Functions `A → Option B`                 |
| **Composition** | $g \circ_K f$, built from `bind`         |
| **Identity**    | `pure` (`some`)                          |

And the three monad laws are the three category axioms. Writing $v$ for a monadic value:

$$
\begin{aligned}
\text{bind}(\text{pure}\ v,\ f) &= f\ v && \text{(left identity)} \\
\text{bind}(v,\ \text{pure}) &= v && \text{(right identity)} \\
\text{bind}(\text{bind}(v, f),\ g) &= \text{bind}(v,\ \lambda x.\ \text{bind}(f\ x,\ g)) && \text{(associativity)}
\end{aligned}
$$

In arrow form they read $\text{pure} \circ_K f = f$, $f \circ_K \text{pure} = f$, and $h \circ_K (g \circ_K f) = (h \circ_K g) \circ_K f$. That is the identity law and associativity, word for word. Associativity is why `kleisli(kleisli(parse, half), small)` and `kleisli(parse, kleisli(half, small))` behave the same, so you never think about how a long chain is parenthesized.

A side note from the [ADT](../../computer%20science/paradigms/functional%20programming/Algebraic%20Data%20Types.md) and [Universal Construction](../../mathematics/category/Category%20Theory%20and%20Why%20We%20Care%20Series/3%20Universal%20Construction.md) notes. `none` carries no data, so it is the unit type, the terminal object $1$. That makes $\text{Option}\ A \cong 1 + A$, a sum of the unit and $A$, the dual of the product type.

## Where the Analogy Cracks

`?.` behaves like a monad, but it doesn't satisfy the laws.

- **It is not generic `bind`.** `?.` only does property access or a method call on the receiver. `andThen` takes any `A → Option B`, including functions that fail for their own reasons.
- **Nullable types don't nest.** In TypeScript, `(T | undefined) | undefined` collapses to `T | undefined`, so a present `undefined` can't be told apart from a missing value. That breaks left identity:

```ts
const bindNullable = <A, B>(x: A | undefined, f: (a: A) => B | undefined) =>
  x === undefined ? undefined : f(x);

const orZero = (x: number | undefined): number => x ?? 0;
const v: number | undefined = undefined;

bindNullable(v, orZero); // → undefined  (bind (pure v) f)
orZero(v);               // → 0          (f v), not equal
```

  The tagged `Option<T>` above doesn't have this problem, because `some(undefined)` and `none` are different values.
- **`null` and `undefined` are conflated.** Optional chaining treats both as "missing", so you can't distinguish absent from explicitly cleared.
