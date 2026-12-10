# 更新日志 (Changelog)

本文件记录 AllWSL 公开发行版本的变更与安装包校验信息，便于用户核对不同下载渠道的文件一致性。

---

## `v1.0.0`（2026-12-10）· 模式一全协议与智能导入升级

- **代理模式一（手动配置）全面升级**：
  - 新增一键粘贴分享链接识别填入，兼容 `vless://`、`vmess://`、`trojan://`、`ss://`、`socks5://`、`http(s)://`、`IP:端口` 及 Xray JSON。
  - 新增 `TCP / WebSocket / gRPC / HTTPUpgrade / XHTTP / H2` 传输方式与 `Reality / TLS / None` 参数组装，修复残留 `PublicKey` 覆盖安全层及无效流控冲突问题。
  - 新增前置中文防呆校验与 Xray 内核错误中文定位翻译（覆盖端口范围、UUID 格式、32 字节 Reality 公钥、偶数位 ShortId 等）。

| 版本阶段 | 安装包文件名 | 文件大小（字节） | SHA-256 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| 当前最新构建（2026-12-10） | `AllWSL-Setup-1.0.0.exe` | `1,422,868,886` | `4215BCB47BB502A26D0BA864AB95F01228447701F72D1EE5F593B598D0659062` | **最新推荐下载** |
| 初始更名构建（2026-12-02） | `AllWSL-Setup-1.0.0.exe` | `1,422,848,278` | `485F64E0548029F60D7931579DE28CDE40BB9CAB7FF80D05C30D8EFD0C668E04` | 已替换归档 |
| 早期预览包（已归档） | `VirtualSystem-Setup-1.0.0.exe` | `1,422,847,491` | `B9D9672F2572BDF7BFA01B6A5BEB82E1ECED56B324494A319450BA32D5AB452C` | 已停用并重定向至新版 |

---

## `v1.0.0`（2026-12-02）· 正式更名发布

- **产品名称统一**：将早期测试预览名称 `Virtual System` 统一正式命名为 **`AllWSL`**（主程序为 `AllWSL.exe`，安装包为 `AllWSL-Setup-1.0.0.exe`）。
- **官网域名上线**：官方网站与手册统一切换至 `https://www.timbro.cc/allwsl/`（原测试阶段临时 IP 地址已同步迁移至主域名）。
- **重新打包说明**：本次将程序名称、安装目录（`%LOCALAPPDATA%\Programs\AllWSL`）及内部界面标题统一更名为 `AllWSL` 并重新封装安装器，因此文件字节数与 SHA-256 与早期 `VirtualSystem-Setup-1.0.0.exe` 不同。
