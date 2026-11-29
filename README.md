## Clash Meta for Android

A Graphical user interface of [Clash.Meta](https://github.com/MetaCubeX/Clash.Meta) for Android

### Feature

Feature of [Clash.Meta](https://github.com/MetaCubeX/Clash.Meta)

[<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
     alt="Get it on F-Droid"
     height="80">](https://f-droid.org/packages/com.github.metacubex.clash.meta/)

### Remote Find N2 profile

[Import URL: encrypted complete profile](https://raw.githubusercontent.com/DanknesSIK/ClashMetaForAndroid/main/profiles/find-n2.yaml)

In Clash Meta, choose **配置 → 新建 → 从 URL 导入**, paste the raw URL, enter the separately supplied **Age 私钥**, and set **自动更新** to **360** minutes. The same URL is used for future profile updates. See [profile details and maintenance](profiles/README.md). The public file is age ASCII-armored ciphertext; the decryption key and plaintext profile are kept outside the repository.

This profile makes `PikPak-Auto` and `ChatGPT-NonHK` manually selectable and retains an automatic option inside each. No additional per-node exclusions are enabled; ChatGPT retains its Hong Kong filter. Its static nodes come from the saved November 15 profile; the original node subscription has not been refreshed. Rule providers continue to update independently.

PikPak traffic is matched by its Android package, confirmed service domains, and the known STUN endpoint before direct-routing rules. Each proxy rule has an adjacent reject guard to prevent unsupported UDP from falling through to DIRECT; direct/pass outbound types are excluded and service DNS uses DoH through `PikPak-Auto`. Keep the VPN running in rule mode and include PikPak in its app access control. See the [routing evidence and device verification limits](https://github.com/DanknesSIK/shadowrocket-adblock-auto/blob/main/clash-meta/find-n2/PIKPAK-ROUTING.md).

### Shared rules for Find N2 and FlClash

- [Find N2 configuration and checked rule mirror](https://github.com/DanknesSIK/shadowrocket-adblock-auto/tree/main/clash-meta/find-n2)
- [FlClash merge example and connection checks](https://github.com/DanknesSIK/shadowrocket-adblock-auto/tree/main/clash-meta/flclash)

For Find N2, apply the documented helper to a local copy of the existing profile and reimport the output. The profile uses the shared mirror for PikPak and rejects the exact `adx.ads.heytapmobi.com` host. Check that PikPak has real nodes and verify the two PikPak endpoints before making the profile your default. On Windows, use explicit provider names in `use` and retain any existing Windows process routing. Rule updates are published by the mirror and fetched by imported profiles. APK updates follow this fork's build and release process.

The shared helper now upgrades the existing `PikPak-Auto` and `ChatGPT-NonHK` tabs themselves to manual selectors. Choose a real node to fix the exit, or choose `PikPak-自动测速` / `ChatGPT-自动测速` to restore automatic selection. ChatGPT excludes Hong Kong by node name in both modes; automatic helpers use a 30-minute interval and a 150-ms tolerance and are hidden from the top-level group tabs on supported builds. Existing `*-Select` groups are retained only as hidden compatibility aliases.

For a locally imported profile, export the current complete YAML, run the shared helper, then reimport and activate the generated profile. The encrypted remote profile above already includes the change. Updating this repository or refreshing rule providers does not change the group types in an already imported local profile. The public merge example contains no subscription or nodes and is not a standalone profile.

### Requirement

- Android 5.0+ (minimum)
- Android 7.0+ (recommend)
- `armeabi-v7a` , `arm64-v8a`, `x86` or `x86_64` Architecture

### Build

1. Update submodules

   ```bash
   git submodule update --init --recursive
   ```

2. Install **OpenJDK 11**, **Android SDK**, **CMake** and **Golang**

3. Create `local.properties` in project root with

   ```properties
   sdk.dir=/path/to/android-sdk
   ```

4. (Optional) Custom app package name. Add the following configuration to `local.properties`.

   ```properties
   # config your ownn applicationId, or it will be 'com.github.metacubex.clash'
   custom.application.id=com.my.compile.clash
   # remove application id suffix, or the applicaion id will be 'com.github.metacubex.clash.alpha'
   remove.suffix=true

5. Create `signing.properties` in project root with

   ```properties
   keystore.path=/path/to/keystore/file
   keystore.password=<key store password>
   key.alias=<key alias>
   key.password=<key password>
   ```

6. Build

   ```bash
   ./gradlew app:assembleAlphaRelease
   ```

### Automation

APP package name is `com.github.metacubex.clash.meta`

- Toggle Clash.Meta service status
  - Send intent to activity `com.github.kr328.clash.ExternalControlActivity` with action `com.github.metacubex.clash.meta.action.TOGGLE_CLASH`
- Start Clash.Meta service
  - Send intent to activity `com.github.kr328.clash.ExternalControlActivity` with action `com.github.metacubex.clash.meta.action.START_CLASH`
- Stop Clash.Meta service
  - Send intent to activity `com.github.kr328.clash.ExternalControlActivity` with action `com.github.metacubex.clash.meta.action.STOP_CLASH`
- Import a profile
  - URL Scheme `clash://install-config?url=<encoded URI>` or `clashmeta://install-config?url=<encoded URI>`

### Contribution and Project Maintenance

#### Meta Kernel

- CMFA uses the kernel from `android-real` branch under `MetaCubeX/Clash.Meta`, which is a merge of the main `Alpha` branch and `android-open`.
  - If you want to contribute to the kernel, make PRs to `Alpha` branch of the Meta kernel repository.
  - If you want to contribute Android-specific patches to the kernel, make PRs to  `android-open` branch of the Meta kernel repository.

#### Maintenance

- When `MetaCubeX/Clash.Meta` kernel is updated to a new version, the `Update Dependencies` actions in this repo will be triggered automatically.
  - It will pull the new version of the meta kernel, update all the golang dependencies, and create a PR without manual intervention.
  - If there is any compile error in PR, you need to fix it before merging. Alternatively, you may merge the PR directly.
- Manually triggering `Build Pre-Release` actions will compile and publish a `PreRelease` version.
- Manually triggering `Build Release` actions will compile, tag and publish a `Release` version.
  - You must fill the blank `Release Tag` with the tag you want to release in the format of `v1.2.3`.
  - `versionName` and `versionCode` in `build.gradle.kts` will be automatically bumped to the tag you filled above.

