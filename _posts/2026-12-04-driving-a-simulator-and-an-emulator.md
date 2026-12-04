---
layout: post
title: "Driving a Simulator and an Emulator From an Agent"
date: 2026-12-04 09:00:00 -0600
summary: "The rules our agents follow when they QA on the iOS Simulator and the Android emulator: one approval per session, taps by accessibility element, app state set through files instead of taps, a Mac that stays awake, a headless emulator, a release build that installs beside the debug one, and a clean machine at the end. Both skills are included."
tags: [ai-agents, skills, qa, ios, android]
model: "Claude Opus 5.5"
last_edited: 2026-12-04
last_edited_by: "Claude Opus 5.5"
---

An agent checking a paywall screen on the iOS Simulator tapped by coordinate. The tap landed on "Try 1 week free" and bought a local StoreKit test trial. Uninstalling the app cleared it, but the next agent would have seen a paid account and drawn the wrong conclusion.

In the [Hello Weather](https://helloweather.com) iOS and Android repos, agents check screen changes on a simulator or emulator before a person sees the PR. A [November post](/skills-behind-unattended-agent-runs/) explains why a green test suite isn't enough and what a long QA run looks like. This post is about the mechanics underneath: how an agent drives a simulator or an emulator without breaking anything, and how it sets up the state a check needs. Nearly every rule came from a specific mistake, and both skills are at the end.

## Ask once, then stop asking

Screen driving can take the person's window focus. A simulator window pops up, and a click lands in the wrong app. So the `simulator-qa` skill asks for approval once, at the start of a session. After that, builds and simulator checks need no further permission. The kickoff of an unattended run counts as that approval.

The approval covers the whole round: every check, device, and retest. An unattended run can't stop to ask.

The same idea applies to shell permissions. Agents run `xcrun simctl` dozens of times in a session, so the skill asks for that one command prefix to be allowed, not every shell command. When a specific Xcode is needed, the command sets `DEVELOPER_DIR` with `env` in front of `xcrun simctl`. That keeps the permission rule able to match it.

## Tap the element, not the coordinate

Since Xcode 27 there's no Simulator.app. Simulators show up in Device Hub, and an agent drives them through computer use: screenshots and clicks on the simulator's screen. That works, but a coordinate is a guess about where a button is. Near a purchase button, a wrong guess costs money, or at least a test trial.

The rule is to tap by accessibility element, taken from a fresh screenshot, whenever a purchase button is anywhere near. A few more rules in the same section came from the same kind of accident:

- Scroll by dragging, because the mouse wheel does nothing. A short drag flings a long way, so start with 15 to 60 points and zoom in to check.
- A screenshot in the middle of a drag needs the pointer moved back to where it started before releasing. Releasing over an open context menu taps whatever item is under the pointer. That once took a saved location off the favorites list.
- Typing from the Mac doesn't reach the simulator, and there's no paste. Search fields go to a person or a UI test.
- A system dialog can cover the simulator, block the clicks, and still be left out of screenshots.

## Set the state, don't tap your way to it

Many checks need a state that is hard to reach by tapping: a paid account, an active severe weather alert, rain at the current location, onboarding turned off. The skill sets that state directly instead.

The app keeps its settings in an app group, the shared container the app, widgets, and Watch app all read. A plain `defaults write` with the app group's name writes to the wrong place on a simulator. The skill resolves the container path first and writes to its preferences file while the app isn't running:

```sh
xcrun simctl get_app_container <device> <bundle-id> <app-group>
xcrun simctl spawn <device> defaults write <container>/Library/Preferences/<app-group> <key> -string <value>
```

Server data works the same way. A live alert rarely has the severity a check needs, so the agent puts the app in the background, edits the cached forecast in the app group, and brings the app back. It reads the cache instead of fetching. A cold launch would fetch and overwrite the edit, so the order matters.

There are limits. StoreKit resets the paid flag at launch, so writing it to defaults doesn't stick. A paid-only screen needs a simulator with a test purchase, or a temporary local code edit that is reverted before the final diff. Widgets can't read a simulated location either, so widget fetches get tested on a saved place.

## Keep the Mac awake

A locked Mac stops all screen driving, and only a person can unlock it. Before the first screen step, the agent runs `sysadminctl -screenLock status`. If it says `immediate`, any screen saver locks the Mac, and the agent says so before the person walks away. Then it starts `caffeinate -d -i` and leaves it running until no QA is left in the session.

The obvious way to check for a lock, an `osascript` call to System Events, hangs on an Automation permission prompt. That prompt then sits on top of the simulator. The skill takes a full-screen screenshot instead. If the login window is in front, the Mac is locked. The agent never types a password and never waits. It finishes what needs no screen and puts the remaining checks in one issue for the person to run when they're back.

## Android runs without a window

The Android emulator can start headless:

```sh
emulator -avd <avd> -no-window -no-audio -no-boot-anim
```

It doesn't touch the Mac's screen at all, so an Android check can run while another session drives the iOS Simulator. The agent reads the screen with `adb exec-out screencap` and finds tap targets in the view tree from `uiautomator dump`, not by guessing coordinates.

State goes in through files here too. The emulator image has `sqlite3`, and it works under `run-as`, so the agent can edit the app's database directly after force-stopping the app. Background work runs on demand with `cmd jobscheduler run -f`, which is how a check confirms a notification posts without waiting half an hour for the schedule.

The gotchas are mostly about Apple silicon, as of late 2026. Only arm64 images boot. No image for Android 7 to 11 ran at all, so those versions are reported as untested instead of retried. A fresh emulator spends its first ten minutes compiling Play Services, which causes system-wide "app not responding" dialogs that look like app bugs. The skill says to wait until `dex2oat64` is gone from the process list before testing anything.

## Test the build you ship

Debug builds skip R8, the tool that strips and renames code in Android release builds. A class that R8 removes by mistake crashes only in release. So the emulator skill has a release-build check. `bin/release-qa` builds a release APK with a `.r8qa` application ID suffix and the debug signing key. It installs beside the other builds and can't be uploaded to Google Play. Crash reporting is off in it, so it sends nothing.

The script takes no arguments, on purpose. It's pre-approved in the permission rules, and real release builds stay behind a prompt.

When a check needs Google Play's real purchase flow, the agent buys a sandbox subscription on a signed-in license-tester account. It goes ahead only if the Play sheet says "Test card, always approves" and "You will not be charged". It never buys a test lifetime product, because that stays on the account for good.

## Leave the machine as you found it

Each skill ends with cleanup. Shut down the simulators the session booted. Remove the widgets and test shortcuts it added. Reset each default it wrote, clear a simulated location, and restore font scale and network settings on the emulator. Never create a new simulator when an existing one fits, and never download a runtime unasked. The person's machine is shared, and the next session, human or agent, should find it the way the last one did.

## Results

- Screen-changing PRs carry proof from a simulator or emulator, and an iOS CI check now fails a screen change with no screenshot.
- Each rule records a mistake that happened once. We haven't counted how often the rules have prevented a repeat.
- The cost is a long skill. `simulator-qa` is about 140 lines and `emulator-qa` about 165, and both keep growing as new gotchas turn up.

## Lessons Learned

- Ask for screen access once per session. Asking per action trains the person to approve without reading.
- Near anything that costs money, tap by accessibility element, never by coordinate.
- Set test state through the app's storage, not through taps. It's faster and repeatable.
- Detect a locked screen with a screenshot. Scripted checks can raise their own permission prompts.
- Build a release variant that installs beside the debug one, so release-only crashes show up before users find them.

## The skills

Both are adapted from the repos. Bundle IDs, app-group names, and file names are placeholders.

````markdown
---
name: simulator-qa
description: Reliable visual QA in the iOS Simulator - signed launches, screen driving, app-group state, scenario setup, screenshots, and cleanup. Use when driving the simulator, changing QA state with simctl, capturing UI comparisons, or diagnosing entitlement failures during simulator QA.
---

# Simulator QA

Use an existing simulator and the stable Xcode the test scripts select. Simulator windows,
screen driving and screenshots can take the user's window focus, so get the user's express
approval once at the start of a session. After that, builds and simulator QA need no further
permission; tell other sessions first and run one job at a time.

When you select a toolchain explicitly, use
`env DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun simctl ...` so a
permission rule can match the command without allowing every shell command.

## Driving the screen

From Xcode 27 there is no Simulator.app: simulators show in Device Hub. Request
computer-use access to Device Hub and click the simulator's screen to tap.

- Pick a device with one click in the sidebar. A double-click opens an extra window; close
  strays with Window > Merge All Windows, then cmd-W.
- Scroll by dragging; the mouse wheel does nothing. A short drag flings a long way, so start
  with 15 to 60 points and zoom to check. Long-press: mouse down, wait two seconds, mouse up.
- Typing from the Mac does not reach the simulator, even with Capture Keyboard on, and there
  is no paste. Hand typed input (search fields, Spotlight) to a person or a UI test.
- Open an app that is hard to reach by tapping with `xcrun simctl launch <device> <bundle id>`.
- Tap a button by its accessibility element, not a coordinate, when a purchase button is
  anywhere near. A coordinate tap once landed on "Try 1 week free" and bought a local
  StoreKit test trial. Uninstalling the app clears it.
- Background control can't press items in a SwiftUI context menu or long-press. Set that
  state through app-group defaults instead, or ask for full-screen control at the kickoff,
  while the user can approve it.
- A screenshot mid-drag: mouse down on the row, wait 0.6s, move 10 then 25 points, take the
  screenshot, then move back to the start before mouse up, so the drop changes nothing.
  Releasing over an open context menu taps the item under the pointer (it once removed a
  favorite).
- A system dialog can cover the simulator, block clicks, and be filtered out of screenshots.
- `simctl` screenshots leave out the Dynamic Island; zoom the host window to see it. On a
  foldable, `simctl io <device> screenshot` needs `--display`.

## Scenario state

- Location-dependent content: move the device with `xcrun simctl location <device> set
  <lat>,<lon>`. Clear it with `location <device> clear` when done. App extensions such as
  widgets cannot read the simulated location; test their fetches on a saved place.
- Paid-only screens: StoreKit can reset an entitlement flag at launch, so writing the key may
  not stick. Use a simulator with a test purchase, or a temporary local code edit that you
  revert before the final diff. Check `git diff` shows the edit before you build.
- Server-driven content you can't wait for (an alert, an edge case): send the app to the
  background, edit the cached response in the app group, then bring it forward so it reads
  the cache. A cold launch fetches and overwrites the edit.
- Background work shows in the app's own log, if it writes one, with no screen needed.
- First launch and onboarding: on a fresh install, launch once first; the first launch
  overwrites earlier writes.
- A system prompt left on screen (location, notifications) hangs the next test run with
  "The test runner hung before establishing connection". Answer it before building.
- Proof that a view reloaded or a widget timeline was requested:
  `xcrun simctl spawn <device> log show --last <n>m --predicate 'process == "<name>"'`.

## Keep the screen unlocked

A locked Mac stops all screen driving, and only the user can unlock it.

- Before the first screen step, run `sysadminctl -screenLock status`. `immediate` means any
  screen saver or display sleep locks the Mac, so tell the user before they step away.
- Start `caffeinate -d -i -t 28800` before the first screen step and leave it running until
  no QA is left in the session.
- Check for a lock with a full-screen screenshot, not `osascript` and System Events: that
  call hangs on an Automation permission prompt, which then sits over the simulator.
- If `loginwindow` is in front, the Mac is locked. Never enter a password or wait. Finish
  what needs no screen, put the remaining checks in one QA batch issue, and ask the user to
  unlock and say go.

## Signed app host

Install the app through the project's test command (for example `bin/unit-test`), which
builds a correctly signed host. Do not install a raw `DerivedData/.../Debug-iphonesimulator`
build with `simctl`: it can lack the app-group entitlement and crash at launch.

```sh
xcrun simctl terminate <device> <bundle-id>
xcrun simctl launch <device> <bundle-id>
```

## App-group state

Plain `defaults write <app-group> ...` targets the wrong domain. Resolve the container and
write its explicit preferences path while the app is terminated:

```sh
xcrun simctl get_app_container <device> <bundle-id> <app-group>
xcrun simctl spawn <device> defaults write <container>/Library/Preferences/<app-group> <key> -string <value>
```

Set only the state the scenario needs. Leave refresh, location and other behavior alone
unless they are what you are testing.

## Capture and comparison

- Pin the simulator model, color scheme and content-size category.
- Keep data and viewport equal when judging pixel fidelity; otherwise compare layout and
  behavior, not values.
- `simctl` has no general tap or swipe injection. Drive taps through the screen, an existing
  UI test, or screenshots the user provides.
- Never commit QA-only code or reordering. If a temporary local edit is unavoidable, revert
  it before the final diff and rebuild the real code.

## Finish

Shut down any simulator booted for the session. Never create a new simulator when an existing
one fits, and never download a runtime without being asked. Remove widgets, controls and test
shortcuts you added, reset each default you wrote, and clear a simulated location. Stop
`caffeinate` once no QA is left.
````

````markdown
---
name: emulator-qa
description: Headless QA on the Android emulator - start without a window, screenshots, app databases, a test membership, forcing background jobs, and release-build checks. Use when running the app on the emulator, setting up app state for a check, or asked to QA a release.
---

# Emulator QA

An emulator run needs the owner's approval once per session.

## Start and look

- Start with no window: `emulator -avd <avd> -no-window -no-audio -no-boot-anim`. It does
  not touch the Mac's screen, so it can run while another session drives the iOS simulator.
- Screenshot: `adb exec-out screencap -p > shot.png`. View tree: `adb shell uiautomator
  dump`, then `adb shell cat /sdcard/window_dump.xml`. Find tap targets in the tree, not by
  guessing coordinates.
- `adb` and `emulator` are often not on the PATH: use
  `~/Library/Android/sdk/platform-tools/adb` and `~/Library/Android/sdk/emulator/emulator`.
- When another session also needs an emulator, start on separate ports (`-port 5554`,
  `-port 5556`) and name the serial in every command (`adb -s emulator-5554`). A bare `adb`
  fails with two devices, and `adb emu kill` without `-s` can stop the other one.

## App state

- Emulator images have `sqlite3`, and it works under `run-as`. Force-stop the app first and
  end with `pragma wal_checkpoint(TRUNCATE);`:
  `adb shell "run-as <package> sqlite3 databases/<db> \"...\""`.
- Shared prefs: force-stop, then edit `shared_prefs/<file>.xml` with `run-as` and `sed -i`.
- Background work: find the job with `adb shell dumpsys jobscheduler | grep "JOB #.*<package>"`
  and run it with `adb shell cmd jobscheduler run -f <package> <id>`. A force-stop parks the
  app's jobs until it is opened from the launcher.
- Read posted notifications with `adb shell dumpsys notification --noredact`.
- Time-of-day logic: set the emulator's time zone with
  `adb shell setprop persist.sys.timezone <zone>` to reach the hours you need.

## Release build (R8)

This proves R8, which strips and renames code, didn't break anything.

1. Build a release APK with a different application ID suffix (for example `.r8qa`) and the
   debug key, so it installs beside the other builds and can't be uploaded to the store. Turn
   crash reporting off in it so it sends no events and no mapping files.
2. API keys restricted to your real app IDs won't work in it (maps, search). Plan around that.
3. Checks without a device: `grep "R8:"` in the build output (Kotlin-metadata warnings mean R8
   is older than the Kotlin version).
4. Uninstall it after.

## A real test purchase

When a check needs the store's purchase flow, buy a sandbox subscription on a signed-in
license-tester account. Go on only if the Play sheet says "Test card, always approves" and
"You will not be charged". Test subscriptions renew every few minutes and end after a few
renewals. Never buy a test lifetime or one-time product: it stays on the account for good.
Play's error dialogs ignore `adb shell input tap`; Back closes them. "Test card, always
declines" gives a real failure path.

## Gotchas (Apple silicon, late 2026)

- Make arm64 AVDs; x86 and x86_64 images don't boot. No image for Android 7-11 ran, so say
  those versions are untested rather than retrying.
- A fresh AVD compiles Play Services for its first ~10 minutes, which causes system-wide
  ANRs. Wait until `dex2oat64` is gone from `adb shell ps -A` before testing.
- Run one emulator at a time when judging ANRs: with three up, system ANRs could not be told
  apart from app bugs.
- Low storage makes `adb install` fail with "not enough space". For the run,
  `adb shell settings put global sys_storage_threshold_max_bytes 104857600`; at the end,
  `settings delete global sys_storage_threshold_max_bytes`.
- `adb emu geo fix` may not reach an app using a balanced-power location request. Set the
  system test providers instead, then relaunch: `adb shell appops set com.android.shell
  android:mock_location allow`, then for each of `gps`, `network` and `fused`:
  `cmd location providers add-test-provider <p>`, `set-test-provider-enabled <p> true`,
  `set-test-provider-location <p> --location <lat>,<lon> --accuracy 10`.
- The geocoder answers repeat coordinates from its cache even in airplane mode. To test a
  failed lookup offline, use coordinates it hasn't seen.
- Only exported activities can be opened with `am start`; tap through to the rest.
- If the app's dark mode follows something other than the system (a server value, a time),
  set it in the app's own setting when testing.

## A connected phone

Before any `adb shell input` on a real phone, check `adb shell dumpsys window` shows the
debug app in `mFocusedApp` and `isKeyguardShowing=false`; a locked phone still names the app
behind the lock screen. A stray tap once changed a setting in the installed production app.
Note each phone setting you change and restore it at the end.

## Finish

Say in the PR or issue what state the run left on the emulator (permissions, developer mode,
test purchase, installed build), restore any font scale or network setting you changed, and
shut the emulator down: `adb emu kill`.
````
