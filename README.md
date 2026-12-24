# Surge Loopback Module

Surge 模块：把 `10.7.0.1` 回环到本机，供 SideStore / LiveContainer / Skydive 使用，替代 LocalDevVPN。

## 安装

Surge 首页 → 修改 → 模块 → 安装新模块，粘贴：

```
https://raw.githubusercontent.com/id770097959/surge-loopback-module/main/SideStore-Loopback.sgmodule
```

启用后：

1. 打开增强模式；
2. 断开 Surge 再重连；
3. 关掉其他 VPN（LocalDevVPN / Tailscale 等）；
4. SideStore 连接配置里 Device IP 填 `10.7.0.1`，Confirm 显示 Reachable。

## 要求

- Surge iOS 5.23.0 及以上（需要 IP Rewrite 的 reflect）
- 回环与 Anisette 无关；登录报错 -80045/503 需在 SideStore 内换 Anisette 源
