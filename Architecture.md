# Architecture

wyr models dependency wiring as pure data. Registries are immutable graphs of bindings that describe how to compute values, and resolution is a deterministic walk of that graph. This page outlines the pieces that make that happen.

---

## Registry Model
- **Keys** — Every service is keyed by a unique symbol declared in the `Components` interface. This gives TypeScript a precise mapping from key to runtime type.
- **Bindings** — A binding stores the dependency list plus a factory (async function or class constructor). `toValue` factories have an empty dependency list.
- **Internal Storage** — Registries are plain records (`UDepGraph`) keyed by the symbol. They never mutate; each bind returns a new `InternalWyr` with a spread copy of the registry plus the new binding.

## Compile-Time Guarantees
- `Resolvable`, `ResolvableTuple`, and `ResolvableRecord` walk the declared dependency graph at the type level and reject missing or cyclic keys before runtime.
- Helper utilities (`Missing`, `MissingEval`, etc.) produce descriptive compiler errors so consumers see *which* key cannot be satisfied.

## Wiring Pipeline
1. `wire` collects the requested keys and recursively resolves their dependencies.
2. Each binding’s dependencies are resolved in parallel using promises; the promise is memoised so downstream nodes reuse the same instance.
3. The result is a promise-backed container that `wireTuple`, `wireRecord`, and `wire` unwrap into concrete service instances.

Because registries are immutable, multiple wiring operations can run concurrently without interfering.

## Snapshot Registries
`snapshot` materialises a subset of keys into a fresh registry by calling `wireTuple`, awaiting the results, and re-binding them as `toValue` nodes. The new registry contains only value bindings without dependency edges, which is ideal for tests or shipping dependency-free bundles.

## Composition
- `merge` spreads two registries into one, with later bindings overriding earlier ones for overlapping keys.
- Registries can be layered to model feature modules or environments; because bindings are data, it is trivial to diff or inspect the resulting graph.

## Runtime Determinism
All wiring flows through a single `wire` implementation that enforces:
- No hidden caches beyond the per-resolution memoisation.
- Stable topological order: independent branches resolve in parallel, but results are awaited in a predictable shape.
- Errors propagate with the key that failed, making debugging straight-forward.

This structure keeps wyr small, testable, and transparent—every behaviour is encoded as data transformation on registries rather than container mutation.
