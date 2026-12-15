<p align="center">
  <img src="docs/logo.png" width="160" alt="聚合助手">
</p>

<h1 align="center">聚合助手</h1>

<p align="center">
  <img src="https://img.shields.io/github/v/release/iosjs520/JuheAssistant?label=version&color=blue" alt="Version">
  <img src="https://img.shields.io/badge/iOS-17.0%2B-black?logo=apple" alt="Platform">
  <img src="https://img.shields.io/badge/Swift-SwiftUI-orange?logo=swift" alt="SwiftUI">
  <img src="https://img.shields.io/badge/license-GPLv3-blue" alt="License">
</p>

<p align="center"><b>简体中文</b></p>

免越狱 iPhone 系统工具，基于 hotd0g 沙盒逃逸。普通自签名可用，不用 TrollStore、不用 App Group。支持 **iOS 17.0+**，真机验证 iPhone 17 Pro Max / iOS 27.0.1。

## 功能

| 类别 | 工具 |
| --- | --- |
| 微信 | 液态玻璃、半屏相册，实验开关缓存锁定 |
| 状态栏 | 运营商（双卡）、网络制式（含手动任意写与趣味款）、时钟、电量、信号格、Wi-Fi 格，隐藏 VPN/定位/方向锁/闹钟/静音/专注/蓝牙图标，一键还原；首次改注销生效，第二次改需完整重启 |
| 桌面 | 图标替换、红点角标一键清/单清（带备份）、注销刷新桌面 |
| 铃声 | 系统铃声导入（电话铃声可用），旧登记只读探针 + 手动修复 |
| 相机 | 直方图、长焦画中画、专业参数、持久快门/白平衡、前后双摄等开关（重启生效） |
| 应用容器 | 文件浏览/预览/导出/删除/重命名/新建/编辑，写入带确认与备份；真实图标与名称联网拉取、本地缓存 |
| 应用详情 | 空间透镜、文件查找、安全备份（双向校验）、恢复演练（只演练不覆盖）、增长趋势、清缓存、图片视频批量导出 |
| 数据库与文件 | SQLite 只读查看 + 导出一致副本、Hex 分页查看/搜索/改字节、压缩解压（防路径穿越） |
| 重复文件 | 流式全量 SHA-256 比对，只查看不删除 |
| 设备 | 设备信息、电池健康（最大容量/循环次数）、远程更新（SHA-256 校验） |

## 安全

危险写已关闭：SQLite 原库写回、恢复覆盖、采样去重删除。备份清单与实际文件双向校验，校验不过不报成功；恢复只做演练报告，不覆盖原数据。

## 兼容性

- **iOS 17.0+**（需 hotd0g 可用的系统版本）；真机验证 iPhone 17 Pro Max / iOS 27.0.1。
- 无需越狱、无需 App Group，个人证书自签名可用。
- 不是越狱：无 root、不读钥匙串、不绕 TCC、不改 App 本体。

## 截图

<p align="center">
  <img src="docs/screenshots/home.jpg" width="200" alt="首页">
  <img src="docs/screenshots/apps.jpg" width="200" alt="应用列表">
  <img src="docs/screenshots/app-detail.jpg" width="200" alt="应用详情">
  <img src="docs/screenshots/clean.jpg" width="200" alt="清理">
</p>

<p align="center">首页 · 应用列表 · 应用详情 · 清理（iPhone 17 Pro Max / iOS 27.0.1 真机）</p>

## 下载

到 [Releases](https://github.com/iosjs520/JuheAssistant/releases) 下载未签名 IPA，用自己的签名工具（全能签 / AltStore / SideStore 等）自签名安装。App 内「设置 → 检查更新」可拉取新版，IPA 与远程配置均按 SHA-256 校验，校验不过不安装。

## 致谢

- [lostfnm / Simon Münch — hotd0g](https://github.com/lostfnm/hotd0g)（GPL-3.0）
- [huami1314 — Facet](https://github.com/huami1314/Facet)：状态栏档案格式与注销时序对照（GPL-3.0），编码器自实现，UI 自有设计
- NeoSpring 注销原理（neonmodder123 / skadz108 / rooootdev）

## 许可证

GPL-3.0，见 [LICENSE](LICENSE)。
