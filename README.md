# Gboard AI Writing Tools (LSPosed)

Standalone **LSPosed** module that enables **Gboard AI Writing Tools** — **proofreading (grammar & typo checking)**, **AI rewriting styles**, and **LLM-based grammar checking** — on stock Play Store-updated **Gboard** (`com.google.android.inputmethod.latin`) on any rooted Android 13+ ROM (HyperOS, OxygenOS, OneUI, AOSP, etc.), without needing a Pixel, AICore/Gemini Nano, or Yasvara ROM.

Based on [Yasvara's `ketik-hook`](https://github.com/Yasvara/android_vendor_yasvara/tree/yasvara-17.0/ketik-hook), with built-in Managed Config injection so no external setup or ROM service is required.

## What It Does

1. **Enables Gboard AI Writing Tools & LLM Grammar Check (zero setup):** Hooks `RestrictionsManager.getApplicationRestrictions()` inside Gboard to inject the required Managed Config flags automatically:
   * `writing_helper = true`
   * `writing_tools = true`
   * `enable_writing_tools_for_minors = true`
   * `enable_writing_tools_cooperative_mode = true`
   * `enable_llm_based_grammar_checker = true`
2. **Cloud AI fallback (`ServerSideGenAi`):** Hooks Gboard's `ProofreadModelTag` handler getter so that on phones without On-Device (AICore / Gemini Nano) or Hybrid GenAI, Gboard falls back to its built-in `ServerSideGenAi` handler instead of disabling Writing Tools (`NONE`). (If On-Device or Hybrid GenAI is already active on your device, it leaves it untouched.)
3. **Unlocks immutable flags:** Hooks Gboard's `FlagManager` flag-creation method so experimental flags compiled as immutable constants (such as `enable_llm_based_grammar_checker`) become mutable via `MANAGED_CONFIG`.
4. **Survives Play Store updates:** Uses a pure-Java DEX structural fingerprinter (`DexFingerprinter`) to locate obfuscated Gboard classes and methods dynamically at runtime, caching results per Gboard `versionCode` / APK timestamp. Fails closed per hook so Gboard never crashes if an anchor changes in a future update.

## Requirements

* **Android 13+** (`minSdkVersion 33`)
* **LSPosed** (Zygisk / Magisk / KernelSU)
* **Play Store-updated Gboard** (tested on Gboard `18.8.4-beta`; older preinstalled system builds such as `16.0.x` do not contain the newer Writing Tools architecture)

---

## Option 1: Download Prebuilt APK

1. Download **`GboardAIWritingTools-signed.apk`** from the [Releases](https://github.com/AndreGamaliel/gboard-ai-writing-tools/releases) page.
2. Install the APK on your phone.
3. Open **LSPosed Manager** → enable **Gboard AI Writing Tools** → confirm **Gboard** (`com.google.android.inputmethod.latin`) is selected in scope.
4. **Force-stop Gboard** (or reboot) and open any text field (set Gboard to English to use Proofread / Writing Tools).

### Verify via `adb logcat`
```bash
adb logcat -s GboardAIWritingTools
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
git clone https://github.com/AndreGamaliel/gboard-ai-writing-tools.git
cd gboard-ai-writing-tools
./build.sh
```

The signed APK is written to `./GboardAIWritingTools-signed.apk`.

*(Optional)* To sign with your own keystore instead of auto-generating `gboard-ai-writing-tools.jks`:
```bash
KEYSTORE_PATH=/path/to/my.jks KEY_ALIAS=myalias KEY_PASS=mypass ./build.sh
```

### GitHub Actions Auto-Build & Release
Every push to `main` builds `GboardAIWritingTools-signed.apk` as a workflow artifact, and pushing a version tag (e.g. `git tag v1.2 && git push origin v1.2`) automatically builds and publishes the APK to GitHub Releases. You can optionally set `KEYSTORE_BASE64`, `KEY_ALIAS`, and `KEY_PASS` repository secrets for consistent release signing.

---

## Credits & License

* Original `ketik-hook` and `DexFingerprinter` by **The Yasvara Project** ([`Yasvara/android_vendor_yasvara`](https://github.com/Yasvara/android_vendor_yasvara/tree/yasvara-17.0/ketik-hook)).
* Licensed under **GPL-3.0-or-later** — see [LICENSE](LICENSE).
