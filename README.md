# Remove-Ad · 小火箭广告过滤

在 Shadowrocket 订阅一次，即可同时过滤番茄小说和稷下書院的广告。以后只需刷新这一个模块，无需切换主配置。

## 统一订阅地址

```text
https://raw.githubusercontent.com/Innsly5232/Remove-Ad/main/Remove-Ad.sgmodule
```

## 在 iPhone 或 iPad 上启用

1. 复制上面的地址，打开 Shadowrocket →「配置」→「模块」→ 右上角「＋」，粘贴并下载。
2. 勾选「Remove-Ad 广告过滤」。如果之前装过「番茄小说广告过滤」或「稷下書院广告过滤」，取消勾选旧模块即可，无需删除。
3. 在首页将「全局路由」设为「配置」，打开连接开关，再重新打开番茄小说或刷新网页。

已有订阅时，在模块列表刷新 Remove-Ad 并重新连接。确认已包含下方增强规则后，可停用旧的本地番茄增强模块，避免重复匹配。模块不修改节点、DNS 或默认代理策略。

## 番茄小说增强过滤

- 统一模块已包含 `ads3-normal-lf.zijieapi.com`、`ads3-normal-gl2.zijieapi.com`、`ads5-normal-gl2.zijieapi.com` 和 `v3-novelapp.ixigua.com`。所有域名规则均可在关闭 HTTPS 解密时使用。
- 本模块向 HTTPS 解密列表追加 `is.snssdk.com`，仅对该主机的 `/api/ad/union/sdk/get_ads` 请求执行拒绝重写。该重写需要开启 HTTPS 解密并信任本机证书。开启后，其他应用访问该主机的 HTTPS 流量也可能被解密。只需域名过滤时可保持解密关闭。
- 拦截视频不能解锁章节。如果正常视频或「看广告继续阅读」无法加载，请暂时停用本模块和重复的本地规则，重新连接后再试。

## 过滤范围

| 来源 | 精确匹配的域名数 | 使用提示 |
| --- | ---: | --- |
| 番茄小说 | 12 | 可能仍有章节广告，奖励视频也可能无法播放。 |
| 稷下書院（look.twword.com、www.novel543.com） | 10 | 网页可能保留空白广告位，可尝试 Chrome 的阅读模式。 |

规则会影响所有通过 Shadowrocket 访问这些域名的应用和网站。如果其他应用出现异常，先停用合并模块再重试。

## 旧订阅

原有的 [番茄小说](https://raw.githubusercontent.com/Innsly5232/Remove-Ad/main/Fanqie-AdBlock.sgmodule) 和 [稷下書院](https://raw.githubusercontent.com/Innsly5232/Remove-Ad/main/Novel543.sgmodule) 链接保留，方便只需其中一组规则的用户。后续新增规则以统一订阅为准。
