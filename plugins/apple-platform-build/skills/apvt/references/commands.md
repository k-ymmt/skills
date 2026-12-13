# apvt command reference

Condensed from `apvt --help`, `apvt <command> --help`, and the README of https://github.com/k-ymmt/apvt (apvt 0.9.1). When a detail matters, `apvt <command> --help` is authoritative for the installed version.

## Commands

| command | does |
|---|---|
| `apvt run [--scheme S] [--platform P] [--device D] [--no-launch] [--warnings] [-- <app arguments>]` | Finds the `.xcworkspace` / `.xcodeproj` in the current folder, its app scheme and the destination (the booted simulator or this Mac), builds with `xcodebuild` in Xcode's DerivedData (Debug), then `apvt launch`es the built app. A failed build prints only its `file:line: error:` lines. `--project` / `--workspace` / `--configuration` when needed. |
| `apvt launch <app> [-- <app arguments>] [--device D] [--wait S] [--identity I] [--rebuild]` | Starts (or restarts: a running instance is terminated first) an app with the agent and waits until the agent answers (`--wait`, default 15 s). `<app>` is a built macOS `.app`, a built simulator `.app`, or the bundle id of an app installed on the booted simulator. Simulator: runs `setup` when needed, turns on the accessibility setting that identifiers and `tap` need when something switched it off, installs a given `.app`, launches with simctl. macOS: loads the agent through `DYLD_INSERT_LIBRARIES`, signs the agent with the app's team certificate when the Hardened Runtime requires it (`--identity` picks another), issues a sandbox extension for a sandboxed app, and refuses an app that can never load the agent (a release build), naming the build setting to change. |
| `apvt setup [--device D] [--rebuild]` | Simulator only. Builds the agent for the simulator (cached under `~/Library/Caches/apvt/`) and sets `DYLD_INSERT_LIBRARIES` in the simulator's launchd, so every app launched afterwards by `simctl` or the home screen loads it. Apps already running must be relaunched. Lasts until the simulator shuts down. |
| `apvt teardown [--device D]` | Simulator only. Undoes `setup`; apps launched from then on run without the agent. |
| `apvt status [--device D]` | Booted simulators, whether each is set up, simulator apps running with the agent and without it (with the exact relaunch command), and macOS apps that have the agent (with `loaded by launch` or `loaded by env`, and `sandboxed: pipes`). |
| `apvt inspect` | Layout issues on the current screen (macOS: in one window), one per line, with `@N` node numbers and the fix per rule; with `--source <dir>`, the source lines each issue probably comes from. Notes failed requests, active `net` rules, logged errors and hangs. Exit 1 on an error. |
| `apvt verify --baseline before.json [--source dir] [--save after.json] [--ignore rule:selector]` | Compares the screen now with a snapshot saved by `inspect --save`: fixed, still there, new (matched by type, identifier and text, since `@N` changes), and how the old issues' nodes moved or resized. Exit 1 while errors remain (`--fail-on`). |
| `apvt tap <selector> [--index n] [--fallback] [--modifiers cmd,shift,option,ctrl] [--double] [--right] [--include-system]` | Taps (macOS: clicks) the middle of the node's visible part, then waits for the screen to settle. iOS: a synthesized touch (UIKit controls, list rows; a text field gets the keyboard focus); SwiftUI buttons, toggles and links, in a list too, pressed through accessibility; a view with an `.onTapGesture` gets a touch event its gesture sees. macOS: a click posted to the app's event queue, which also works while another app is in front. A `#identifier` the app set reaches system chrome (a toolbar button) when nothing of the app's has it; `--include-system` matches system and private views by any selector, and "no node matches" says when a system view would. A segmented `Picker`'s option (`text:Second`) is tapped on the `UISegment` that draws it; a `Button` in a `ContentUnavailableView`'s actions is pressed. `--index` counts only nodes on screen, so a removed `List` row's hidden cell is skipped. A node scrolled or clipped out of view is refused: scroll it into view first. No Accessibility permission, no simulator window. Says when another view took the tap and when the app crashed, and prints `warning:` when the control or gesture most likely did not get it. A Toggle, UISwitch, NSSwitch, checkbox or a row holding one is tapped on the switch and prints `switch @30 Switch: off → on`, or `warning: switch … is still off after the tap`. `--fallback`: public API only (control actions, row selection, accessibility activation); does not run `.onTapGesture` on iOS. `--modifiers` holds keys during the touch or click (aliases `⌘`, `command`, `alt`, `opt`, `control`, …): macOS posts flagsChanged events and answers `NSEvent.modifierFlags`; iOS sends the keys through the hardware keyboard so `UIEvent.modifierFlags` and UIKit gesture recognizers see them, but `.onTapGesture` most likely does not run (the tap warns). `--double` taps twice as one double tap (UIKit recognizers and SwiftUI `.onTapGesture(count: 2)`). `--right` is a right click (macOS only). macOS: a tap that opens a menu prints `a menu opened as window 1: "Rename", … · apvt tap 'text=Rename' --window 1 · apvt key esc closes it`. A tap with any of these is always a real touch, never an accessibility press. |
| `apvt shake [--direct]` | iOS Simulator only. Does what Simulator's Device › Shake does (`simctl notify_post <udid> com.apple.UIKit.SimulatorShake`), after the agent has found the key window's first responder and the `motionBegan` / `motionEnded` overrides up its responder chain and started watching them (each call recorded, then run unchanged). Prints where the shake went, one `got it: <responder> — motionEnded (…, in <binary>)` line per override of the app that got it, `UIKit got it too: …`, and a `warning:` when nothing of the app's got it; then settles like `tap`. Within 10 s of a launch it lets the screen settle first. `--direct`: the agent gives UIKit's motion event, set to a shake, to the first responder's `motionBegan` / `motionEnded` itself. Not reached: CoreMotion accelerometer shake detection. macOS: usage error (exit 2). |
| `apvt key <combo>... [--direct]` | Presses keys one after another: `cmd+s`, `cmd+shift+z` (also `⌘⇧Z`, `cmd-s`), `esc`, `tab`, `shift+tab`, `return`, `delete`, `forwarddelete`, `space`, `up`/`down`/`left`/`right`, `home`/`end`/`pageup`/`pagedown`, `f1`–`f12`, characters (`A` = shift+a, `?` = shift+/). Prints per key what took it (`menu item "Save" (File)`, `key command "Save" ⌘S of …`, the focused field, the open menu) and the method, the focus after it and the field's value, then waits for the screen to settle. macOS: key events in the app's event queue, so menu key equivalents, `.keyboardShortcut`, `.onKeyPress`, `keyDown` and the field editor all see them. iOS: UIKit's hardware keyboard events and presses (`UIKeyCommand`, `.keyboardShortcut`, `.onKeyPress`, `pressesBegan`); characters, space, delete and return in a focused field are typed through `UIKeyInput`. The first key after an iOS launch can take 5–15 s. `--direct` (iOS): perform the key command or edit the field without key events. |
| `apvt flow <file.yml> [--from N] [--until N] [--var NAME=value] [--keep-going] [--verbose]` | Runs the file's steps (`app:`, `device:` or `platform:`, `steps:` of apvt commands without `apvt`: `run`, `launch`, `tap`, `key`, `shake`, `type`, `inspect`, `verify`, `assert`, `query`, `tree`, `screenshot`, `net …`, `logs`, `crash`, `status`, `wait <s>`) in the file's folder, adding the flow's `--app` / `--device` / `--platform`, and prints ✓ / ✗ per step, with a tap's `warning:` lines under it. A failed check is ✗ and the flow goes on; a step that cannot run stops it (`!`) with its output. `${NAME}` / `${NAME:-default}` from `--var` or the environment. Exit 0 all passed, 1 a check failed, 3 stopped. `--app` / `--device` / `--platform` override the file's. |
| `apvt perf [--for S] [--top N] [--all] [--save f.json] [-- <command>]` | SwiftUI body evaluations per view type of the app (updates, instances, ms per update, total ms, `same`) and frame intervals, measured for `--for` seconds (default 3) or while `<command>` runs plus 0.5 s (`apvt …` runs this apvt). Findings: `slow-body`, `over-invalidation`, `slow-frames`, each with a fix. `apvt perf start` / `apvt perf stop` measure around anything; `apvt perf report f.json` reprints a saved one. Reads SwiftUI's private AttributeGraph profiler: `same` is exact on macOS, approximate in the simulator; it says `cannot measure` on an OS without the symbols. |
| `apvt net [show <id> \| mock \| fail \| rewrite \| rules \| remove \| save f.har \| replay f.har [--strict]]` | The app's HTTP requests since launch (URLSession, NSURLConnection), and rules that answer or change them: `mock <url> --json '…' [--status] [--delay ms] [--times n]`, `fail <url> --error offline\|timeout\|dns\|…`, `rewrite <url> --set 'items[0].title="…"'`. A URL pattern is a substring, a `*` pattern or `re:<regex>`. Rules apply to later requests and last across relaunches until `remove`. `save` / `replay` use HAR (also from Proxyman, Charles or a browser). |
| `apvt logs [--level error\|hang] [--since 30s]` | os_log / Logger / NSLog of the app and its stdout / stderr; `--level hang`: main-thread hangs of a second or more with the app's function that blocked. |
| `apvt crash [--app A] [--lines N]` | The last crash: cause (Swift's message, the exception, the signal), the app's frame with file:line from the system's crash report, the crashed thread, and the prints, requests and hangs just before. Works after the app is gone. |
| `apvt tree` | The view tree with frames: `@N Type #identifier "text" (x,y wxh) [SwiftUI modifiers] {traits} !issues`. Same-frame chains print as `A > B`. |
| `apvt query <selector>` | Every node the selector matches: frame, ancestors, children, text metrics, issues. Exit 1 when nothing matches. |
| `apvt assert <selector> [checks]` | Checks every matching node; exit 1 when any check fails. With no checks, asserts existence. |
| `apvt screenshot <file.png>` | PNG of the screen (macOS: the inspected window) with issues outlined and labelled `@N` (red: error, orange: warning, dashed: the other nodes an issue involves). |
| `apvt rules [--platform ios-simulator\|macos]` | What `inspect` checks and how to fix each, worded for that platform (default `ios-simulator`). |
| `apvt type <text> [--replace] [--submit]` | Inserts text into the text input that has keyboard focus, through `UIKeyInput` (macOS: `NSTextInputClient`) as the keyboard does (SwiftUI bindings and delegates see it). `--replace` clears the field first, `--submit` presses Return. Prints the field and its value. Tap or click the field first. Takes `--device`, `--app`, `--window`, `--platform`, `--wait`, `--json`. |
| `apvt launch-env [<App.app>] [--device D] [--identity I] [--xcode] [--shell] [--compact]` | Prints, as JSON (one line with `--compact`; quoted `KEY=value` lines with `--shell`), the environment that makes an app launched by Xcode load the agent. Without an argument, for simulator apps: pass it as `environmentVariables` of Xcode MCP's `DeviceInteractionInstallAndRun` (`--xcode` adds `"$(inherited)": ""`), or put it in the scheme's Run environment; builds the agent if needed and leaves launchd alone. With a macOS `.app`: the variables for that app, for the scheme's Run > Environment Variables (Xcode MCP's `RunProject` takes no environment); for a sandboxed app they include a sandbox extension token valid until the Mac restarts. |
| `apvt guide` / `apvt skill [--install]` | The long help; a SKILL.md for coding agents. |
| `apvt debug swiftui-raw <file.json>` / `apvt debug methods <Class>` | Diagnostics for apvt itself; not needed for layout work. |

## Options shared by inspect, verify, tree, query, assert, screenshot, tap, type

| option | meaning |
|---|---|
| `--device <name\|udid>` | Simulator. Default: the only booted one. |
| `--app <bundle-id\|process\|pid>` | App. Default: the only running app whose agent answers, in a simulator or on the Mac (in a simulator only the foreground app does). |
| `--window <number\|title>` | macOS: the window to look at, by number (1 is the frontmost) or title (exact, else containing). Default: the key window; the header of every report lists the others. |
| `--platform ios-simulator\|macos` | Which side to ask. Default: wherever the one answering app is. Needed, like `--app`, when a simulator app and a macOS app both have the agent. |
| `--wait <seconds>` | Wait for the app's agent to appear, for example right after `simctl launch`. Use `--wait 10` after a launch not made by `apvt launch`. |
| `--settle` | Take snapshots until two in a row have the same layout and no request is running (up to 5 s after the first), then look; it names the nodes that kept changing. After a launch, a tap or a reload. |
| `--snapshot <file.json>` | Read a snapshot saved with `--save` instead of asking the app. Not for `screenshot`. |
| `--json` | Print JSON instead of text. |

`inspect`, `verify` and `tree` take `--save <file.json>`. `inspect` and `verify` take `--source <dir>` (default `$APVT_SOURCE`) and `--ignore <rule>:<selector>` (repeatable): leaves out that rule's issues on the nodes the selector matches (for `overlap`, either node), as in `--ignore 'truncated:#title'`. A note counts what was left out and names an `--ignore` that matched nothing; `verify` refuses `@N` selectors. `inspect` also takes `--annotate <file.png>` (screenshot with the issues outlined), `--rule <name>` (repeatable or comma-separated, to run only some rules), `--limit <n>` (0 = all, default 40), `--fail-on error|warning|never` (default `error`), and `--min-target <pt>` (default 24, the `small-target` threshold).

`tree` takes `--all` (include private views, system chrome and what a hidden view holds, such as a `List` cell kept for reuse), `--depth <n>`, and `--root <selector>` (only the subtree of the first match). `query`, `assert` and `tap` take `--include-system`. `screenshot` takes `--outline issues|all` (`all` also boxes every visible element in blue with its `@N`) and `--plain` (no drawing).

## Selectors (query, assert, tree --root, assert references)

| selector | matches |
|---|---|
| `@12` | the node numbered 12 in this snapshot (numbers change between snapshots) |
| `#follow` | accessibility identifier equals `follow` |
| `text:Follow` | text, label or placeholder contains `Follow`, case-insensitive |
| `text="Recent posts"` | text is exactly `Recent posts` |
| `type:Button` | type or class name, case-insensitive (`Text`, `UILabel`, `HStack`, `.frame`, …) |
| `role:control` | role: `window`, `container`, `text`, `image`, `control`, `shape`, `spacer`, `scroll`, `hosting` |
| `follow` | bare word: an identifier, or else an exact text |

Join terms with commas; all must match: `type:Text,text:Inbox`. Quote the whole selector in the shell. Only `@N` reaches system and private views unless `--include-system` is given; `tap` also lets a `#identifier` reach them when nothing of the app's matches.

## Assertion checks

Every check runs on every node the selector matches. A `<ref>` is a selector that matches exactly one node, or `screen` / `safe-area` (macOS: `window`). A `<size>` is a number or an operator and number: `150`, `">=44"`, `"<=100"`. Equality checks allow `--tolerance <pt>` of slack (default 0.5).

| flag | passes when |
|---|---|
| `--count <n>` | exactly n nodes match |
| `--visible` | on screen (macOS: inside the window), not hidden, not clipped, not zero-sized |
| `--inside <ref>` | the frame lies within the reference |
| `--not-truncated` | no `truncated`, `squeezed` or `clipped` issue on the node |
| `--no-overlap` | no `overlap` issue involving the node |
| `--no-issues` | no issue of any rule on the node |
| `--width <size>` / `--height <size>` | the frame's size satisfies the comparison |
| `--min-width <n>` / `--min-height <n>` | shorthand for `">=n"` |
| `--align-leading`, `--align-trailing`, `--align-top`, `--align-bottom`, `--align-center-x`, `--align-center-y <ref>` | that edge or center equals the reference's |
| `--same-width <ref>` / `--same-height <ref>` | the size equals the reference's |
| `--left-of`, `--right-of`, `--above`, `--below <ref>` | entirely on that side of the reference |
| `--spacing <size>` | with a direction flag: the gap between the two |

Output is one `PASS` / `FAIL` line per check with the measured values, then a summary line.

## Rules and fixes

| rule | finds | fix (summary of `apvt rules`) |
|---|---|---|
| `offscreen` | content cut off by, or beyond, the screen edge (macOS: the window's), not inside a scroll view | Find the container that grew wider than the screen or window or the fixed size/offset that moved it. SwiftUI: remove `.fixedSize()` / fixed `.frame(width:)` on long content, let Text wrap, or use `ViewThatFits` / a ScrollView; on macOS also give the window a minimum size its content fits (`.frame(minWidth:minHeight:)` on the root view with `.windowResizability(.contentSize)`). UIKit / AppKit: pin leading and trailing instead of a fixed width; AppKit: set the window's `contentMinSize`. |
| `wider-than-screen` | a container wider than the screen (macOS: the window), naming the fixed-size children that pushed it | SwiftUI: drop `.fixedSize()`, replace `.frame(width: N)` with `.frame(maxWidth: .infinity)`, add `.lineLimit` / `.minimumScaleFactor`, wrap in `ScrollView(.horizontal)`, or (macOS) raise the window's minimum width. UIKit / AppKit: replace width constants with leading/trailing constraints or lower their priority. |
| `clipped` | content hidden by an ancestor that clips (`clipsToBounds`, `.clipped()`) | Grow the clipping container or drop its fixed height, or remove the clipping. UIKit / AppKit: constrain the container's height to its content. |
| `truncated` | text that needs more room than its frame, measured with its font | SwiftUI: remove fixed `.frame(width:/height:)` or `.lineLimit(1)`, or let it wrap with `.fixedSize(horizontal: false, vertical: true)`. UIKit: `numberOfLines = 0` and pin leading/trailing. AppKit: `NSTextField(wrappingLabelWithString:)` with leading/trailing constraints; for a button drop the width constant. If one line is intended, shorten the text or add `minimumScaleFactor`. |
| `squeezed` | text narrower than its longest word, or a control collapsed to zero | A sibling took the space. SwiftUI: `.layoutPriority(1)` or `.fixedSize()` on the squeezed view, and let the long sibling truncate or wrap. UIKit / AppKit: raise the content compression resistance priority. |
| `overlap` | texts or controls drawn on top of each other (an error when a text crosses a control's edge, a warning when it sits wholly inside one) | SwiftUI: an `.offset()` or `ZStack` moved one onto another; use `.overlay(alignment:)`, padding or alignment instead. UIKit / AppKit: constrain one below/beside the other instead of to the same anchors. |
| `unsafe-area` | text or a control under the status bar, Dynamic Island or home indicator (off on macOS) | SwiftUI: apply `.ignoresSafeArea()` only to the background, not the content. UIKit: constrain to `view.safeAreaLayoutGuide`. |
| `small-target` | a control smaller than 24x24pt (WCAG 2.5.8); off on macOS unless `--rule small-target` | Make the tappable area at least 44x44pt (HIG): SwiftUI `.frame(minWidth: 44, minHeight: 44)` plus `.contentShape(Rectangle())`; UIKit larger bounds or `point(inside:with:)`. |
| `lone-divider` | a SwiftUI `Divider` alone in an `HStack`, drawn as a vertical line about 10pt tall that separates nothing (a warning) | In an `HStack` a Divider is vertical. For a horizontal rule wrap it in a `VStack` or move it out of the `HStack`. |
| `ambiguous-layout` | a UIKit or AppKit view whose Auto Layout frame is ambiguous | Add the missing constraints so x, y, width and height are each determined. |
| `broken-constraint` | `Unable to simultaneously satisfy constraints`, with the conflicting set | Remove one of the listed constraints or lower one's priority below 1000. |

Not checked: contrast and color. Conflicts inside UIKit's own views (alerts, the keyboard) are left out.

## Exit codes

| code | meaning |
|---|---|
| 0 | ok |
| 1 | a check failed: `assert` failed, `inspect` found an error (or a warning with `--fail-on warning`), `verify` found errors left, a `flow` check failed, `query` matched nothing |
| 2 | usage error (bad selector, size, rule name) |
| 3 | environment or app: no booted simulator, not set up, no app with the agent, nothing focused for `type`, an app that cannot load the agent, a crash after `tap` / `type`; `flow`: stopped at a step |

Errors print `error:` / `why:` / `fix:` lines with the command that fixes the situation; run that command rather than retrying.

## Why Xcode's Run needs launch-env

Simulator: 
`apvt setup` sets `DYLD_INSERT_LIBRARIES` in the simulator's launchd. Xcode's Run passes its own `DYLD_INSERT_LIBRARIES` (the Main Thread Checker), which replaces launchd's value, and Xcode re-imports any debugger breakpoint without its commands, so loading the agent through the debugger was dropped. Either pass `apvt launch-env`'s variables to Xcode's launch (they put the agent itself into `DYLD_INSERT_LIBRARIES` for that launch), or stop and relaunch with `xcrun simctl launch <udid> <bundle-id>`; the installed build then starts with the agent. SwiftUI frames are only available when the agent is in before the first view graph is built, which is why relaunching, not attaching, is required.

macOS: there is no launchd setup; the agent goes into each launch. `apvt launch` passes it to `open -n --env`. Xcode's Run starts the executable with the scheme's environment, so the variables of `apvt launch-env App.app` must be in the scheme. Whether dyld and library validation accept the agent depends on the app's signature: an ad-hoc Debug build ("Sign to Run Locally") loads it as is; a Debug build signed by a development certificate needs the agent signed by the same team, which apvt does from the keychain; Hardened Runtime without `get-task-allow` (a release build) never loads it.

## Sample app

`Examples/APVTSample` in the apvt repository has screens with planted defects (`profile`, `pricing`, `badge`, `header`, `form`, `uikit`, `divider`), clean ones (`settings`, `feed`, `network`), `trouble` (hangs and crashes on purpose: `apvt tap '#crash-swift'`, then `apvt crash`) and `perf` (`apvt perf` reports slow-body `SlowSummary`, over-invalidation `ModelRow` and slow-frames), `keys` (shortcuts, focus, modifier and double taps; `flows/keys.yml`, on an iPad simulator for iOS) and `shake` (`apvt shake` must count on both the SwiftUI and the UIKit counter; `flows/shake.yml`); example flows are in `Examples/*/flows/`; open one with `xcrun simctl launch booted dev.apvt.sample -screen pricing`. `Examples/APVTMacSample` is the macOS counterpart (a sandboxed app with fixed 420x520pt windows; screens `profile`, `pricing`, `badge`, `header`, `form`, `appkit`, `divider` with defects, `settings`, `feed`, `network` clean, `trouble`, `perf`, `keys` with a context menu and a ⌘/⇧-click list): build it, then `apvt launch path/to/APVTMacSample.app -- -screen pricing`. `-inspector YES` adds a second window and `-sheet YES` a sheet, for practicing `--window`. Either is a quick way to confirm the setup works before inspecting the user's app.
