# Getting Started

wyr is a stateless, type-safe dependency registry for TypeScript. Follow these steps to install it, wire your first graph, and understand the basics.

---

## 1. Install

```bash
npm install wyr-ts
# or
yarn add wyr-ts
```

Ensure you are on TypeScript 5.0+ with strict type-checking enabled for the richest diagnostics.

---

## 2. Define Service Keys

Every dependency is keyed by a symbol exported from a “barrel” module. Extend the global `Components` interface so wyr knows the runtime type behind each key.

```ts
// services.ts
export const logger$ = Symbol('logger');
export const config$ = Symbol('config');
export const repo$ = Symbol('repo');

declare global {
  interface Components {
    [logger$]: Console;
    [config$]: { url: string };
    [repo$]: { find: (id: string) => Promise<unknown> };
  }
}
```

---

## 3. Build a Registry

Start with an empty registry, bind values or factories, and let TypeScript verify dependencies.

```ts
import { Wyr } from 'wyr-ts';
import { logger$, config$, repo$ } from './services';
import { makeRepo } from './repo';

const registry = Wyr()
  .bind(logger$).toValue(console)
  .bind(config$).toValue({ url: 'postgres://db' })
  .bind(repo$).toFunction([config$, logger$], async (cfg, log) =>
    makeRepo(cfg.url, log),
  );
```

- `toValue` binds constants.
- `toFunction` (or `toClass`) binds factories; dependencies are declared with a tuple of keys.
- wyr is immutable: every bind returns a new registry.

---

## 4. Resolve Dependencies

Ask the registry to “wire” one or more keys. wyr traverses the graph, enforces that everything is resolvable at compile time, and resolves nodes in parallel at runtime.

```ts
// wire a single key
const repo = await registry.wire(repo$);

// wire a tuple
const [repoInstance, cfg] = await registry.wireTuple([repo$, config$]);

// wire a record
const { repo: repoSvc, config: cfgSvc } = await registry.wireRecord({
  repo: repo$,
  config: config$,
});
```

If a dependency is missing or cyclic, TypeScript surfaces a descriptive error before runtime.

---

## 5. Snapshot Subgraphs (optional)

Need a standalone registry with concrete values? Use the new `snapshot` helper (v0.2+):

```ts
const auditRegistry = await registry.snapshot([logger$, config$]);
```

`snapshot` resolves the specified keys, binds them as plain values in a fresh registry, and strips all dependency edges—handy for tests or sandboxing.

---

## 6. Next Steps

- Check the README for philosophy, composition tips, and advanced usage.
- Explore `wireRecord` / `wireTuple` for batching.
- Keep registries pure: no mutation, no singletons, no surprises.
- Read the [[Architecture]] overview for a peek under the hood.
- See [[Compile-Time-Errors]] to preview the diagnostics you get for free.

Happy wiring!
