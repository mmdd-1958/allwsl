# AllWSL · Windows 桌面多环境隔离工作台

> **仓库性质声明（请先阅读）**：  
> **AllWSL 是一款闭源发布的 Windows 桌面软件**，核心源码暂不公开。本 GitHub 仓库仅用于**官方发布说明、安装包校验信息、更新日志（[CHANGELOG.md](./CHANGELOG.md)）、安全边界说明（[SECURITY.md](./SECURITY.md)）与 Issues 反馈**。  
> 完整使用手册与专题文章托管于官网：https://www.timbro.cc/allwsl/

---

## 简介

**AllWSL**（Windows 10 / 11 x64）面向需要在一台电脑上同时维护多个互不干扰工作区的使用场景，例如 AI 编程工具（Claude / Cursor 等）多账号隔离、跨境多店铺运营、独立项目开发与沙盒试跑测试。

核心设计目标是将多个账号或项目从“共用同一个浏览器与系统用户目录”拆分为各自独立的**工作档案（Profile）**：
- **独立浏览环境**：每个档案拥有独立配置目录、缓存、Cookie 及地区时区/语言对齐。
- **独立代理隧道绑定**：支持手动节点配置、本地已有端口接入或服务端密钥导入，按档案隔离网络出口与基础防泄漏校验。
- **隔离终端与本地应用沙盒（按需启用）**：支持按档案切换独立的命令行工作环境与桌面应用数据目录，减少跨项目数据串号风险。

---

## 安装包下载与 SHA-256 校验

| 项目 | 说明 |
| :--- | :--- |
| 当前版本 | `v1.0.0`（2026-12-10 更新安装包，记录见 [CHANGELOG.md](./CHANGELOG.md)） |
| 适用系统 | Windows 10 / Windows 11（64 位 `x64`） |
| 安装包文件 | `AllWSL-Setup-1.0.0.exe` |
| 安装包大小 | `1356.95 MB`（`1,422,868,886` 字节） |
| 官方官网直连 | https://www.timbro.cc/downloads/AllWSL-Setup-1.0.0.exe |
| GitHub Releases | https://github.com/mmdd-1958/allwsl/releases/latest |
| SHA-256 校验值 | `4215BCB47BB502A26D0BA864AB95F01228447701F72D1EE5F593B598D0659062` |

### 下载后建议先校验哈希

在 Windows 命令提示符或 PowerShell 中执行以下任一命令，核对输出是否与上方官方 SHA-256 完全一致：

```powershell
# PowerShell
Get-FileHash .\AllWSL-Setup-1.0.0.exe -Algorithm SHA256
```

```bat
:: CMD
certutil -hashfile AllWSL-Setup-1.0.0.exe SHA256
```

---

## 为什么安装包有 `1.35 GB`？（体积组成说明）

为了避免用户安装后还要额外下载第三方浏览内核和运行环境，安装包内直接打包了完整离线运行依赖（经 `LZMA2` 压缩前约 `2.80 GB`，压缩后为 `1356.95 MB`）：

| 内置组件 | 未压缩体积（实测） | 用途 |
| :--- | :--- | :--- |
| 独立离线浏览器环境 | 约 `2479 MB` | 为各个隔离档案提供独立浏览器内核与隔离缓存目录 |
| 桌面端运行时（Electron） | 约 `357.25 MB` | 桌面主程序运行框架（`AllWSL.exe`） |
| 本地网络核心组件 | 约 `31.6 MB` | 按档案绑定的独立代理转发与出口检查核心 |
| 界面与图标资源 | `< 1 MB` | 安装包图标与本地基础配置 |

---

## 安装权限与安全使用建议

- **安装无需管理员权限**：安装器配置为 `PrivilegesRequired=lowest`，默认安装在当前用户目录 `%LOCALAPPDATA%\Programs\AllWSL`，不写入系统核心目录，可在 Windows「应用和功能」中一键卸载。
- **可选系统组件说明**：仅当用户主动点击桌面上的「安装虚拟机」初始化独立 Linux 终端子环境时，才会调用系统自带 WSL 功能并在用户选择的目录创建专用发行版；仅使用浏览隔离与本地应用多开功能无需开启 WSL。
- **首次试用建议**：由于本软件为闭源二进制发行（见 [SECURITY.md](./SECURITY.md)），如果您对闭源软件比较谨慎，**非常建议先在 Windows Sandbox（Windows 沙盒）或测试机中校验哈希并试跑观察**，确认符合需求后再迁移正式环境。

---

## 相关文档与反馈渠道

- **工具导航主站**：https://www.timbro.cc/
- **产品官网 & 功能介绍**：https://www.timbro.cc/allwsl/
- **完整使用手册（`/allwsl/文档`）**：https://www.timbro.cc/allwsl/文档/
- **版本更新与历史更名说明**：[CHANGELOG.md](./CHANGELOG.md)
- **安全校验与隐私边界说明**：[SECURITY.md](./SECURITY.md)
- **软件分发与使用条款**：[LICENSE.md](./LICENSE.md)
- **问题反馈（优先）**：欢迎直接在本仓库提交 [GitHub Issues](https://github.com/mmdd-1958/allwsl/issues)
- **社群与教程渠道**：
  - 官方 QQ 交流群 & 抖音 `@彻城清`（实操教程与线路/使用答疑）

| 🐧 官方 QQ 交流群 | 🎵 抖音 `@彻城清` |
| :---: | :---: |
| <img src="https://www.timbro.cc/allwsl/assets/qq-group-qr.png" width="190" alt="AllWSL QQ 交流群二维码" /> | <img src="https://www.timbro.cc/allwsl/assets/douyin-qr.jpg" width="190" alt="抖音 @彻城清 二维码" /> |
