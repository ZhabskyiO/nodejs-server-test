---
name: Deprecation Policy
description: Reviews how things are retired — flags silent deletions and renames that skipped a deprecation release, marker notices missing a replacement or removal condition, warnings that are noisy or unactionable, removals done without measuring usage, and deprecation markers that have sat unremoved for years.
type: rubric
---

# Deprecation Policy

Apply this rubric to any diff that removes, renames, replaces, or retires something consumers use,
and to any diff that adds or edits a deprecation marker.

The governing idea is simple and the failures are consistent: **a thing is never deleted in the
release that first tells anyone it is going away.** Between "this exists" and "this is gone" there
must be a release where both are true — the old path still works, and the consumer has been told,
in a way they can act on, what replaces it and by when.

This rubric is about the retirement process, not about whether a change is breaking. A removal can
be correctly identified as breaking, correctly released under a major version, and still be a
defect here, because consumers were given no window in which to migrate.

## 0. Scope

In scope, when the thing already shipped and something outside the changed file uses it:

- an exported symbol, type, entry point, or subpath removed or renamed
- a route, endpoint, event name, or message type retired
- a field removed from a payload, or an accepted value removed from a set
- a configuration key, flag, environment setting, or file format retired
- a database column or stored shape dropped
- a capability replaced by a differently-named successor
- a deprecation marker being added, edited, or removed

Out of scope: anything private to the changed file, anything never released, and anything created
and removed within the same diff.

**Stability level sets the obligation.** A stable surface carries the full process below. Beta
carries a shortened one. Alpha, experimental, internal, and private surfaces carry none: they may be
removed without notice, and you should report nothing. When no level is declared, treat the surface
as stable, because an undeclared surface is one nobody agreed could vanish.

## 1. The rule

**Nothing is removed that was not first deprecated, in an earlier release, with a notice the
consumer could act on.**

Two independent failures follow, and a diff can contain either:

- **Silent deletion** — the thing is gone, and no prior release said it would be. CRITICAL.
- **Inadequate notice** — a marker exists, but it does not tell the consumer what replaces the
  thing, or when it disappears, so there is nothing to plan against. WARNING.

Adding a deprecation marker is itself a safe, additive change. It removes nothing and breaks
nobody, so there is never a reason to skip it on compatibility grounds. When a diff removes
something with no marker in its history, the correct outcome is not "bump the version harder" — it
is to split the change into two releases.

## 2. The lifecycle

Five stages. Each has an exit criterion, and skipping one is the finding.

1. **Decide and announce.** The replacement exists and works before the old thing is marked. A
   deprecation that points at nothing, or at something not yet shipped, tells consumers to wait
   rather than to move.
2. **Mark.** Add a machine-readable marker plus a human-readable notice, in a release where the old
   path still works exactly as before. Exit criterion: consumers can see the notice through their
   normal tooling without reading a changelog.
3. **Warn.** Surface it where the consumer is actually working — at build time, at call time, or in
   the response. Exit criterion: a consumer using the old path is told so, once, with a next step.
4. **Measure.** Observe real usage. Exit criterion: usage is at zero, or the remaining users are
   known and have been contacted.
5. **Remove.** Only after the window has elapsed and stage 4's criterion is met.

The ordering matters more than the calendar. A window that expires while usage is still high means
the notice did not work, not that the removal is now due.

## 3. Anatomy of an adequate notice

A marker must answer five questions. Missing any of the last three is a WARNING; a marker that is
only the word "deprecated" is close to useless.

1. **What** is deprecated — carried by the marker's placement.
2. **Why** — one clause. Consumers weigh migration effort against the reason.
3. **What replaces it** — named precisely enough to search for. "Use the new API" is not a
   replacement; a symbol name or path is.
4. **Since when** — the release in which deprecation began. This lets a consumer tell a fresh
   deprecation from one that has been pending for years.
5. **When it disappears** — a release number, a date, or an explicit condition. "Removed in 5.0.0"
   and "removed once no caller remains" are both acceptable. Nothing at all is not.

Prefer the ecosystem's standard machine-readable marker over a comment, because the standard one
reaches consumers through their existing tooling. Most ecosystems provide one, and several carry
dedicated slots for the last two elements — a since-version and a scheduled-for-removal flag.
Where the interface is an HTTP surface rather than code, the equivalent is a pair of response
headers: one announcing deprecation and one announcing the retirement date. The retirement date
must never be earlier than the deprecation date.

A notice in a changelog alone does not satisfy stage 2. Consumers do not read changelogs for
libraries that are working.

## 4. Silent deletion, including the disguised kinds

The obvious case is deleting an exported symbol. These are the ones that get missed, and each is
CRITICAL when it lands without a prior deprecation release:

- **Rename without an alias.** A rename is a deletion plus an addition. Keep the old name as a
  deprecated alias for the window.
- **Moving a symbol to a different entry point or path**, when the old path no longer resolves.
- **Narrowing an export map or package manifest** so a previously importable path stops resolving.
  Nothing in the source diff shows this.
- **Removing an accepted value** from an enum or parameter set.
- **Removing a field from a response**, even one that looks unused.
- **Retiring a route** by deleting its handler rather than making it respond with a retirement
  notice for a window.
- **Changing a default**, which silently removes the old behavior from everyone who never set it
  explicitly.
- **Dropping support** for a runtime, platform, or format, which removes the capability for a
  population rather than a symbol from a namespace.
- **Deleting a configuration key** so that a deployment supplying it either fails or, worse,
  silently ignores it.
- **Tightening validation**, which removes the ability to send input that used to work.

The last three are the ones reviewers most often let through, because no identifier disappears.

## 5. Windows

How long the old thing must keep working. Longer is safer; the numbers below are a floor, not a
target.

| Surface | Minimum window |
|---|---|
| Stable, widely used, external consumers | one major version, and never less than two minor releases |
| Stable, internal consumers only | two releases, or one quarter |
| Beta | one release, or one quarter |
| Alpha, experimental, internal | none required |
| Runtime, platform, or format support | longer than the above; consumers may not control their environment |

Two rules that matter more than the specific numbers:

- **The thing must be usable for the entire window, unchanged.** Degrading it, making it slower,
  or making it warn so loudly it is unusable does not count as keeping it. A window during which
  the old path is painful is a removal with extra steps.
- **A window measured only in releases is meaningless if releases are frequent.** Three releases
  in a fortnight is not a window. State both a release count and an elapsed time, and honour
  whichever is longer.

## 6. Warnings that work

Stage 3 fails more often than any other, and the reason is always the same: the warning was not
actionable, or it was not relevant, or there were too many of them.

- **Actionable** means the message names the replacement and where the offending call is. A warning
  that says something is deprecated without saying what to do instead generates a search, not a
  migration.
- **Relevant** means it reaches the person who can fix it, at the moment they can fix it. A warning
  fired from deep inside a transitive dependency, at runtime, in production logs, reaches nobody
  who can act.
- **Emit once, not per call.** A warning inside a hot path floods output, gets filtered, and
  suppresses every other warning with it. Deduplicate by call site.
- **Do not make it fatal during the window.** Failing the build on a deprecation is enforcement,
  and enforcement belongs at the end of the window, not the start.
- **Build-time beats runtime.** A marker the type checker or linter surfaces while the consumer is
  writing the call is worth more than any log line.

Alert fatigue is the failure mode to watch for. When a diff adds a warning to something called in a
loop, or adds a fifth warning to a surface that already has four, flag it: the population of
warnings has to stay small enough to read.

## 7. Measure before removing

You cannot retire what you cannot see. A removal justified only by "the window elapsed" is a guess.

Before stage 5, there must be evidence: a usage metric, a request counter labelled by the version
being retired, an access log, a dependency search across known consumers, or — for an internal
surface — a code search proving zero references.

For an HTTP surface, count requests to the deprecated path and label them with the release that
removes it, so the question "is anyone still calling this?" has a dashboard answer rather than an
opinion.

Flag a removal with no evidence of measurement at WARNING. Flag one where measurement exists and
shows live traffic at CRITICAL, regardless of the window.

## 8. Who does the migration

A deprecation that only announces is advisory. It reduces new adoption slightly and rarely causes
anyone to migrate, because for every consumer the work is unfunded and their own priorities are not.

A deprecation that actually completes is compulsory: it has a schedule, an enforcement mechanism at
the end, and — the part that decides whether it works — **the team doing the deprecating does the
migration work**, rather than distributing it to every consumer. Expertise in the migration lives
in one place; replicating it across every caller is the expensive way.

Practical consequences to look for in a diff:

- an automated migration, codemod, or script accompanying a non-trivial deprecation
- **backsliding prevention** — a lint rule, a build check, or an allowlist that stops *new* uses of
  the deprecated thing appearing. Without it, deprecation is whack-a-mole: consumers keep adding
  calls while the deprecating team removes them
- a named owner. A deprecation with no owner does not progress

Flag a large deprecation with no migration aid and no backsliding prevention at SUGGESTION. It will
not finish, and the marker becomes debt.

## 9. The opposite failure: deprecation debt

Markers that never lead to removal are their own problem. They train consumers to ignore the
marker, and the maintenance burden the deprecation was meant to shed is still being carried.

Flag at SUGGESTION when the diff touches:

- a marker with no removal condition, or one whose stated removal release has already shipped
- a deprecated item still being extended, fixed, or documented as though current
- a surface where deprecated items outnumber current ones
- a marker older than two major versions

The two failures are symmetric. Removing without deprecating breaks consumers; deprecating without
removing breaks the process that protects them. A healthy diff moves things through the pipeline
rather than adding to either end of it.

## 10. Worked examples

### Removing an exported function

```diff
  // CRITICAL - silent deletion. No release ever said this was going away.
  // The version bump does not fix this; consumers had no migration window.
- export function parseConfig(raw: string): Config
+ export function loadConfig(raw: string): Config
```

```diff
  // CORRECT - release one keeps both, with an adequate notice.
  /**
   * @deprecated since 4.3.0. Use loadConfig, which accepts the same input
   * and additionally resolves includes. Removed in 5.0.0.
   */
  export function parseConfig(raw: string): Config {
    return loadConfig(raw)
  }
+ export function loadConfig(raw: string): Config
  // Release two, at 5.0.0, deletes parseConfig.
```

### An inadequate marker

```diff
  // WARNING - names no replacement, no since-version, no removal condition.
  // A consumer reading this learns only that they should feel uneasy.
+ /** @deprecated */
  export function computeScore(run: Run): number
```

```diff
  // CORRECT - all five elements present.
+ /**
+  * @deprecated since 2.7.0. Superseded by scoreRun, which handles partial
+  * runs correctly. Removed once no caller remains; tracked in issue 812.
+  */
  export function computeScore(run: Run): number
```

### A warning that floods

```diff
  // WARNING - this sits in a per-item loop. A thousand-item run emits a
  // thousand lines, the output gets filtered, and every other warning in
  // the system is suppressed along with it.
  function toRow(item: Item) {
+   logger.warn('toRow is deprecated')
    ...
  }
```

```diff
  // CORRECT - once per call site, and it says what to do.
+ const warned = new Set()
  function toRow(item: Item, caller = 'unknown') {
+   if (!warned.has(caller)) {
+     warned.add(caller)
+     logger.warn(`toRow is deprecated, use toRecord. Called from ${caller}.`)
+   }
    ...
  }
```

### Retiring an HTTP route

```diff
  // CRITICAL - the handler is gone. Every caller gets a 404 with no
  // explanation, no replacement, and no warning in any prior release.
- app.get('/v1/reports', listReports)
+ app.get('/v1/summaries', listSummaries)
```

```diff
  // CORRECT - the old route keeps working for the window and announces its
  // own retirement, so callers discover it without reading release notes.
  app.get('/v1/reports', (req, reply) => {
+   reply.header('Deprecation', '@1785888000')
+   reply.header('Sunset', 'Wed, 31 Dec 2026 23:59:59 GMT')
+   reply.header('Link', '</v1/summaries>; rel="successor-version"')
    return listReports(req)
  })
+ app.get('/v1/summaries', listSummaries)
```

### Renaming a configuration key

```diff
  // CRITICAL - every existing deployment sets the old key. Depending on the
  // loader this either fails at boot or silently falls back to a default,
  // which is worse because nothing surfaces.
- const timeout = config.requestTimeout
+ const timeout = config.httpTimeoutMs
```

```diff
  // CORRECT - accept both for the window, warn once, prefer the new key.
+ const timeout = config.httpTimeoutMs ?? config.requestTimeout
+ if (config.requestTimeout !== undefined) {
+   warnOnce('requestTimeout is deprecated since 3.2.0, use httpTimeoutMs. Removed in 4.0.0.')
+ }
```

### Removing on schedule, without evidence

```diff
  // WARNING - the window did elapse, but nothing here shows anyone checked
  // whether the path is still in use. "The date passed" is not evidence.
- app.get('/v1/legacy-export', legacyExport)
```

```
  // CORRECT - remove after the counter for this path has read zero across a
  // full traffic cycle, and say so in the change description. If it has not
  // reached zero, the notice failed; extend the window and contact the
  // remaining callers rather than removing on schedule.
```

## 11. Do NOT flag

- Adding a deprecation marker without removing anything. That is the prescribed first step; approve
  it.
- A removal where the diff or its history shows a prior deprecation release and an elapsed window.
- Removing something alpha, experimental, internal, or private, at any point.
- Removing something added and never released.
- Changes confined to symbols that are private to the file.
- A deprecated item kept working, even long past its stated removal — that is debt, at SUGGESTION
  at most, and never a blocker.
- A marker whose removal condition is a condition rather than a date. "Removed once no caller
  remains" is a valid answer to question five.
- Warnings emitted at build time rather than at runtime. That is the preferred placement.
- A deprecation that ships alongside its replacement in the same release. That is correct: the
  replacement must exist before the marker is useful.
- Shortened windows on a beta surface, or none on an alpha one.

## 12. Reporting

Every finding must contain, in this order:

1. The exact removed, renamed, or marked line, quoted from the diff.
2. Which lifecycle stage in section 2 was skipped, named explicitly, or which of the five notice
   elements in section 3 is missing.
3. Who is affected and what they observe — a build failure, a 404, a silent fallback to a default.
   Silent failures are worse than loud ones; say which this is.
4. The concrete fix: the marker text to add, the alias to keep, the header to set, or the split
   into two releases.

If you cannot quote a line, there is no finding. Report one finding per retired element, at its
definition, not once per caller.
