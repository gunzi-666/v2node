# v2node
A v2board backend base on moddified xray-core.
一个基于修改版xray内核的V2board节点服务端。

**注意： 本项目需要搭配[修改版V2board](https://github.com/wyx2685/v2board)**

## 软件安装

### 一键安装

```
wget -N https://raw.githubusercontent.com/gunzi-666/v2node/main/script/install.sh && bash install.sh
```

### 一键安装（Gvboard 版，含审计）

```
wget -N https://raw.githubusercontent.com/gunzi-666/v2node/gvboard/script/install.sh && bash install.sh
```

Gvboard 版从 `gvboard` 分支发布，版本号带 `-gvboard` 后缀（如 `v0.4.9-gvboard.1`），以预发布版本发布，不会成为常规版本的“最新版”。安装、`v2node update` 只会安装 Gvboard 版；指定版本时请写完整版本号。

## 节点机模式（Gvboard）

Gvboard 面板在系统配置“节点”中开启“节点机一次性接入”后，在“服务器 → 节点机”添加节点机，复制面板生成的命令在服务器上以 root 执行即可：

```
wget -N https://raw.githubusercontent.com/gunzi-666/v2node/gvboard/script/install.sh && bash install.sh --panel https://panel.example.com --code 面板生成的接入码
```

- 接入码 30 分钟内有效、只能使用一次；接入后本机凭据保存在 `/etc/v2node/machines/`（每个面板一个文件，仅 root 可读），不需要通讯密钥，也不需要编写配置文件。已安装的 v2node 也可以直接执行 `v2node enroll --panel 面板地址 --code 接入码` 后重启。
- **一台服务器可以接入多个面板**：对另一个面板执行它生成的安装命令即可，已接入的面板保留；对同一面板再次执行会替换原凭据。`v2node unenroll` 列出已接入的面板，`v2node unenroll --panel 面板地址` 移除某个面板（重启后生效，面板上的节点机需在面板中删除）。旧版的 `/etc/v2node/machine.json` 仍然读取，下次接入时自动移入目录。
- 运行哪些节点、各节点是否开启审计、日志级别都由面板下发，v2node 按各面板的拉取间隔获取；任一面板变化后全部节点一起重新加载（其它面板的节点会短暂中断）。日志级别取各面板与 `config.json` 中最详细的一个。
- `/etc/v2node/config.json` 存在时其中的节点同时运行（例如再对接一个原版 v2board 面板）；修改后自动重新加载。删除全部凭据并重启即回到只用配置文件的方式。
- 端口冲突：节点按 `config.json` → 各面板（按接入先后）→ 节点顺序启动，端口与传输层（TCP / UDP）都相同时跳过后来的节点；获取节点信息失败、没有用户等启动失败的节点也只跳过该节点。被跳过的节点与原因会上报给节点所属的面板（「节点机」页面显示），不自动重试，任一面板或 `config.json` 变化、重启 v2node 时再试。
- 节点证书（面板未指定路径时）保存在 `/etc/v2node/certs/面板地址/`，各面板互不影响；从旧版升级后证书会按各模式重新获取一次。
- 面板吊销或删除节点机后（连续 3 次被该面板拒绝），v2node 只停止该面板的节点，之后继续定期重试；重新接入请在面板生成新的安装命令。
- 远程更新（`v0.4.9-gvboard.3` 起）：面板「节点机」页面下发版本号后，v2node 从本仓库的 GitHub Release 下载本机架构的安装包，按 `.dgst` 校验 sha256、确认新程序能运行后替换并原地重启；失败时保留原程序并把原因报给面板。只更新程序，不更新 geoip / geosite；支持 Linux 与 FreeBSD。接入多个面板时只接受比当前版本新的版本（防止两个面板来回降级）。

## 审计（Gvboard）

搭配 [Gvboard](https://github.com/gunzi-666/gvboard) 面板时，可以在节点配置中开启审计：

```json
{
    "Nodes": [
        {
            "ApiHost": "https://panel.example.com",
            "NodeID": 1,
            "ApiKey": "节点通信密钥",
            "AuditEnable": true
        }
    ]
}
```

- `AuditEnable` 默认关闭，关闭时与常规版本完全相同，不请求审计接口。
- 开启后随节点信息一起从面板拉取审计规则（`/api/v1/server/UniProxy/audit`），随流量一起上报命中记录。
- 规则动作：记录（放行并上报）、阻断（断开连接并上报）、重置 UUID 与订阅（断开该连接并上报，面板收到上报后重置该订阅的 UUID 与订阅链接，旧 UUID 随下一次用户同步失效）、封禁用户（断开连接，本节点 10 分钟内拒绝该用户的所有连接，面板收到上报后封禁整个账号）。命中多条规则时按 封禁 > 重置 > 阻断 > 记录 处理。
- 节点不做 DNS 解析：域名规则只匹配客户端请求或嗅探到的域名，IP 规则只匹配直接以 IP 访问的连接。
- 面板不支持审计接口（返回 404）时视为没有规则。

## 构建
``` bash
GOEXPERIMENT=jsonv2 go build -v -o build_assets/v2node -trimpath -ldflags "-X 'github.com/wyx2685/v2node/cmd.version=$version' -s -w -buildid="
```

## Stars 增长记录

[![Stargazers over time](https://starchart.cc/wyx2685/v2node.svg?variant=adaptive)](https://starchart.cc/wyx2685/v2node)
