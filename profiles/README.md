# Find N2 远程配置

固定导入地址：

```text
https://raw.githubusercontent.com/DanknesSIK/ClashMetaForAndroid/main/profiles/find-n2.yaml
```

这是完整配置的 age ASCII armor 密文，需配合单独提供的解密私钥使用。仓库只保存密文和用于后续加密的公钥 `find-n2.recipient.txt`。

## 导入与更新

1. Clash Meta 打开「配置 → 新建 → 从 URL 导入」。
2. 「URL」填上面的固定地址。
3. 「Age 私钥」填单独保存的 `AGE-SECRET-KEY-…`。此配置必须填写该项。
4. 「自动更新」填 `360`（分钟，即 6 小时），保存并启用。

「Age 私钥」和「自动更新」位于当前版本的配置属性页。若安装版没有私钥栏，需先升级到支持 age 的版本。首次下载需能访问 GitHub Raw。

手机会按上述间隔重新抓取同一个完整配置地址；分流规则提供者另按配置每 24 小时刷新。

## 当前内容

- `PikPak-Auto` 和 `ChatGPT-NonHK` 均为手动选择组；选择具体节点可固定出口，选择组内「自动测速」可恢复自动模式。
- 已撤销 `中转线路2-新加坡OVH01`、`中转线路2-日本01`、`中转线路2-香港自有机房01` 的专项排除，三项均恢复到 PikPak 的手动和自动候选中；ChatGPT 保留原有的香港节点过滤。
- ChatGPT 继续按节点名称排除香港；PikPak 可选择其余香港节点。
- PikPak Android 包名、官方根域／备用域名及已确认的 STUN IP 优先走 `PikPak-Auto`。每条代理规则后紧接同条件 `REJECT`，防止 UDP 不受节点支持时回落到直连；PikPak 组按类型排除 Direct/Pass 等出口，空组拒绝连接。
- PikPak DNS 通过显式绑定 `PikPak-Auto` 的 DoH 解析，节点引导解析和其他服务 DNS 保留。配置以规则模式运行。VPN 必须接管 PikPak，不能在应用访问控制中绕过它；配置不能控制 VPN 关闭时的连接。
- 节点与基础设置来自 2026-11-15 保存的完整配置。没有重新请求原节点订阅，之后在手机本地新增的定制配置不包含在这份快照中。节点可用性需在设备上验证。
- 原 `#!MANAGED-CONFIG` 注释已移除，远程更新源为本页给出的仓库 Raw 地址。

更新后重连 VPN 并重新打开 PikPak，检查其连接命中代理节点或被拒绝。已完成生成与防直连回退检查，尚未完成手机抓包验证。完整依据与限制见 [PikPak 代理出口说明](https://github.com/DanknesSIK/shadowrocket-adblock-auto/blob/main/clash-meta/find-n2/PIKPAK-ROUTING.md)。

## 维护同一地址

私下用最新完整配置运行 [共享生成脚本](https://github.com/DanknesSIK/shadowrocket-adblock-auto/blob/main/clash-meta/find-n2/apply.mjs)，再用本目录公钥生成 age ASCII armor 密文，替换 `find-n2.yaml`。例如：

```bash
age --armor -R profiles/find-n2.recipient.txt -o /private/new-find-n2.yaml /private/FindN2-Remote-Profile.yaml
```

确认解密所得内容与新完整配置一致后，只提交新密文。私钥、明文、原节点订阅地址及认证信息不得提交。公钥应保持不变，除非同时安排设备更换私钥。

更新共享脚本本身不会重建此密文；节点只有在此完整文件被更新后才改变。规则镜像的日常更新通过 `rule-providers` 单独生效。
