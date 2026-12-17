# AOS productization and release gate

AOS (AUREN Operating System) is an experimental fork based on [tiann/iDroid](https://github.com/tiann/iDroid). This document separates source-code progress from a distributable product. A green host-test workflow alone does not make an Android APK ready.

## Current release state

- [x] AOS name selected.
- [x] Dedicated development branch exists; upstream-derived `main` remains untouched.
- [x] README identifies this as an experimental fork and does not point users to an upstream APK as an AOS download.
- [ ] AOS application ID/package name approved and migrated consistently.
- [ ] Original AOS launcher icon, monochrome icon, web mark, and boot artwork created.
- [ ] All user-visible app strings and in-app links reviewed for AOS identity and fork attribution.
- [ ] Host regression suite passes on ARM64.
- [ ] Android build completes with the full required component set.
- [ ] APK manifest, package ID, permissions, ABI, native libraries, and bundled assets inspected.
- [ ] Install, first-run, firmware preparation, boot, networking, graphics, audio, input, background execution, and uninstall tested on supported physical devices.
- [ ] Huawei MatePad 11.5 / Android 12 compatibility explicitly tested; no compatibility claim before that test.
- [ ] Release APK signed with a dedicated AOS release key; signing secrets are never committed.
- [ ] SHA-256 recorded; signature verified; dependency and malware/security scans completed and recorded.
- [ ] GPL-3.0-or-later source, notices, third-party licenses, and trademark separation preserved.
- [ ] Release notes list known limitations and supported device configurations.

## Identity migration requirements

Before distributing a modified build, follow upstream `TRADEMARKS.md`:

1. Use AOS's own name, not the iDroid app name.
2. Use a distinct Android application ID. The candidate `com.aurenindustries.aos` is a proposal only; confirm it before migration.
3. Replace the upstream launcher and boot artwork with original AOS artwork. Do not reuse the iDroid project picture.
4. Update the Android manifest, Java package declarations and source paths, app-data paths, scripts, installer/deployment helpers, documentation, and any provider or authority identifiers that depend on the package.
5. Retain clear attribution that AOS is based on iDroid, preserve applicable copyright notices and GPL terms, and do not imply upstream endorsement.

A partial package rename is unsafe: it can break Android component resolution, app-private paths, Shizuku integration, update behavior, and developer deployment scripts. Treat the migration as one reviewed change set.

## Build and test gates

### Host regression

The ARM64 host workflow is useful for kernel and host-side regression coverage. Review every test result, including explicit skips. A skipped test is not a pass. Fix failures at their source and rerun the workflow before promoting the branch.

### Android packaging

The upstream build guide requires Android SDK platform 37, build-tools, NDK 29, CMake, Ninja, JDK, Go, Python/uv, and other component-specific dependencies. Some guest components and the Metal bundle require macOS with Xcode. A Linux-only build must not be described as a complete product if those components are missing.

Inspect the APK contents and verify that every expected component is present. Do not publish an APK that the build script merely packaged with missing components.

### Device validation

Test on physical devices and record exact model, Android version, kernel, ABI, RAM, GPU/driver, and test outcome. Keep compatibility claims limited to configurations actually tested. An ARM64 host CI pass is not evidence that a particular Android tablet can boot iOS.

### Security and release

Use a dedicated release signing key stored outside the repository. Verify the APK signature and SHA-256 after building. Record the scanner, date, file hash, and result for any security scan; never claim an antivirus scan passed without a real report.

## Branching policy

- `main` is the upstream-derived reference and stays untouched unless explicitly authorized.
- Productization changes are developed on AOS feature branches and reviewed before integration into `auren/development`.
- Do not publish a release from an unreviewed feature branch.
