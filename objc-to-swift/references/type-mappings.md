# Type & Idiom Mappings

Baseline references: Apple's "Migrating Your Objective-C Code to Swift" and "Importing Objective-C into Swift" (developer.apple.com/documentation/swift). This file covers the mappings plus the judgment calls the official docs leave out.

## Foundation types

| Objective-C | Swift | Notes |
|---|---|---|
| `NSString *` | `String` | See pitfalls §8 for UTF-16 range math. Keep `NSString` only when using NSString-specific API heavily (rare). |
| `NSArray<T> *` | `[T]` | Value semantics — see pitfalls §2 before converting shared mutables. |
| `NSMutableArray` | `var [T]` *or keep class-owned* | Only after the shared-mutation audit. |
| `NSDictionary<K,V> *` | `[K: V]` | Heterogeneous `NSDictionary` (mixed value types) → define a typed struct or keep `[String: Any]` at the boundary only. |
| `NSNumber *` | `Int`/`Double`/`Bool` | Choose the type the code actually stores. `NSNumber` in collections: prefer typed collections; keep `NSNumber` only for genuinely polymorphic numeric storage. |
| `NSData *` | `Data` | |
| `NSDate *` | `Date` | |
| `NSURL *` | `URL` | `URL(string:)` is failable where `NSURL URLWithString:` returned nil — same behavior, but now the compiler forces handling. |
| `NSIndexPath` | `IndexPath` | |
| `NSValue`-boxed structs | the struct itself (`CGRect`, etc.) | |
| `id` | `Any` (or a protocol/generic if usage reveals one) | Prefer discovering the real type over `Any`. |
| `instancetype` | `Self` / the concrete type | |
| `NSInteger`/`NSUInteger` | `Int` | See pitfalls §7 for underflow traps. |
| `CGFloat` | `CGFloat` | Keep — UIKit APIs expect it. |
| `SEL` | `Selector` / `#selector(...)` | `#selector` is compile-checked — always prefer it over string selectors. |

## Nullability

- `nonnull` → non-optional; `nullable` → `T?`; `null_resettable` → property with non-optional getter, nullable setter — implement as a non-optional computed property over an optional stored one with an explicit default.
- Unannotated headers import as implicitly unwrapped (`T!`). Never consume those directly — annotate the header first (SKILL.md Step 2).
- Ban `!` in migrated code. The only exceptions: `@IBOutlet var label: UILabel!` (UIKit lifecycle) and test scaffolding.

## Properties and attributes

| Obj-C attribute | Swift |
|---|---|
| `copy` | Value types make it automatic for String/Array/Dictionary. For reference types (`NSAttributedString` etc.), use `@NSCopying` or copy in `didSet`. |
| `weak` | `weak var` (optional) |
| `assign` (object) | `unowned` **only** if lifetime is provably bound; otherwise `weak` + handling. `assign` object properties were dangling-pointer bugs waiting to happen — `weak` is the stability-preserving upgrade. |
| `assign` (scalar) | plain `var` |
| `readonly` | `let`, or `private(set) var` if mutated internally |
| `atomic` | No Swift equivalent — atomic never provided real thread safety anyway. If the property is accessed cross-thread, that's a concurrency.md problem (actor/lock), not a property-attribute problem. |
| `class` properties | `static`/`class var` |
| IBOutlet/IBAction | `@IBOutlet weak var` / `@IBAction func` — keep exact method signatures so storyboard connections survive (see interop.md). |

## Enums, options, constants, macros

- `NS_ENUM` → `enum Name: Int32/Int { }` — **keep the raw type and raw values identical** if values are persisted, serialized, or sent over the wire. Add cases in the same order; never renumber.
- `NS_OPTIONS` → `struct Name: OptionSet` with the same raw values.
- `#define kTimeout 30` → `static let` inside an enum namespace (`enum Constants { static let timeout: TimeInterval = 30 }`) or nested in the relevant type. Match the numeric type the usage sites expect.
- Function-like macros → functions (usually `@inlinable` not needed; just write the function).
- Conditional-compilation macros (`#if DEBUG`) → Swift `#if DEBUG` (needs `SWIFT_ACTIVE_COMPILATION_CONDITIONS`).
- `extern NSString *const SomeKey` → `static let someKey = "..."` — **the string value must stay byte-identical** (it may live in persisted plists, UserDefaults, notification names, analytics).

## Error handling

`- (BOOL)doThing:(NSError **)error` → `func doThing() throws`. The importer does this automatically for imported Obj-C; when *rewriting* the implementation:

- Preserve error domains/codes if anything inspects them: define `enum ThingError: Error` but bridge via `NSError` with the same domain/code where consumers check `error.domain`/`error.code`.
- Obj-C methods returning `nil` + NSError → `func fetch() throws -> Thing` (non-optional return; the nil case becomes the throw).
- Methods where callers pass NULL for the error and ignore failures: `try?` at those call sites reproduces the old behavior exactly.

## Common idiom translations

```objectivec
// Obj-C respondsToSelector guard
if ([self.delegate respondsToSelector:@selector(managerDidFinish:)]) {
    [self.delegate managerDidFinish:self];
}
```
```swift
// Swift: optional protocol requirement (@objc protocols) → optional chaining
delegate?.managerDidFinish?(self)
// Or better, if no Obj-C consumers remain: split into required methods
// or provide default implementations via protocol extension.
```

```objectivec
// Type-check-and-cast loops
for (id item in items) {
    if ([item isKindOfClass:[Product class]]) { Product *p = (Product *)item; ... }
}
```
```swift
for case let product as Product in items { ... }
// or: items.compactMap { $0 as? Product }
```

```objectivec
// Lazy accessor pattern
- (NSDateFormatter *)formatter {
    if (!_formatter) { _formatter = [NSDateFormatter new]; ... }
    return _formatter;
}
```
```swift
private lazy var formatter: DateFormatter = {
    let f = DateFormatter()
    // ...
    return f
}()
// Caveat: Obj-C pattern re-creates after being set to nil; `lazy` initializes once.
// If code nils the ivar to reset, replicate with an optional + computed property.
```

```objectivec
// Singleton
+ (instancetype)sharedManager {
    static Manager *shared; static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{ shared = [Manager new]; });
    return shared;
}
```
```swift
static let shared = Manager()   // same once-semantics, thread-safe
// Keep the class name & `shared` spelling; add @objc if Obj-C still calls it.
```

## String-y APIs to convert on sight

- `NSStringFromSelector`/string selectors → `#selector`
- KVC `valueForKey:` where the key is a compile-time constant → direct property access or `\.keyPath`
- `NSPredicate` format strings on Swift-only types → closures/`filter` (but predicates feeding Core Data/NSFetchRequest must stay predicates)