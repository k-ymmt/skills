---
name: apvt
description: Find and fix layout mistakes in an iOS app running in the iOS Simulator or in a native macOS app (AppKit or SwiftUI) with apvt (Apple Platform View Tester), which reads the live view tree with frames in points, and measure SwiftUI views that re-evaluate their body too often or too slowly. Use after changing a SwiftUI view, UIKit or AppKit layout, when a user reports text cut off, overlapping, truncated, off-screen or outside the window, under the status bar, or too small to tap, when a SwiftUI screen stutters, hitches or burns CPU, or when asked to verify a screen's or window's layout, assert view positions, replay the steps to a screen, press keyboard shortcuts or modifier-clicks in the app, shake the simulator, or get an annotated screenshot. Not for physical devices, Mac Catalyst, release builds, or color contrast.
argument-hint: "[screen or question, e.g. 'check the profile screen' or 'is #follow at least 44pt wide']"
metadata:
  short-description: Find layout bugs and slow SwiftUI views in a running app
---

# apvt: see the real layout of a simulator or Mac app

`apvt` (https://github.com/k-ymmt/apvt) injects a small agent into an app launched on the iOS Simulator or on the Mac and reports what the views really look like: the tree with frames in points, and the layout mistakes in it. It also taps (with modifier keys), presses keys and shortcuts, types, replays the steps to a screen (`apvt flow`), records the app's requests, logs and crashes, and counts SwiftUI body evaluations (`apvt perf`). Use it instead of guessing from a screenshot or from the source, because SwiftUI's final frames are only known at runtime and a screenshot cannot tell a truncated text from an intentionally short one.

## Task

$ARGUMENTS

If the line above still reads `$ARGUMENTS` literally, the task is the text the user wrote alongside the skill mention; with nothing given, inspect the screen the app currently shows and fix the errors it reports.

## Preconditions

- `apvt` on PATH. If `apvt --version` fails, tell the user in one sentence and give `brew install k-ymmt/tap/apvt`; do not install it unasked. It needs macOS 15+, Xcode (with the iOS Simulator platform for simulator apps), and Swift 6.2+.
- apvt 0.9.1 or newer. If `apvt --version` is lower, give `brew upgrade apvt`.
- Supported: apps in the iOS Simulator, and native AppKit or SwiftUI macOS apps from a Debug build of the user's own project. Not supported: physical devices, Mac Catalyst or iOS apps on the Mac, release builds, apps the user did not build. For those, say so and fall back to the Xcode MCP tools of the `apple-platform-build` skill. To verify behavior (taps, flows, crashes, logs) in the simulator rather than layout alone, use the `simulator-verify` skill, which drives the app and calls apvt on each screen.
- iOS: one booted simulator, or pass `--device <name|udid>` to every command.

## Workflow

1. **Build.** In the folder of the `.xcodeproj` / `.xcworkspace`, `apvt run [-- app arguments]` builds (Debug, Xcode's DerivedData, so incremental), prints only the error lines when the build fails, and launches the app with the agent: steps 1 and 2 in one command (`--scheme`, `--platform macos`, `--no-launch` when needed). Otherwise `BuildProject` (Xcode MCP) or `xcodebuild`, Debug configuration. The path of the built `.app` is `BUILT_PRODUCTS_DIR/FULL_PRODUCT_NAME` from `xcodebuild -showBuildSettings`; for a simulator app the bundle id (`PRODUCT_BUNDLE_IDENTIFIER`) also works.
2. **Launch so the agent loads.** `apvt launch` is the simple path for both platforms. It terminates a running instance, starts the app with the agent, and waits until the agent answers; arguments after `--` go to the app:

   ```bash
   apvt launch path/to/MyApp.app -- -screen profile
   ```

   - iOS Simulator: it runs `apvt setup` when the simulator is not set up yet (once per boot), installs a given `.app`, and launches it. After setup, `xcrun simctl launch` and the home screen also start apps with the agent.
   - macOS: nothing to set up. It refuses an app that can never load the agent (Hardened Runtime without `get-task-allow`, as in a release build) and its error says which build setting to change; apvt never re-signs the app. With the Hardened Runtime it signs its own agent with the app's team certificate from the keychain (`--identity` picks another). Sandboxed apps work.
   - **Launched by Xcode instead** (Run, `RunProject`, `DeviceInteractionInstallAndRun`): Xcode replaces the variables that load the agent, so that app answers nothing unless the launch gets them. In the simulator, `apvt launch-env --xcode --device <udid>` prints JSON with `"$(inherited)": ""`; pass it as `environmentVariables` of `DeviceInteractionInstallAndRun` (the `simulator-verify` skill builds on this). For a Mac app, `apvt launch-env path/to/MyApp.app` prints the variables for the scheme's Run > Environment Variables, because `RunProject` takes no environment; editing the scheme changes the user's project, so ask first, and prefer `apvt launch` when Xcode's console is not needed. The sandbox token in it lasts until the Mac restarts.

   `apvt status` lists the apps that carry the agent on both platforms and prints the relaunch command for simulator apps running without it.
3. **Reach the screen.** Launch arguments (`-- -screen profile`), a deep link (`xcrun simctl openurl booted <url>` in the simulator), or `apvt tap <selector>` (`apvt tap '#settings'`, `apvt tap text:Checkout`): it taps (macOS: clicks) the middle of the node's visible part, then waits for the screen to settle, with no Accessibility permission and no simulator window; it says when another view took the tap. A toolbar button is tapped by the identifier the app gave it (`apvt tap '#add'`), which reaches system chrome when nothing of the app's has it; add `--include-system` to match system views by text or type too, as "no node matches" suggests when one would. A segmented `Picker`'s option is `apvt tap text:Second`. After a `List` row is removed, `--index 1` is the first match on screen. Read a `warning:` line as "the tap most likely did nothing" and follow its advice before judging the screen. A Toggle, a switch or a row holding one is tapped on the switch itself and the tap reports the change, `switch @30 Switch: off → on`, or warns when the value stayed the same; trust that line rather than the label's text. Tapping a text field focuses it; then `apvt type "text"` (`--replace`, `--submit` for Return). Keys and shortcuts: `apvt key cmd+s`, `apvt key tab shift+tab`, `apvt key esc`, `apvt key down down return` (one line per key: what took it, a menu item or key command by name, and where the focus went); a modified click: `apvt tap '#row' --modifiers cmd,shift`, `--double`, and on macOS `--right`. When a tap opens a menu on macOS, its output lists the items and the command that picks one (`apvt tap 'text=Rename' --window 1`); use that command, since the menu is a window of its own. Shake (iOS Simulator): `apvt shake` does Device › Shake and names the app's `motionEnded` overrides that got it (`got it: …` lines); a `warning:` means nothing of the app's was on the first responder's chain, and `--direct` sends the shake from inside the app. In the simulator only the foreground app answers; iOS suspends the others. When the screen takes several steps to reach, write them into a flow file once (see Flows) instead of retyping them after every fix.
4. **Inspect.** After `apvt launch` the agent is already up; after any other launch add `--wait 10`:

   ```bash
   apvt inspect --source . --save before.json
   ```

   Each line names a rule, a node `@N`, its frame `(x,y widthxheight)` in points, and what is wrong, followed by how to fix that kind of issue. With `--source <dir>`, `src file:line` lines under an issue name the modifiers or constraints that probably cause it; read those first (they are guesses from the code's text). `inspect` already says how to fix what it found, so `apvt rules` is not a step. Exit code 1 means at least one error; 0 means none (`--fail-on warning` to tighten, `--fail-on never` for a report only). `--save` keeps the evidence for `verify`; add `--annotate before.png` and read the PNG when the text alone does not make the problem clear. A note about failed requests, logged errors or a main-thread hang points outside the layout: read `apvt net` / `apvt logs` first. After a launch or tap whose screen still loads, add `--settle`.

   When a finding is meant to be there (a title that may end in "…"), leave it out with `--ignore 'truncated:#title'` (a rule and a selector, repeatable) on `inspect` and `verify`, so the exit code still catches the rest. Use it only where the user, the spec or the code shows the intent, never to get to exit 0, and list each one in the report. `verify` takes no `@N` there, because the numbers change.

   On macOS, `inspect` and every other command look at one window: the key window unless `--window <number|title>` names another. Read the header line before the issues: it names the window inspected, and an `other windows:` line lists the rest. If the window you are checking is not the one named, rerun with `--window <title>`, and keep passing it to `query`, `assert` and `screenshot`. The key window may be an inspector panel or a sheet; "no issues" (exit 0) for the wrong window proves nothing. Frames there are points from the window's top-left corner, title bar included.
5. **Understand one node before editing.** `apvt query @N` shows the node, its ancestors with their frames and SwiftUI modifiers, text metrics (the width the text needs versus what it has), and its issues; this is what points at the modifier or constraint to change. `apvt tree --root <selector>` shows a subtree; `apvt rules` repeats the fix for each rule (`apvt rules --platform macos` for the Mac wording). Rule messages already name suspects (for example the `.fixedSize` child that pushed a container past the screen or window); start from those.
6. **Fix, rebuild, relaunch, verify.** `apvt run` (or the flow), then `apvt verify --baseline before.json --source .`: fixed, still there and new issues, matched by type, identifier and text, and where the old nodes are now; it exits 1 while errors remain. Node numbers change between snapshots, so re-read them from the new output instead of reusing old `@N`. Stop and report after three rounds on the same issue rather than thrashing.
7. **Assert what you meant**, not only that `inspect` is quiet. `inspect` checks only its listed rules; an assertion fixes the intent in a command the user can rerun:

   ```bash
   apvt assert '#follow' --visible --inside safe-area --min-width 44
   apvt assert 'type:Text,text:Inbox' --not-truncated --no-overlap
   apvt assert '#plan-free' --same-width '#plan-pro' --align-top '#plan-pro' --left-of '#plan-pro' --spacing 12
   ```

   Selectors: `@12`, `#identifier`, `text:Sub`, `text="Exact"`, `type:Button`, `role:control`, terms joined by commas. References (`--inside`, `--align-*`, `--left-of`, …) must match exactly one node, or be `screen` / `safe-area` (macOS: `window`).

## Flows: the steps to a screen, written once

A YAML file, one apvt command per step as typed without `apvt`:

```yaml
app: dev.example.app        # or platform: macos; device: <simulator> when several are booted
steps:
  - run -- -screen checkout # or: launch -- -screen checkout
  - tap '#email'            # quote selectors: # starts a YAML comment
  - type "${EMAIL:-a@b.dev}" --submit
  - tap '#gift-wrap'        # a switch: the step shows off → on
  - key tab cmd+s           # a key or shortcut per word
  - assert '#total' --visible --inside screen
  - inspect
```

`apvt flow checkout.yml` prints one ✓ / ✗ line per step. A failed check (`inspect` error, `assert`, `verify`) is ✗ and the flow goes on; a step that cannot run (no match, a crash) stops it with that step's output (run `apvt crash` next). Exit 0 all passed, 1 a check failed, 3 stopped. Steps run in the file's folder; `--from N` / `--until N` run part of it, `--var NAME=value` fills `${NAME}`, `--verbose` prints every output. Write one when a screen takes more than a launch argument to reach or the user wants a check they can rerun; save it next to the code (`flows/`) only if the user wants it kept.

## Performance (SwiftUI): `apvt perf`

```bash
apvt perf                          # the next 3 s (--for N), the app left alone
apvt perf -- apvt tap '#refresh'   # while a command runs (a tap, a flow), and 0.5 s after
apvt perf start; …; apvt perf stop # around anything
```

It prints the frames (slow: over 33 ms, the worst one and when), the app's view types by body evaluations (updates, instances, ms per update, total, `same`: the share whose result did not change), and findings, each with a fix:

- `slow-body X`: one evaluation of X's body takes longer than a frame. Move the work (sorting, grouping, formatting, decoding) out of `body` into the model, `init` or a `.task`, and keep the result in state.
- `over-invalidation X`: many instances re-evaluated with the same result: they read state they do not show (a whole `ObservableObject`). Pass the values they show, or use `@Observable`, or split the state.
- `slow-frames`: late frames, with the slow body that likely caused them.

To measure an interaction, run it under perf (`apvt perf -- apvt tap '#tax-toggle'`), and check the tap's `off → on` line: a tap that flipped nothing measured nothing. Measure before the fix, fix, `apvt run`, measure the same way again and compare the numbers; that comparison is the evidence. When the cause is plain in a short file, read the code first and use perf to verify the fix; it earns most where the cause is not visible in the code (many views, a library, a body slow only with real data). The counts come from SwiftUI's private AttributeGraph profiler: `same` is exact on macOS and approximate in the simulator, so treat `over-invalidation` as a hint to confirm in the code. `--save f.json` keeps a measurement (`apvt perf report f.json`), `--all` adds SwiftUI's own types.

## Requests, logs and crashes

- `apvt net` lists the app's HTTP requests since launch, `apvt net show <id>` one of them. `apvt net mock|fail|rewrite <url> …` changes the answers (long texts, empty lists, errors without a backend) until `apvt net remove`; make the app send the request again, then `inspect`. `apvt net save run.har` / `apvt net replay run.har --strict` repeat a run without the server.
- `apvt logs --level error` shows what the app logged; `--level hang` shows main-thread hangs of a second or more and the app's function that blocked.
- `apvt crash` after the app died: the cause, the app's frame with file:line, and what it printed and requested just before. `tap` and `type` say at once when the app crashed.

## Reporting

Quote the issue lines from `inspect` as apvt printed them, say which source change fixed each, and end with the final `apvt verify`, `apvt inspect`, `apvt assert` or `apvt flow` result. For performance, give the `apvt perf` numbers before and after (updates and ms of the named views, slow frames) measured the same way. When the user asked for a report only, give the issue lines with the suggested fix for each and say that the fixes are unverified. On macOS, name the window each result is for. When you could not verify, for example because the app could not be relaunched under the agent, say that first instead of reporting the fix as done. Include the annotated screenshot path when you wrote one.

## Limits worth knowing

- Fonts are only partly visible to the agent; an issue that relies on a guessed font is reported as a warning, not an error. Read warnings with that in mind.
- Contrast, color, Dynamic Type sizes other than the current one, and logic are not checked. "No issues found" means none of its rules fired on this screen.
- On macOS, `unsafe-area` and `small-target` are off (`--rule small-target` turns the latter on), and `offscreen` / `wider-than-screen` measure against the window. Sheets, popovers and panels are windows of their own.
- With an agent in a simulator app and in a macOS app at once, every command needs `--app <bundle-id>` or `--platform ios-simulator|macos`.
- Private framework views and system chrome (navigation bar, keyboard, a Mac window's title bar) are folded out of the tree and out of the issues, and so is what a hidden view holds (a `List` cell kept for reuse after its row was removed); `--all` on `tree` or `--include-system` on `query`/`assert`/`tap` brings them back. A `#identifier` in `tap` reaches system chrome on its own when nothing of the app's matches.
- A relative-date `Text` reads as the screen shows it, except one laid out with TextKit 2 (`.lineHeight(…)`, a selectable `Text`), which reads as it would read now.
- Every command takes `--json` for parsing and `--snapshot file.json` to re-read a saved snapshot without the app. `screenshot` and `--annotate` need the running app; on macOS they capture the inspected window.
- Keys: on macOS a menu item's or SwiftUI `.keyboardShortcut`'s shortcut, `.onKeyPress`, `keyDown` and text field keys all work, menu and context menus included. On iOS the keys go through UIKit's hardware keyboard (iPad or iPhone simulator): `UIKeyCommand` / `.keyboardShortcut`, `.onKeyPress` and `pressesBegan` see them; text keys in a focused field are typed as text. The first key after an iOS launch can take 5–15 s. `--right` is macOS only. `apvt key --direct` (iOS) performs the matching key command or edits the field without key events, when the hardware path does not reach the app.
- Tap gestures on iOS: a plain `apvt tap` runs `.onTapGesture`, and `--double` runs `.onTapGesture(count: 2)`. With `--modifiers` or `--fallback` the gesture most likely does not run, and the tap warns. SwiftUI buttons, toggles and links are pressed through accessibility; when the tap warns that the app offers no accessibility element, relaunch with `apvt launch`, which turns the simulator's accessibility setting on.
- Shake (iOS Simulator only): reaches `motionBegan` / `motionEnded` overrides on the first responder's chain (a first-responder view controller, a `UIWindow` override behind a SwiftUI `.onShake`). Shake detection from CoreMotion's accelerometer is not reached (the simulator has no sensor data). On macOS it is a usage error.
- `apvt teardown` undoes the simulator setup when the user wants the simulator back to normal. On the Mac, quitting the app removes the agent.

The full command, selector, assertion and rule reference is in [references/commands.md](references/commands.md); `apvt guide` and `apvt <command> --help` are authoritative for the installed version.
