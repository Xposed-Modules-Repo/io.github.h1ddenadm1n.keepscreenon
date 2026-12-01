# Keep-Screen-On

[简体中文](README.md) | [English](README_en.md)

> Android 16 / LSPosed screen-on module: blocks timeout sleep, takes over manual brightness; Extreme mode ignores lock-screen/sleep signals and swallows the power key.

| Item | Environment |
| --- | --- |
| Android | 16 |
| LSPosed | 2.2.1 |
| libxposed API | 102 |
| Build | `compileSdk 37` / `targetSdk 36` / `minSdk 31` |
| Application ID | `io.github.h1ddenadm1n.keepscreenon` |
| Scope | System framework (system_server) + System UI |

| Download / Release | Link |
| --- | --- |
| LSPosed module page | https://modules.lsposed.org/module/io.github.h1ddenadm1n.keepscreenon |
| All versions / Releases | https://github.com/Xposed-Modules-Repo/io.github.h1ddenadm1n.keepscreenon/releases |
| Source | https://github.com/H1DDENADM1N/Keep-Screen-On |

The module does not modify any third-party app code. It hooks the system power, input and lock-screen paths inside **system_server** and **System UI**, and pushes configuration from the module UI immediately. The architecture follows Keep-Music-Playing by the same author (libxposed API 102, same config bus and remote config-file publishing).

## 1. Feature overview

| Capability | Description |
| --- | --- |
| Keep screen on | Holds a system display wake lock to prevent timeout sleep and auto-dimming |
| Manual brightness | 0–100% slider takes over system brightness (auto-brightness disabled); 0% is dimmest (near black), 100% is max |
| Extreme · ignore lock signals | Intercepts every `goToSleepInternal` request and suppresses the lock screen in System UI |
| Extreme · ignore physical keys | Swallows the power/sleep key while the screen is on, preventing key-triggered sleep |
| Watchdog | In Extreme mode, re-wakes the panel if it ever goes dark |
| Instant apply | Every toggle/slider change is saved and pushed immediately — no "Save" button |

## 2. How it works

```mermaid
flowchart LR
    L["LSPosed"] --> S["system_server Hook"]
    L --> U["System UI Hook"]

    S --> S1["Hold SCREEN_BRIGHT wake lock"]
    S --> S2["Intercept goToSleepInternal"]
    S --> S3["Take over system brightness (manual)"]
    S --> S4["Swallow power/sleep key (Extreme)"]
    S --> S5["Watchdog re-wake (Extreme)"]

    U --> U1["Suppress KeyguardViewMediator.doKeyguardLocked (Extreme)"]
```

| Mechanism | Location | Key point |
| --- | --- | --- |
| Keep awake | `PowerManagerService` | A `SCREEN_BRIGHT` wake lock implies `WAKE_LOCK_STAY_AWAKE`, making "bed time" false, so no dim and no timeout sleep |
| Sleep interception | `PowerManagerService.goToSleepInternal` | Normal mode blocks timeout only (reason=2); Extreme blocks all reasons |
| Power key | `PhoneWindowManager.interceptKeyBeforeQueueing` | Extreme mode consumes `KEYCODE_POWER` / `KEYCODE_SLEEP` while interactive |
| Lock-screen suppression | `com.android.systemui.keyguard.KeyguardViewMediator` | Extreme mode skips `doKeyguardLocked`, so the lock screen never appears |
| Brightness | `Settings.System` manual brightness | Forces `SCREEN_BRIGHTNESS_MODE=manual`, writes the value, and restores it on disable |

> The signature of `goToSleepInternal` varies by release: `(long, int, int)` on older versions, `(IntArray, long, int, int)` on Android 16. The module derives the reason argument position from the parameter types (the slot after `long eventTime`), so it works with both layouts.

## 3. Install & enable

```mermaid
flowchart TD
    I1["Install APK"] --> I2["Enable module in LSPosed"]
    I2 --> I3["Scope: System framework + System UI"]
    I3 --> I4["Reboot device"]
    I4 --> I5["Open module, adjust mode/brightness"]
    I5 --> I6["Start verifying"]
```

| Change | How it takes effect |
| --- | --- |
| First install, APK update, LSPosed scope change | Reboot the device |
| Toggles / mode / brightness in the app | Applied by system_server within ~1.5 s |
| "System framework" not selected | Keep-on, brightness, key and sleep interception all inactive |
| "System UI" not selected | Only lock-screen suppression is inactive; the rest still works |

> In LSPosed, "System framework" maps to `system` (system_server) and "System UI" maps to `com.android.systemui`. They cover the power/input path and the lock-screen path respectively.

## 4. Settings overview

| Option | Default | Purpose |
| --- | --- | --- |
| Enable module | On | Master switch |
| Working mode | Keep on (Normal) | Normal / Extreme |
| Screen brightness | 100% | 0–100% manual brightness; 0% dimmest, 100% max |
| Ignore physical keys | On | Swallow power/sleep key in Extreme mode |
| Ignore lock signals | On | Suppress lock screen in Extreme mode |

> There is no "Save" button: each change is written locally and pushed to system_server, applied within ~1.5 s.

## 5. Modes

| Mode | Sleep | Power key | Lock screen | Use case |
| --- | --- | --- | --- | --- |
| Keep on (Normal) | Blocks timeout sleep | Still sleeps normally | Normal | Video, casting, presentations, monitoring |
| Extreme | Blocks every sleep/lock signal | Swallowed while screen on | Never shown | Extreme debugging, unattended experiments |

| Mode | Extra behavior |
| --- | --- |
| Normal | Blocks only `GO_TO_SLEEP_REASON_TIMEOUT`; brightness set by the slider |
| Extreme | Blocks all `goToSleepInternal` reasons; swallows keys; suppresses lock screen; watchdog re-wake |

## 6. Brightness control

The brightness slider takes over the system "manual brightness" and disables auto-brightness while enabled.

| Slider | System brightness | Note |
| --- | --- | --- |
| 0% | ≈1 (minimum) | Dimmest level that keeps the panel powered (visually near black) |
| 50% | ≈128 | Medium |
| 100% | 255 | Maximum |

| Detail | Behavior |
| --- | --- |
| Write method | Writes both the integer brightness and the gamma float brightness (kept in sync by `BrightnessSynchronizer`), covering Android 14+ |
| 0% floor | Clamped to the minimum-on level (1) so a literal `0` is not treated as "display off", which would break keep-on |
| Non-destructive restore | The original brightness mode/value are saved to `/data/system/kso_brightness_original` before the first takeover |
| Disable module | Restores the original mode (auto/manual) and value, then deletes the state file |
| Across reboot | The state file persists, so even after a system_server restart or a later boot the original can be restored correctly |

## 7. Extreme mode

```mermaid
flowchart TD
    E1["Extreme enabled"] --> E2["Intercept goToSleepInternal (all reasons)"]
    E1 --> E3["Swallow power/sleep key (only while lit)"]
    E1 --> E4["System UI skips doKeyguardLocked"]
    E1 --> E5["Watchdog: wakeUp when !isInteractive"]
    E3 --> E6{"Screen lit?"}
    E6 -- "Yes" --> E7["Swallow: key does not sleep"]
    E6 -- "No" --> E8["Allow: keep an escape hatch to wake"]
```

| Behavior | Trigger | Result |
| --- | --- | --- |
| Swallow power key | Extreme + ignore keys + screen on | Power/sleep key does nothing |
| Allow power key | Extreme + screen off | Key can wake the panel, avoiding a stuck black screen |
| Lock suppression | Extreme + ignore lock + System UI in scope | Lock screen no longer appears |
| Auto re-wake | Extreme mode | Checks every ~1.5 s; calls `wakeUp` if the screen went dark |

> Extreme mode significantly increases power drain and may interfere with security behaviors that rely on normal locking/sleep (e.g. biometrics, timeout lock). Use it only briefly in controlled experiments where you clearly need it.

## 8. Config sync & effect

| Channel | Role |
| --- | --- |
| Remote SharedPreferences | Written by the app UI, read by system_server |
| Remote properties file | `keep_screen_on.properties`, refreshed by system_server every ~1.5 s as a fallback |
| State file | `/data/system/kso_brightness_original`, used for safe brightness restore |

Keys: `enabled` / `mode` / `brightness` / `ignore_keys` / `ignore_lock`.

## 9. Verification matrix

| Step | Setting | Expected |
| --- | --- | --- |
| 1 | Normal mode, brightness 50% | After shortening the timeout, the screen does not sleep; brightness is about half |
| 2 | Drag the brightness slider | System brightness follows the slider in real time |
| 3 | Press power key in Normal mode | Screen sleeps normally (Normal does not swallow keys) |
| 4 | Switch to Extreme, press power while lit | Screen stays on — no sleep, no lock screen |
| 5 | Wait for timeout in Extreme | Screen stays on |
| 6 | Disable module | Brightness restored to the original; timeout sleep works again |

## 10. Log tags

| Tag | Source | What to watch |
| --- | --- | --- |
| `KSO` | Module entry | Loaded process, system_server flag |
| `KSO-System` | system_server | `Sleep hooks installed`, `Display wake lock acquired`, `Blocked sleep request` |
| `KSO-Keyguard` | System UI | `Installed N keyguard hooks` |
| `KSO-Bright` | system_server | Brightness apply/restore, state-file IO |
| `KSO-Config` | Module process | Remote config publish failures |

Filter with `logcat -s KSO KSO-System KSO-Keyguard KSO-Bright`.

## 11. Build

| Requirement | Value |
| --- | --- |
| JDK | 17 or newer |
| Android SDK | 37 |
| targetSdk | 36 |
| Android Gradle Plugin | 9.5.3 |
| Gradle | 9.6.0 (Wrapper) |

| OS | Command |
| --- | --- |
| Linux / macOS | `./gradlew :app:assembleRelease` |
| Windows | `.\gradlew.bat :app:assembleRelease` |

| Item | Note |
| --- | --- |
| Release artifact | `app/build/outputs/apk/release/app-release.apk` |
| Release signing | Reads the uncommitted `keystore.properties`; builds unsigned if absent |
| Obfuscation | R8 disabled in Release (`minifyEnabled false`) to keep reflection stable |
| Module metadata | `META-INF/xposed/module.prop` / `scope.list` / `java_init.list` |

> Do not commit release keys or passwords; `keystore.properties`, `*.jks`, `*.keystore` are already in `.gitignore`.

## 12. Limitations & troubleshooting

```mermaid
flowchart TD
    T1["Feature not working"] --> T2{"Module enabled in LSPosed?"}
    T2 -- "No" --> F1["Enable and reboot"]
    T2 -- "Yes" --> T3{"Scope granted?"}
    T3 -- "No" --> F2["Select System framework + System UI and reboot"]
    T3 -- "Yes" --> T4{"Correct mode enabled?"}
    T4 -- "No" --> F3["Extreme features require Extreme mode"]
    T4 -- "Yes" --> T5{"Brightness/lock still wrong?"}
    T5 -- "Yes" --> F4["Check KSO-System / KSO-Bright logs"]
    T5 -- "No" --> F5["Re-run the verification matrix"]
```

| Limitation | Impact |
| --- | --- |
| Depends on LSPosed and Android 16 internals | Other versions or OEM ROMs may behave differently |
| Methods matched by name + parameter derivation | If an OEM heavily changes names/layout, the hook is skipped automatically |
| Brightness via system manual setting | Some OEM adaptive policies may override it; the module keeps correcting it |
| 0% clamped to minimum-on | The panel cannot be truly "off"; only visually near black |
| Extreme key swallowing | Power key is inert while lit; allowed when dark so you can wake |
| Lock suppression needs System UI scope | Without it, only sleep interception applies |
| Wake lock + watchdog | Continuous lighting noticeably increases power drain |

## 13. Risk & exposure

> This is not a stealth module: it is low-visibility to ordinary apps but visible to security scanners/risk engines and apps with package visibility.

| Observer | Can detect | Main basis |
| --- | --- | --- |
| Ordinary apps | Usually not directly | Cannot see the hook logic the module builds |
| Apps with `QUERY_ALL_PACKAGES` | Yes | Module package name and launcher entry |
| Security scans / RASP | Yes | LSPosed / Xposed metadata, module list |
| Apps reading system settings | Yes | `SCREEN_BRIGHTNESS` mode/value forced to manual/specific values |
| Apps relying on sleep/lock | Yes, via behavior | Screen no longer sleeps, lock screen no longer appears |

Use this module only for personal learning, research and authorized testing. Do not use it to bypass device security policies or to violate the laws of your jurisdiction.

## 14. License

This project is released under the [Apache License 2.0](LICENSE). Copyright © 2026 H1DDENADM1N.

The referenced Keep-Music-Playing by the same author is also licensed under Apache License 2.0; third-party dependencies (such as LSPosed / libxposed API and the Gradle Wrapper) remain under their own licenses. The software is provided "as is", without warranty of any kind; see [LICENSE](LICENSE) for the full terms.
