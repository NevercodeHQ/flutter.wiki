# Knowing the Flutter engine

## Setup
- Great Wiki page, usually up-to-date:
    https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment
- Specific prerequisites on each platforms (mainly related to compilers for C++ and native code).
- Installation takes time (lot of downloads, on my computer the engine directory contains 245000 files, 36Go).
- Need to be regurlarly updated (kept in sync with the framework version to run apps with a custom engine).

---

## What you get after installation?
- Everything to compile and run a custom engine.
- All Flutter engine source code for the 7 platforms (Android, iOS, Fuschia, Linux, MacOS, Web, Windows).
- Many of the Flutter engine dependencies source code (Dart SDK, Skia, etc).

---

## Where are located interesting files?
- Platform dependent code:
    - Android: src/flutter/shell/platforms/android - C++ / Java
    - iOS: src/flutter/shell/platforms/darwin/ios - Objective C++
    - MacOS: src/flutter/shell/platforms/darwin/macos - Objective C++
    - Linux: src/flutter/shell/platforms/linux - C++
    - Windows: src/flutter/shell/platforms/windows - C++
    - Fuchsia: src/flutter/shell/platforms/fuchsia - C++
    - Web: src/flutter/lib/web_ui - Dart
- Common C++ code:
    - src/flutter/common
    - src/flutter/display_list
    - src/flutter/impeller
    - src/flutter/...
- Main dependencies:
    - src/third_party/skia
    - src/third_party/dart
    - src/third_party/web_dependencies/canvaskit
    - src/third_party/...

---

## Can it be useful for the triage team?
- Better understanding of engine responsability.
- cc-ing the right contributor? (looking who made recent changes)
- Going one step further on issue summary? (not that easy, time consuming, ...):
    - https://github.com/flutter/flutter/issues/73651
    - https://github.com/flutter/flutter/issues/116511
    - https://github.com/flutter/flutter/issues/118504
    - https://github.com/flutter/flutter/issues/108431

---
## Next step, investigating with a custom engine.
- Compiling the engine: https://github.com/flutter/flutter/wiki/Compiling-the-engine
- First compilation can be very long and eat all CPU: more than 1 hour on my Mac Mini, 40minutes on my Linux machine.
- Next compilations are incremental and very fast.
- Forget about debugging tools: use print statements (debugging tools can be difficult to setup, I have not try because print statements are good enough for my work and work the same with all cases).
- Command line to launch with a custom engine (platform specific):

    `
        flutter run -d chrome --web-renderer=html --local-engine-src-path /home/bruno/Nevercode/engine/src --local-engine=host_debug_unopt lib/main.dart
    `
- Can be setup easily in VSCode (probably in Android Studio too).


