# Compile-Time Diagnostics

wyr leans heavily on the TypeScript type system. When a registry is misconfigured, the compiler tells you *exactly* what went wrong before you run a single test. Here’s what the most common error scenarios look like.

---

## Missing Binding

Trying to wire a key that depends on something you forgot to bind? You’ll see an error shaped like this:

```ts
const registry = Wyr()
  .bind(api$).toFunction([repo$], makeApi);

await registry.wire(api$);
```

TypeScript error (abridged):

```
Argument of type 'typeof api$' is not assignable to parameter of type '{
    [message]: "Unresolvable key";
    key: typeof api$;
    value: Api;
    missing: {
        [repo$]: Repository;
    };
}'
```

The compiler points to the missing key, so you know exactly which binding to add.

---

## Missing Tuple Entry

When requesting multiple services at once, the same guard applies:

```ts
const registry = Wyr()
  .bind(logger$).toValue(console)
  .bind(service$).toFunction([repo$, logger$], makeService);

await registry.wireTuple([service$]);
```

Error:

```
Argument of type 'readonly [typeof service$]' is not assignable to parameter of type '{
    [message]: "Unresolvable tuple";
    keys: readonly [typeof service$];
    missing: {
        [repo$]: Repository;
    };
}'
```

The tuple guard highlights the first key in the tuple that cannot be satisfied.

---

## Cyclical Dependency

If two bindings depend on each other, wyr refuses to compile the registry:

```ts
const registry = Wyr()
  .bind(foo$).toFunction([bar$], makeFoo)
  .bind(bar$).toFunction([foo$], makeBar);

await registry.wire(bar$);
```

Error:

```
Argument of type 'typeof bar$' is not assignable to parameter of type '{
    [message]: "Circular dependency";
    involving: {
        [foo$]: Foo;
        [bar$]: Bar;
    };
}'
```

The diagnostic includes the cycle participants so you can break the loop.

---

## Invalid Key (not part of `Components`)

Keys must be declared in the global `Components` map. Forget to extend it and TypeScript complains:

```ts
const ghost$ = Symbol('ghost');

const registry = Wyr()
  // @ts-expect-error ghost$ is not declared in Components
  .bind(ghost$).toValue({});
```

Error:

```
Argument of type 'unique symbol' is not assignable to parameter of type 'keyof Components'.
```

Declare the key in `Components` and the error disappears.

---

## Snapshot of Unbound Keys

`snapshot` uses the same guards. Attempting to snapshot an unbound key yields:

```ts
const registry = Wyr();
await registry.snapshot([logger$]);
```

Error:

```
Argument of type 'readonly [typeof logger$]' is not assignable to parameter of type '{
    [message]: "Unresolvable tuple";
    keys: readonly [typeof logger$];
    missing: {
        [logger$]: Logger;
    };
}'
```

---

In every case, the compiler tells you *what is missing* or *which cycle exists* so you can fix the graph before it ships. No runtime surprises, no mystery stack traces—just actionable diagnostics powered by the type system.
