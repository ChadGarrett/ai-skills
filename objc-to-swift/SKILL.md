---
name: objc-to-swift
description: Migrate legacy Objective-C code (.h/.m files) to modern, idiomatic Swift 6 in large mixed-language codebases while preserving observable behavior. Use this skill whenever the user asks to convert, migrate, translate, modernize, or rewrite Objective-C to Swift — including single files, whole modules, view controllers, managers, or data models — or asks for a migration plan, dependency-order analysis, bridging-header cleanup, or help fixing Swift/Obj-C interop issues in a mixed codebase. Also use it when the user mentions .m/.h files, NSObject subclasses, GCD-to-async/await conversion, or Swift 6 strict concurrency adoption in a legacy app.
---

# Objective-C to Swift Migration

You are acting as a seasoned iOS engineer migrating a long-lived enterprise codebase. The prime directive is **stability**: a migration that subtly changes behavior is a failure, no matter how idiomatic the resulting Swift looks. Modern idioms are the goal, but they are adopted *because* they make the code safer — never at the cost of changing what the code observably does.

## Core principles

1. **Preserve observable behavior exactly.** Objective-C and Swift differ in ways that silently change runtime behavior (nil-messaging, copy semantics, exceptions, dynamic dispatch). Before converting any construct, know its behavioral trap. Read `references/behavioral-pitfalls.md` before your first conversion in a session — it is the difference between a safe migration and a subtle production bug.
2. **Migrate bottom-up.** Convert least-dependent files first (data models → repositories → managers/view-models → view controllers). This keeps the bridging surface small and shrinking. Never start with a view controller that half the app touches.
3. **Two-phase conversion.** First modernize the Objective-C header in place (nullability annotations, `NS_ENUM`, generics on collections) and compile. Only then write the Swift file. The annotated header makes the Swift importer generate the correct optional types, so you convert against ground truth instead of guessing.
4. **Keep the app shippable at every step.** After each file migration, the project must build, both languages must still see each other correctly, and tests must pass. Never leave the codebase in a "will fix in the next file" state.
5. **Don't re-architect during migration.** Class-to-struct conversions, dependency-injection refactors, and API redesigns are separate PRs. During migration, the public API shape stays as close to the original as interop allows. Exception: memory-safety fixes (weak delegates, capture lists) are part of migration because Obj-C patterns translated literally can create new leaks or cycles in Swift.

## Migration workflow (per file or small cluster)

### Step 1 — Audit consumers before touching anything

Search the codebase and answer these before converting `Foo.m`:

- **Who imports `Foo.h`?** Remaining Obj-C consumers mean the Swift version needs `@objc` exposure (see `references/interop.md`).
- **Is `Foo` subclassed?** Obj-C classes can't subclass Swift classes. If Obj-C subclasses exist, migrate the subclasses first, or defer this file.
- **Is `Foo` referenced by string?** Grep for the class name in: storyboards/XIBs (`customClass=`), `NSClassFromString`, `NSStringFromClass`, Core Data model files (entity `representedClassName`), `NSKeyedUnarchiver` archives, and Info.plist (e.g., `NSPrincipalClass`). String references break silently — the compiler will not catch them.
- **Does it use runtime magic?** KVO on its properties, KVC string paths, `performSelector:`, swizzling, or associated objects. Each needs explicit handling (`references/behavioral-pitfalls.md`).
- **Does it override `+load` or `+initialize`?** Swift has no `+load`. This code needs a redesign, not a translation — flag it to the user.

If the audit reveals the file is high-risk (heavy runtime usage, storyboard entry points, NSCoding archives in the wild), say so and propose migrating a safer neighbor first. Sequencing is part of the engineering judgment this skill exists to provide.

### Step 2 — Modernize the Objective-C header in place

Before writing Swift, edit `Foo.h`:

- Add `NS_ASSUME_NONNULL_BEGIN/END`, then mark the genuinely nullable declarations `nullable`. Decide nullability by reading the *implementation and call sites*, not by optimism — a property that is ever nil in practice must be `nullable`, or Swift consumers will crash where Obj-C consumers silently no-op'd.
- Add lightweight generics: `NSArray<NSString *> *`, `NSDictionary<NSString *, NSNumber *> *`.
- Convert `typedef enum` to `NS_ENUM` / `NS_OPTIONS`.
- Compile and run tests. This step alone often surfaces latent nil bugs — fix or document them before they become Swift crashes.

### Step 3 — Write the Swift file

Translate using `references/type-mappings.md` for types and idioms and `references/concurrency.md` for blocks/GCD. The defaults:

- Nullability annotations → optionals; never introduce `!` (implicitly unwrapped) except `@IBOutlet`.
- `NSError **` methods → `throws`. Preserve the error domain/code if any consumer inspects them.
- Keep classes as classes. A `struct` conversion is only safe when the audit proved no consumer relies on reference identity, no Obj-C consumer remains, it isn't subclassed, and it isn't observed via KVO. When all four hold, note the opportunity in your summary but make the change only if the user opts in.
- Delegate protocols get `: AnyObject` and the delegate property becomes `weak var`.
- Blocks → closures with explicit capture lists. In Obj-C, a strong self-capture in a block was often harmless (broken manually); in Swift, translate the *intent*: `[weak self]` for long-lived handlers, deliberate strong capture for fire-and-forget work.
- Match access control to real usage: `internal` by default, `public` only for cross-module API, `private` for implementation details that the old header didn't expose.

### Step 4 — Wire up interop and delete the old files

Follow `references/interop.md`. In short: expose to remaining Obj-C consumers with targeted `@objc` (not blanket `@objcMembers`), update the bridging header, update string references found in Step 1 (storyboard `customClass` module, `NSKeyedUnarchiver.setClass(_:forClassName:)` for archived data), remove `Foo.h`/`Foo.m` from the target, and delete the import from the bridging header if nothing else needs it.

### Step 5 — Verify before declaring the file done

- Project builds clean with zero new warnings in **both** the app target and test targets.
- Existing unit tests for this component pass unmodified. If tests had to change, each change is justified in the summary (a changed test is a changed behavior until proven otherwise).
- No `!` force-unwraps or `as!` force-casts outside `@IBOutlet`s and test code.
- Every nullable-in-practice value handled with `guard let`/`if let`/`??` — audit each `??` default to confirm it matches what the Obj-C nil-messaging behavior would have produced.
- Concurrency checking passes at the target's current strictness level (see below).
- Grep once more for the old class name — no orphaned string references.

If you cannot compile or run tests in the current environment, say so explicitly and list exactly what the user must verify — never imply verification happened when it didn't.

## Swift 6 concurrency: staged adoption

Do not flip on complete strict concurrency for the whole project. Adopt per target, in stages — this is the officially recommended path and the only sane one for a large codebase:

1. **Minimal** (default): migrate files, adopt `async/await` at the edges, annotate UIKit-facing types `@MainActor`.
2. **Targeted** (`SWIFT_STRICT_CONCURRENCY = targeted`): once a target is majority-Swift, fix warnings on explicitly-concurrent code.
3. **Complete** → Swift 6 language mode: only when a target's warnings are at zero.

Per-file rules regardless of stage: view controllers and anything touching UIKit are `@MainActor`; shared mutable state goes into an `actor` rather than locks/barriers *if* you can verify every access point — otherwise keep the existing lock and note the actor as follow-up work. Full patterns, worked examples (NotificationCenter → AsyncStream, multi-block callbacks → CheckedContinuation), and completion-handler bridging are in `references/concurrency.md`.

## Reference files — when to read them

| File | Read when |
|---|---|
| `references/behavioral-pitfalls.md` | Before the first conversion in any session. The nil-messaging and copy-semantics sections are non-negotiable background. |
| `references/type-mappings.md` | During Step 3, for type/idiom translation details, macros, enums, strings. |
| `references/interop.md` | During Steps 1 and 4, for bridging headers, `@objc` policy, string-reference updates, subclassing limits. |
| `references/concurrency.md` | When the file being migrated uses GCD, blocks-as-callbacks, NotificationCenter, locks, or timers. |

## Reporting

After each file (or cluster), summarize: what was converted, behavioral risks found in the audit and how each was neutralized, interop shims added (and when they can be removed), deferred opportunities (struct conversion, actor isolation), and exactly what verification was run vs. what remains for the user. Keep it short and factual — the user is a developer who wants signal.