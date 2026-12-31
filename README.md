# Moterra 飞驰之地　启动器

![首页](images/home.jpg)

《飞驰之地》是一款拉力赛车游戏，目前处于公开测试阶段，当前版本 Alpha 2.0“此去沐尘”，全部内容免费。

- 赛道：沐尘100（约 100 公里）、肯尼亚裂谷赛段（34.65 公里）
- 赛车：奥迪 A3 Rally、Torvik Caracal Rally1

![沐尘100](images/stage.jpg)

## 爱发电

Moterra《飞驰之地》已入驻爱发电，创作者 **ChefZC**，正在创作 Moterra 拟真赛车游戏：

**<https://afdian.com/a/chefzc0815>**

喜欢这个项目，可以在爱发电支持后续开发。会员方案和权益可以在启动器的“会员”页查看，付款暂未开放。

## 下载

**[下载 MoterraSetup.exe](https://github.com/ChefDavid0815/moterra-launcher/releases/latest/download/MoterraSetup.exe)**（6.4 MB）

运行安装程序，打开启动器，点“安装”。启动器会下载、校验并安装游戏（约 40 GB），不需要 GitHub 账号。

启动 Alpha 2.0 需要登录 Moterra 账号，在启动器里用邮箱验证码即可注册。首次启动需要连接网络，之后 7 天内可以离线游玩，每个账号可以登记两台电脑。

已经安装旧版启动器的玩家，请先在“设置”中更新启动器，再更新游戏。

游戏需要 Microsoft Visual C++ 2015–2022 运行库（x64），大多数电脑已经安装。启动时提示缺少运行库，请安装[微软官方版本](https://aka.ms/vs/17/release/vc_redist.x64.exe)。

安装程序还没有代码签名证书，Windows 可能提示“已保护你的电脑”。请先核对[发布页](https://github.com/ChefDavid0815/moterra-launcher/releases/latest)上的 SHA-256，再点“更多信息”和“仍要运行”。

## 系统配置

| | 最低（按测试数据推算） | 推荐 |
| --- | --- | --- |
| 系统 | Windows 11 | Windows 11 |
| 显卡 | GeForce RTX 4080、5080 或 5070 Ti，16 GB 显存 | GeForce RTX 4090、5090 或 5090 笔记本，24 GB 显存 |
| 内存 | 32 GB | 64 GB |
| 硬盘 | 固态硬盘，45 GB 可用空间 | 固态硬盘，45 GB 可用空间 |

推荐一栏实际测试过的机型是 RTX 5090 笔记本，其余型号按同级性能列出。8 GB 与 12 GB 显存的显卡可能无法流畅运行，AMD 与 Intel 显卡尚未测试。

## 启动器功能

![商店](images/store.jpg)

- 商店分赛车和赛道两类，介绍页可以拖动查看挡位、转速、赛段路线和海拔；愿望单与购物车（付款尚未开放）
- 六档会员方案，专属壁纸与海报、开发日志、投票和交流频道（付款尚未开放）

![会员](images/member.jpg)

- 邮箱验证码登录，设置昵称、车号、头像和简介；登录后进入游戏自动识别账号

![下载页](images/download.jpg)

- 多线程下载，随时暂停；断网、关机后从中断处继续
- 逐块校验 SHA-256，清单带数字签名；文件损坏时只重新下载损坏的部分
- 增量更新，更新前自动备份存档，可以回到旧版本
- 选择安装位置，移动已安装的游戏，导入已有的游戏文件夹
- 在启动器里调整五档画质、光照方式、DLSS 与帧生成
- 存档备份与恢复，个人最佳成绩，游戏时长，F8 截图
- 限速、定时下载、深色模式、开机启动、托盘运行、自动更新

## 反馈

请在 [Issues](https://github.com/ChefDavid0815/moterra-launcher/issues) 里描述问题，附上显卡型号、系统版本和运行日志（启动器“设置”页底部可以打开）。

## 致谢

地图数据 © OpenStreetMap contributors，ODbL 1.0。地形数据来自 NASA SRTM 与哥白尼 GLO-30（© DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018 provided under COPERNICUS by the European Union and ESA; all rights reserved）。
启动器字体：Geist、思源黑体、Barlow Condensed，SIL Open Font License 1.1。
游戏使用 Unreal® Engine，© Epic Games, Inc.；NVIDIA DLSS、Streamline、Reflex，© NVIDIA Corporation。
完整的素材来源见游戏目录里的致谢文件。
