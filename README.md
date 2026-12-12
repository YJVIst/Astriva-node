# Astriva Node

Astriva 社区版节点发行仓库。支持 amd64 和 arm64 的 systemd Linux，每个架构的压缩包包含 Rust 被控、sing-box、Xray、配套源码和许可。

节点 v0.13.18 支持 sing-box 与 Xray 分别上报状态、重试和重启。请先将主控升级到 v0.24.15，再分批升级节点。节点管理显示服务器在线状态，在服务器管理中查看各内核状态。

在主控后台「服务器管理」添加服务器，将生成的短期接入命令在节点服务器的 root 终端执行。使用可信的 HTTPS 面板地址。节点注册成功后，回到后台建立节点并绑定套餐。单台或批量升级均通过「服务器管理」发起。

| 命令 | 用途 |
| --- | --- |
| `astriva status` | 查看被控与代理内核状态 |
| `astriva log` | 查看运行日志 |
| `astriva core stop` | 暂停本机代理服务 |
| `astriva core start` | 恢复代理服务 |
| `astriva core uninstall --confirm` | 卸载本机代理内核 |
| `astriva uninstall --confirm` | 退役并卸载整个被控 |

[主控安装](https://github.com/YJVIst/Astriva) · [源码与构建](https://github.com/YJVIst/unit) · [发行包](https://github.com/YJVIst/Astriva-node/releases)

由 Astriva 项目团队与 OpenAI Codex（AI 开发助手）协作开发。
