# Apple 更新与定位屏蔽

阻断 iOS 通过系统通道更新「受信任资产（Trust Store）」、下载 OTA 资产、以及查询 WiFi 定位数据。

## 为什么需要

iOS 会在后台静默拉取定位与证书资产。在需要固定资产版本、或需要阻止定位校验的场景下，这些请求必须被从连接层直接掐断。

**为什么不用 DNS 屏蔽**：DNS 有四个绕不过去的洞 ——

1. 换网络就换 DNS（连一个别人的热点，屏蔽立刻失效）
2. DoH / DoT 加密解析直接跳过
3. 缓存 IP 直连，压根不发 DNS 查询
4. 只拦 A 记录时 AAAA 照样通

客户端 `REJECT` 在建立连接之前就把请求断掉，跟当前网络无关，上面四条全部堵住。

## 订阅地址

**插件方式**

```
https://raw.githubusercontent.com/Omni-2n/loon-plugins/main/apple-block/apple-block.plugin
```

> Loon → 配置 → 插件 → 右上角 `+` → 粘贴上面地址

**远程规则方式**

```
https://raw.githubusercontent.com/Omni-2n/loon-plugins/main/apple-block/apple-block.list
```

> Loon → 配置 → 规则 → 右上角 `+` → 远程规则 → 粘贴地址 → 策略选 `REJECT`

两种方式二选一，不要同时开，否则规则重复。

## 规则覆盖范围

| 分组 | 域名 | 作用 |
|---|---|---|
| 定位服务 | `ls.apple.com` `gs-loc.apple.com` `gs-loc-cn.apple.com` | WiFi / 基站定位查询 |
| 系统更新 | `mesu.apple.com` `appldnld` `oscdn` `osrecovery` `updates*.cdn-apple.com` `swcdn/swscan/swdist/swdownload` | OTA 与资产下发 |
| PKI / 签名 | `gsra` `skl` `wkms-public` | 证书与资产校验 |
| 设备管理 | `gdmf` `gdmf-ados` | 设备侧通道 |
| 遥测 | `xp.apple.com` | 分析上报 |
| 防绕过 | `doh.dns.apple.com` `dns.apple.com` | 加密 DNS |

共 22 条。

## 生效验证

在 iPhone 上用 Safari 打开：

```
http://mesu.apple.com
```

- **打不开 / 空白** → 规则生效
- **能打开** → 规则没生效，检查 Loon 是否在运行、规则是否已引用并启用

再切到**蜂窝数据**测一次，确认不是只有 Wi-Fi 下才生效。

> ⚠️ 不要用「资产版本号有没有变」判断规则是否有效。版本没变只能说明「还没被拉」，不能说明「拉不到」。

## 副作用

- 「设置 → 通用 → 软件更新」会一直显示无法检查更新，属预期行为
- 系统 OTA 升级会被一并阻断，需要升级时临时关闭本规则
- 只影响本机，不影响同一网络下的其他设备
- `xp.apple.com` 是遥测，封掉不影响功能
