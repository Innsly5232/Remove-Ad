# Remove-Ad · 小火箭广告过滤

在 Shadowrocket 用一个模块过滤部分应用开屏广告、网页广告、番茄小说和稷下書院广告。所有规则随模块一起下载，无外部脚本。不改节点、DNS、默认代理或分流策略组。

## 原订阅地址

```text
https://raw.githubusercontent.com/Innsly5232/Remove-Ad/main/Remove-Ad.sgmodule
```

- 已订阅时，在「配置 → 模块」刷新 **Remove-Ad 广告过滤**，确认描述含「阅读增强版 2026.12.15-r3」，再重新连接。
- 首次使用时，复制上面的地址，在「配置 → 模块 → ＋」粘贴并启用。首页「全局路由」选择「配置」。
- 可以同时启用其他模块。建议关闭重复的番茄、稷下書院和本地增强测试模块，便于排查。

## 过滤范围

| 分类 | 处理方式 |
| --- | --- |
| 应用与开屏 | 筛选 12306、高德、微博、小红书、喜马拉雅等应用的广告或素材域名，以及部分广告平台和测量服务。 |
| Chrome 等浏览器 | 拦截部分广告投放与竞价请求。网页可能保留空位，也可能显示与正文同域的广告。 |
| 番茄小说 | 保留原有域名，增加广告服务、素材分片和奖励视频拦截。拒绝视频请求不会赋予阅读权限。 |
| 稷下書院 | 保留 look.twword.com 和 www.novel543.com 的 10 条第三方广告域名规则。 |

模块含 148 条精确域名、5 条通配域名和 7 条路径重写。为兼容旧配置，部分精确域名也会被通配规则覆盖。规则按主机和路径生效，其他应用使用相同服务时也会受到影响。

## 番茄阅读资源过滤

r3 新增对 `p3-novel.byteimg.com`、`p6-novel.byteimg.com` 和 `lf3-reading.fqnovelpic.com` 的整域名拦截，尝试减少翻页视频和底部横幅。尚未确认这些主机只提供广告。若封面、插图或正文加载异常，停用本模块和同名规则的本地测试模块，再单独导入[上一版 r2](https://raw.githubusercontent.com/Innsly5232/Remove-Ad/86650656ec2cb506a658e432ef4d778a61d359a4/Remove-Ad.sgmodule)。r2 保留开屏过滤与原有解密范围。

## 开屏过滤的解密范围

域名过滤无需 HTTPS 解密。启用解密且信任本机证书后，小火箭可以读取以下主机的 HTTPS 请求和响应，包括同一主机上的非广告内容。只需域名过滤时可关闭 HTTPS 解密，但这会同时影响其他依赖解密的模块。

下表是已有的 5 条开屏重写，涉及 6 个指定主机。匹配后返回 HTTP 200 空响应。没有解密通配符，不加载远程脚本。

| 应用 | 解密主机 | 仅拦截 |
| --- | --- | --- |
| 淘宝 | guide-acs.m.taobao.com | gw 下的 mtop.taobao.wireless.home.splash.awesome.get |
| 闲鱼 | acs.m.goofish.com | gw 下以 .splash.ads 结尾的 mtop 方法 |
| 拼多多 | api.pinduoduo.com、api.yangkeduo.com | /api/cappuccino/splash |
| 美团配送 | peisongapi.meituan.com | /client/getInitiateImage，不涵盖所有美团客户端 |
| 去哪儿 | client.qunar.com | /pitcher-proxy 中 qrt 参数值为 p_splashAd 的请求 |

原有的第 7 个主机 is.snssdk.com 继续用于广告 SDK 的 get_ads、stats、settings 路径。另保留一条仅匹配明文 HTTP 的广告素材重写。以上路径基于公开规则做了收窄，只经过离线模拟，未验证每个版本的应用仍使用这些接口。

## 排查与回退

遇到登录、支付、下单、视频或继续阅读异常，先停用本模块并重新连接，对照测试。需要缩小解密范围时，停用增强版，单独导入[早期综合模块](https://raw.githubusercontent.com/Innsly5232/Remove-Ad/b67244d892dba3e2a742a042dbbfdc405c7e343d/Remove-Ad.sgmodule)。早期综合版仅追加 is.snssdk.com。也可选择[更早的 22 条规则版](https://raw.githubusercontent.com/Innsly5232/Remove-Ad/b2ef763fabe560d223c6beb0a7556365d91df46e/Remove-Ad.sgmodule)。固定版本不会自动跟随主分支更新。

仍可单独使用[番茄小说](https://raw.githubusercontent.com/Innsly5232/Remove-Ad/main/Fanqie-AdBlock.sgmodule)或[稷下書院](https://raw.githubusercontent.com/Innsly5232/Remove-Ad/main/Novel543.sgmodule)旧订阅。新增规则以统一模块为准。

## 规则参考

- 综合与网页域名参考[秋风纯广告版](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)、[blackmatrix7](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket/Advertising) 和 [217heidai](https://github.com/217heidai/adblockfilters)。
- 开屏域名和路径参考[墨鱼去开屏](https://github.com/ddgksf2013/ddgksf2013)的 [2025-08-04 公开存档](https://gist.github.com/SimpleMaxR/2e93127c2d666cd3d89ffc985f6fa150)，只采用筛选后的广告主机和开屏接口，不执行存档脚本。
- 小说规则参考 [sve1r](https://github.com/sve1r/Rules-For-Quantumult-X/blob/692aec6a28c0d7c1d44d69febb581632a8175e9f/Rules/App/TomatoNovel.list) 和 [zqzess](https://github.com/zqzess/rule_for_quantumultX/blob/97d9aa430ccd8e2c012ad2f12119b61d4afff72a/QuantumultX/rewrite/FanQieNovel.qxrewrite)。

规则经筛选后随本仓库版本发布，不会自动跟随上游变化。
