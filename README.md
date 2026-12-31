# 发票台账 · Windows 发布与在线更新源

[下载最新版 Windows 便携包](https://github.com/antigeneeal394/invoice-vault-releases/releases/latest/download/invoice-vault-windows-portable.zip) · [发布记录与校验文件](https://github.com/antigeneeal394/invoice-vault-releases/releases)

本仓库仅提供 Windows 便携客户端、SHA-256 校验文件和在线更新清单。发票完全在本地离线识别，台账及图片保存在用户本机 `data` 目录中。

## 直接在原软件内一键更新（v1.8.8 及以上推荐，无需再额外下载软件）

- **已安装 v1.8.8 / v1.9.0 / v1.9.1 版本**：打开原软件，直接点击左下角「检查软件更新」→「一键更新」，程序会自动暂停空闲热文件夹监听、下载安装包、核验官方 SHA-256、完整备份原台账、原地替换程序并重启，继续沿用原台账和桌面快捷方式。
- **首次全新安装**：完整解压 [Windows 便携包（v1.9.2）](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.9.2/invoice-vault-windows-portable.zip)，运行「票据出入库台账.exe」。
- **极早期旧版（如 v1.7.0）**：仅首次迁移时可使用 [v1.8.8 一次性升级助手](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.8.8/invoice-vault-update.exe)，升级后所有后续版本均直接在软件内一键更新。

## v1.9.2 更新亮点

- **后端全 8 方向与镜像自动纠偏**：全面覆盖 `90° / 180° / 270°` 旋转、左右镜像、上下翻转及旋转+镜像组合（无论是否带二维码），自动识别并翻正保存为正图，彻底解决扫描仪/高拍仪图片倒置或左右反字问题。
- **高拍仪镜头新增「左右镜像」「上下翻转」开关**：在「摄像头 / 高拍仪拍照」与 `0°/90°/180°/270°` 联动生效并自动记忆，实时画面、绿框四边追踪与拍照导出像素完全一致；扫描裁剪微调同步新增「左右镜像」。
- **已入库发票原图一键翻正**：在「发票详情」原图下方新增「左转 90°」「右转 90°」「倒置 180°」「左右镜像」，历史已扫反的票样点击即可原地修正保存。
- **完整保留 v1.9.1 / v1.9.0 全部功能**：全场景独立窗口放大缩小看图、原软件内一键原地升级、Excel/CSV 批量导入与智能合规异常审计。
