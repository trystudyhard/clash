# clash

Clash / mihomo 的配置骨架，外加 Windows 客户端 **Clash Verge Rev** 的安装包（放在 Releases 里）。

> 仓库本身不含任何节点或订阅信息，`proxies` 为空，开箱只走直连。

## 目录结构

```
config/
  config.yaml          最小可运行配置模板（端口 7890，规则模式）
  rules/
    direct.list        直连规则
    proxy.list         走代理规则
    reject.list        拦截规则
dist/                  本地下载的安装包（已 gitignore，不入库）
```

## 使用方式

1. 在 [Releases](../../releases) 下载 `Clash.Verge_2.5.10_x64-setup.exe` 并安装。
2. 复制 `config/config.yaml` 到 Clash Verge 的配置目录，或直接导入订阅。
3. 把你自己机场的节点填进 `proxies:`，并在 `proxy-groups` 里引用。
4. 默认混合端口 `7890`（HTTP + SOCKS 复用），控制端口 `127.0.0.1:9090`。

## 安装包校验

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| `Clash.Verge_2.5.10_x64-setup.exe` | 60,045,702 B | `929da9303b643b80ce309ab29f618e37a5562f515d1fa55ebf5b86c822504450` |

校验命令（Windows）：

```powershell
Get-FileHash .\Clash.Verge_2.5.10_x64-setup.exe -Algorithm SHA256
```

## 说明

- Clash Verge Rev 采用 GPL-3.0 许可，安装包原样转载自其[官方发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases/tag/v2.5.10)。
- `config/rules/*.list` 是精简示例，不是完整规则集，按需自行扩充。
