# NFC 卡片控制 · NFC Card Control

根据读卡器请求和本机学习记录，在小米钱包已有卡片中选择合适的卡。支持手动选卡、独立刷卡页、悬浮面板和自定义卡面。关闭简洁刷卡后，可保留小米原生刷卡页并使用智能选卡。

**安装前请核对小米智能卡 26.10.09.4.f（4230）与 LSPosed API 102。** Android 13 是安装下限。请只使用已获授权、能在小米钱包正常使用的卡片。普通门卡支持有限的多卡尝试。交通卡在符合条件时参与评分。银行卡及需要验证的卡片由钱包原生流程处理。

> 首次迁移请核对包名 `io.github.tinelese.nfccardcontrol`。早期版本可能也显示 1.0.0（148）。先停用旧模块并重启，单独安装新包并重新授权。设置、卡面及学习记录不会自动迁移。

1. 在 LSPosed 启用模块，确认已选中小米智能卡、系统框架和 NFC 服务，按提示重启。
2. 在「设置 → 诊断与维护」核对连接，在小米智能卡中开启智能选卡。
3. 先用普通门卡核对手动选卡。自动切卡与门禁放行需分别确认。

[中文说明与截图](https://github.com/tinelese/NFC-Card-Control/blob/main/README.zh-CN.md) · [安装与升级](https://github.com/tinelese/NFC-Card-Control/blob/main/docs/INSTALLATION.md) · [适配范围](https://github.com/tinelese/NFC-Card-Control/blob/main/docs/COMPATIBILITY.md) · [隐私](https://github.com/tinelese/NFC-Card-Control/blob/main/PRIVACY.md) · [反馈](https://github.com/tinelese/NFC-Card-Control/issues)

## English

Select existing Xiaomi Wallet cards using reader requests and on-device learning. Requires Xiaomi Smart Card 26.10.09.4.f (4230) and LSPosed API 102. Android 13 is the minimum for installation. The UI is in Chinese. Disable any earlier package before installing separately. See the [English guide](https://github.com/tinelese/NFC-Card-Control) before enabling the module.

Maintained by [tinelese](https://github.com/tinelese). [Apache License 2.0 with Commons Clause](https://github.com/tinelese/NFC-Card-Control/blob/main/LICENSE) · [Third-party notices](https://github.com/tinelese/NFC-Card-Control/blob/main/THIRD_PARTY_NOTICES.md)
