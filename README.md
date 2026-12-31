# 发票台账 · Windows 发布与在线更新源

[下载最新版 Windows 便携包](https://github.com/antigeneeal394/invoice-vault-releases/releases/latest/download/invoice-vault-windows-portable.zip) · [发布记录与校验文件](https://github.com/antigeneeal394/invoice-vault-releases/releases)

本仓库仅提供 Windows 便携客户端、SHA-256 校验文件和在线更新清单。发票完全在本地离线识别，台账及图片保存在用户本机 `data` 目录中。

## 直接在原软件内一键更新（v1.8.8 及以上推荐，无需再额外下载软件）

- **已安装 v1.8.8 ～ v1.9.2 版本**：打开原软件，国内网络建议先在「检查软件更新 → 下载线路」选择 **`国内加速镜像 2（gh-proxy.com）`**，点击「一键更新」完成这一次完整升级；**升至 v1.9.3 后，后续常规更新自动仅下载约 0.6 MB 增量补丁，几秒完成！**
- **首次全新安装**：完整解压 [Windows 便携包（v1.9.3）](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.9.3/invoice-vault-windows-portable.zip)，运行「票据出入库台账.exe」。
- **极早期旧版（如 v1.7.0）**：仅首次迁移时可使用 [v1.8.8 一次性升级助手](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.8.8/invoice-vault-update.exe)，升级后所有后续版本均直接在软件内一键更新。

## v1.9.3 更新亮点

- **约 0.6 MB 极速增量补丁更新（体积缩小约 170 倍）**：核心业务逻辑编译为纯 `.pyc` 字节码独立打包（`invoice-vault-patch.zip`），升至 v1.9.3 后后续常规版本仅需下载约 600 KB 即可完成完整闭库备份、校验与秒级原地重启；底层依赖变动时自动无缝回退完整包。
- **中国大陆多节点并行竞速 + 4 线程分片下载**：切换为 4 个实测高可用国内加速节点（`gh-proxy.com` / 香港专线 `hk.gh-proxy.com` / EdgeOne `edgeone.gh-proxy.com` / `ghproxy.net`），默认「智能测速优选」并行探测最快节点，大包自动 4 线程 HTTP Range 并发下载，持续限速（<120 KB/s）或断流自动切节点。
- **更新清单国内 CDN 兜底**：直连 GitHub 超时时自动经由 jsDelivr 国内 CDN 拉取 `latest.json`，告别国内检查更新超时。
- **完整保留 v1.9.2 / v1.9.1 / v1.9.0 全部功能**：全 8 方向/镜像自动纠偏、独立可缩放看图窗口、升级备份管理、Excel/CSV 批量导入与智能合规异常审计。
