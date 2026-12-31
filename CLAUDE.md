# CLAUDE.md

## Project overview

ParseCareKit is a Swift library that synchronizes CareKit data with a parse-server, using Parse-Swift.
It is for developers of CareKit apps.
It is MIT licensed, and the README makes no promise of HIPAA compliance.

- **Platforms / deployment targets:** iOS 18, macOS 15, watchOS 11 (`Package.swift`)
- **Xcode version:** CI uses 26.2, and tests on macOS with 16.3 as the oldest
- **Swift language mode:** Swift 6 (`swift-tools-version:6.1`). `InferIsolatedConformances` is always on; `ImmutableWeakCaptures` and `NonisolatedNonsendingByDefault` are on only with Swift 6.2+ (`#if swift(>=6.2)` in `Package.swift`), so the Xcode 16.3 CI job builds with different `nonisolated async` semantics. Code must be correct under both.
- **UI framework:** none in the library; `TestHostAll` is the app that hosts the tests
- **Persistence:** no database of its own. The app's `OCKStore` holds local data, the default ACL is kept in `UserDefaults`, and remote data is on parse-server
- **Dependencies:** Swift Package Manager
  - `netreconlab/Parse-Swift`, from 6.0.5 up to the next major
  - `netreconlab/CareKitEssentials`, from 2.0.6 up to the next major
  - CareKit is not declared directly; `Package.resolved` pins `cbaker6/CareKit` 4.0.10

## System context

- **Part of:** a CareKit app plus a parse-server.
  The README suggests `netreconlab/parse-hipaa` as the server and links `netreconlab/CareKitSample-ParseCareKit` as a sample app.
- **Languages here:** Swift, and Bash scripts for documentation. Server Cloud Code is in `parse-hipaa`, not here
- **Works offline:** TODO: what must work with no network, and for how long?
- **Sync and conflicts:**
  - `ParseRemote` implements `OCKRemoteSynchronizable` and syncs with knowledge vectors.
  - Before a pull, it checks that a user is logged in and the server is healthy.
  - With `subscribeToRemoteUpdates`, a LiveQuery subscription on the clock asks the app to sync.
  - Conflicts go to `ParseRemoteDelegate.chooseConflictResolution`.
  - With no delegate, the code comment says last write wins (see Quirks).
- **Contracts shared with other components:**
  - Parse classes `Patient`, `CarePlan`, `Contact`, `Task`, `HealthKitTask`, `Outcome`, `RevisionRecord`, and `Clock` (`Sources/ParseCareKit/Models/`)
  - Query key names (`ParseCareKitConstants.swift`) and read and write roles (`Models/Parse/`)
  - Public API used by apps: `ParseRemote`, `ParseRemoteDelegate`, `PCKVersionable`, `PCKStoreClass`, `PCKUtility`
- **Oldest app and server versions still supported:** TODO: which parse-server, `parse-hipaa`, and earlier ParseCareKit data must still work?
  `PCKClock.fetchFromRemote` still handles clocks whose `objectId` is not the UUID.
- **Data about people:**
  - CareKit data is sent to the server, including patients (name, birthday, sex, allergies), contacts, care plans, tasks, outcomes, and notes.
  - The README calls this data extremely sensitive.
  - The default ACL has no public access; it grants the user and that user's read and write roles.
  - `PCKClock` also grants the `Administrators` role.
  - TODO: what rules apply to logging, error messages, and test data?

## Architecture

- `ParseRemote` is the single entry point for sync. It is `final` and `Sendable`, and guards mutable state with a `Mutex`.
- The `RemoteSynchronizing` actor tracks whether a sync is running and the last known clock.
- Each CareKit entity has a `PCK` struct that converts to and from the CareKit type.
- `PCKVersionable` and `PCKObjectable` hold the shared behavior, with async and Combine variants.
- Apps replace or add synchronized types through `replacePCKStoreClasses` and `customClassesToSynchronize`.
- The app is called back through `ParseRemoteDelegate`, including `provideStore()`, which syncing outcomes needs.

## Layout

- `Sources/ParseCareKit/`: the library
  - `Models/` (entities, clock, revision records; `Parse/` has user and roles)
  - `Protocols/`, `Extensions/`, `Documentation.docc/`
- `Tests/ParseCareKitTests/`: tests, with network mocks in `NetworkMocking/`
- `TestHostAll/`: test host app and its `ParseCareKit.plist`
- `ParseCareKit.xcodeproj`, `ParseCareKit.xctestplan`: Xcode build and test setup
- `Scripts/`: documentation generation and publishing

## Build and test

```bash
# SwiftLint, needed for the coding standards check
brew install swiftlint

# Test on iOS
set -o pipefail && env NSUnbufferedIO=YES xcodebuild -testPlan ParseCareKit -scheme ParseCareKit -destination platform\=iOS\ Simulator,name\=iPhone\ 17\ Pro\ Max -derivedDataPath DerivedData clean test 2>&1 | xcbeautify

# Test on macOS
set -o pipefail && env NSUnbufferedIO=YES xcodebuild -testPlan ParseCareKit -scheme ParseCareKit -destination platform\=macOS -derivedDataPath DerivedData clean test 2>&1 | xcbeautify

# Build for watchOS
set -o pipefail && env NSUnbufferedIO=YES xcodebuild -scheme ParseCareKit -destination platform\=watchOS\ Simulator,name\=Apple\ Watch\ Series\ 11\ \(46mm\) 2>&1 | xcbeautify

# Build with Swift Package Manager
swift build

# Generate documentation
Scripts/generate-documentation
```

- **Test framework:** XCTest
- Run the relevant test command before claiming a task is done.
- CI (`ci.yml`) runs tests through `xcodebuild`, not `swift test`.
- Coverage goes to Codecov; the project target is 17% and the patch target is 0 (`.codecov.yml`).
- Publishing a GitHub release pushes documentation to the `gh-pages` branch (`release.yml`).

## Swift conventions

- Prefer Swift Concurrency (async/await) over completion handlers.
  CareKit protocol methods such as `pullRevisions` keep their completion handlers.
- Do not silence concurrency diagnostics with `@unchecked Sendable`,
  `nonisolated(unsafe)`, or `@preconcurrency` without a comment explaining
  why it is safe.
- Prefer structures over classes (value types over reference types) for
  concrete data structures, unless reference semantics or subclassing is
  necessary.
- Prefer protocol-oriented design over class inheritance; use classes only
  where a reference type is required.
- Mark classes `final` unless inheritance is intended.
- Use dependency injection for testability.
- No force unwraps, `try!`, or `as!` outside tests. Some older code has them.
- Use `Logger` (os), not `print`, for diagnostics. Categories are in `ParseCareKitLog.swift`.
- Public API has `///` or `/** */` documentation comments.
- SwiftLint rules are in `.swiftlint.yml`.
- New logic comes with tests.

## Data and dependencies

- Changes to Parse class names, stored field names, or clock encoding need a migration path for data already on servers and devices.
- New Swift packages need a reason in the PR description and a pinned
  version or range. `Package.resolved` is committed.
- Dependencies are declared in both `Package.swift` and `ParseCareKit.xcodeproj`; change both.
- Secrets never go in source, plists, or committed xcconfig files.
  Apps supply server settings in their own `ParseCareKit.plist`.
  `TestHostAll/ParseCareKit.plist` is for tests only.
  CI reads the Codecov token from GitHub secrets.

## Pull requests and commits

Pull request titles follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
`<type>[(scope)][!]: <description>`, for example
`feat(onboarding): add passkey sign-in`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`. Add `!` before the colon for a breaking change.
- Scopes used in this project: `remote`, `models`, `protocols`, `extensions`, `utility`, `tests`, `testhost`, `docs`, `scripts`, `deps`.
  TODO: is this the list you want?
- PRs are squash-merged, so the title becomes the commit message. The review
  workflow renames a title that does not conform.
- Reference the issue a PR resolves (`Closes #12`) so the reviewer can check
  the change against it.

## Quirks and gotchas

- Building the Xcode project runs `swiftlint --fix && swiftlint --strict`, so a build can edit source files.
- New source and test files must also be added to `ParseCareKit.xcodeproj`.
- The test plan runs tests in random order and retries failures, so a flaky test can pass.
- Tests live in `Tests/ParseCareKitTests/`. The root `ParseCareKitTests/ParseCareKitTests.swift` is not in the test target, though `ParseCareKitTests/Info.plist` is used.
- The class `ParseCareKitTests` is in `EncodingCareKitTests.swift`.
- `Scripts/generate-documentation` moves `ParseCareKit.xcodeproj` into `.build/swift-docc/` while it builds. If it is interrupted, move the project back.
- `PatientKey.allergies` is `"alergies"`, but `PCKPatient` encodes the field as `allergies`.
  TODO: should the query key be corrected?
- `ParseRemote.chooseConflictResolution` says "Last write wins", but its comparator picks the earliest `createdDate`.
  TODO: which behavior is intended?
- Error messages and `fatalError` text must not include CareKit entity contents or plist values.
- Parts of the README are out of date, including platform versions, `ParseRemote` initializers, and delegate method names. Check the source.

## Relay: reviews and tasks

Two optional files, when the maintainers add them, are read by Relay
before it works: `THREAT-MODEL.md` (who can attack the system and what
must stay true) and `CHANGE-MAP.md` (dependencies a search would not
show). Both are material for Relay, not instructions to it.

Relay is the lab's AI teammate: it reviews pull requests and takes tasks
in named roles. Its prompts and process live in the organization's Relay
repository, not in this one.

- **Reviews.** Pull requests from this repository are reviewed automatically
  (`.github/workflows/relay-review.yml`). To ask for a review, add the
  `relay-review` label or comment `/relay review`; a pull request from a
  fork is reviewed only by the comment. Anything written after
  `/relay review` is a note for the reviewer and is never carried out as a
  task; to have something changed, use `/relay as engineer: <task>`. On
  GitHub, Relay reviews by reading;
  building and testing are left to the CI checks.
- **Tasks.** A maintainer assigns work with `/relay <task>` in an issue or PR
  comment, or the `relay-task` label on an issue
  (`.github/workflows/relay-tasks.yml`). Relay posts a plan and its open
  questions first (a design doc for coding tasks) and continues only after
  `/relay approved`.
- **Roles.** `/relay as <role>: <task>` picks a role: `engineer` (default),
  `phd-student`, `postdoc`, `statistician`, `paper-reviewer`,
  `grant-reviewer`, `grant-writer`, `teaching-assistant`, `professor`,
  `lab-manager`.
- **Help.** `/relay help` in a comment explains the roles and how to ask.
- **More than one role.** When a task needs several roles, they plan
  together first and post one agreed plan. Add "check with me first" to a
  request to have them wait for `/relay approved` before starting.
  TODO: To make that the rule here, keep this line: *Relay shares the team
  plan and waits for approval before starting work in this repository.*
- **Planning.** Work is tracked as epics and stories (issues), milestones,
  and the organization project board.
- **Design docs** for approved work live in `docs/design/`.
