# 安全与验证说明 (Security Policy)

## 1. 发行方式与透明声明

- **AllWSL 为闭源发布的 Windows 桌面应用程序**，本 GitHub 仓库不托管应用程序源代码，仅提供公开说明、版本号与校验信息。
- 因为用户无法在本仓库直接审计二进制代码，我们理解安全敏感用户对闭源软件的谨慎态度，强烈建议您在安装使用前完成下述核验步骤。

---

## 2. 安装包完整性校验

请勿从第三方网盘或未列明的镜像下载安装程序。官方仅认可以下两个下载渠道：
- 官方主站直连：`https://www.timbro.cc/downloads/AllWSL-Setup-1.0.0.exe`
- GitHub Releases：`https://github.com/mmdd-1958/allwsl/releases/latest`

下载完成后，请核对文件 SHA-256 是否严格匹配当前官方公布值（`v1.0.0`）：

```text
485F64E0548029F60D7931579DE28CDE40BB9CAB7FF80D05C30D8EFD0C668E04
```

PowerShell 核验命令：

```powershell
(Get-FileHash .\AllWSL-Setup-1.0.0.exe -Algorithm SHA256).Hash
```

若哈希不一致，请勿运行并立即删除文件。

---

## 3. 权限范围与本地存储位置

- **安装权限**：采用普通用户级安装（Inno Setup `PrivilegesRequired=lowest`），**安装过程不申请 UAC 管理员提权**。
- **程序目录**：默认安装至 `%LOCALAPPDATA%\Programs\AllWSL`。
- **档案与沙盒数据**：各工作档案数据相互隔离存放，卸载或删除对应档案目录即可清理。
- **可选 WSL 能力**：仅在用户主动触发安装专用开发终端时，才使用 Windows 原生 `wsl.exe` 管理专用子系统 `VirtualSystem-Ubuntu`（不会修改用户电脑上原有的其他 WSL 发行版）。

---

## 4. 试跑评估建议

首次尝试本工具的用户，推荐采取以下最小风险测试步骤：
1. 在 **Windows Sandbox（Windows 沙盒）** 或非主力测试环境中启动安装。
2. 校验 `AllWSL-Setup-1.0.0.exe` 的 SHA-256 与体积（`1,422,848,278` 字节）。
3. 先使用非核心测试账号验证网络出口与隔离功能，确认满足您的预期后再投入日常使用。

---

## 5. 安全漏洞与问题上报

如果您在使用过程中发现任何安装校验异常、安全隐患或功能故障：
- 请通过 [GitHub Issues](https://github.com/mmdd-1958/allwsl/issues) 公开提交复现步骤（请勿在公开 Issue 中附带个人代理节点或账号凭据）；
- 涉及敏感漏洞需私下沟通时，可通过官网公布的官方联系渠道直接反馈给维护团队。
