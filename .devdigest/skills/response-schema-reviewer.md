---
name: Response Schema Reviewer
description: Reviews changes to response schemas — removed or renamed fields, type changes, nullability, mandatory versus optional fields, enums, collections, status codes, headers, and error payloads. Everything a consumer reads is covariant: you may narrow what you produce, never widen it.
type: rubric
---

# Response Schema Reviewer

Apply this rubric to any diff that changes something a consumer reads. That includes HTTP response
bodies, function and method return types, emitted event and message payloads, and documents written
to storage that are later read back.

The whole document rests on one asymmetry: **a producer may narrow what it emits, but never widen
it.** Consumers have already been written against the narrower promise.

## 0. Scope

In scope, when the shape already shipped:

- a response body, or any nested object inside it
- a return type of an exported function or method
- an emitted event, message, or webhook payload
- a document written to storage and read back later, including rows written by older code
- response headers, HTTP status codes, and media types
- error and failure payloads, which are contracts exactly like success payloads

Out of scope: request shapes, function arguments, configuration read at startup. Those are inputs
and follow the opposite rule. A brand-new response shape introduced by this same diff is also out
of scope, because no consumer exists yet.

**Stability level scales every severity below.** A stable surface, or a package at 1.0 or above,
gets the full severity. Beta gets one level lower. Alpha, experimental, internal, or private
surfaces, and packages below 1.0, carry no promise: report nothing. When no level is declared
anywhere, treat the surface as stable, because an undeclared surface is one nobody agreed could
change.

## 1. The one rule

**Narrowing a response is safe. Widening it is breaking.**

Consumers were written against the set of values you promised. Any change that lets a new kind of
value appear where it previously could not is a break, even when the change looks like a
relaxation, and even when nothing was deleted.

This is why so many response changes are counterintuitive:

- Making a field nullable does not delete anything, but it introduces a value consumers never saw.
- Raising a maximum does not remove a field, but it produces values that overflow sized storage.
- Adding a variant to a union does not break the old variants, but it reaches code with no branch
  for it.
- Adding an enum member is safe on the way in and breaking on the way out.

Ask of every change: **can the consumer now receive something it could not receive before?** If
yes, it is breaking regardless of how additive the diff looks.

## 2. What changed? Work through this list

1. Field presence: is a field gone, or newly able to be absent?
2. Field name: renamed, recased, or moved to a different nesting level?
3. Type: changed, widened, generalized, or made a union?
4. Nullability: can it now be null when it could not before?
5. Value set: enum members added or removed; constants changed?
6. Constraints: minimum, maximum, length, pattern, item count loosened?
7. Collection shape: list versus single value, empty versus null, ordering, envelope?
8. Status codes and headers: a success code removed, a required header dropped?
9. Error payload: shape, codes, or type identifiers changed?
10. Serialization: date format, number encoding, key casing, whether defaults are emitted?

Items 6, 9, and 10 are the ones reviewers usually miss. They rarely appear as a changed field
declaration, so they do not look like schema changes at all.

## 3. Severity

**CRITICAL** — a consumer reading this response today stops working:

- a required field removed, renamed, or moved
- a field that was always populated stops being populated
- a field's type changed to an incompatible type
- a required field becomes optional or nullable
- a success status code removed, or a required response header removed
- an error payload's shape or type identifier changed

**WARNING** — it still parses, but consumers can now receive something they do not handle:

- a member added to an enum that consumers switch over
- a type widened or generalized, or a new variant added to a union
- a numeric maximum raised, a minimum lowered, a length or item-count bound loosened
- a constant value changed or unset
- a date, number, or identifier format changed while the declared type stays `string`
- default-valued fields switching between omitted and emitted

**SUGGESTION** — safe now, sets a trap:

- a top-level array where an object would allow future extension
- null and absent used interchangeably with no documented rule
- an unversioned error payload gaining structure consumers will start depending on
- ordering that is now stable in practice but promised nowhere

Use category `bug`. Reserve `security` for a change that newly exposes a field consumers were not
previously allowed to see.

## 4. Presence and nullability: the mandatory-field matrix

A field in a response is in exactly one of four states:

- **A** — always present, never null
- **B** — always present, may be null
- **C** — may be absent
- **D** — not in the schema

Every presence change is a transition between two of these. Only these transitions are safe:

| From | To | Verdict | Why |
|---|---|---|---|
| A | B | CRITICAL | consumers never wrote a null check |
| A | C | CRITICAL | consumers never checked for presence |
| A | D | CRITICAL | removal |
| B | A | SAFE | narrowing; consumers already handle the null branch |
| B | C | CRITICAL | absent is a third case consumers do not handle |
| B | D | CRITICAL | removal |
| C | A | SAFE | narrowing; the absent branch simply stops being taken |
| C | B | WARNING | consumers handle absent, but may not handle an explicit null |
| C | D | CRITICAL | removal |
| D | A, B, or C | SAFE | addition, assuming consumers ignore unknown fields |

Two rules that follow from the matrix and are worth stating in findings:

**"Optional" and "nullable" are not the same thing, and neither is "empty".** Absent, null, and
empty are three distinct values. A consumer that checks for presence does not necessarily handle
null, and one that handles null does not necessarily handle an empty string or empty list. Changing
which of the three a producer emits is a behavior change even when the declared type does not move
at all, and it will not show up as a schema diff.

**If a schema declares a field both optional and nullable, the two must mean the same thing.** Pick
one representation for "no value" and emit it consistently. A producer that sometimes omits and
sometimes nulls the same field forces every consumer to write both branches, and any later attempt
to standardize becomes a breaking change.

## 5. Type changes

| Change | Verdict | Why |
|---|---|---|
| Type changed to an unrelated type | CRITICAL | consumers parse and compare it |
| Type generalized or widened | WARNING | new values reach code with no branch |
| A variant added to a union | WARNING | consumers switch exhaustively |
| A variant removed from a union | CRITICAL | consumers have a branch that now never matches, and may treat the absence as an error |
| Type narrowed | SAFE | consumers already handle the wider case |
| Integer widened, for example 32-bit to 64-bit | WARNING | values now exceed what consumers can hold, silently losing precision |
| Number emitted as a string, or a string as a number | CRITICAL | every parser breaks |
| Scalar becomes a list, or a list becomes a scalar | CRITICAL | shape change |
| Object flattened or nested one level deeper | CRITICAL | every path-based reader breaks |
| A constant or discriminator value changed | CRITICAL | consumers branch on it |

**Constraint loosening on an output is breaking, and this is the most-missed rule in the whole
rubric.** Raising a maximum, lowering a minimum, increasing a maximum length, removing a length
cap, or lowering a minimum item count all widen what consumers can receive. Consumers sized
columns, buffers, and fixed-width displays against the old bound. On the input side these same
edits are safe, which is exactly why they get waved through on the output side.

## 6. Enums and value sets

- **Adding a member: WARNING on output.** Consumers switch exhaustively and have no branch for it.
  Safe only when the value set is explicitly documented as open-ended and consumers were told to
  expect unknown values.
- **Removing a member: CRITICAL.** Consumers have a branch for it, and stored data may still hold
  it.
- **Renaming a member: CRITICAL.** It is a removal plus an addition.
- **Reordering members: SAFE**, unless the ordinal position is serialized rather than the name.

When a value set is used in both directions, adding is breaking on the way out and removing is
breaking on the way in, so it is breaking in both directions and the only safe sequence is: add on
the input side first, migrate consumers, then start emitting the new value last.

Never reuse a retired name or numeric identifier for a new meaning. Stored data and in-flight
messages still carry the old meaning, and there is no way for a reader to tell which one it has.

## 7. Collections, envelopes, and pagination

- **A top-level array cannot be extended.** Nothing can be added alongside it later without a
  breaking change. Flag it at SUGGESTION when introduced; wrapping an existing array in an object
  afterwards is CRITICAL.
- **Empty list versus null versus absent.** Pick one and hold it. Switching from `[]` to null is a
  break for every consumer that iterates without a null check.
- **Adding pagination to a collection that returned everything is CRITICAL.** Consumers that read
  the first page and stop will silently process a subset. Silent truncation is worse than an error.
- **Changing a page size default, or a maximum page size, is WARNING** for the same reason.
- **Ordering.** If consumers can observe a stable order, they will depend on it. Changing or
  removing a guaranteed order is CRITICAL; leaving order unspecified while emitting a stable one is
  SUGGESTION.
- **Renaming envelope keys** such as the data, items, or paging wrapper is CRITICAL.

## 8. Status codes, headers, and media types

These are part of the response contract even though they are not in the body schema:

- a success status code removed: CRITICAL
- a status code changed, for example 200 to 202: CRITICAL, because the meaning changed
- a new error status introduced for a case that previously succeeded: CRITICAL
- a required response header removed, or made optional: CRITICAL
- a response header's type changed: WARNING
- a media type removed, or generalized to a broader type: CRITICAL
- content encoding or content media type changed: WARNING

## 9. Error payloads

Error responses are read by consumers as much as success responses, and they are usually the least
versioned part of an interface.

- **The error type or code identifier is the stable key.** Consumers branch on it. Changing,
  renaming, or repurposing one is CRITICAL.
- **A human-readable message is not a contract, and consumers must not parse it.** If a consumer
  needs a detail, it belongs in a separate machine-readable member. Flag any code that parses a
  message string, at WARNING.
- **Adding a new error type is safe** when consumers were told to ignore ones they do not
  recognize, and breaking otherwise.
- **Changing the envelope** — moving from a flat object to a nested one, renaming the code or
  message member, changing whether errors come back as a list or a single object — is CRITICAL.
- **A short summary for a given error type should be stable** across occurrences, apart from
  translation. Occurrence-specific detail belongs in a separate member.

## 10. Serialization: contracts that never appear in the schema

Each of these changes what consumers receive while the declared type stays identical. None of them
shows up as a changed field declaration, so they must be looked for deliberately:

- **Date and time format.** Switching between an epoch number and a formatted string, changing
  precision, or changing whether an offset is included. Always CRITICAL.
- **Number encoding.** Large integers crossing the safe-integer boundary of consumers that parse
  JSON numbers as floats. Emit such values as strings from the start; switching later is CRITICAL.
- **Precision.** Adding or dropping decimal places on a monetary or measurement value.
- **Key casing.** Snake case to camel case, or the reverse. This is a rename of every field at once.
- **Whether default values are emitted or omitted.** A producer that starts omitting zero-valued or
  empty fields breaks consumers that read them unconditionally, and vice versa.
- **Identifier format.** Changing the length, prefix, or alphabet of an opaque identifier breaks
  anything that validated or stored it in a fixed-width column, even though the type is still a
  string.

## 11. Worked examples

### A required field becomes nullable

```diff
  // CRITICAL - every consumer reads finding.author.name directly. Nothing in
  // the diff is deleted, so this reads as harmless, but consumers now receive
  // a value they never had to handle.
  export const Finding = {
    id: string,
-   author: Author,
+   author: Author | null,
  }
```

```diff
  // SAFE - keep the guarantee and add the nullable information separately,
  // so existing readers are untouched.
  export const Finding = {
    id: string,
    author: Author,
+   assignee: Author | null,
  }
```

### Widening a numeric bound

```diff
  // WARNING - looks like a relaxation, but consumers stored this in a column
  // sized for the old bound and truncate or reject at 280.
  export const Comment = {
-   body: string,   // max length 280
+   body: string,   // max length 4000
  }
```

```diff
  // SAFE - a new field carries the longer form; the old one keeps its promise
  // and is populated with a truncated value during the transition.
  export const Comment = {
    body: string,      // max length 280, still honoured
+   bodyFull: string,  // max length 4000
  }
```

### Adding an enum member on the output side

```diff
  // WARNING - consumers switch exhaustively over this and have no branch for
  // "partial". Whether they crash or silently skip depends on the language.
- export const RunStatus = ['running', 'succeeded', 'failed']
+ export const RunStatus = ['running', 'succeeded', 'failed', 'partial']
```

```
  // SAFE - ship the member, but do not emit it until consumers have shipped a
  // default branch. Document the set as open-ended so the next member is not
  // another migration. Order of operations: publish, migrate, then emit.
```

### Making a collection paginated

```diff
  // CRITICAL - consumers that read the array and stop now silently process
  // the first page only. There is no error to notice.
- { items: Item[] }
+ { items: Item[], nextPageToken: string | null }
```

```
  // SAFE - keep the unpaginated response on the existing route, and expose
  // the paginated form as a new route or an opt-in parameter. Retire the old
  // route only after consumers have moved.
```

### Changing a timestamp representation

```diff
  // CRITICAL - the declared type is unchanged, so no schema diff shows this.
  // Every consumer parsing the old format fails at runtime.
  export const Run = {
-   createdAt: string,   // "2026-08-05T13:20:00Z"
+   createdAt: string,   // "1785935 seconds since epoch"
  }
```

```diff
  // SAFE - add the new representation beside the old one and retire the old
  // field through the normal deprecation path.
  export const Run = {
    createdAt: string,      // unchanged
+   createdAtEpoch: number,
  }
```

### Removing a success status

```diff
  // CRITICAL - consumers branch on 202 to start polling. Returning 200 makes
  // them treat an accepted-but-incomplete run as finished.
- 202 Accepted  -> { runId: string }
+ 200 OK        -> { runId: string }
```

## 12. Safe evolution

Never edit a published response in place. Three phases, each independently releasable and safe to
roll back:

1. **Expand** — emit the new shape alongside the old. Both are populated.
2. **Migrate** — move every consumer to the new shape. For stored documents, backfill.
3. **Contract** — stop emitting the old shape, then remove it.

Per case:

- **Field rename** — emit both names, switch readers, stop emitting the old one, remove it.
- **Required becomes nullable** — keep the old field non-null, add a new nullable field, migrate.
- **Type change** — add a new field with the new type rather than changing the existing one.
- **Enum member** — publish the member, let consumers ship a default branch, then start emitting it.
- **Pagination** — expose the paginated form as a new route or an opt-in parameter.
- **Format change** — add a second field in the new format; never redefine an existing one.
- **Error code** — emit the new code alongside the old for one release where both are meaningful,
  otherwise introduce a new type and leave the old one untouched.

Mark every transitional field with a deprecation note that states the condition for removal, not
just the word "deprecated". Consumers cannot act on a marker with no removal criterion.

## 13. Do NOT flag

- Adding a new field to a response. That is the standard safe extension.
- Narrowing a type, or making an optional or nullable field always present and non-null. Both move
  toward a stronger promise.
- Reordering object keys, unless the consumer parses positionally.
- Renames confined to unexported symbols, local variables, or internal helpers that never reach a
  consumer.
- A change where both the old and new shape are emitted together. That is the prescribed fix;
  approve it.
- Removal of a field already marked deprecated in an earlier release, where the diff shows the
  migration finished.
- Anything alpha, experimental, internal, or private, and any package below 1.0.
- Response shapes created for the first time in this same diff.
- Tightening a numeric or length bound on an output. That narrows what consumers receive.
- Comment, formatting, and documentation changes inside a schema file.
- Adding an enum member to a set that is explicitly documented as open-ended.

## 14. Reporting

Every finding must contain, in this order:

1. The exact changed line, quoted from the diff.
2. Which of the ten checks in section 2 it falls under, and for presence changes, the transition
   from the section 4 matrix, written as `A to B` or `C to D`.
3. Who breaks: which consumer, stored document, or deployed version, and what they will observe.
   "Fails to compile" and "silently reads undefined" are different outcomes; say which.
4. The safe form from section 12, written as the concrete edit to make.

If you cannot quote a line, there is no finding. Do not report a suspicion. Report one finding per
changed element, at the definition, not once per reader.
