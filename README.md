# Bililive-go for Synology DSM 7

把 [bililive-go/bililive-go](https://github.com/bililive-go/bililive-go) 的最新版本封装成群晖 DSM 7 套件（SPK），由 GitHub Actions 定时构建并发布。

支持多平台的直播录制工具。

## 特性

- 不依赖 Docker，直接运行上游原生二进制
- 跟随上游 Release 自动构建，**同时跟踪预发布版本（pre-release）**，通常在上游发版后数小时内产出新包
- 同时提供 x86_64 与 ARM 两种架构
- 构建过程固定时间戳，同版本产物可重现

## 版本号规则

上游版本映射为群晖可比较版本号，采用 **「基础版本 + 同版本打包序号」**：

```text
v0.9.0-rc.4  →  0.9.0-1
v0.9.0-rc.5  →  0.9.0-2
v0.9.0       →  0.9.0-3   （正式版在已有序号上继续递增）
```

- 基础版本取上游 tag 去掉预发布后缀（`0.9.0-rc.4` → `0.9.0`）
- 序号从 1 开始，**同一基础版本每打包一次递增 1**
- 每个 Release 说明里的「上游版本」字段标明对应上游哪个具体版本
- 目的：确保群晖套件中心能识别版本升级，不会因为上游发预发布版或重新打包而漏掉更新

## 安装

### 手动安装

在 [Releases](../../releases) 下载对应架构的安装包，然后到套件中心 →「手动安装」：

| 架构 | 文件 |
| --- | --- |
| x86_64 机型 | `Bililive_<version>_x86_64.spk` |
| ARM 机型 | `Bililive_<version>_armv8.spk` |

若不确定机型对应的架构，可在 DSM「控制面板 → 信息中心」查看，或参考 [群晖机型列表](https://kb.synology.com/DSM/tutorial/What_kind_of_CPU_does_my_NAS_have)。

### 通过套件源安装

把本仓库的 Release 汇总到自建套件源后，即可在套件中心直接搜索安装。仓库本身不提供在线套件源。

## 配置

配置文件位于套件安装目录，修改后重启套件生效。

套件数据目录：`/var/packages/Bililive/var`

## 构建

```bash
python build.py
```

产物输出到 `dist/`。构建流程：

1. 查询上游最新 Release（含 pre-release，排除 draft）
2. 按架构匹配对应资产并下载
3. 按「基础版本 + 打包序号」生成群晖版本号
4. 组装 `package.tgz` 与 `INFO`，打成 SPK
5. 生成 `dist/manifest.json` 与发布说明

仓库结构：

```
build.py               构建脚本
spk_builder.py         SPK 封装实现
app.json               套件元数据与上游资产匹配规则
template/              INFO、conf、scripts、UI 等套件框架文件
.github/workflows/     自动构建与发布
```

最低 DSM 版本：7.2-64570

## 免责声明

本项目是社区维护的封装脚本，与上游项目及群晖科技均无隶属关系。软件本身版权归上游作者所有，使用前请阅读上游项目的许可证。
