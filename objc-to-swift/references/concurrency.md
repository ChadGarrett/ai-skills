# Concurrency Migration: GCD & Blocks → Swift Concurrency

References: swift.org/migration (the Swift 6 migration hub), "Adopting strict concurrency in Swift 6 apps" and "Calling Objective-C APIs Asynchronously" (developer.apple.com). Patterns and judgment below.

## Strategy: staged, per-target

`SWIFT_STRICT_CONCURRENCY`: `minimal` → `targeted` → `complete` → Swift 6 language mode. Move a target one notch only when the previous notch is warning-free. Never enable `complete` codebase-wide as step one — the warning avalanche stalls migrations and tempts people into `@unchecked Sendable`, which is worse than not migrating.

While in `minimal`/`targeted`, still write new Swift as if `complete` were on (Sendable value types, `@MainActor` UI, actors for shared state). That makes the eventual notch-up cheap.

## Decision table

| Legacy pattern | Convert to | Stability caveat |
|---|---|---|
| Completion-handler method (single callback) | `async` function via `withCheckedThrowingContinuation` | Continuation must resume **exactly once** on every path — audit early returns and error branches. Double-resume crashes; no-resume hangs forever. |
| Success + failure blocks | `async throws` (see Example 2) | Same exactly-once rule across both blocks. |
| `dispatch_async(main, ...)` for UI | `@MainActor` isolation on the type/method | Don't sprinkle `await MainActor.run {}` — isolate the type. |
| `dispatch_async(global, ...)` for background work | `Task.detached` rarely; usually restructure as `async` function called from a `Task` | Preserve QoS if the original specified one. |
| Serial queue guarding state | `actor` **if** all access points are migrated in the same pass | Half-migrated guarding (some callers through the actor, some still on the queue) is *worse* than the queue. If you can't convert every access point now, keep the queue and note the actor as follow-up. |
| `dispatch_barrier` / reader-writer | `actor` | Same caveat. |
| `NSLock`/`os_unfair_lock` around simple state | `actor`, or keep the lock behind a `Sendable`-audited wrapper | Locks are not automatically wrong; a correct lock beats a wrong actor refactor. |
| `dispatch_once` | `static let` | Free win, always safe. |
| `dispatch_group` | `async let` / `withTaskGroup` | Watch for the group being used across method boundaries — that shape needs restructuring, not translation. |
| `NSOperationQueue` dependencies | Structured concurrency (`async let`, task groups) | Operation cancellation/priority semantics differ; migrate simple cases, defer complex dependency graphs. |
| `performSelector(onMainThread:)` | `@MainActor` method + direct call | |
| `NSTimer` | Keep `Timer` (block-based) or `Task` + `Task.sleep` loop | Timer tolerance/runloop-mode behavior differs from a sleep loop; keep `Timer` when firing precision or runloop interaction matters (e.g., scrolling). |

## UIKit rule

Every `UIViewController`, `UIView`, and anything that touches them is `@MainActor`. In Swift 6 mode UIKit types already are; annotating your migrated types now prevents a wall of warnings at the `complete` notch. Delegate callbacks from legacy Obj-C that arrive on background threads (URLConnection-era code does this!) must hop: make the Swift protocol method `@MainActor` and let the compiler insert the checks, or `Task { @MainActor in ... }` inside the callback.

## Sendable

- Payload types crossing concurrency boundaries become `Sendable` value types (see Example 1's `SyncResult`). Convert `NSDictionary` payloads to typed structs *at the boundary* — untyped dictionaries crossing isolation are exactly where Swift 6 errors will pile up.
- `@unchecked Sendable` is a code smell during migration. Legitimate only for: a class guarding all state with an internal lock (document which lock), or wrapping a thread-safe C/Obj-C type. Every use gets a comment justifying it.
- Non-Sendable legacy Obj-C classes crossing boundaries: don't fight it with `@unchecked` — pass Sendable snapshots (IDs, value copies) instead and re-fetch on the other side.

## Example 1: NSNotificationCenter observer → AsyncStream

Legacy pattern — manual observer tokens, dictionary payloads, `removeObserver:` bookkeeping:

```objectivec
// LegacyManager.m
_observerToken = [[NSNotificationCenter defaultCenter]
    addObserverForName:DataSyncDidCompleteNotification object:nil
    queue:[NSOperationQueue mainQueue]
    usingBlock:^(NSNotification *note) {
        NSNumber *count = note.userInfo[DataSyncRecordCountKey];
        NSLog(@"Sync complete with records: %@", count);
    }];
```

Modern Swift — typed Sendable payload, AsyncStream, cancellation-driven cleanup:

```swift
public struct SyncResult: Sendable {
    public let recordCount: Int
}

public actor ModernSyncMonitor {
    private var observationTask: Task<Void, Never>?

    // Names must stay byte-identical to the Obj-C constants: they may be
    // posted by not-yet-migrated code or persisted in analytics.
    public static let syncNotificationName = Notification.Name("DataSyncDidCompleteNotification")
    public static let recordCountKey = "DataSyncRecordCountKey"

    public func observeSyncEvents() -> AsyncStream<SyncResult> {
        AsyncStream { continuation in
            let observer = NotificationCenter.default.addObserver(
                forName: Self.syncNotificationName, object: nil, queue: nil
            ) { notification in
                let count = (notification.userInfo?[Self.recordCountKey] as? NSNumber)?.intValue ?? 0
                continuation.yield(SyncResult(recordCount: count))
            }
            continuation.onTermination = { @Sendable _ in
                NotificationCenter.default.removeObserver(observer)
            }
        }
    }

    public func startMonitoring() {
        guard observationTask == nil else { return }
        observationTask = Task { [weak self] in
            guard let self else { return }
            for await event in await self.observeSyncEvents() {
                guard !Task.isCancelled else { break }
                print("Captured safe sync update: \(event.recordCount)")
            }
        }
    }

    public func stopMonitoring() {
        observationTask?.cancel()
        observationTask = nil
    }
}
```

Behavioral note: the legacy observer delivered on the **main queue**; the stream above yields on the posting thread. If handlers touch UI, either keep `queue: .main` in the bridge or isolate the consumer `@MainActor` — don't change delivery context silently.

## Example 2: success/failure blocks → CheckedContinuation

```objectivec
// LegacyNetworkService.h
- (void)fetchProfileDataWithID:(NSString *)profileID
                       success:(void (^)(NSDictionary *profile))successBlock
                       failure:(void (^)(NSError *error))failureBlock;
```

```swift
public enum ServiceError: Error, Sendable {
    case parsingFailed
    case system(Error)
}

public struct UserProfile: Sendable {
    public let identifier: String
    public let displayName: String
}

public final class ModernNetworkAdapter: Sendable {
    private let legacyService: LegacyNetworkService

    public init(legacyService: LegacyNetworkService = LegacyNetworkService()) {
        self.legacyService = legacyService
    }

    public func fetchProfile(withID profileID: String) async throws -> UserProfile {
        try await withCheckedThrowingContinuation { continuation in
            legacyService.fetchProfileData(withID: profileID, success: { profileDict in
                guard let name = profileDict["displayName"] as? String else {
                    continuation.resume(throwing: ServiceError.parsingFailed)
                    return
                }
                continuation.resume(returning: UserProfile(identifier: profileID, displayName: name))
            }, failure: { nsError in
                continuation.resume(throwing: ServiceError.system(nsError))
            })
        }
    }
}
```

The exactly-once rule in practice: if the legacy method can call *neither* block (fire-and-forget failure modes exist in old code!), the continuation hangs. Read the legacy implementation and confirm every path invokes exactly one block; if not, add a timeout via `withThrowingTaskGroup` racing `Task.sleep`, and flag the legacy bug.

Adapter classes like this are the right shape mid-migration: the legacy service keeps working for Obj-C callers while Swift callers get the async surface. Delete the adapter when the legacy service itself is migrated.