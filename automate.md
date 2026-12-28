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

The reusable TCC checks and packaging scripts live in [macos-tcc](https://github.com/bevry-vibes/macos-tcc). It ships a Rust crate, a Swift package, a doctor CLI, a helper sample, and the app-bundle, signing, and reset scripts. The Rust crate is on crates.io; Swift and the scripts use the repository directly. Clone it, use a git tag or a path dependency, or vendor the scripts. No SwiftPM registry publication is needed.

## build the app

Use a native app bundle. The bundle gives the app a name, an icon, a bundle identifier, and a code signature. macOS uses all four for TCC.

The [macos-tcc scripts](https://github.com/bevry-vibes/macos-tcc/tree/main/scripts) build, sign, and install this bundle. The Swift package also includes a `tcc-helper` sample.

A minimal bundle:

```text
My Task Helper.app/
  Contents/
    Info.plist
    MacOS/MyTaskHelper
    Resources/AppIcon.icns
```

A minimal `Info.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>CFBundleIdentifier</key><string>com.example.mytaskhelper</string>
  <key>CFBundleName</key><string>My Task Helper</string>
  <key>CFBundleDisplayName</key><string>My Task Helper</string>
  <key>CFBundleExecutable</key><string>MyTaskHelper</string>
  <key>CFBundleIconFile</key><string>AppIcon</string>
  <key>CFBundlePackageType</key><string>APPL</string>
  <key>CFBundleShortVersionString</key><string>1.0</string>
  <key>CFBundleVersion</key><string>1</string>
  <key>LSMinimumSystemVersion</key><string>14.0</string>
  <key>LSUIElement</key><true/>
</dict></plist>
```

Set `LSUIElement` to true for a background helper with no Dock icon. Keep the icon and the descriptive name. The TCC prompt reads the name and icon, so a generic name and a blank icon make the prompt harder to trust.

Generate the icon from a 1024 pixel PNG:

```sh
mkdir -p AppIcon.iconset
sips -z 16 16 icon_1024.png --out AppIcon.iconset/icon_16x16.png
sips -z 32 32 icon_1024.png --out AppIcon.iconset/icon_16x16@2x.png
sips -z 32 32 icon_1024.png --out AppIcon.iconset/icon_32x32.png
sips -z 64 64 icon_1024.png --out AppIcon.iconset/icon_32x32@2x.png
sips -z 128 128 icon_1024.png --out AppIcon.iconset/icon_128x128.png
sips -z 256 256 icon_1024.png --out AppIcon.iconset/icon_128x128@2x.png
sips -z 256 256 icon_1024.png --out AppIcon.iconset/icon_256x256.png
sips -z 512 512 icon_1024.png --out AppIcon.iconset/icon_256x256@2x.png
sips -z 512 512 icon_1024.png --out AppIcon.iconset/icon_512x512.png
cp icon_1024.png AppIcon.iconset/icon_512x512@2x.png
iconutil -c icns AppIcon.iconset -o AppIcon.icns
```

Use a native Mach-O executable. Do not make the app a launcher that `exec`s Python or a shell script. TCC attributes the running image, so the prompt can name Python or the shell instead of the app. A native Swift or Objective-C helper avoids that problem.

If the task needs Python or another runtime, keep the native app as the parent process and give it a stable child process. Do not `exec` the runtime.

Prefer a private command directory over `/tmp`. Use a unique name and `0600` files if you must use `/tmp`:

```text
~/Library/Application Support/My Task Helper/
```

Use mode `0700` for the directory and `0600` for command and result files. Do not add a network listener. A local file protocol is enough for a helper.

## sign with a stable identity

A TCC (Transparency, Consent, and Control) grant is keyed to a code requirement, not to an app name.

An ad-hoc signature has only a cdhash. The requirement changes on every rebuild, so the user must grant the permission again.

A certificate signature gives a requirement such as:

```text
identifier "com.example.mytaskhelper" and certificate root = H"…"
```

That requirement survives rebuilds.

Create a self-signed code-signing certificate once. Use Keychain Access > Certificate Assistant > Create a Certificate > Self-Signed Root, then set the certificate type to Code Signing. The `openssl` route needs a configuration file and produces a legacy p12 export. Expect a first key-access prompt.

Sign the app:

```sh
codesign --force --sign "My Task Helper Code Signing" "My Task Helper.app"
codesign -d -r- "My Task Helper.app"
```

The [macos-tcc build script](https://github.com/bevry-vibes/macos-tcc/blob/main/scripts/build-helper-app.sh) implements this flow, including the stable identity lookup and the app bundle.

`security find-identity -v -p codesigning` may not list a self-signed identity. `codesign -s <name>` still resolves it. Trust `codesign`, not `find-identity`.

The first `codesign` with a new key can prompt "codesign wants to access key". Choose Always Allow once. Later signs are silent.

For a quick throwaway test, ad-hoc signing with `-` is acceptable. Do not ship an ad-hoc app that needs a durable grant.

## install and launch

Install the app at a stable path:

```sh
mkdir -p "$HOME/Applications"
rm -rf "$HOME/Applications/My Task Helper.app"
cp -R "My Task Helper.app" "$HOME/Applications/My Task Helper.app"
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -f "$HOME/Applications/My Task Helper.app"
open "$HOME/Applications/My Task Helper.app"
```

Launch the app with `open` or by a double click. LaunchServices makes the app its own responsible process, so the TCC prompt names the app.

Do not launch the inner binary from the terminal for the first run. TCC can attribute the request to the terminal. If the prompt names Terminal or Ghostty, stop. Use `open` and try again.

After the user grants the permission, relaunch the app. TCC caches the decision for a running process. A fresh launch picks up the grant.

## launch at login

Do not install a legacy `~/Library/LaunchAgents/<label>.plist` that runs `/usr/bin/open` for a self-signed app. Login Items shows it as `open` with the generic `exec` icon, or as the signing certificate organization, because `AssociatedBundleIdentifiers` requires a matching Team Identifier and self-signed identities have none.

Embed the LaunchAgent at `Contents/Library/LaunchAgents/<label>.plist` in the app bundle, set `BundleProgram` to a signed helper inside the bundle (such as `Contents/Helpers/<login-helper>`), and register it from the app with `SMAppService.agent(plistName:)`. The helper must only call `open -g -a <app>` (or `open -g -b <bundle-id>`) and exit, so the app process holds the TCC identity and LaunchServices does not start a duplicate. Remove any legacy plist during install and unregister the agent on uninstall.

Verify with `sfltool dumpbtm`: the agent must have `Type: agent`, a relative `Contents/Library/LaunchAgents/...` URL, and `Parent Identifier: 2.<bundle-id>`. A fresh registration starts with the Login Items toggle on and does not preserve an earlier disabled state. `sudo sfltool resetbtm` plus logout clears every app's background approvals, so use it only as a last resort. See [macos-tcc](https://github.com/bevry-vibes/macos-tcc) for the packaging guidance.

## request only what you need

Request the smallest service that completes the task.

| service | use it for | preflight or request |
| --- | --- | --- |
| System & App Protection Override | read or control other apps through the AX API | `AXIsProcessTrusted`, `AXIsProcessTrustedWithOptions` (on macOS 27.3 or later, add `kAXTrustedCheckOptionTargetBundleIdentifier` for specific target apps) |
| Other apps' data | read another app's container or app group container | macOS 27 denies this by default and does not prompt. The user grants the app access to the container in System Settings > Privacy & Security > Files & Folders. |
| Automation | send Apple events to a named app | `AEDeterminePermissionToAutomateTarget`, or send the first event |
| Screen Recording | capture the screen or a window | `CGPreflightScreenCaptureAccess`, `CGRequestScreenCaptureAccess` |
| Input Monitoring | read keyboard events through an event tap | `CGPreflightListenEventAccess`, `CGRequestListenEventAccess` |
| Files and Folders | read or write Desktop, Documents, Downloads, removable volumes, or network volumes | the first file access |
| Full Disk Access | read protected paths that no scoped API reaches | no preflight API |

The AX API covers UI automation. On macOS 27.3 the user grants non-Apple apps this access under System & App Protection Override (the Accessibility pane lists only Apple-designated apps). Screen Recording is separate. A tool can read the AX tree without Screen Recording. A screenshot or a pixel check needs Screen Recording.

The TCC service key, reset name, and AX API identifiers keep the historical name Accessibility: `Service::Accessibility`, `.accessibility`, `tccutil reset Accessibility`, and `AXIsProcessTrusted`.

The [macos-tcc](https://github.com/bevry-vibes/macos-tcc) Rust crate and Swift package wrap these preflight and request calls.

Do not request Full Disk Access when Files and Folders or a scoped API is enough. Full Disk Access has no preflight API. Use a protected path as a probe. Choose a path that the OS protects even from a Full Disk Access app. A successful open means the grant is present. A missing file means "try the next probe", not "denied".

### macOS 27 and 27.3 permissions

- **Other apps' data:** macOS 27 denies access to another developer's app data containers and app group containers by default. It does not prompt the user. The user grants the app access to the specific container in System Settings > Privacy & Security > Files & Folders. An app with a bundle identifier can receive a container grant. A process without a bundle identifier cannot, and needs Full Disk Access.
- **Full Disk Access folders:** on macOS 27.3 the user can grant Full Disk Access to chosen folders only. Choose Folder appears when the user approves the request. Folder grants can be edited from the info button beside the app in Files & Folders.
- **System & App Protection Override is per target on macOS 27.3:** on macOS 27.3 or later the user approves non-Apple apps under System Settings > Privacy & Security > System & App Protection Override; the Accessibility pane lists only Apple-designated apps. Under the hood, pass `kAXTrustedCheckOptionTargetBundleIdentifier` to `AXIsProcessTrustedWithOptions`: one bundle identifier or an array. Add `kAXTrustedCheckOptionPrompt` to request access to those apps only. The result is advisory, and a rejected request returns `kAXErrorAPIDisabled`. Do not cache the result. Use `kAXTrustedCheckTargetAllApplications` only when the task truly needs every app.
- **No prompt for independent apps:** the system shows the prompt only for Apple-entitled apps. Settings panes can be separate ExtensionKit processes: for example, the Notifications pane is `com.apple.Notifications-Settings.extension` ("Notifications (System Settings)"), and a grant for `com.apple.systempreferences` alone exposes only the System Settings sidebar. Such extensions are `XPC!` bundles that Choose Apps cannot select. Include every pane extension in `kAXTrustedCheckOptionTargetBundleIdentifier`, but when per-target access cannot cover a Settings extension or synthetic input is needed, ask the user to grant Override System Protections to the task-specific helper only. For regular apps, open System Settings > Privacy & Security > System & App Protection Override, click +, choose Recently Requested (or Choose App…) and select the app, then choose Choose Apps, select the target apps, and pick At Any Time or Ask First. Never grant Terminal or Ghostty. Ask First shows a temporary "Allow Until Tomorrow" prompt that can lapse when the target app restarts or the screen locks.
- **Per-target access does not grant synthetic input:** `CGPreflightPostEventAccess()` stays false and WindowServer logs `EventQuarantine` rejections for `CGEvent.post`. `CGEvent.postToPid` mouse clicks do not register either. Posting input events needs the broad Override System Protections grant under System & App Protection Override. Prefer AX actions such as `AXShowMenu` on an element and `AXPress` on the menu item when the app acts on one target app.
- **Detect grants by polling:** poll the status check while an explainer or help window is on screen. Use a non-modal help window with live checkmarks. Quit and relaunch the app when TCC caches an old answer.

Add purpose strings to `Info.plist` when the app touches files or sends Apple events:

```xml
<key>NSAppleEventsUsageDescription</key>
<string>My Task Helper uses System Settings to apply your choices.</string>
<key>NSDesktopFolderUsageDescription</key>
<string>My Task Helper reads the files you select on your Desktop.</string>
```

Request access from the app, not from a shell (on macOS 27.3 users approve it under System & App Protection Override):

```swift
import ApplicationServices

let options = [kAXTrustedCheckOptionPrompt.takeUnretainedValue() as String: true] as CFDictionary
let trusted = AXIsProcessTrustedWithOptions(options)
```

If the app is not approved, show a short explanation. On macOS 27.3 or later, independent apps are added under System Settings > Privacy & Security > System & App Protection Override: click +, choose Recently Requested (or Choose App…), choose Choose Apps for regular apps, and select the target app and At Any Time or Ask First. If the helper must drive a Settings extension or post synthetic input, use Override System Protections for the task-specific helper only. On earlier macOS, open the Accessibility pane:

```sh
open "x-apple.systempreferences:com.apple.settings.PrivacySecurity.extension?Privacy_Accessibility"
```

The prompt and the System Settings row must name the task-specific app.

## reset a stale grant

A stale row can stay in System Settings after a signature change. Remove the old row and grant the current app.

```sh
tccutil reset Accessibility com.example.mytaskhelper
tccutil reset ScreenCapture com.example.mytaskhelper
tccutil reset ListenEvent com.example.mytaskhelper
tccutil reset AppleEvents com.example.mytaskhelper
tccutil reset SystemPolicyAllFiles com.example.mytaskhelper
tccutil reset SystemPolicyAppData com.example.mytaskhelper
tccutil reset SystemPolicyAppDataDetailed com.example.mytaskhelper
```

On macOS 27, per-target and global System & App Protection Override grants both reset with the TCC service name `Accessibility`. Other-app data grants use `SystemPolicyAppData` and `SystemPolicyAppDataDetailed`; Full Disk Access uses `SystemPolicyAllFiles`.

Service names vary by macOS. Check `tccutil help` when a name is rejected. Reset only your app's bundle identifier. Do not reset another app's grants without the user's approval.

The [macos-tcc reset script](https://github.com/bevry-vibes/macos-tcc/blob/main/scripts/tcc-reset.sh) wraps these commands.

After a reset, relaunch the app and request the permission again. Read the TCC log when the requirement does not match:

```sh
log show --predicate 'subsystem == "com.apple.TCC"' --last 2m
```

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

- [build.md](build.md) covers app packaging, login-autostart, code signing, and the TCC model for menu-bar apps.
- [design.md](design.md) records evergreen decisions and hard-won lessons.
- The [say-voice](https://github.com/bevry-vibes/say-voice) project covers the announcement voice.
- [macos-tcc](https://github.com/bevry-vibes/macos-tcc) is the code companion: Rust crate, Swift package, doctor CLIs, helper sample, and app-bundle scripts.
