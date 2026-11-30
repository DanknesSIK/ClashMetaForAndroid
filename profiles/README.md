# Find N2 远程配置

固定导入 URL 保持可用。

```text
https://raw.githubusercontent.com/DanknesSIK/ClashMetaForAndroid/main/profiles/find-n2.yaml
```

这是完整 YAML 的 age 密文。使用此前保存的 Age 私钥导入，自动更新可设为 360 分钟。公钥和设备私钥配对继续沿用。

## 当前内容

PikPak 已恢复普通分流，旧的专属分组、域名与进程规则、STUN IP、拒绝回退、专属 DNS 和远程规则提供器已清理。PikPak 实际出口取决于普通规则和 `主代理` 的当前选择，部分国内规则匹配的请求可能直连。

ChatGPT 保留 `ChatGPT-NonHK` 手动选择入口及 `ChatGPT-自动测速`，按节点名称排除香港。节点、ChatGPT 之外的分组和通用规则使用原完整配置。更新后重新连接 VPN 并重启 PikPak，实际登录仍需设备验证。

## 维护

[共享生成器](https://github.com/DanknesSIK/shadowrocket-adblock-auto/blob/main/clash-meta/find-n2/apply.mjs) 可将现有完整配置迁移到当前结构。私下使用 `profiles/find-n2.recipient.txt` 公钥重新加密，完整订阅仍发布到同一 URL。

私钥和明文节点凭据只留在私人文件中。仓库保存密文与公钥。
