# Quantumult X 插件合集

个人自用的 Quantumult X 重写与分流规则仓库。

## 目录

| 插件 | 重写 | 分流 | 说明 |
| --- | --- | --- | --- |
| 阿里巴巴（1688）去广告 | `1688-rewrite.conf` | `1688-filter.list` | 由杏九的 Surge 模块转换：开屏/弹窗/首页与搜索推广/推荐瀑布流净化，埋点与广告域名拦截 |

## 使用

- 重写：在 Quantumult X「重写 - 引用」中添加 `.conf` 的 raw 链接；开启重写与 MitM 并信任根证书。
- 分流：在 Quantumult X「分流 - 引用」中添加 `.list` 的 raw 链接。
- 也可以把内容粘贴到本地配置：重写行放 `[rewrite_local]` 下，`hostname` 行的主机名追加到 `[mitm]` 已有的 hostname 后面，分流规则放 `[filter_local]` 下。
