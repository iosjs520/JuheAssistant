# 聚合助手更新源

公开更新源仓库：Releases 放未签名 IPA，`update.json` 是更新清单，`config.json` 是远程配置（公告/趣味制式）。

App 设置里点「检查更新」拉取 `update.json`，IPA 与远程配置都按清单里的 SHA-256 校验，校验不过不安装不用。

安装：下载 IPA 后用自己的签名工具（全能签/AltStore 等）自签名安装。免越狱、无需 App Group，iOS 17.0+。
