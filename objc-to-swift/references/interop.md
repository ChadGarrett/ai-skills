# Swift ⇄ Objective-C Interop in a Mixed Codebase

Reference: Apple's "Importing Objective-C into Swift" and "Importing Swift into Objective-C" (developer.apple.com/documentation/swift). Mechanics below, then policy.

## The two bridges

**Obj-C → Swift (app targets):** the bridging header (`$(SWIFT_OBJC_BRIDGING_HEADER)`). Every `.h` imported there is visible to all Swift in the target.
- Keep it *minimal and shrinking*: it is the migration's progress bar. When the last Swift consumer of an Obj-C header disappears (because that file got migrated), remove the import the same day.
- Framework targets have no bridging header — Obj-C must be exposed via the umbrella header (public) or module map (internal). If the codebase has internal frameworks, check which mechanism each uses before moving files.

**Swift → Obj-C:** the generated header `ModuleName-Swift.h`. Obj-C files import it (`#import "MyApp-Swift.h"`, in `.m` files only — never in `.h` files; forward-declare instead: `@class MyMigratedThing;`). Importing it in headers causes cyclic-import build failures — this is one of the most common mixed-codebase build breaks.

## @objc exposure policy

Only what remaining Obj-C consumers actually call gets exposed:

- Prefer targeted `@objc` on the specific methods/properties consumed. Avoid `@objcMembers` — it bloats the generated header, forces Obj-C-compatible types everywhere, and hides which API is legacy-facing.
- A class visible to Obj-C must inherit (transitively) from `NSObject`.
- Swift-only features (structs, non-`Int`-raw enums, generics, protocol extensions, tuples, non-`@objc` protocols) cannot be exposed. If an Obj-C consumer needs one, either migrate that consumer first (preferred — check the dependency order) or add a thin `@objc` wrapper class and mark it `// TODO(migration): delete when <consumer> is migrated`.
- Track every `@objc` you add with that TODO convention. When a migration removes the last Obj-C consumer, grep the TODOs and strip the attributes — leftover `@objc` quietly blocks structs, actors, and Swift 6 adoption later.
- `@objc` names: the importer renames Swift methods for Obj-C (`fetchProfile(withID:)` ← `fetchProfileDataWithID:`). When replacing a class Obj-C still calls, pin exact selectors with `@objc(fetchProfileDataWithID:success:failure:)` so existing call sites and any string selectors keep working.

## String-referenced classes: the silent breakers

The compiler verifies none of these. Handle each explicitly when migrating class `Foo`:

1. **Storyboards/XIBs:** `grep -r 'customClass="Foo"' *.storyboard *.xib`. After migration the class moves into a Swift module — set the "Module" field (or `customModule=` attribute) or the app crashes at load with "Unknown class Foo in Interface Builder file". Keep `@IBOutlet`/`@IBAction` signatures identical; renaming one orphans the connection and produces a runtime crash on `setValue:forUndefinedKey:`.
2. **NSCoding archives:** data archived by users under the Obj-C class name will fail to unarchive against the Swift class (which is namespaced `ModuleName.Foo`). Before the first unarchive: `NSKeyedUnarchiver.setClass(Foo.self, forClassName: "Foo")` and, for forward compatibility during staged rollout, `NSKeyedArchiver.setClassName("Foo", for: Foo.self)`. Adopt `NSSecureCoding` while you're there.
3. **Core Data:** entity `representedClassName` in the .xcdatamodel must become `ModuleName.Foo` (or set "Current Product Module"). `NSManagedObject` subclasses stay classes forever; their attributes stay `@NSManaged`.
4. **`NSClassFromString("Foo")`:** returns nil for Swift classes unless the string includes the module or the class declares `@objc(Foo)`. Prefer `@objc(Foo)` on the migrated class when runtime lookup by the bare name must keep working.
5. **Info.plist / analytics / crash-reporting maps** that mention class names.

## Subclassing and categories

- **Obj-C cannot subclass Swift classes.** Migration order must be leaves-first within a class hierarchy: subclasses before base classes. If `LegacyViewController` (Obj-C) extends `BaseViewController` and you migrate the base first, the build breaks with no good workaround.
- Obj-C categories on a class being migrated: fold them into the Swift file as `extension`s in the same pass, or leave the category temporarily targeting the Swift class via `@objc` exposure. Categories adding *stored* state via associated objects need explicit redesign.
- Swift extensions can't add stored properties — associated-object patterns from categories either become real stored properties (if you own the class now) or stay as a documented shim.

## Build hygiene for every migration PR

- Both the `.h/.m` removal *and* target-membership updates in the same commit — a stale `.m` compiling alongside the new Swift class produces duplicate-symbol or duplicate-class runtime weirdness.
- Search for `#import "Foo.h"` across the repo; every hit must be removed or redirected to `-Swift.h`.
- Build the **test target** too: test files often import headers the app target forgot about.
- If the project uses static libraries with Obj-C + Swift mixing, verify `ALWAYS_EMBED_SWIFT_STANDARD_LIBRARIES` / linker settings once, early, on a trivial file — not mid-migration on a critical one.