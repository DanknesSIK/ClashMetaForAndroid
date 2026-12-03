# Find N2 完整远程配置

固定订阅 URL 保持不变：

```text
https://raw.githubusercontent.com/DanknesSIK/ClashMetaForAndroid/main/profiles/find-n2.yaml
```

该文件是包含原有节点的完整 YAML 的 Age 密文，继续使用此前保存的 Age 私钥。Clash Meta 中打开“配置”，对原远程订阅执行“更新”，更新成功后重新连接 VPN；自动更新可设为 360 分钟。已经导入的本地配置不会随仓库改动而自动变更。

## 公开分流方案

打开 [routing.example.yaml](routing.example.yaml) 可直接查看完整分组和规则，不必查看密文。示例使用文档地址 192.0.2.1，不含真实节点，不能直接用于联网。

当前包含国内直连、同花顺直连、ChatGPT/Gemini 非香港分流、YouTube、Netflix、Telegram、微软、苹果、国外媒体、游戏平台、可关闭的域名广告过滤与漏网兜底。每类海外服务可独立选节点或自动测速；微软和苹果默认直连。Steam 国内下载先直连。新增自动测速间隔 30 分钟、容差 150 毫秒。

ChatGPT-NonHK 沿用原分组名，覆盖 Gemini；按节点名称排除香港。广告过滤选择 REJECT 开启、DIRECT 关闭，包括 adx.ads.heytapmobi.com。PikPak 继续普通分流，部分国内规则可能直连。

## 维护与验证

[完整策略及维护程序](https://github.com/DanknesSIK/shadowrocket-adblock-auto/tree/main/clash-meta/find-n2) 负责迁移与镜像更新。规则提供器每天刷新，新增 GitHub 规则由主代理下载。完整加密配置的更新仍需使用私钥解密当前版本、迁移，再用 profiles/find-n2.recipient.txt 公钥加密后发布到原路径。私钥和明文节点不可提交。

发布前应验证迁移测试、内核配置与规则加载，确认节点保留且无循环引用。设备上的登录、播放与网络连通性还需在手机实际验证。
