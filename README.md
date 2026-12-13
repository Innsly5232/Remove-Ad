# 小说广告过滤

两个 Shadowrocket 模块可单独启用。使用精确域名规则，无需安装证书或开启 HTTPS 解密。模块不修改节点、DNS 或默认代理策略。

## 订阅地址

**番茄小说** · 拦截 6 个广告相关域名。部分章节广告和观看视频任务可能仍会显示。

```text
https://raw.githubusercontent.com/Innsly5232/Remove-Ad/main/Fanqie-AdBlock.sgmodule
```

**稷下書院** · 拦截在 look.twword.com 和 www.novel543.com 阅读时观察到的 10 个广告服务域名。网页可能保留空白广告位，可尝试 Chrome 的阅读模式。

```text
https://raw.githubusercontent.com/Innsly5232/Remove-Ad/main/Novel543.sgmodule
```

## 在 iPhone 或 iPad 上使用

1. 复制所需的订阅地址。打开 Shadowrocket，依次点「配置」→「模块」→ 右上角「＋」，粘贴链接并下载。每次添加一个模块。
2. 勾选下载的模块。如果之前手动添加过相同的本地规则，先停用旧版，避免重复。
3. 在首页将「全局路由」设为「配置」，打开连接开关。实际流量去向由当前主配置决定。
4. 重新打开小说 App 或刷新章节页。更新时在模块列表刷新远程模块，订阅地址保持不变。

## 使用范围

规则对经过 Shadowrocket 的请求生效，其他使用相同广告服务的网站和 App 也可能受影响。若阅读、翻章或奖励视频异常，可单独停用对应模块，再刷新页面。
