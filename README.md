## Clash Meta for Android

A Graphical user interface of [Clash.Meta](https://github.com/MetaCubeX/Clash.Meta) for Android

### Feature

Feature of [Clash.Meta](https://github.com/MetaCubeX/Clash.Meta)

[<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
     alt="Get it on F-Droid"
     height="80">](https://f-droid.org/packages/com.github.metacubex.clash.meta/)

### Find N2 完整分流配置

固定订阅地址：[find-n2.yaml](https://raw.githubusercontent.com/DanknesSIK/ClashMetaForAndroid/main/profiles/find-n2.yaml)。这是包含私人节点的完整配置密文，继续使用原 Age 私钥导入；自动更新可设为 360 分钟。

**想看分流方案，请打开 [公开完整配置示例](profiles/routing.example.yaml)**，其中包含全部分组、规则和规则提供器。示例节点是文档保留地址，必须替换后才能联网。真实节点只存在于加密订阅中。

| 分类 | 默认出口 |
| --- | --- |
| 局域网、同花顺 | 直连 |
| ChatGPT、Gemini、规则覆盖的海外 AI | ChatGPT-NonHK，支持非香港手选与自动测速 |
| YouTube、Netflix、Telegram | 各自独立分组，默认跟随主代理 |
| 微软、OneDrive、Bing、苹果 | 默认直连，可分别切换代理 |
| 国外媒体、游戏平台 | 各自独立分组，默认跟随主代理 |
| Steam 国内下载 | 优先直连 |
| 国内网站、国内媒体与国内 IP | 国内直连 |
| 广告 | 广告过滤组；REJECT 开启，DIRECT 关闭 |
| 其他流量 | 主代理与漏网之鱼兜底 |

各服务支持手动选择节点。新增自动测速使用 30 分钟间隔与 150 毫秒容差。香港排除按节点名称匹配，不保证实际地区与服务解锁。PikPak 继续按通用规则分流，没有专属分组。

[配置导入说明](profiles/README.md) · [规则维护与迁移程序](https://github.com/DanknesSIK/shadowrocket-adblock-auto/tree/main/clash-meta/find-n2)

规则镜像每日检查，配置内的规则提供器每天刷新，并经主代理获取新增 GitHub 规则。更新手机上的**完整远程配置**才会刷新分组；仅刷新规则清单不会增加分组。客户端 APK 更新与配置更新独立。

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

