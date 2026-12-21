# 小火箭配置

国内直连走本地流量，国外走代理且 DNS 不泄露。规则源用 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 的远程规则集，自己更新。

## 导入

小火箭「配置」→ 右上角加号 → 粘贴下面这个链接下载 → 点它选「使用配置」。全局路由选「配置」模式，然后把 VPN 关掉重开一次，清掉旧的 CDN 缓存。

```
https://raw.githubusercontent.com/CCyhu/shadowrocket-conf/main/shadowrocket.conf
```

## 为什么不用流传的 sr_cnip

那份配置把 Telegram 的 IP 规则排在很前面，又没带 `no-resolve`。客户端为了判断域名在不在那个网段里，得先把每个域名解析一遍；如果 DNS 覆写带了 `#proxy`，这次解析就走国外节点。结果是国内域名先绕一圈国外，拿回来还常常是境外 CDN 节点，国内自然卡。它也没有任何国内直连域名规则，只有最后一条 `GEOIP,CN,DIRECT`。

这份的顺序反过来：国内域名光看名字判直连，不解析；所有 IP 规则带 `no-resolve`；`GEOIP` 只兜底纯 IP 连接。

## DNS 怎么分的

- 主 DNS 是 Google 和 Cloudflare 的 DoH 带 `#proxy`，查询本身走节点
- 直连 DNS 是阿里和腾讯 DoH，只解析已经判成直连的国内域名，CDN 就近调度靠它
- 备用也带 `#proxy`，不回落系统 DNS。节点挂了国外上不了，但查询不会漏出去，国内照常
- 硬编码的明文 DNS 被劫持回来，代理流量不走 QUIC

## 一句实话

国内站是直连的，所以它看得到你的真实 IP，这没法避免——想要国内快就得直连。不漏的是国外那侧：国外站看到节点出口，DNS 也在节点那边解析。

少数「域名不在表里、服务器却在国内」的站会走代理，这是拿覆盖率换不绕路。哪个 App 还卡，把它的域名补进 `[Rule]` 第 3 段就行。

`raw.githubusercontent.com` 在国内直连经常打不开。导入的时候如果没挂节点、下载失败，用这个 CDN 镜像，内容一样：

```
https://cdn.jsdelivr.net/gh/CCyhu/shadowrocket-conf@main/shadowrocket.conf
```

配置里已经把 `githubusercontent.com` 写成了走代理，所以挂着节点的时候，远程规则集更新不受影响。

IPv6 是打开的，但没设首选。国内直连能吃到 v6 线路，代理那边仍优先 IPv4，免得不支持 v6 出口的节点被 AAAA 记录拖住。局域网的 v6 私有地址在隧道外，不进规则。
