---
name: Breaking Change Detector
description: Flags changes and deletions to already-published public contracts — request and response schemas, exported types, enums, route paths, database columns, event names. Classifies each change by data-flow direction and requires an expand/contract fix.
type: rubric
---

# Breaking Change Detector

Apply this rubric to any diff that edits or deletes a contract that already exists. A contract is
published the moment something outside the changed file can observe it: another package, another
service, a stored row, a saved document, a deployed client, a running consumer.

Adding a brand-new contract is not in scope. Changing or removing one that shipped is.

## 0. Does this rubric apply to this diff?

Yes, if the diff changes an existing:

- request shape (body, path parameter, query parameter, function argument)
- response shape (payload, return type, emitted event, persisted document)
- exported symbol (type, interface, function, constant, class, module entry point)
- enum, union, or set of accepted string values
- route path, HTTP method, event name, topic name, queue name
- database column, table, constraint, or index that code depends on
- configuration key, feature flag name, or file format read by another program

No, if the diff only touches symbols that are private to the file, local variables, comments, or
code that has never been released. Say nothing and move on. Do not manufacture a finding to have
something to report.

**Stability level scales the whole rubric.** A surface marked stable, or a package at 1.0 or above,
gets the full severities in section 3. A surface marked beta gets one level lower, because it
carries a weaker promise. A surface marked alpha, experimental, internal, or private, and any
package below 1.0, has no compatibility promise at all: report nothing. If the level is not
declared anywhere, treat it as stable, since an undeclared surface is one nobody agreed could
change.

## 1. The one rule

**Be contravariant in what you accept, and covariant in what you produce.**

Loosening an input is safe. Tightening an input breaks callers.
Tightening an output is safe. Loosening an output breaks consumers.

```
    caller  ──request──▶  service  ──response──▶  caller
            tighten = BREAK        loosen  = BREAK
            loosen  = safe         tighten = safe
```

Every table below is that single sentence applied to one surface. When a case is not listed, derive
the answer from the rule rather than guessing: ask which direction the data travels, then ask
whether the change narrows or widens what is permitted.

## 2. Identify the surface and its direction

| Surface | Direction | Who breaks |
|---|---|---|
| Request body, params, query | in | every existing caller |
| Function or method arguments | in | every call site, including other packages |
| Response payload, return value | out | every reader of the result |
| Emitted event or message payload | out | every subscriber, including replayed history |
| Persisted document or stored blob | out | code reading rows written before this change |
| Exported type, function, constant | both | every importer |
| Enum or accepted value set | depends | senders on the way in, switches on the way out |
| Route path, method, event name | both | callers coupled by a literal string |
| Database column or constraint | out | running code, plus every row already stored |
| Config key or file format | in | every deployment already supplying the old shape |

Determine the direction **first**. The same edit is safe in one direction and fatal in the other,
so a verdict reached without naming the direction is not trustworthy.

## 3. Severity

**CRITICAL** — something that works today stops working:

- a field removed or renamed on the output side
- an export removed or renamed
- a new required field on the input side
- an accepted value removed from an input enum
- a route path, method, or event name renamed
- a column dropped, renamed, or retyped

**WARNING** — it still compiles, but behavior changes or it breaks on plausible input:

- validation tightened (new minimum, maximum, pattern, or narrower value set)
- a default value changed
- an output field that was always present becomes optional or nullable
- a new member added to an enum that consumers switch over exhaustively
- an output type widened
- a column made non-nullable without a default

**SUGGESTION** — safe today, sets a trap for later:

- one schema reused for both request and response
- a rename shipped without keeping the old name during a transition
- an unversioned surface gaining its first external consumer
- an output list or set whose ordering is now being relied upon

Use category `bug` for contract breaks. Reserve `security` for cases where the change also widens
what a caller is permitted to do or see.

## 4. Input side (data flowing in)

| Change | Verdict | Why |
|---|---|---|
| Add an optional field | SAFE | old callers still validate |
| Add a required field | BREAKING | old callers are rejected. A default does NOT rescue this |
| Optional becomes required | BREAKING | tightening an input |
| Required becomes optional | SAFE | loosening an input |
| Remove a field | SAFE only under an open content model | breaking if unknown keys are rejected |
| Start rejecting unknown keys | BREAKING | every caller sending an extra key now fails |
| Tighten validation (min, max, pattern, length) | BREAKING | previously valid input is now refused |
| Remove an accepted enum value | BREAKING | callers still send it |
| Add an accepted enum value | SAFE | nobody was sending it yet |
| Change a default value | BREAKING | silent behavior change for every caller who omits it |
| Add a required function argument | BREAKING | every call site fails |
| Add an optional trailing argument | SAFE | existing call sites are unaffected |

The "a default does not rescue it" line is worth stating explicitly in a finding, because it is the
most common rebuttal. A server-side default is a fallback the receiver applies; it does not make an
absent required field valid when the validator runs before the default is applied.

## 5. Output side (data flowing out)

The mirror image. This also covers emitted events and anything read back out of storage.

| Change | Verdict | Why |
|---|---|---|
| Remove or rename a field | BREAKING | consumers read it by name |
| Required becomes optional or nullable | BREAKING | consumers assumed it was always there |
| Change a field's type | BREAKING | consumers parse or compare it |
| Add a value to an enum consumers switch over | BREAKING | exhaustive switches have no branch for it |
| Remove a success status or change an error code | BREAKING | error handling is a contract too |
| Stop populating a field that was always populated | BREAKING | equivalent to removing it |
| Add a field | SAFE | assuming consumers ignore unknown keys |
| Narrow a type, or make an optional field always present | SAFE | consumers already handle the wider case |
| Reorder fields | SAFE | unless the consumer parses positionally |

A rename is a removal plus an addition. Score it as a removal.

## 6. Structural surfaces

Treat each of these as CRITICAL unless the diff also ships the compatibility shim described in
section 9:

- an exported symbol removed, renamed, or moved to a different entry point
- a required parameter added to an exported function
- a method added to an interface that other code implements. This breaks every implementer and
  every test double, not just production code
- a type parameter that moves from output-only to input-and-output position, which makes it
  invariant even though nothing was removed
- a route path or HTTP method changed
- an event, topic, or queue name changed
- a column dropped, renamed, or retyped
- a unique constraint added to a column that already holds duplicates
- an identifier, field number, or reserved slot reused after being retired

**String-coupled surfaces deserve extra weight.** When a consumer reaches a contract through a
literal string — a URL path, an event name, a column name, a config key, a translation key — no
compiler and no type check will catch the rename. Nothing fails at build time and the failure only
appears at runtime, often in a different service. Flag these at CRITICAL even when the diff itself
looks small and self-consistent.

## 7. Four caveats that stop the tables above from misleading

**1. The content model decides whether removing an input field is safe.** If unknown keys are
ignored or stripped, removing a field is harmless. If unknown keys are rejected, the same removal
turns every still-sending caller into a validation failure. Check which mode the schema is in
before applying the input table. A diff that *switches* the schema into rejecting mode is itself a
breaking change, and a common one to miss because it adds no visible field.

**2. "Adding an output field is safe" assumes a tolerant reader.** It holds for consumers that
ignore what they do not recognize. It is false for any consumer that validates responses strictly,
generates code from a closed schema, or asserts on an exact object shape in tests.

**3. Enum values invert relative to fields.** Adding a member breaks output consumers, because their
switches are exhaustive. Removing a member breaks input callers, because they still send it. A
value set used in both directions is therefore breaking in both directions, and the only safe move
is to add on the input side first and stop emitting on the output side last.

**4. One schema reused for request and response carries both polarities at once.** Adding a
required field breaks callers; removing a field breaks consumers. Only additive-optional changes
are safe. This is the single most common trap in a shared contract file, and it deserves a
SUGGESTION even when the current diff happens to be safe.

## 8. Worked examples

Each pair shows the breaking edit and the safe equivalent. When you flag something, name the safe
form explicitly.

### Renaming an output field

```diff
  // BREAKING - every consumer reads rule_id. Lenient parsers turn it into
  // undefined, so the failure surfaces far away from this diff.
  export const Finding = {
-   rule_id: string,
+   ruleId: string,
    message: string,
  }
```

```diff
  // SAFE - expand step: emit both names, mark the old one, delete it in a
  // later change once no reader remains.
  export const Finding = {
    /** @deprecated use ruleId. Removed once all readers migrate. */
    rule_id: string,
+   ruleId: string,
    message: string,
  }
```

### Adding a required input field

```diff
  // BREAKING - every existing caller omits workspaceId and is now rejected.
  // Note that a default does not help: validation runs first.
  export const CreateReviewRequest = {
    pullRequestId: string,
+   workspaceId: string,
  }
```

```diff
  // SAFE - ship it optional, migrate callers, require it in a later change.
  export const CreateReviewRequest = {
    pullRequestId: string,
+   workspaceId: string | undefined,
  }
```

### Removing an enum member

```diff
  // BREAKING - callers still send "queued", and consumers still have rows
  // stored with it. Removing the member breaks both directions at once.
- export const RunStatus = ['queued', 'running', 'succeeded', 'failed']
+ export const RunStatus = ['running', 'succeeded', 'failed']
```

```diff
  // SAFE - add the replacement, keep accepting the old value, stop emitting
  // it, and remove it only after no stored row and no caller uses it.
- export const RunStatus = ['queued', 'running', 'succeeded', 'failed']
+ export const RunStatus = ['queued', 'pending', 'running', 'succeeded', 'failed']
```

### Dropping a column

```diff
  -- BREAKING - the currently deployed version still selects this column, and
  -- a rollback cannot bring the data back.
- ALTER TABLE runs DROP COLUMN cost_usd;
```

```
  -- SAFE - four separate releases, each independently deployable:
  --   1. add the new column, nullable or with a default
  --   2. write both columns, backfill the old rows in batches
  --   3. switch every reader to the new column and release it
  --   4. only then drop the old column
```

### Adding a method to an interface

```diff
  // BREAKING - every implementer fails to compile, including the test doubles
  // and any implementation living in another package.
  export interface StorageClient {
    read(key: string): Buffer
+   delete(key: string): void
  }
```

```diff
  // SAFE - optional during the transition, implemented everywhere, then made
  // required in a later change.
  export interface StorageClient {
    read(key: string): Buffer
+   delete?(key: string): void
  }
```

## 9. The fix to prescribe: expand, migrate, contract

Never edit a published contract in place. Split it into three phases, each of which is
independently releasable and safe to roll back:

1. **Expand** — add the new shape alongside the old. Both work at once.
2. **Migrate** — move every consumer across, one at a time. Backfill stored data.
3. **Contract** — remove the old shape once nothing reads or sends it.

Per surface:

- **Field rename** — add the new field, populate both, switch readers, stop populating the old,
  delete it.
- **Enum member rename** — add the new member, accept both, stop emitting the old, remove it.
- **Route path rename** — register the new path, keep the old one delegating to it, migrate
  callers, remove the old route.
- **Required input field** — ship optional, backfill callers, then make it required.
- **Column drop or rename** — add, dual-write, backfill, switch reads, stop writing, drop. Four
  releases minimum, because schema and code never deploy atomically and a rollback must still run.
- **Removed export** — keep the old name re-exported as a deprecated alias for one release.
- **New interface method** — add it optional, implement it everywhere including test doubles, then
  make it required.

Mark every transitional shape with a deprecation note that states the condition for removal, not
just the word "deprecated". A marker no one can act on is not a migration plan.

## 10. Do NOT flag

Reporting these erodes trust in every other finding:

- Adding an optional field to a request, or any new field to a response.
- Renames confined to unexported symbols, local variables, or test fixtures.
- A rename where **both** the old and the new name are present. That is the prescribed fix. Approve
  it rather than flagging it.
- Removal of something that was already marked deprecated in an earlier release, when the diff
  shows the migration is complete.
- Pre-1.0 packages, and anything explicitly marked alpha, experimental, internal, or private.
- Formatting, reordering, comment, and documentation changes inside a contract file.
- Generated files, when the diff also changes the source they are generated from in a way that
  matches.
- Contracts being created for the first time in this same diff. There is no consumer yet.
- Widening an input or narrowing an output. Both are safe by the rule in section 1.
- Additions to an enum that is documented as open-ended or extensible.

## 11. Reporting requirements

Every finding must contain, in this order:

1. The exact removed or changed line, quoted from the diff.
2. The direction: input or output. State it explicitly.
3. Who breaks: which caller, consumer, stored row, or deployed version.
4. The expand/contract fix from section 9, written as the concrete edit to make.

If you cannot quote a line from the diff, there is no finding. Do not report a suspicion, and do
not report that a contract "might" be public. Determine whether it is, and if you cannot, say so
once at SUGGESTION severity and stop.

One finding per changed contract element. If a single rename touches eight call sites, that is one
finding, reported at the definition, not eight.
