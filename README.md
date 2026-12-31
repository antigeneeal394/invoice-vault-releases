# 发票台账 · Windows 发布与在线更新源

[下载最新版 Windows 便携包](https://github.com/antigeneeal394/invoice-vault-releases/releases/latest/download/invoice-vault-windows-portable.zip) · [发布记录与校验文件](https://github.com/antigeneeal394/invoice-vault-releases/releases)

本仓库仅提供 Windows 便携客户端、SHA-256 校验文件和在线更新清单。发票完全在本地离线识别，台账及图片保存在用户本机 `data` 目录中。

## 直接在原软件内一键更新（v1.8.8 及以上推荐，无需再额外下载软件）

- **已安装 v1.8.8 及以上版本**：打开原软件，直接点击左下角「检查软件更新」→「一键更新」，程序会自动暂停空闲热文件夹监听、下载安装包、核验官方 SHA-256、完整备份原台账、原地替换程序并重启，继续沿用原台账和桌面快捷方式。
- **首次全新安装**：完整解压 [Windows 便携包（v1.9.0）](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.9.0/invoice-vault-windows-portable.zip)，运行「票据出入库台账.exe」。
- **极早期旧版（如 v1.7.0）**：仅首次迁移时可使用 [v1.8.8 一次性升级助手](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.8.8/invoice-vault-update.exe)，升级后所有后续版本均直接在软件内一键更新。

## v1.9.0 更新亮点

- **原软件内一键更新增强**：新增下载中断自动断点续传（HTTP Range），GitHub 直连受阻时自动回退国内加速线路（同时严格通过官方 SHA-256 校验）；在「本地数据与设置」新增 **软件升级自动备份管理**，可查看各次升级备份体积并安全清理旧备份释放磁盘空间。
- **Excel / CSV 历史台账批量导入**：支持直接导入国家税务总局电子税务局（数字账户）导出表及本软件导出的 `.xlsx` / `.csv`，自动匹配中文表头、导入前预览查重（已存在自动跳过绝不覆盖）、支持批量设为「已归档」建立历史防重复查重底库，并提供标准 Excel 模板下载。
- **智能合规与异常审计**：在「统计报表」新增自动排查 **同日同销方同金额多票**（疑似重复开票/一单多报）与 **同销方连号发票**（疑似拆分报销），一键直达台账核查；合规体检新增 **18 位国标税号 Mod-31 校验**、**未来开票日期预警** 与 **红字冲红发票标识**。
- **台账日常效率升级**：新增「批量取消归档」、「导出勾选 Excel」、批量栏与底栏税额合计统计，以及发票详情抽屉「复制摘要」。
