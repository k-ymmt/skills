---
name: apvt
description: Find and fix layout mistakes in an iOS app running in the iOS Simulator or in a native macOS app (AppKit or SwiftUI) with apvt (Apple Platform View Tester), which reads the live view tree with frames in points. Use after changing a SwiftUI view, UIKit or AppKit layout, when a user reports text cut off, overlapping, truncated, off-screen or outside the window, under the status bar, or too small to tap, or when asked to verify a screen's or window's layout, assert view positions, or get an annotated screenshot. Not for physical devices, Mac Catalyst, release builds, or color contrast.
argument-hint: "[screen or question, e.g. 'check the profile screen' or 'is #follow at least 44pt wide']"
metadata:
  short-description: Find layout bugs in a running simulator or Mac app
---

# apvt: see the real layout of a simulator or Mac app

`apvt` (https://github.com/k-ymmt/apvt) injects a small agent into an app launched on the iOS Simulator or on the Mac and reports what the views really look like: the tree with frames in points, and the layout mistakes in it. Use it instead of guessing from a screenshot or from the source, because SwiftUI's final frames are only known at runtime and a screenshot cannot tell a truncated text from an intentionally short one.

## Task

$ARGUMENTS

If the line above still reads `$ARGUMENTS` literally, the task is the text the user wrote alongside the skill mention; with nothing given, inspect the screen the app currently shows and fix the errors it reports.

## Preconditions

- `apvt` on PATH. If `apvt --version` fails, tell the user in one sentence and give `brew install k-ymmt/tap/apvt`; do not install it unasked. It needs macOS 15+, Xcode (with the iOS Simulator platform for simulator apps), and Swift 6.2+.
- Versions: macOS apps and `apvt launch` need 0.3.0; `launch-env` and `type` need 0.2.0. If the installed apvt is older than what the task needs, give `brew upgrade apvt` and say what you can do without it.
- Supported: apps in the iOS Simulator, and native AppKit or SwiftUI macOS apps from a Debug build of the user's own project. Not supported: physical devices, Mac Catalyst or iOS apps on the Mac, release builds, apps the user did not build. For those, say so and fall back to the Xcode MCP tools of the `apple-platform-build` skill. To verify behavior (taps, flows, crashes, logs) in the simulator rather than layout alone, use the `simulator-verify` skill, which drives the app and calls apvt on each screen.
- iOS: one booted simulator, or pass `--device <name|udid>` to every command.

## Workflow

1. **Build.** `BuildProject` (Xcode MCP) or `xcodebuild`, Debug configuration. The path of the built `.app` is `BUILT_PRODUCTS_DIR/FULL_PRODUCT_NAME` from `xcodebuild -showBuildSettings`; for a simulator app the bundle id (`PRODUCT_BUNDLE_IDENTIFIER`) also works.
2. **Launch so the agent loads.** `apvt launch` is the simple path for both platforms. It terminates a running instance, starts the app with the agent, and waits until the agent answers; arguments after `--` go to the app:

   ```bash
   apvt launch path/to/MyApp.app -- -screen profile
   ```

   - iOS Simulator: it runs `apvt setup` when the simulator is not set up yet (once per boot), installs a given `.app`, and launches it. After setup, `xcrun simctl launch` and the home screen also start apps with the agent.
   - macOS: nothing to set up. It refuses an app that can never load the agent (Hardened Runtime without `get-task-allow`, as in a release build) and its error says which build setting to change; apvt never re-signs the app. With the Hardened Runtime it signs its own agent with the app's team certificate from the keychain (`--identity` picks another). Sandboxed apps work.
   - **Launched by Xcode instead** (Run, `RunProject`, `DeviceInteractionInstallAndRun`): Xcode replaces the variables that load the agent, so that app answers nothing unless the launch gets them. In the simulator, `apvt launch-env --xcode --device <udid>` prints JSON with `"$(inherited)": ""`; pass it as `environmentVariables` of `DeviceInteractionInstallAndRun` (the `simulator-verify` skill builds on this). For a Mac app, `apvt launch-env path/to/MyApp.app` prints the variables for the scheme's Run > Environment Variables, because `RunProject` takes no environment; editing the scheme changes the user's project, so ask first, and prefer `apvt launch` when Xcode's console is not needed. The sandbox token in it lasts until the Mac restarts.

   `apvt status` lists the apps that carry the agent on both platforms and prints the relaunch command for simulator apps running without it.
3. **Reach the screen.** Launch arguments (`-- -screen profile`), a deep link (`xcrun simctl openurl booted <url>` in the simulator), or the interaction tools you already have (Xcode's device interaction for the simulator, a computer-use tool for the Mac). To fill a text field, tap or click it, then run `apvt type "text"` (`--replace`, `--submit` for Return). On the Mac, a node's screen point is the window's `at (x,y)` from the `inspect` header plus the node's frame center from `apvt query`. In the simulator only the foreground app answers; iOS suspends the others.
4. **Inspect.** After `apvt launch` the agent is already up; after any other launch add `--wait 10`:

   ```bash
   apvt inspect
   ```

   Each line names a rule, a node `@N`, its frame `(x,y widthxheight)` in points, and what is wrong, followed by how to fix that kind of issue. Exit code 1 means at least one error; 0 means none (`--fail-on warning` to tighten, `--fail-on never` for a report only). Before changing code, keep the evidence: `apvt inspect --save before.json --annotate before.png`, and read the PNG when the text alone does not make the problem clear.

   On macOS, `inspect` and every other command look at one window: the key window unless `--window <number|title>` names another. Read the header line before the issues: it names the window inspected, and an `other windows:` line lists the rest. If the window you are checking is not the one named, rerun with `--window <title>`, and keep passing it to `query`, `assert` and `screenshot`. The key window may be an inspector panel or a sheet; "no issues" (exit 0) for the wrong window proves nothing. Frames there are points from the window's top-left corner, title bar included.
5. **Understand one node before editing.** `apvt query @N` shows the node, its ancestors with their frames and SwiftUI modifiers, text metrics (the width the text needs versus what it has), and its issues; this is what points at the modifier or constraint to change. `apvt tree --root <selector>` shows a subtree; `apvt rules` repeats the fix for each rule (`apvt rules --platform macos` for the Mac wording). Rule messages already name suspects (for example the `.fixedSize` child that pushed a container past the screen or window); start from those.
6. **Fix, rebuild, relaunch, inspect again.** Node numbers change between snapshots, so re-read them from the new `inspect` output instead of reusing old `@N`. Stop and report after three rounds on the same issue rather than thrashing.
7. **Assert what you meant**, not only that `inspect` is quiet. `inspect` checks only its listed rules; an assertion fixes the intent in a command the user can rerun:

   ```bash
   apvt assert '#follow' --visible --inside safe-area --min-width 44
   apvt assert 'type:Text,text:Inbox' --not-truncated --no-overlap
   apvt assert '#plan-free' --same-width '#plan-pro' --align-top '#plan-pro' --left-of '#plan-pro' --spacing 12
   ```

   Selectors: `@12`, `#identifier`, `text:Sub`, `text="Exact"`, `type:Button`, `role:control`, terms joined by commas. References (`--inside`, `--align-*`, `--left-of`, …) must match exactly one node, or be `screen` / `safe-area` (macOS: `window`).

## Reporting

Quote the issue lines from `inspect` as apvt printed them, say which source change fixed each, and end with the final `apvt inspect` or `apvt assert` result. When the user asked for a report only, give the issue lines with the suggested fix for each and say that the fixes are unverified. On macOS, name the window each result is for. When you could not verify, for example because the app could not be relaunched under the agent, say that first instead of reporting the fix as done. Include the annotated screenshot path when you wrote one.

## Limits worth knowing

- Fonts are only partly visible to the agent; an issue that relies on a guessed font is reported as a warning, not an error. Read warnings with that in mind.
- Contrast and color are not checked. Content inside a scroll view is not flagged as offscreen.
- On macOS, `unsafe-area` and `small-target` are off (`--rule small-target` turns the latter on), and `offscreen` / `wider-than-screen` measure against the window. Sheets, popovers and panels are windows of their own.
- With an agent in a simulator app and in a macOS app at once, every command needs `--app <bundle-id>` or `--platform ios-simulator|macos`.
- Private framework views and system chrome (navigation bar, keyboard, a Mac window's title bar) are folded out of the tree and out of the issues; `--all` on `tree` or `--include-system` on `query`/`assert` brings them back.
- Every command takes `--json` for parsing and `--snapshot file.json` to re-read a saved snapshot without the app. `screenshot` and `--annotate` need the running app; on macOS they capture the inspected window.
- `apvt teardown` undoes the simulator setup when the user wants the simulator back to normal. On the Mac, quitting the app removes the agent.

The full command, selector, assertion and rule reference is in [references/commands.md](references/commands.md).
