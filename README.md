# Ketik Hook Standalone

Standalone **LSPosed** module port of [Yasvara's `ketik-hook`](https://github.com/Yasvara/android_vendor_yasvara/tree/yasvara-17.0/ketik-hook) for stock Play Store-updated **Gboard** (`com.google.android.inputmethod.latin`) on any rooted Android 13+ ROM (e.g. HyperOS, OxygenOS, OneUI, AOSP) without needing Yasvara ROM or its system-level Ketik service.

## What It Does

1. **All-in-one Managed Config injection:** Hooks `RestrictionsManager.getApplicationRestrictions()` inside Gboard to supply the required Writing Tools & grammar flags directly — no external DPC or ROM service needed:
   * `writing_helper = true`
   * `writing_tools = true`
   * `enable_writing_tools_for_minors = true`
   * `enable_writing_tools_cooperative_mode = true`
   * `enable_llm_based_grammar_checker = true`
2. **Server-side AI fallback (`ServerSideGenAi`):** Hooks Gboard's `ProofreadModelTag` handler getter so that on devices without AICore / On-Device / Hybrid GenAI, Gboard routes Writing Tools to its built-in `ServerSideGenAi` handler instead of `NONE`. (If On-Device or Hybrid GenAI is already active, it does not override it.)
3. **Unlocks immutable flags:** Hooks Gboard's `FlagManager` flag-creation method so experimental flags compiled as immutable constants (like `enable_llm_based_grammar_checker`) become mutable via `MANAGED_CONFIG`.
4. **Survives Play Store updates:** Uses a pure-Java DEX structural fingerprinter (`DexFingerprinter`) to locate obfuscated Gboard classes/methods at runtime and caches them per Gboard `versionCode` / APK timestamp. Fails closed per hook so Gboard does not crash if anchors change.

## Requirements

* **Android 13+** (`minSdkVersion 33`)
* **LSPosed** (Zygisk / Magisk / KernelSU)
* **Play Store-updated Gboard** (tested on Gboard `18.8.4-beta`; older preinstalled system builds such as `16.0.x` do not contain the newer Writing Tools architecture)

---

## Option 1: Download Prebuilt APK

1. Download **`KetikHookStandalone-signed.apk`** from the [Releases](https://github.com/AndreGamaliel/ketik-hook-standalone/releases) page.
2. Install the APK on your phone.
3. Open **LSPosed Manager** → enable **Ketik Hook Standalone** → confirm **Gboard** (`com.google.android.inputmethod.latin`) is selected in scope.
4. **Force-stop Gboard** (or reboot) and open any text field (set Gboard to English to test Writing Tools / Proofread).

### Verify via `adb logcat`
```bash
adb logcat -s YasvaraKetikHook
```
On a compatible Gboard build you should see `Hooked FlagManager`, `Hooked GenAi handler getter`, and `Resolved dynamic GenAi server handler`.

---

## Option 2: Compile From Source

No Android Studio or Gradle is required — `build.sh` compiles directly using `javac`, `d8`, `aapt2`, `zipalign`, `apksigner`, and `python3` with compile-only Xposed stubs.

### 1. Install dependencies

**Arch Linux (via `paru` / `yay`):**
```bash
paru -S jdk21-openjdk android-sdk-build-tools android-platform
```

**Other Linux distros:**
Install **JDK 17 or 21**, **Python 3**, and the Android SDK **`build-tools`** + **`platforms;android-35` (or newer)**, then export `ANDROID_HOME=/path/to/android-sdk`.

### 2. Clone and build
```bash
git clone https://github.com/AndreGamaliel/ketik-hook-standalone.git
cd ketik-hook-standalone
./build.sh
```

The signed APK is written to `./KetikHookStandalone-signed.apk`.

*(Optional)* To sign with your own keystore instead of auto-generating `ketik-hook-release.jks`:
```bash
KEYSTORE_PATH=/path/to/my.jks KEY_ALIAS=myalias KEY_PASS=mypass ./build.sh
```

---

## Credits & License

* Original `ketik-hook` and `DexFingerprinter` by **The Yasvara Project** ([`Yasvara/android_vendor_yasvara`](https://github.com/Yasvara/android_vendor_yasvara/tree/yasvara-17.0/ketik-hook)).
* Licensed under **GPL-3.0-or-later** — see [LICENSE](LICENSE).
