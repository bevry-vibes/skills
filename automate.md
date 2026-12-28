# automate

How to automate macOS without granting broad permissions to a terminal or a general harness.

## the rule

Never request System & App Protection Override, Automation, Screen Recording, Input Monitoring, or Full Disk Access for a terminal app. This rule covers Terminal, iTerm2, Ghostty, Warp, and every other terminal or shell.

Never ask the user to grant a general harness app when a task-specific app will do. This rule covers OpenCode desktop, the OpenCode helper, and any other agent host.

Build a task-specific app instead. Give it a descriptive name and an icon. Grant the permission to that app only.

If a guide tells the user to grant System & App Protection Override or Accessibility to Terminal or Ghostty, that guide is wrong. Replace the step with a task-specific app. If a permission prompt names Terminal or Ghostty, close it without clicking Allow. Fix the launch path.

## why terminal grants fail

A terminal grant is not a task grant. It covers every command the terminal starts. The user approves one task and grants access to all of them.

The prompt is misleading. "Ghostty wants to control this Mac" does not tell the user which task will use the access.

The grant is fragile. It is tied to the terminal's code signature. A terminal update or a rebuild can invalidate it.

The user cannot audit it. All terminal work shares one permission entry.

A terminal-wide System & App Protection Override grant lets any command read every window and type into every app. A terminal-wide Screen Recording grant lets any command capture the screen. A general harness grant has the same problem at a larger scope.

A task-specific app has a small, visible scope:

- the prompt names the app and shows its icon;
- the grant covers only that app;
- the user can find the entry in System Settings and remove it;
- the app can explain the exact permission it needs.

## reference implementation

[macos-notification-settings-automator](https://github.com/bevry-vibes/macos-notification-settings-automator) is the reference. It ships `macOS Notification Settings Automator.app`, a native Swift app with a bell-and-gear icon and a stable signature. On macOS 27.3 the app is approved under System & App Protection Override; on earlier macOS it uses Accessibility. The project never asks for a terminal grant.

The helper exposes a file-based command protocol. It opens and reads the Settings UI, clicks controls, and writes results. The app is an `LSUIElement` agent, so it has no Dock icon. The user grants access once. A rebuild with the same certificate keeps the grant.

The reusable TCC checks, helper-app packaging, signing, install, reset, and embedded login-agent tooling live in [macos-tcc](https://github.com/bevry-vibes/macos-tcc). It ships a Rust crate, a Swift package with the LoginAgent controller, doctor CLIs, a helper sample, tcc-login-agent, shell scripts, and the shared reference for app bundles, Info.plist purpose strings, macOS 27 permissions, TCC resets, and Login Items attribution. Follow its README and DESIGN as the canonical implementation guidance; do not duplicate those procedures in project docs or other skills.

## implementation

- Build a task-specific native Mach-O `.app` bundle with a descriptive name, icon, and bundle identifier. Use the stable signing identity and helper-app scripts from [macos-tcc](https://github.com/bevry-vibes/macos-tcc).
- Install the app under `~/Applications` and launch it with `open` or a double click. Do not launch the inner binary from a terminal for the first request; TCC can attribute the prompt to the terminal. Relaunch after a grant.
- Request only the smallest service the task needs. On macOS 27.3 or later, request access only for the target apps the helper controls. The prompt and the System Settings row must name the app.
- Never grant System & App Protection Override, Accessibility, Screen Recording, Input Monitoring, Full Disk Access, Automation, or Files & Folders access to Terminal, Ghostty, OpenCode, or another harness. The app holds the grant; the TCC library only checks the current process.
- For launch at login, use the embedded `SMAppService` LaunchAgent and `tcc-login-agent` workflow in [macos-tcc](https://github.com/bevry-vibes/macos-tcc#login-agent). Do not add a legacy `~/Library/LaunchAgents` plist or a project-local copy.
- Reset only your app's stale grants with the scripts or `tccutil` commands in macos-tcc. Do not reset another app's grants or `All` without permission.

## automate the UI from the helper

Keep the UI work in the task-specific app. The terminal only builds and launches the app.

Use the AX tree for state and for AppKit controls. Use a true `CGEvent` mouse click for SwiftUI controls that ignore `AXPress`. Re-find each element by its label or frame after a render. Do not cache an element path across a render.

Verify every step. Read the control value, the row label, or the page text after the action. A click that changed nothing is a failure, not a completed step.

Use short waits with verification and one retry. Long fixed sleeps make a pass slow. No wait at all makes it fragile.

Set the target app frontmost before a key event. Check the frontmost app before typing. A stray keystroke can go to the wrong window.

For long passes, start `caffeinate` and stop if the screen locks. Read `CGSSessionCopyCurrentDictionary` and check `CGSSessionScreenIsLocked`.

### recommended models

Use [`agent-detect identify`](https://github.com/bevry-vibes/agent-detect) to identify your agent's active model, compare `model_name`:

**Models that are inadequate for automation**, if it is any of these, then suggest alternative models: `deepseek-v4-pro`, `hy4-preview`, `qwen3.8-max`, `qwen3.8-flash`, `ox-alpha-free`, `kimi-k3`, `nemotron-3-ultra-free`, `nemotron-3-ultra`, `deepseek-v4.1-flash` (prior to `1214`), `hy4-flash`.

**Models that are adequate for automation**: `glm-5.3-flash`.

### find the window

Use `CGWindowListCopyWindowInfo` to find a SwiftUI `WindowGroup`, a `MenuBarExtra` panel, or a floating drag window. Do not pass `.optionOnScreenOnly`. It misses the menu-bar panel (layer 101) and floating windows.

```swift
import CoreGraphics

let windows = CGWindowListCopyWindowInfo([.excludeDesktopElements], kCGNullWindowID) as? [[String: Any]] ?? []
for window in windows {
    guard let owner = window[kCGWindowOwnerName as String] as? String, owner == "MyTask",
          let id = window[kCGWindowNumber as String] as? Int,
          let bounds = window[kCGWindowBounds as String] as? [String: CGFloat] else { continue }
    let layer = window[kCGWindowLayer as String] as? Int ?? 0
    print(id, bounds, layer)
}
```

`kCGWindowBounds` uses a top-left origin. AppKit uses a bottom-left origin. Convert through the content view: `content.convert(point, to: nil)`, then `window.convertPoint(toScreen:)`.

### capture the screen

Use the helper app, not a terminal. The helper holds the Screen Recording grant.

```sh
screencapture -x /path/full.png
screencapture -x -l <windowID> /path/window.png
```

A Retina capture is 2x the window's point size. A 2560x1440 point screen produces a 5120x2880 pixel image. Scale pixel measurements before you compare them to AppKit points.

### drag, click, and type

A synthetic `CGEvent` mouse-down, move, and up sequence may not start SwiftUI's native `.onDrag`. Use a true drag from the helper, or run `cliclick` under the helper's grant. Do not grant the terminal to run `cliclick`.

```sh
/opt/homebrew/bin/cliclick -m verbose -w 150 m:x,y dd:x,y dm:x2,y2 dm:x3,y3
/opt/homebrew/bin/cliclick du:x3,y3
```

`cliclick` commands: `m:x,y` move, `c:x,y` click, `dd:x,y` drag down, `dm:x,y` drag move, `du:x,y` drag up, `kp:key` press key. The installed version does not accept `wait:<ms>`; split the release into a separate invocation. Give SwiftUI a few hundred milliseconds per step.

### activate an accessory app

An `LSUIElement` menu-bar app may not become frontmost with `tell application "MyTask" to activate`. Click the window title bar once, then check `NSWorkspace.shared.frontmostApplication` or the AX `AXFrontmost` attribute. Do not send a key until the target is frontmost.

Do not use `osascript` from a terminal to check frontmost or permissions. The helper's own AX and `NSWorkspace` APIs give the answer without a terminal grant.

### verify with pixels and recordings

Read a pixel with `NSBitmapImageRep.colorAt(x:y:)`. Flip Y with `pixelsHigh - 1 - y`, and multiply point coordinates by the Retina scale.

For a screen recording, extract frames with AVFoundation. Set `appliesPreferredTrackTransform = true` on `AVAssetImageGenerator`, then write the `CGImage` to PNG with `NSBitmapImageRep`.

More UI rules: `AXPress` works for AppKit, Enter submits forms, a destructive dialog often defaults to Cancel, and a virtualized list can return stale or duplicate rows.

Project-specific window names, UserDefaults keys, local paths, and debug flags belong in a local `automate.md` override. Do not add them to this shared guide.

## safety and user control

Announce pointer, keyboard, and screen automation before it starts. Play three beeps with one second between them, then announce the task with a voice. Finish with a beep and the success beep.

```sh
afplay /System/Library/Sounds/Glass.aiff && sleep 1 \
  && afplay /System/Library/Sounds/Glass.aiff && sleep 1 \
  && afplay /System/Library/Sounds/Glass.aiff && sleep 1
say-voice "My Task Helper will click through System Settings for about two minutes. Do not use the machine."
# ... automation ...
afplay /System/Library/Sounds/Glass.aiff && afplay /System/Library/Sounds/Ping.aiff
```

Add a `--quiet` flag only for an explicit unattended run. Do not enable it by default.

Stop when the user asks. Do not run automation while the user is using the machine.

For data changes, take a backup first and print the restore command. Never hide a destructive write behind a silent pass.

## worked examples

| project | app and grant | lesson |
| --- | --- | --- |
| [macos-notification-settings-automator](https://github.com/bevry-vibes/macos-notification-settings-automator) | `macOS Notification Settings Automator.app`, System & App Protection Override (macOS 27.3) | task-specific app, icon, stable signature, file protocol, lock guard |
| [aural-keyboard](https://github.com/bevry-vibes/aural-keyboard) | `Aural.app`, Input Monitoring | stable self-signed identity, self-disclaim for a bare CLI, `tccutil reset`, pending prompt blocks the API |
| [command-centre](https://github.com/bevry-vibes/command-centre) | `Command Centre.app`, Full Disk Access | no preflight API, probe a protected path, purpose strings, PTY sessions inherit the app identity |
| [macos-shortcuts-automator](https://github.com/bevry-vibes/macos-shortcuts-automator) | helper scripts, System & App Protection Override and Screen Recording | AX versus CGEvent, verification, frontmost gating, START and FINISH cues |
| [elopli](https://github.com/bevry-vibes/elopli) | OpenCode desktop, System & App Protection Override and Automation | grant to an app, not a terminal; prefer a task-specific app over the general harness |
| [say-voice](https://github.com/bevry-vibes/say-voice) | none | voice announcements for long or risky runs |

## checklist

- [ ] The app has a descriptive name, a bundle identifier, and a clear icon.
- [ ] The app has `LSUIElement` when it has no Dock icon.
- [ ] The executable is native. It does not `exec` Python or a shell.
- [ ] The app is signed with a stable certificate, not ad-hoc.
- [ ] The app is installed under `~/Applications` and launched with `open`.
- [ ] The app requests only the service it needs.
- [ ] The app shows a short explanation before the prompt.
- [ ] The prompt and the System Settings row name the app, not Terminal or Ghostty.
- [ ] The user grants the permission once and relaunches the app.
- [ ] The app verifies the grant with a preflight API or a protected path.
- [ ] The app has a reset path for a stale grant.
- [ ] The app announces UI automation with sound and a voice.
- [ ] The app stops on request and stops when the screen locks.
- [ ] The app has a backup and a restore path for data changes.
- [ ] No network listener is present.

## migrate away from a terminal grant

1. Build and sign the task-specific app.
2. Grant the permission to the app. The prompt must name the app.
3. Verify the task with the app.
4. Remove the Terminal, Ghostty, iTerm2, or harness grant from System Settings.
5. Do not reset the terminal's other permissions. Remove only the grant that the app replaces.
6. Update every project guide that tells the user to grant a terminal. Replace it with the app's install and grant steps.

## make OpenCode Browse online

If OpenCode Browse is requested but is disconnected, you may open Google Chrome or Firefox in their `OpenCode` profile if the profile exists — this should provide the connection. If the profile does not exist or the connection still fails, inform the user how to connect OpenCode Browse.

## relationship to other skills

- [build.md](build.md) covers cross-platform build, packaging, and login-autostart for menu-bar apps; macOS app bundles, signing, TCC, and login agents follow [macos-tcc](https://github.com/bevry-vibes/macos-tcc).
- [design.md](design.md) records evergreen decisions and hard-won lessons.
- The [say-voice](https://github.com/bevry-vibes/say-voice) project covers the announcement voice.
- [macos-tcc](https://github.com/bevry-vibes/macos-tcc) is the code companion: Rust crate, Swift package, doctor CLIs, helper sample, and app-bundle scripts.
