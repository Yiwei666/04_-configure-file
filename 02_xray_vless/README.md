# 1. 项目功能

1. windows和linux端xray配置文件


# 2. 文件结构

```
xray_vless_win_route.json            # windows端、包含http和socks5入口协议，支持根据域名进行分流
xray_vless_win_route_IP.json         # windows端、包含http和socks5入口协议，支持根据域名、IP地址进行分流
```


### 1. xray_vless_win_route_IP.json

1. **domainStrategy**

| 参数值 | 含义 | 域名解析时机 |
|---|---|---|
| **`AsIs`** | 按已有的目标信息匹配规则，不为路由主动解析域名 | 不触发用于路由匹配的 DNS 查询 |
| **`IPIfNonMatch`** | 先完整匹配一轮；如果没有命中，再解析域名并重新匹配 | 第一轮所有规则均未命中，且存在 IP 规则时 |
| **`IPOnDemand`** | 匹配过程中一遇到需要 IP 的规则，就解析域名并继续判断 | 遇到 IP 规则时，不必等整轮匹配结束 |

```json
"domainStrategy": "IPIfNonMatch"
"domainStrategy": "AsIs"
"domainStrategy": "IPOnDemand"
```


1. `"IPIfNonMatch"` 这一参数的作用是：当某个域名没有命中前面的域名分流规则时，Xray 可以尝试解析其 IP，再判断是否符合 geoip:cn 等 IP 分流规则。例如，一个网站虽然未被收录进 `geosite:cn`，但解析出的 IP 属于中国大陆，也有机会被识别为直连流量。

代价是部分请求需要额外的 DNS 查询，可能增加连接延迟，也需要留意本地 DNS 的使用和隐私问题。

`"IPIfNonMatch"`：这表示 Xray 会先按原始目标信息遍历规则。如果没有任何规则命中，且目标是域名，才可能解析域名并进行第二轮 IP 匹配。因此，指定域名规则一旦命中，就不会再因为该域名解析出的 IP 而改变分流结果。


2. `AsIs` 是 `routing.domainStrategy` 的默认值，表示路由匹配时使用请求已有的域名或 IP，不为匹配 IP 规则而主动解析域名。域名直连、代理等规则仍正常生效；所有规则均未命中时，使用第一个出站。它只控制路由阶段的解析行为，不会关闭建立连接所需的 DNS 解析。


3. `IPOnDemand` 表示路由按顺序匹配时，一旦遇到需要判断目标 IP 的规则，就主动解析目标域名，并使用解析结果进行匹配。它无需等待所有规则匹配失败才查询 IP，因此前面的 IP 规则可能先命中，使请求不再检查后面的域名规则。


▶️ 将 `Xray-core` 从 v26.3.27 升级至 v26.11.9 后，原配置使用 `routing.domainStrategy: "IPIfNonMatch"` 时，YouTube Music 出现访问异常，日志显示 music.youtube.com 被分流至 direct，随后连接失败。

该策略会在首轮路由规则未命中后解析域名，并根据解析得到的 IP 再次匹配规则；本次异常与这一 IP 匹配环节有关，但尚未确定是 DNS 解析结果、GeoIP 数据还是内核匹配行为导致。

仅将该参数改为 `"AsIs"` 后，相关域名不再触发用于路由匹配的 DNS 查询，而是使用默认的 proxy 出站，访问恢复正常。该修改不影响已明确配置的期刊域名直连规则，但未被域名规则覆盖、此前依靠国内 IP 判断而直连的请求，可能改为默认走代理。


2. 使用 domain: 前缀

```json
// 按子字符串匹配
"domain": ["baidu.com", "nature.com"]

// 匹配域名及其子域名（推荐使用）
"domain": [
  "domain:baidu.com",
  "domain:nature.com"
]
```

`baidu.com`：按子字符串匹配，有可能误匹配包含该字符串的其他域名。
`domain:baidu.com`：只匹配 `baidu.com` 本身及其子域名，如 `www.baidu.com`。

