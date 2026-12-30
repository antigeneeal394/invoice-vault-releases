# 发票台账 · Windows 发布与在线更新源

[下载最新版 Windows 便携包](https://github.com/antigeneeal394/invoice-vault-releases/releases/latest/download/invoice-vault-windows-portable.zip) · [发布记录与校验文件](https://github.com/antigeneeal394/invoice-vault-releases/releases)

本仓库提供 Windows 客户端、SHA-256 校验文件和在线更新清单。发票在本地识别，台账及图片保存在数据目录中。

## v1.8.8 升级修复

- 旧版保留“开启热文件夹自动监听”设置时，退出台账和共享服务后即可原地升级。助手会连同原监听路径、待处理文件、历史台账和图片一起备份，原配置保留。迁移到不同目录时仍需先关闭监听，以免两个程序同时处理同一批文件。
- 修复中文 Windows 备份失败时的提示乱码。备份和校验未通过时保留原程序。图片缺失会指出具体文件，磁盘不足会提示所需空间。
- 从 v1.8.8 开始，软件内「一键更新」会暂停空闲的热文件夹监听。取消下载或失败后自动恢复，成功重启后按原设置监听。识别、保存或入库核对未完成时，需先处理当前票据再更新。

## 升级方法

旧版出现“备份校验未通过”并伴有乱码，或使用 v1.7.0 时，请关闭旧升级助手，下载 [v1.8.8 原地升级程序](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.8.8/invoice-vault-update.exe)。保持原台账打开，确认升级窗口显示 v1.8.8 和原程序路径，点「立即升级」。先处理完待核对的票据，再正常退出所有台账窗口和共享服务。助手会自动备份、校验、替换并重启，不需要手动复制 data 或另下 ZIP。独立升级程序不适用于自定义数据目录。

已使用 v1.8.7 的用户可以在软件里更新。该版本仍需先暂停热文件夹监听，升级后可按原需要重新开启。请保留备份，核对发票数量、金额、原图和监听目录后再继续使用。

首次安装请完整解压 [Windows 便携包](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.8.8/invoice-vault-windows-portable.zip)，运行「票据出入库台账.exe」。
