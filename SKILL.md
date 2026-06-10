---
name: air-apk-64bit
description: Convert a 32-bit Adobe AIR Android APK to 64-bit ARM (arm64-v8a). Use when the user asks to convert an APK from 32 to 64 bit, add 64-bit support, repackage an Adobe AIR APK, or mentions APK 32-bit to 64-bit conversion. Also trigger when the user needs to remove CloudInject or other injection layers from an APK, update AndroidManifest for modern Android compatibility, or needs to work with Harman AIR SDK components. Covers the full pipeline: analysis, cleaning, SDK matching, DEX merging, and repackaging.
compatibility: android-sdk, apktool, java, baksmali, curl
---

# Adobe AIR APK: 32-bit to 64-bit ARM Conversion

Convert a 32-bit Adobe AIR Android APK into a dual-architecture (32 + 64 bit) APK, removing injection layers and meeting modern Android requirements.

## Critical Insight: Version Matching

The Java runtime (`runtimeClasses.jar`) and native library (`libCore.so`) **MUST come from the same AIR SDK version**. Mismatched versions cause JNI registration failures that prevent native library loading.

Within any Harman AIR SDK ZIP, the matching pair lives at:
- **Java runtime**: `lib/android/lib/runtimeClasses.jar`
- **ARM64 native lib**: `runtimes/air/android/device/arm8/Runtime.apk` → extract `lib/arm64-v8a/libCore.so` from this nested APK

## Prerequisites

- `apktool` (APK decode/rebuild)
- Android SDK build-tools (d8, zipalign, apksigner)
- `baksmali` (DEX → smali, available inside AIR SDK at `lib/android/lib/baksmali.jar`)
- Java JDK
- curl + proxy (port 7890 if in China) for SDK download

## Workflow

### Phase 1: Analyze the APK

1. **Unpack the APK** (it's a ZIP) and identify all native libraries:
   ```bash
   find <apk_dir>/lib -name "*.so"
   ```
2. **Determine current architecture** — only `armeabi-v7a/` means 32-bit only.
3. **Check for injection frameworks** — look for `classes2.dex`, `assets/cloudinject`, or `libysshared.so` in `armeabi-v7a/`. These indicate repackaging frameworks like CloudInject (云注入).
4. **Decode AndroidManifest.xml** with `aapt2 dump xmltree` or `apktool d`. Check for `com.cloudinject.feature.App` on the `<application>` tag.
5. **Identify the original AIR version** from `assets/META-INF/AIR/application.xml` namespace.

### Phase 2: Remove Injection Layers

1. **Decode with apktool**: `apktool d <apk> -o <out_dir>`
2. **Delete injection files**:
   - `smali_classes2/` (the entire directory)
   - `assets/cloudinject`
   - `lib/armeabi-v7a/libysshared.so`
3. **Fix AndroidManifest.xml**:
   - Remove `android:name="com.cloudinject.feature.App"` from `<application>`
   - Add modern attributes:
     ```xml
     android:extractNativeLibs="true"
     android:usesCleartextTraffic="true"
     android:requestLegacyExternalStorage="true"
     android:allowBackup="false"
     android:hardwareAccelerated="true"
     android:exported="true"  <!-- on the LAUNCHER activity -->
     ```
   - Add `<uses-sdk android:minSdkVersion="14" android:targetSdkVersion="33"/>`
4. **Fix resource issues** — remove invalid entries from `res/values/raws.xml` and corresponding `public.xml` entries (e.g., CloudInject's bogus `raw/debugger`).
5. **Update apktool.yml**: add `doNotCompress: [arsc]` for Android 11+ compatibility.

### Phase 3: Download Matching AIR SDK

Use the Harman AIR SDK REST API:

```bash
# List all versions
curl -sL --proxy 127.0.0.1:7890 \
  "https://api.airsdk.harman.com/releases?types=production"

# Get download URL for a specific version
curl -sL --proxy 127.0.0.1:7890 \
  "https://api.airsdk.harman.com/releases/<version>/urls?types=production"

# Download the SDK (the URL key is AIR_Win for Windows)
curl -L --proxy 127.0.0.1:7890 -o SDK.zip \
  "https://airsdk.harman.com<path_from_urls>?license=accepted"
```

**Start with the newest stable 51.x version** (e.g., 51.2.2.7). If JNI signature mismatches occur (meaning `libCore.so` and `runtimeClasses.jar` are from different versions), try downloading an older SDK where they match. The SDK ZIP is ~570 MB.

### Phase 4: Extract and Prepare Runtime

Extract from the downloaded SDK ZIP:

```python
import zipfile
with zipfile.ZipFile('SDK.zip') as z:
    # Extract Java runtime
    z.extract('lib/android/lib/runtimeClasses.jar', output_dir)
    
    # Extract the ARM64 Runtime.apk (contains matching libCore.so)
    z.extract('runtimes/air/android/device/arm8/Runtime.apk', output_dir)
    z.extract('runtimes/air/android/device/Runtime.apk', output_dir)  # armeabi-v7a

# From the ARM64 Runtime.apk, extract native libraries
with zipfile.ZipFile('runtimes/air/android/device/arm8/Runtime.apk') as z:
    for f in z.namelist():
        if f.startswith('lib/'):
            z.extract(f, 'native_libs/arm64/')
```

### Phase 5: Convert runtimeClasses.jar to Smali

```bash
# 1. Convert JAR to DEX
mkdir dex_out
d8 --lib android.jar --release --output dex_out runtimeClasses.jar

# 2. Decompile DEX to smali using baksmali from the SDK
java -jar baksmali.jar --output smali_out dex_out/classes.dex
```

### Phase 6: Merge DEX Classes

**Strategy**: Start with the new runtime smali as base, add only what's missing from the original.

1. **New runtime smali** (`smali_out/com/`) contains the AIR framework classes matching `libCore.so`.
2. **Original APK smali** contains:
   - App-specific classes (`air/<package>/AppEntry.smali`, `R.smali`, etc.)
   - ADT-generated classes (`CameraUIProvider`, `AIRExpandableFileChooser`, `AndroidStageText`, `AndroidWebView`, `ResourceIdMap`, etc.)
   - Third-party libraries (`dk/`, `android/`)

**Merge process**:
```bash
# Use new runtime as base
cp -r smali_out/com/ apk_final/smali/com/

# Copy only app-specific classes
cp -r original_smali/air/ apk_final/smali/air/

# For com/adobe/air, copy only classes NOT in the new runtime
# (ADT-generated packaging classes)
python3 -c "
import os, shutil
for f in os.listdir(original_air_smali):
    if not os.path.exists(os.path.join(runtime_air_smali, f)):
        shutil.copy2(...)
"
```

### Phase 7: Add Native Libraries

Replace `libCore.so` with the matching version from Runtime.apk:

```bash
cp native_libs/arm64/lib/arm64-v8a/libCore.so apk_final/lib/arm64-v8a/
cp native_libs/arm64/lib/arm64-v8a/libysshared.so apk_final/lib/arm64-v8a/

# Keep original 32-bit libs
cp original_apk/lib/armeabi-v7a/libCore.so apk_final/lib/armeabi-v7a/
```

### Phase 8: Rebuild, Sign, and Test

```bash
# Rebuild
apktool b -f apk_final -o repackaged.apk

# Align
zipalign -f -p 4 repackaged.apk repackaged_aligned.apk

# Sign (v1+v2 for maximum compatibility)
apksigner sign --v1-signing-enabled true --v2-signing-enabled true \
  --v3-signing-enabled false --v4-signing-enabled false \
  --ks debug.keystore --ks-pass pass:android repackaged.apk

# Test on emulator
adb install -r repackaged.apk
adb shell am start -n <package>/.AppEntry
adb logcat -d | grep -E "FATAL|Failed to register"
```

## Troubleshooting

### "Failed to register native method" on startup
**libCore.so and runtime smali are from different AIR versions.** Verify they came from the same SDK ZIP. Use the Runtime.apk's libCore.so, not one from another source.

### "INSTALL_PARSE_FAILED_MANIFEST_MALFORMED"
Missing `android:exported` on activity with intent-filter (required for targetSdk 31+).

### "Targeting R+ requires resources.arsc stored uncompressed"
Add `doNotCompress: [arsc]` to `apktool.yml` and run `zipalign`.

### "ClassNotFoundException: CameraUIProvider" or similar
The class is an ADT-generated packaging class. It exists in the original DEX but not in `runtimeClasses.jar`. Ensure Phase 6 copies non-conflicting original classes.

### "INSTALL_FAILED_NO_MATCHING_ABIS"
The device/emulator doesn't support any of the APK's architectures. x86_64 emulators need either ARM translation (libhoudini, included in Google APIs images) or x86_64 native libs.
