# 发票台账 · Windows 发布与在线更新源

[下载最新版 Windows 便携包](https://github.com/antigeneeal394/invoice-vault-releases/releases/latest/download/invoice-vault-windows-portable.zip) · [发布记录与校验文件](https://github.com/antigeneeal394/invoice-vault-releases/releases)

本仓库仅提供 Windows 便携客户端、SHA-256 校验文件和在线更新清单。发票完全在本地离线识别，台账及图片保存在用户本机 `data` 目录中。

## 直接在原软件内一键更新（v1.8.8 及以上推荐，无需再额外下载软件）

- **已安装 v1.8.8 / v1.9.0 及以上版本**：打开原软件，直接点击左下角「检查软件更新」→「一键更新」，程序会自动暂停空闲热文件夹监听、下载安装包、核验官方 SHA-256、完整备份原台账、原地替换程序并重启，继续沿用原台账和桌面快捷方式。
- **首次全新安装**：完整解压 [Windows 便携包（v1.9.1）](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.9.1/invoice-vault-windows-portable.zip)，运行「票据出入库台账.exe」。
- **极早期旧版（如 v1.7.0）**：仅首次迁移时可使用 [v1.8.8 一次性升级助手](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.8.8/invoice-vault-update.exe)，升级后所有后续版本均直接在软件内一键更新。

## v1.9.1 更新亮点

- **全场景独立窗口看图（支持自由放大缩小）**：在智能入库工作台预览、台账缩略图、发票详情抽屉、重复预警双图对比、扫描裁剪预览与 A4 拼版打印预览中，点击任意票样图片均会打开独立看图窗口（Windows 桌面版为原生独立子窗口，支持移动、缩放大小及同时打开多张发票并排比对；重复点击同一张票样自动激活已有窗口）。
- **专业核票看图操作**：支持鼠标滚轮以光标为中心无级缩放（10%–800%）、工具栏 `＋/－` 缩放、左键拖拽平移、双击一键切换适应窗口/放大查看、1:1 原始尺寸、适应窗口、左右 90° 旋转、原图打印及 `Esc` 快速关闭。
- **完整保留 v1.9.0 全部增强**：原软件内一键原地升级（断点续传 + 国内加速线路回退 + 升级历史备份管理）、Excel/CSV（含电子税务局导出表）批量导入、智能合规异常审计与批量取消归档。
