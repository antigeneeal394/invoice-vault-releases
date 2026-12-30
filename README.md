# 发票台账 · Windows 发布与在线更新源

[下载最新版 Windows 便携包](https://github.com/antigeneeal394/invoice-vault-releases/releases/latest/download/invoice-vault-windows-portable.zip) · [发布记录与校验文件](https://github.com/antigeneeal394/invoice-vault-releases/releases)

本仓库提供 Windows 客户端、SHA-256 校验文件和在线更新清单。发票在本地识别，台账及图片保存在数据目录中。

## v1.8.7 更新内容

- 增加资金往来结算票据识别，保留票号前导零，分别显示交款人、收款单位、收费项目、数量、标准和金额。核对明细计算结果与大小写合计。盖章处读数有分歧、漏项或金额不符时，暂停自动入库，等待单张确认。
- Windows 客户端内置「一键更新」。从本版起，在软件内点击一次即可下载、校验、备份、安装并重启。无需另下升级助手，也无需手动复制数据。
- 升级时先关闭旧客户端，在数据目录旁创建「发票台账备份-…」并校验台账、图片和设置。备份不含更新缓存和以往的数据库快照。新版核对原数据路径、历史记录及图片后才确认成功。
- 更新前请保存工作，处理完待核对的照片并暂停热文件夹监听。空间不足、备份未通过时保留原程序。更新窗口可查看备份位置和上次更新结果。

## 旧版首次升级

v1.8.5 可在软件内下载更新并点「立即重启完成更新」。旧版尚未内置完整备份功能。如仍使用 v1.7.0、软件内更新失败，或希望这次也自动完整备份，可下载 [v1.8.7 一次性升级程序](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.8.7/invoice-vault-update.exe)。保持旧版打开，核对程序路径，点击「立即升级」，再按提示正常退出旧版。升级程序内含新版，会自动备份、校验并重新打开原台账，无需另外下载 ZIP。自定义数据目录不适用此独立升级程序。

首次使用请完整解压 [Windows 便携包](https://github.com/antigeneeal394/invoice-vault-releases/releases/download/v1.8.7/invoice-vault-windows-portable.zip)，运行「票据出入库台账.exe」。保留此文件名以兼容旧版快捷方式。
