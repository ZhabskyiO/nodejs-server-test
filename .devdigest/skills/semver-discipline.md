---
name: Semver Discipline
description: Decides which version bump a change requires — major, minor, or patch — and flags diffs whose declared version does not match what they actually changed. Covers the public API declaration, the zero-dot-x regime, packaging and runtime surfaces, behavioral changes, and deprecation as a two-step.
type: rubric
---

# Semver Discipline

Apply this rubric to any diff in an artifact that carries a version number others depend on: a
published package, a library, a service with a versioned interface, a schema, a plugin contract.

The other contract rubrics answer "is this change breaking?" This one answers the next question:
**what version number must this release carry, and does the diff actually declare it?**

A change that is correctly identified as breaking but shipped as a minor is still a defect. Consumers
using a range that permits minor upgrades will receive it automatically, and their build or runtime
will break without any action on their part. The version number is the only signal they get.

## 0. Scope, and the prerequisite nobody satisfies

In scope: any diff that changes the behavior or shape of a versioned artifact, together with the
manifest that declares its version.

Out of scope: internal applications that nothing depends on, code behind a private boundary,
anything never published or tagged.

**Before any of this works, the artifact must declare what its public API is.** A version number is
a promise about a specific surface, and if nobody wrote down which surface, the promise is empty.
The declaration can live in code, in exported entry points, or purely in documentation, but it must
exist.

When you cannot determine whether a changed symbol is public, that is itself the finding. Report it
once at SUGGESTION and say what is missing. Do not guess and then build a severity on the guess.

**Stability level scales everything below.** A package at 1.0 or above with a declared public API
gets the full severities. A surface marked beta gets one level lower. Alpha, experimental, internal,
or private surfaces carry no promise: report nothing about them. When no level is declared, treat
the surface as stable — an undeclared surface is one nobody agreed could change.

## 1. The decision procedure

Take a consumer written against the previous version. Change nothing on their side. Upgrade.

Ask three separate questions, in order:

1. **Does it still build?** Removed or renamed exports, changed signatures, new required arguments,
   tightened types, removed entry points. A build break is always MAJOR.
2. **Does it still run?** Same code compiles but now throws, returns a different shape, hits a
   removed route, fails validation that used to pass, or requires a runtime it does not have. A
   runtime break is always MAJOR.
3. **Does it still behave the same?** It builds and runs, but produces different output, different
   ordering, different defaults, different timing, or different errors. This is the hard case;
   section 5 covers it.

If all three answers are yes and the diff adds capability, it is MINOR.
If all three are yes and the diff only corrects a defect, it is PATCH.
If any answer is no, it is MAJOR. There is no fourth option and no partial credit.

Then check the diff's manifest. **A finding exists whenever the required bump and the declared bump
disagree.** If the version was not touched at all, that is the same defect: the release will inherit
whatever the previous number was.

## 2. What forces a MAJOR

### Symbols and signatures

- an exported symbol removed, renamed, or moved to a different entry point
- a required parameter added, or parameter order changed
- a parameter type narrowed, or a return type widened
- an exported type made stricter: a new required property, an optional property made required
- a member added to an interface or protocol that consumers implement, without a default
- a type parameter that gains an input position, making it invariant
- a symbol's kind changed: a value becoming a type only, a function becoming a class, a named
  export becoming a default one

### Values, defaults, and errors

- a default value changed
- an accepted input value set narrowed
- validation tightened so previously accepted input is rejected
- an error type, code, or class changed, or a case that used to succeed now failing
- a returned constant or discriminator value changed

### Packaging and distribution

This is the category most often missed, because none of it appears in the source code:

- an entry point or subpath removed, or the set of exported paths narrowed. **Introducing an
  explicit export map is itself a major change** unless every path that previously resolved is
  still listed, because anything reaching into an unlisted internal path stops resolving
- module format changed, or a dual-format package becoming single-format
- type declarations removed, relocated, or made unresolvable under a resolution mode that
  previously worked. Types are part of the public API; breaking them breaks consumers even when the
  runtime code is untouched
- the minimum runtime, language, or compiler version raised
- a supported platform, architecture, or environment dropped
- a peer dependency added, or its accepted range narrowed
- a bundled capability moved behind an opt-in flag

### Behavior

- output, ordering, or formatting changed in a way consumers can observe
- a synchronous operation becoming asynchronous, or the reverse
- a guarantee withdrawn: idempotency, ordering, atomicity, stability of identifiers

## 3. What is MINOR

- new exported symbols, types, or entry points
- new optional parameters, added last
- new optional properties on an input type
- new properties on an output type, when consumers ignore unknown ones
- a parameter type widened, or a return type narrowed
- a member added to an interface with a working default
- a new opt-in capability that is off unless requested
- **marking something deprecated.** Deprecation adds information and removes nothing; it is minor
  by definition. Only the removal is major
- a defect corrected where the previous behavior contradicted the documented contract, and no
  reasonable consumer could have depended on it

## 4. What is PATCH

- a defect corrected so that behavior now matches the documented contract
- performance improvements with no observable behavioral difference
- internal refactoring behind the public surface
- documentation, comments, and metadata that do not change what resolves

Note that a security fix is not automatically a patch. If closing the hole narrows what callers may
do, it is a breaking change that happens to be necessary. Ship it, and say so plainly in the
release notes, rather than disguising the break as a patch.

## 5. The third category: possibly-breaking

Not every change lands cleanly in one bucket. A rigorous treatment of this problem recognizes a
third class: changes that *can* break a consumer, where the probability is low enough that
maintainers accept the risk rather than force a major.

Typical members:

- adding a symbol whose name may collide with something a consumer already defines or imports
  broadly
- adding a defaulted member to an interface, where the name may collide with an existing one
- raising a minimum runtime version, which is breaking for anyone unable to upgrade but is
  conventionally treated as minor
- adding a dependency, which can perturb resolution for consumers with tight constraints
- introducing a new warning or lint that fails builds configured to treat warnings as errors

Treat these as **WARNING, with a recommendation, not a verdict.** Say what could break, estimate
who is exposed, and let the maintainer decide. The point of naming this category is to stop two
failure modes at once: shipping a real break as a minor, and blocking a release over a theoretical
one.

The distinguishing question is not "could this break someone?" — under enough usage the answer is
always yes. It is **"would a reasonable consumer following the documented contract break?"**

## 6. Below 1.0 is a different regime

Under a zero major version, anything may change at any time and the public surface is explicitly not
stable. So a breaking change does not force a bump to 1.0.

But the convention that fills the gap has a sharp edge worth knowing, because the dominant range
operator does not mean the same thing on both sides of 1.0. The caret permits changes that do not
modify the leftmost non-zero element:

- at `^1.2.3`, a consumer accepts every later 1.x. A minor reaches everyone automatically.
- at `^0.2.3`, a consumer accepts only later 0.2.x. A bump to 0.3.0 reaches **nobody** automatically.
- at `^0.0.3`, a consumer accepts nothing further at all.

The practical consequence: **below 1.0, the minor position acts as the major position.** A breaking
change goes in the minor slot, and consumers are protected by default. This is why breaking changes
in 0.x releases are tolerable, and it stops being true the moment the package hits 1.0.

Two things to flag:

- a breaking change in a 0.x package released as a **patch** bump. That does reach consumers
  automatically, and it is a real defect even below 1.0.
- a package at 0.x that clearly has dependents and a stable surface. Recommend 1.0 at SUGGESTION;
  staying at 0.x indefinitely to avoid the discipline is a smell, not a strategy.

## 7. Behavioral change, and the limit of the whole system

With enough consumers, every observable behavior of a system is depended on by somebody, whether or
not it was ever promised. Undocumented output ordering, an error message's exact wording, timing,
the precise shape of a log line, even a bug — all of it becomes an implicit contract.

Taken literally this makes every change breaking, which would make versioning useless. The
resolution is that **the documented contract is what the version number covers.** Correcting
behavior so it matches the spec is a fix. Changing behavior the spec guaranteed is a break.

So when a diff changes behavior, ask in this order:

1. Was the old behavior documented or otherwise promised? If yes, changing it is MAJOR.
2. Did the old behavior contradict the documentation? If yes, this is a fix: PATCH, and mention the
   change in the release notes anyway.
3. Was the behavior simply unspecified? Judgment call. Weight it by how observable it was and how
   likely consumers depended on it. Unspecified but highly visible — ordering of a returned list,
   the format of an identifier — should be treated as MAJOR in practice.

Undocumented behavior that consumers plainly rely on is not a licence to change it freely. It is a
sign the documentation is incomplete.

## 8. Deprecation is the two-step, and it is not optional

The intended path for removing anything:

1. Update the documentation to say what is going away and what replaces it.
2. Release a **minor** with the deprecation marker in place, and keep the old thing working.
3. Remove it in the next **major**.

A removal that never had a deprecation release is a finding on its own, even when the version bump
is correctly major. Consumers get no warning window and no overlap in which both paths work.

Every marker must state the condition or release for removal. "Deprecated" alone gives consumers
nothing to plan against.

## 9. Living with multiple majors

A major version is a new artifact, not an edit to the old one. Consumers must be able to move on
their own schedule, which means:

- the new major is distinguishable at the point of use — a different name, a different path, or a
  different declared version, so both can coexist during migration
- the previous major continues to receive fixes for a stated window
- a migration guide exists that names every break and its replacement
- automated migration is provided where the change is mechanical

An accidental break already released as a minor is fixed the same way: restore compatibility and
release a corrected minor immediately, then do the break properly as a major. Do not leave the
broken minor as the current release and document around it.

## 10. Worked examples

Each pair shows the wrong version decision and the right one.

### A new required option

```diff
  // WRONG - shipped as 2.4.0. Every existing caller omits `workspace` and now
  // fails at runtime. A minor reaches all of them automatically.
  export function createClient(options: {
    endpoint: string,
+   workspace: string,
  })
```

```diff
  // RIGHT - either make it optional and stay MINOR at 2.4.0 ...
  export function createClient(options: {
    endpoint: string,
+   workspace?: string,
  })

  // ... or keep it required and release 3.0.0 with a migration note.
```

### Adding an export map

```diff
  // WRONG - shipped as 1.6.0. Consumers importing "pkg/lib/format" have done
  // so for years. Nothing in the source changed, so this looks like packaging
  // housekeeping, but every unlisted path now fails to resolve.
  {
    "name": "pkg",
+   "exports": { ".": "./dist/index.js" }
  }
```

```diff
  // RIGHT - list every path that previously resolved, and it stays MINOR.
  {
    "name": "pkg",
+   "exports": {
+     ".": "./dist/index.js",
+     "./lib/format": "./dist/lib/format.js"
+   }
  }
```

### Raising the minimum runtime

```diff
  // POSSIBLY-BREAKING - conventionally a minor, but it is a hard break for
  // anyone pinned to the old runtime. Report it, recommend, do not block.
  {
-   "engines": { "node": ">=18" }
+   "engines": { "node": ">=22" }
  }
```

### Fixing a defect that consumers relied on

```diff
  // The old code returned results in insertion order. Nothing documented it.
  // Consumers observed it and depended on it.
- return Object.values(index)
+ return Object.values(index).sort(byName)
```

```
  // WRONG as 3.1.4 (patch), if ordering was documented or plainly observable.
  // RIGHT as 4.0.0, or as 3.2.0 with the sort behind an opt-in flag and the
  // old order kept as the default until the next major.
```

### Deprecating rather than removing

```diff
  // WRONG - shipped as 5.0.0. The bump is correct, but consumers had no
  // release in which both paths worked, so there is no migration window.
- export function parseConfig(raw: string): Config
+ export function loadConfig(raw: string): Config
```

```diff
  // RIGHT - 4.3.0 (MINOR) ships both, with the old one marked. 5.0.0 removes it.
  /** @deprecated use loadConfig. Removed in 5.0.0. */
  export function parseConfig(raw: string): Config
+ export function loadConfig(raw: string): Config
```

### Below 1.0

```diff
  // WRONG - a breaking change released as 0.4.2 (patch). Consumers on ^0.4.1
  // receive it automatically and break.
  // RIGHT - release it as 0.5.0. Under a zero major, the minor slot acts as
  // the major slot, and ^0.4.1 will not cross it.
```

## 11. Release hygiene that must accompany a major

When the diff declares a major, check these too. Each missing item is a WARNING:

- release notes enumerate every break, not just the headline one
- a migration guide gives the replacement for each removed or changed item
- each removal had a prior deprecation release
- the previous major has a stated support window
- the version was bumped in every place that declares it, consistently
- any lockfile, published range, or downstream manifest inside the same repository is updated

## 12. Do NOT flag

- Additions: new exports, new optional parameters added last, new optional properties, new opt-in
  capabilities.
- Widening an input or narrowing an output. Both move toward a stronger promise.
- Changes to code behind a private boundary, internal helpers, or anything the declared public API
  excludes.
- Breaking changes in a 0.x package released under a **minor** bump. That is the correct convention.
- Anything alpha, experimental, internal, or private, at any version.
- A deprecation marker added without a removal. That is the prescribed first step; approve it.
- A major bump that looks larger than necessary. Over-bumping is a maintainer's prerogative and
  costs consumers nothing but effort.
- Version bumps in a lockfile or a dependency range that do not change the artifact's own surface.
- Documentation, comment, test, and build-configuration changes that do not alter what resolves or
  what runs.
- A theoretical break with no plausible consumer, unless it fits section 5, in which case report it
  as a recommendation rather than a defect.

## 13. Reporting

Every finding must contain, in this order:

1. The exact changed line, quoted from the diff.
2. Which of the three questions in section 1 it fails — build, run, or behave — stated explicitly.
   If it fails none of them and this is a section 5 judgment call, say that instead.
3. The version the diff declares, and the version this change requires.
4. The alternative: either the compatible form of the change that would keep the smaller bump, or
   the deprecation step that should precede it.

Severity follows the gap between declared and required. A breaking change shipped as patch or minor
is CRITICAL. A missing deprecation step, or a possibly-breaking change shipped without a note, is
WARNING. Release-hygiene gaps and an undeclared public API are SUGGESTION.

If you cannot quote a line, there is no finding. One finding per changed element, reported at the
definition, not once per call site.
