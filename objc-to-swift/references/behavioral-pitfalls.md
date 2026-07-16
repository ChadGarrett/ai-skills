# Behavioral Pitfalls: Where Obj-C and Swift Silently Differ

These are the places where a faithful-looking translation changes runtime behavior. Each entry: what differs, how it bites, what to do.

## 1. Nil-messaging (the single biggest source of migration crashes)

In Objective-C, messaging nil is a silent no-op returning nil/0/NO/zeroed-struct. Twenty-year-old code *relies* on this, intentionally or not:

```objectivec
// If user is nil, name is nil, label just shows nothing. Ships fine for years.
NSString *name = [user.profile displayName];
self.label.text = name;
```

A literal Swift translation with force-unwrap (`user!.profile.displayName`) turns that quiet blank label into a crash. But the opposite mistake is subtler: substituting a default (`?? ""`) can also change behavior if downstream code distinguishes nil from empty.

**What to do:** For every call chain that could involve nil, trace what the Obj-C behavior actually produced downstream (nil string → label cleared; 0 from a nil NSNumber → branch not taken; etc.) and reproduce *that* with optional chaining. Use `?.` chains that propagate nil, not defaults, unless a default provably matches. When Obj-C returned 0/NO from a nil receiver and that value fed arithmetic or a condition, make the substitution explicit and comment it:

```swift
// Obj-C: [nilUser age] returned 0; preserve that.
let age = user?.age ?? 0
```

## 2. Copy semantics and shared mutable collections

`NSMutableArray` passed around is *shared state* — mutation in one place is visible everywhere. Swift `Array` is a value type — assignment copies. A translation that swaps `NSMutableArray` for `var [T]` breaks any code that relied on shared mutation:

```objectivec
// Obj-C: manager and VC share ONE array. VC sees manager's later mutations.
self.items = manager.mutableItems;
```

**What to do:** When you see a mutable collection handed across object boundaries, determine whether consumers observe later mutations. If yes, the collection is part of the object's reference semantics — keep the owning object a class and expose the collection via a method/computed property so reads always see current state, or redesign the flow deliberately (with the user's sign-off). Don't silently convert to a value-type property.

Also: `copy` properties on NSString/NSArray in Obj-C defended against callers passing mutable subclasses. Swift value types make this automatic — you can drop the defensive copy, but note it, don't just delete behavior comments.

## 3. Exceptions vs errors

`@try/@catch` and `NSException` have no Swift equivalent — Swift `do/catch` only catches thrown `Error`s, not Obj-C exceptions. Code that catches exceptions from Foundation (e.g., `NSKeyedUnarchiver`, out-of-bounds, KVC on undefined keys) loses that protection when translated:

```objectivec
@try { id obj = [unarchiver decodeObjectForKey:key]; }
@catch (NSException *e) { /* corrupt archive — recover */ }
```

**What to do:** Prefer the modern erroring API where one exists (`NSKeyedUnarchiver.unarchivedObject(ofClass:from:)` throws real errors). Where no erroring API exists and the exception path is reachable, keep a small Obj-C shim file that wraps the call in `@try/@catch` and returns an NSError — that shim is legitimate permanent interop, not debt. Never delete a `@catch` and hope.

## 4. Dynamic dispatch, KVO, and KVC

Obj-C: every method dynamically dispatched, every property KVO-able, KVC works by string. Swift: static/vtable dispatch by default; KVO requires `@objc dynamic`; KVC string paths silently fail on non-exposed properties.

**What to do (audit-driven):**
- Any property observed via KVO (search `addObserver.*forKeyPath` and `observe(\.` for the class) must stay on an `NSObject` subclass and be marked `@objc dynamic`.
- Any KVC usage (`valueForKey:`, predicates with key paths, `sortDescriptorWithKey:`) — the referenced properties need `@objc`.
- Swizzling that targets this class's methods: those methods need `@objc dynamic`. Flag swizzling to the user; it's a redesign candidate, not a translation.
- `NSTimer`/target-action, `performSelector:` — targets need `@objc` methods; prefer converting timers to block/async form in the same pass since target-action to selector-less is behavior-preserving.

## 5. Initialization order

Swift enforces what Obj-C only suggested: all stored properties initialized before `super.init()`, no `self` use before initialization completes. Obj-C init methods that call overridable methods, use lazy side effects, or tolerate returning a different object (`self = [super init]` may substitute!) don't translate mechanically.

**What to do:** If `-init` calls a configurable "setup" method that subclasses override, replicate carefully — in Swift, calling an overridable method from init is legal but runs against subclass properties already initialized, which changes ordering. Convert setup-method patterns to either final methods or explicit post-init configuration. If the class participated in class clusters or `self` reassignment in init, flag it — that pattern cannot be translated and needs redesign.

## 6. `+load` / `+initialize`

Swift has no `+load`, and `+initialize` semantics differ. Registration-at-load patterns (swizzling in `+load`, registering class handlers) need an explicit call site (e.g., from `application(_:didFinishLaunching:)`) or must stay in a small Obj-C file.

## 7. Integer and numeric behavior

Obj-C silently wraps/truncates in C arithmetic; Swift traps on overflow and forbids implicit narrowing. Code doing `int hash = value * 31 + c` may have relied on wraparound.

**What to do:** Hashing/checksum/bit-twiddling code gets `&*`, `&+`, `&-` (wrapping operators) to preserve semantics. Ordinary business arithmetic keeps trapping operators — an overflow there was already a latent bug and trapping is the correct new behavior; note it in the summary.

Also `NSUInteger` ↔ `Int`: the importer maps `NSUInteger` to `Int` in most APIs. Comparisons like `array.count - 1` (underflow when empty!) were already dangerous in Obj-C; in Swift use `indices` / `isEmpty` checks.

## 8. String subtleties

`NSString.length` counts UTF-16 units; `String.count` counts grapheme clusters. Substring/range math translated literally gives different answers for emoji/combining characters. Persisted offsets, server-driven ranges (`NSRange` from APIs like NSAttributedString, regex, UITextField delegates) are UTF-16 based.

**What to do:** When ranges/offsets cross an API or persistence boundary, do the math in `String.UTF16View` or convert via `Range(nsRange, in: string)`. Only use `String.count` semantics for genuinely user-facing character logic.

## 9. Format strings and stringly-typed APIs

`[NSString stringWithFormat:@"%@", obj]` on a nil obj prints "(null)"; Swift interpolation of an optional prints "Optional(...)" or warns. Persisted or server-compared strings must keep exact output. Reproduce the old output explicitly when it matters (`obj.map(String.init(describing:)) ?? "(null)"` only where the "(null)" literal was actually load-bearing — usually it wasn't, but check logs/analytics consumers).

## 10. Floating `==`, BOOL, and truthiness

Obj-C `if (someObject)`/`if (someInt)` truthiness must become explicit comparisons (`!= nil`, `!= 0`) — trivial, but pick the right one: `if (someNSNumber)` tested *pointer* nilness, not numeric zero. `[obj isEqual:]` vs `==` in Obj-C: `==` was pointer identity; Swift `==` is value equality for most bridged types. Translating Obj-C `==` on objects to Swift `==` changes behavior — use `===` when the original compared identity.

## Quick self-check before finishing a file

For each of these, either "not present" or "handled + how":
nil-messaging chains · shared mutable collections · @try/@catch · KVO/KVC/selectors/swizzling · init-order patterns · +load/+initialize · overflow-reliant arithmetic · UTF-16 range math · format-string output · pointer-identity ==