# 校内其他软件网站相关

涉及校内除教务系统外其他软件/网站的项目。

> 共 92 个仓库 · 信息最后更新：2026-11-24

## 校园网/网络服务

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [JIANG54864/fix-bilibili-cdn](https://github.com/JIANG54864/fix-bilibili-cdn) | 2026-11-23 10:41 | 2026-11-23 10:41 | PowerShell | — | PowerShell脚本 | Diagnose and fix Bilibili CDN stalls caused by bad DNS answers on campus networks (Windows hosts pinning) |
| [iskoldt-X/SRUN-authenticator](https://github.com/iskoldt-X/SRUN-authenticator) | 2022-06-04 14:13 | 2026-11-17 06:45 | Python | Python | 命令行脚本/工具 | 校园网深澜认证Python 脚本，支持Docker 旨在方便同学们的日常使用。默认国科大UCAS，其他学校也可以使用。 |
| [AofPS01/ucas-net-keeper](https://github.com/AofPS01/ucas-net-keeper) | 2026-06-20 05:01 | 2026-11-15 15:09 | Python | Python, Shell | 命令行脚本/工具 | 国科大校园网深澜门户（portal.ucas.ac.cn）保活工具：定时查询在线状态、掉线即自动重新认证，含流量阈值与每日凌晨重登策略，配 systemd 用户级 timer 每10分钟运行。 |
| [mochenli25/ucas-srun-portal](https://github.com/mochenli25/ucas-srun-portal) | 2026-09-28 12:15 | 2026-10-10 12:08 | Python | — | 命令行脚本/工具 | 国科大深澜校园网认证命令行脚本（Python）：对 portal.ucas.ac.cn 自动检测在线状态与内网 IP，完成 challenge/XXTEA 加密登录与登出，失败自动换备用域名重试，账号密码以 Fernet 加密存储。 |
| [KINGFIOX/portal-ucas-ac-cn](https://github.com/KINGFIOX/portal-ucas-ac-cn) | 2026-09-15 15:35 | 2026-09-30 12:42 | Python | — | 命令行脚本/工具 | Headless CLI for the UCAS Srun portal (portal.ucas.ac.cn): stdlib-only XXTEA auth, signs in other devices by IP/ac_id |
| [GrassedgeT/ucas-ipgw](https://github.com/GrassedgeT/ucas-ipgw) | 2026-09-06 14:39 | 2026-09-06 14:39 | Rust | — | 跨平台桌面应用（Tauri+Svelte） + 移动端App（Tauri/Android） | 国科大校园网深澜认证客户端（Tauri 2+Rust，含Android端）：1:1移植portal.ucas.ac.cn登录页Portal.js的XXTEA加密流程，支持一键登录、在线状态查询、凭据本机保存与桌面小部件免开应用登录 |
| [ChiamZhang/SRun-Network-Auto-Login](https://github.com/ChiamZhang/SRun-Network-Auto-Login) | 2026-03-30 11:42 | 2026-09-03 13:25 | Shell | Shell | 命令行脚本/工具+Windows桌面应用（Tkinter） | SRun-Network-Auto-Login 是一套面向深澜SRun 网关的命令行小工具，用来在终端里完成深澜（SRun）门户认证，适合不想每次手动打开浏览器、或需要开机/定时自动保活的场景。项目不依赖图形界面。目前已经支持北航 北理工 国科大 |
| [Auroraee/ucas-auto-login](https://github.com/Auroraee/ucas-auto-login) | 2026-05-10 20:32 | 2026-06-16 11:54 | Python | Python | 命令行脚本/工具 | 国科大校园网自动登录 & 智能监控工具 (UCAS Srun portal auto-login) |
| [eyeholeman2333/UCAS_Login](https://github.com/eyeholeman2333/UCAS_Login) | 2026-06-03 18:45 | 2026-06-03 18:47 | Python | — | 命令行脚本/工具 | 用于链接UCAS校园网认证的脚本，解释都在代码里了 |
| [chensuhandsome/UCAS-Portal-Auto-Signin](https://github.com/chensuhandsome/UCAS-Portal-Auto-Signin) | 2026-04-30 04:03 | 2026-04-30 04:04 | PowerShell | PowerShell | PowerShell脚本 | This is a PowerShell script set for UCAS/SRun campus portal auto login. |
| [winston0603/auto_login_for_UCAS](https://github.com/winston0603/auto_login_for_UCAS) | 2026-03-11 01:37 | 2026-03-11 01:41 | Python | Python | 命令行脚本/工具 | 国科大深澜认证自动登录 适用于命令行，没有图形界面、网络驱动齐全的嵌入式设备 或其他想要自动登录的Linux设备 需事先安装python环境、加密和请求包 以openwrt 24.10及之前 为例： opkg install python3-light python3-urllib python3-codecs python3-openssl 之后将本脚本下载到本地，赋予执行权限： chmod +x ./auto login.py 默认 |
| [nemowang2003/ucas-portal-legacy](https://github.com/nemowang2003/ucas-portal-legacy) | 2025-11-24 23:06 | 2026-01-04 08:51 | Python | Python, Shell | 命令行脚本/工具 | 中国科学院大学 (UCAS) 校园网 Portal 认证命令行工具。 |
| [zhu-chen/UCAS_AutoLogin](https://github.com/zhu-chen/UCAS_AutoLogin) | 2025-09-09 22:27 | 2025-09-09 22:53 | Python | Python | Selenium自动化 | 一个基于 Python 和 Selenium 的校园网自动登录工具，专为中国科学院大学（UCAS）校园网认证系统设计。支持开机自启动，让您告别每次开机手动登录校园网的烦恼。；本项目旨在解决校园网用户每次开机都需要手动打开浏览器登录校园网的重复性问题。通过模拟真实的浏览器操作，脚本能够： |
| [bbluray/UCAS-srun-login-script](https://github.com/bbluray/UCAS-srun-login-script) | 2021-07-30 14:03 | 2025-08-18 20:52 | Python | Python, Shell | 命令行脚本/工具 | 采用python编写的中国科学院大学深澜校园网登录脚本，实现命令行登录或者断线重连等，增加跨设备远程登录，登出 |
| [enxi06/ucas_srun_go](https://github.com/enxi06/ucas_srun_go) | 2025-04-15 19:48 | 2025-05-13 13:14 | Go | Go, Shell | 其他（Go托盘常驻认证工具） | 国科大校园网深澜认证 Go 工具（Windows 托盘常驻）：定时检测并自动向 portal.ucas.ac.cn 发起认证登录，掉线自动重连，带系统通知、托盘图标与日志，支持开机自启。 |
| [LIU-Xnd/ucas-netlogin](https://github.com/LIU-Xnd/ucas-netlogin) | 2025-03-18 21:33 | 2025-05-02 23:04 | Python | Python | Selenium自动化 | Automatically login network portal for UCAS network. |
| [Yam0214/UCAS-Campus-Network-Auto-Login](https://github.com/Yam0214/UCAS-Campus-Network-Auto-Login) | 2024-05-12 17:35 | 2024-06-27 13:07 | Python | Python, Shell, Go, Batchfile | Selenium自动化 | 中国科学院大学（国科大）校园网自动登录脚本 |
| [Mikumikunisiteageru/CASMailScribe](https://github.com/Mikumikunisiteageru/CASMailScribe) | 2023-12-16 23:41 | 2024-02-02 17:44 | — | — | 命令行脚本/工具 | 可备份中科院系统邮箱中信件到本地。；Windows 系统中安装 Python 3 及 wheel 包（ pip install wheel ）之后运行 install.bat 即可。 |
| [Ding998/Srun_AutoLogin_Selenium](https://github.com/Ding998/Srun_AutoLogin_Selenium) | 2023-04-09 18:11 | 2023-06-28 17:38 | Python | Python | Selenium自动化 | 深澜软件校园网自动登录（国科大中关村宿舍区测试） |
| [kurikomoe/ucas_portal_login](https://github.com/kurikomoe/ucas_portal_login) | 2022-12-03 02:01 | 2022-12-03 02:31 | JavaScript | JavaScript, JavaScript/TypeScript, Go, Java | 命令行脚本/工具 | 国科大青年公寓网络登录 (login script for ucas portal) |
| [myzhibei/UCAS_Auto_Login_Campus_Network](https://github.com/myzhibei/UCAS_Auto_Login_Campus_Network) | 2022-11-09 21:01 | 2022-11-09 21:06 | — | — | Selenium自动化 | Script to automatically log into the UCAS campus network with a task schedule that starts whenever the system account is unlocked |
| [hellolwt/ucas-srun](https://github.com/hellolwt/ucas-srun) | 2022-10-01 20:49 | 2022-09-24 16:38 | Python | Python, Shell | 命令行脚本/工具 | 国科大校园网深澜认证脚本包：改自 BIT-srun-login-script 并修正 IP 识别正则以适配国科大，含登录/下线示例与掉线自动重连的在线监测脚本，适合服务器后台保活。 |
| [IanSmith123/ucas-wifi](https://github.com/IanSmith123/ucas-wifi) | 2019-09-09 18:51 | 2022-08-26 13:28 | Python | Python, Shell | 命令行脚本/工具 | 国科大校园网 WiFi 命令行登录工具（Python）：自动检测联网状态并登录 eportal 认证网关（210.77.16.21），支持注销、查剩余流量与本地保存账号 |
| [Torches97/UCAS-Network-Login-for-SRUN](https://github.com/Torches97/UCAS-Network-Login-for-SRUN) | 2021-08-20 18:01 | 2021-09-09 16:02 | Python | Python, Go, C# | 命令行脚本/工具 | UCAS-Network-Login-for-SRUN 国科大校园网自动登录脚本，远程服务器无界面脚本登录。 目前满足2021年8月1日更新后的校园网门户网站。 Introdcution + This is a new website used by UCAS from 8/1/2021. + The version is SRunCGIAuthIntfSvr V1.18 B20210412. + Welcome for feedbac |
| [RDSJC/UCAS-CampusNetwork-AutoLogin](https://github.com/RDSJC/UCAS-CampusNetwork-AutoLogin) | 2021-08-29 21:40 | 2021-08-31 21:03 | Python | Python | Selenium自动化 | 中国科学院大学(国科大)校园网自动登录脚本 |
| [sud0why/UCAS_network](https://github.com/sud0why/UCAS_network) | 2019-08-26 18:54 | 2019-08-27 19:12 | — | — | 命令行脚本/工具 | 校园网辅助脚本，实现流量自由 |
| [ChanceAroundYou/ucasAutoLog](https://github.com/ChanceAroundYou/ucasAutoLog) | 2017-04-06 05:06 | 2019-06-14 17:20 | Python | Python | 跨平台桌面应用（PyQt） | UCAS--国科大校园网自动登录程序 由于早已经毕业无法接触校园网环境，本软件很早以前就 停止维护 ，仅供参考 说明 本软件用于中国科学院大学校园网自动登录，若非我校校园网用户请勿下载使用（反正也用不了） 软件原理是寻找未修改默认密码的校园网账号，使用其流量 因手段不太光彩，且流量有限， 请勿大规模推广 功能 软件主要功能为 1. 自动登录（包括断线重连，一定时间切换账号） 2. 寻找可用账号（建议每隔5天运行一次，可以在 src 文件 |
| [vastskymiaow/UCAS-Network-Login](https://github.com/vastskymiaow/UCAS-Network-Login) | 2019-05-18 10:44 | 2019-05-21 23:42 | Python | Python, Shell, Go | 命令行脚本/工具 | A python program that helps you log in UCAS network for free. 自动登录国科大校园网 |
| [Chriskuei/Uon-for-Mac](https://github.com/Chriskuei/Uon-for-Mac) | 2019-05-16 19:08 | 2019-05-18 18:00 | Swift | Swift | 其他（macOS原生应用） | Uon (UCAS Online): macOS menu bar app for the campus network eportal, one-click login/logout with online account info. |
| [Chriskuei/Uoner](https://github.com/Chriskuei/Uoner) | 2019-05-16 22:39 | 2019-05-18 15:23 | Swift | Swift | 移动端App（iOS原生） | Uoner (UCAS Online): iOS client for the campus network eportal with RSA-encrypted login and a Today widget. |
| [renfliu/ucas](https://github.com/renfliu/ucas) | 2017-08-19 19:15 | 2018-11-17 21:44 | — | — | 命令行脚本/工具 | 命令行的方式登录UCAS网络；ucas.py is a python script for ucas network |
| [WenqingWu/campus-login](https://github.com/WenqingWu/campus-login) | 2018-03-29 12:40 | 2018-05-28 21:22 | Python | Python, JavaScript | 命令行脚本/工具 | campus-login python入门 模拟登录 login.py 国科大校园网模拟登录脚本 使用时指定用户名，密码即可 login-ict.js 中科院计算所内网登录js脚本 使用时指定用户名，密码，以及需要登录的主机的IP地址 |
| [opencas/issues](https://github.com/opencas/issues) | 2018-03-31 17:26 | 2018-03-31 17:50 | — | — | 文档/资料 | OpenCAS Issues Request；Issue 要求（尽量满足） |
| [zhhongzhi/LogInUcas](https://github.com/zhhongzhi/LogInUcas) | 2017-10-16 21:00 | 2017-10-16 21:02 | Python | Python | Selenium自动化 | LogInUcas 中国科学院大学校园网登陆 -- 感谢‘’分享的校园网登陆功能，最近校园网好像改登陆方式了，原来的登陆方式不好用了，一直没找到新的登陆方法。 -- 采用粗暴的模拟浏览器点击操作的方法 依赖： python python 包 selenium firefox driver 在ubuntu系统下使用，未在其他操作系统测试 |
| [hikean/ucas_utils](https://github.com/hikean/ucas_utils) | 2017-09-02 15:07 | 2017-10-02 15:44 | — | — | 命令行脚本/工具 | Some useful utils of UCAS (eg: only UCAS network auto-login for now) |
| [yueyangming/Auto_login_UCAS_Campus](https://github.com/yueyangming/Auto_login_UCAS_Campus) | 2017-05-17 22:32 | 2017-09-20 18:06 | — | — | 命令行脚本/工具 | 国科大校园网自动登录脚本：向eportal认证网关(210.77.16.21)提交账号登录，保留会话初始化、Cookie构造与登录三个函数，可用于开机联网或树莓派自动认证 |
| [cleardusk/UCAS](https://github.com/cleardusk/UCAS) | 2016-10-03 14:32 | 2016-10-13 13:20 | — | — | 命令行脚本/工具 | 国科大校园网认证命令行工具：登录/注销eportal网关(210.77.16.21)，支持UCAS-Wireless与中国联通两种入口，config.json配置账号后一条命令联网，另有Android(QPython)分支 |
| [gzstzsj/UCASLoginCLI](https://github.com/gzstzsj/UCASLoginCLI) | 2015-09-22 08:57 | 2016-09-28 23:02 | — | — | 命令行脚本/工具 | Basic CLI for UCAS ePortal；UCASLoginCLI is a basic command-line interface with limited features which can be used to log-in to/off from a UCAS network account. It can be used on servers via ssh sessions or on personal computers without graphical web browsers w |
| [banben/ucas_free_network](https://github.com/banben/ucas_free_network) | 2016-06-25 01:48 | 2016-07-07 21:18 | — | — | 浏览器插件 | UCAS 国科大上网免流Chrome插件 |
| [zhujinliang/cas_login](https://github.com/zhujinliang/cas_login) | 2012-12-23 13:19 | 2013-09-09 20:44 | — | — | 命令行脚本/工具 | 国科大校园网认证登录脚本（Python2）：对接auth.ucas.ac.cn认证，命令行一键登出或连接城域、国内、国际三种出口，登录登出带桌面通知 |
| [void-main/UCASLogin-osx](https://github.com/void-main/UCASLogin-osx) | 2013-02-26 10:43 | 2013-02-27 14:13 | — | — | 其他 | UCAS学校网络登陆助手——国科大校园网认证(auth.ucas.ac.cn)的Mac原生客户端：支持选择入口登录与注销，密码存钥匙串，托盘隐蔽交互，集成Sparkle自动更新 |
| [arg0/cas_network_login](https://github.com/arg0/cas_network_login) | 2013-01-12 16:07 | 2013-01-12 16:25 | Python | Python | 命令行脚本/工具 | 国科大校园网认证（auth.ucas.ac.cn）命令行登录脚本：Python+Shell 实现，支持登出与城域/国内/国际三种连接模式切换（Python 2 旧代码） |

## 校车/票务

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [2bebetter/Shuttle_reservation](https://github.com/2bebetter/Shuttle_reservation) | 2021-03-26 10:42 | 2021-04-09 15:18 | Python | Python, Shell | 命令行脚本/工具 | For UCAS IIE's Bcyy\给国科大信工所写的班车预约系统 |
| [ygchen1/UCAS-Bus-Ticket-Assistant](https://github.com/ygchen1/UCAS-Bus-Ticket-Assistant) | 2018-11-09 16:40 | 2019-08-16 22:54 | Python | Python | 命令行脚本/工具 | 国科大校车票务系统（payment.ucas.ac.cn）抢票脚本：tesseract 识别验证码自动登录，按班车代码与日期循环下单，成功后输出支付链接并可微信提醒 |
| [wonderkun/ucas_rushBuy_ticket](https://github.com/wonderkun/ucas_rushBuy_ticket) | 2017-09-27 08:18 | 2018-04-18 00:11 | — | — | 命令行脚本/工具 | ucas rushBuy ticket；快速qiangpiao程序 |

## 图书馆/文献资源

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [eveylyh/UCAS](https://github.com/eveylyh/UCAS) | 2023-07-26 18:42 | 2023-07-27 00:08 | Python | Python | Windows桌面应用（Tkinter）+Selenium自动化 | UCAS 文献自动下载 python 脚本。支持 ACS 、Elsevier-SD、SpringerLink全文电子期刊、ACM Digital Library全文数据库(国际)等。 |
| [learningzjp/SEP-based-WOS-crawler](https://github.com/learningzjp/SEP-based-WOS-crawler) | 2022-04-13 15:42 | 2022-04-13 16:05 | Python | Python | Selenium自动化 | 经国科大 SEP 账号登录并借图书馆代理访问 Web of Science 的 Selenium 爬虫：自动分批导出检索结果为 Excel/TXT 并按记录区间重命名 |

## 校园活动/志愿服务

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [jxuan-he/UCAS-StarrySkyVolunteers-TrainStation-Schedule](https://github.com/jxuan-he/UCAS-StarrySkyVolunteers-TrainStation-Schedule) | 2026-04-21 19:30 | 2026-04-21 19:33 | — | — | 命令行脚本/工具 | 怀柔北站志愿者自动排班系统；根据问卷星导出的固定格式报名表（ .xlsx ），自动提取时段、分配志愿者，并生成排班表和维护累计次数总表。 |
| [jxuan-he/UCAS-StarrySkyVolunteers-ClothesRecycle-Schedule](https://github.com/jxuan-he/UCAS-StarrySkyVolunteers-ClothesRecycle-Schedule) | 2026-04-11 06:25 | 2026-04-11 06:26 | Python | Python, Shell | 命令行脚本/工具 | 国科大本科旧衣回收志愿活动排班脚本：读取问卷星报名表，按零调剂优先、班次均衡、先报先排等规则自动生成 Markdown 排班表 |

## 宿舍/生活服务

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [tbjuechen/hias-dorm-rush](https://github.com/tbjuechen/hias-dorm-rush) | 2025-08-08 17:08 | 2025-08-08 17:17 | Python | Python | 命令行脚本/工具 | 国科大杭高院宿舍秒杀脚本；免责声明：本脚本仅用于测试与逆向学习。禁止用于未经授权的自动化抢占、绕过验证码或规避任何安全/使用条款。作者不对因使用本脚本造成的任何法律责任或损失承担责任。 |

## 校园应用/生活服务

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [0709ZRL/UCAS_Orchestra](https://github.com/0709ZRL/UCAS_Orchestra) | 2026-07-05 20:12 | 2026-10-30 10:44 | JavaScript | — | Web应用（Express+原生HTML前端） | 国科大民族管弦乐团内部管理平台（Node/Express+MySQL，附微信小程序API）：团员声部档案、排练/演出通知与报名、10米内定位打卡、出勤统计大屏与Excel导出、琴房预约、乐谱与后勤管理 |
| [songjy-ucas/Autocheckin_for_ISRC](https://github.com/songjy-ucas/Autocheckin_for_ISRC) | 2026-10-14 11:21 | 2026-10-14 17:46 | Python | — | 命令行脚本/工具 + 浏览器插件 | ISRC LLMAPI 网关（llmapi.isrc.ac.cn）每日自动签到：Python 版以个人访问令牌调用签到接口并可注册 Windows 计划任务；另有 Edge/Chrome MV3 扩展复用浏览器登录态定时签到、失败重试。 |
| [BeWaterMyFriend7/Ucats](https://github.com/BeWaterMyFriend7/Ucats) | 2021-10-10 11:51 | 2026-03-13 01:34 | — | — | 移动端App（微信小程序） | 国科大猫咪图鉴——小程序ucats，基于北大猫协修改。增强和优化了后管的修改编辑，支持图片编辑修改，包括头像的编辑，更加方便 |
| [wutianze/cap](https://github.com/wutianze/cap) | 2018-11-28 01:02 | 2023-03-24 05:11 | — | — | Web应用（Spring Boot） | 国科大校园图片站Web应用：Spring Boot+Spring Security注册登录与CSRF防护，支持图片上传/删除、按日期范围与按ID检索浏览，Thymeleaf页面与jQuery交互 |
| [Za-ck/question_answering_bot](https://github.com/Za-ck/question_answering_bot) | 2022-12-10 21:52 | 2022-12-11 02:08 | — | — | Web应用（Flask） | 国科大常见问题检索式问答机器人：Flask 提供 HTTP 问答接口，用 sentence-transformers 多语言句向量与 Faiss 在 ucas_faq.xlsx 问答库中匹配最相近答案返回 |
| [zqrzxwkr-group/question_answering](https://github.com/zqrzxwkr-group/question_answering) | 2021-11-18 22:21 | 2021-11-24 10:59 | — | — | Web应用（Flask） | question: string；answer: string |
| [Luo2017/UCASGathering](https://github.com/Luo2017/UCASGathering) | 2021-03-18 19:48 | 2021-03-18 19:52 | — | — | Web应用（Ruby on Rails） | 果壳小聚（UCASGathering）；本项目是一个基于Ruby on Rails的手机端web项目，目的是为国科大在校学生提供一个认识他人、组队聚会的平台， |
| [bufuchangfeng/weucas-ui](https://github.com/bufuchangfeng/weucas-ui) | 2019-11-11 15:26 | 2021-01-05 17:07 | — | — | 移动端App（QQ小程序） | 果壳儿前端（中国科学院大学校园生活QQ小程序） |
| [gaomali/UCASer-sharing](https://github.com/gaomali/UCASer-sharing) | 2019-01-23 22:04 | 2019-01-24 21:53 | — | — | Web应用（Ruby on Rails） | 国科大资源分享的微信公众号后台"小紫"：Rails 4.2+MongoDB 实现，记录关注者消息并统计条数，支持 set 存资料、info 查询、ruby 指令在服务端执行 Ruby 代码返回结果，另含 JS-SDK 签名接口 |
| [SoftwareEngineering001/evaluation-of-community](https://github.com/SoftwareEngineering001/evaluation-of-community) | 2018-11-11 20:15 | 2019-01-23 23:50 | JavaScript | JavaScript, JavaScript/TypeScript, Java, CSS, Ruby | Web应用（Rails） | 国科大评课社区的宗旨是解决同学们选课过程中，对课程了解缺乏的问题，提供一个同学们交流课程体会，相互学习共同进步的平台。在社区里，您可以对课程进行评价、与同学们交流课程体会与心得、发布自己的学习经验和考试总结。目前处于开发初期，更多的功能尽情期待...... 项目团队 谭伟 Tovi 、董昕州 Kikod 、全威 LegendQW 、翟诗岚 shilan1996 、刘晴 gwyneth6767 |
| [wakafa1/Schelper](https://github.com/wakafa1/Schelper) | 2017-06-17 20:56 | 2018-12-28 23:22 | — | — | 移动端App（Android） | 国科大校园安卓应用「Schelper」：查看本科教育网（bkjy.ucas.ac.cn）通知并可内嵌浏览、后台定时提醒，另附果壳聊天室与国科大资讯推送功能 |
| [EasyExchange/EE-miniapp](https://github.com/EasyExchange/EE-miniapp) | 2017-12-27 14:17 | 2018-02-06 21:59 | — | — | 移动端App（微信小程序） | 国科大 EasyExchange 校园二手闲置交易平台微信小程序端：含首页商品流、发布闲置、分类搜索、商品详情、站内聊天与个人中心等页面 |
| [ucaslk1234/Home_UCAS](https://github.com/ucaslk1234/Home_UCAS) | 2018-01-08 13:47 | 2018-01-27 15:13 | — | — | Web应用（Ruby on Rails） | sharing information，makefriends |
| [youthpasses/ucastzm](https://github.com/youthpasses/ucastzm) | 2015-12-21 03:26 | 2016-01-22 16:45 | — | — | Web应用（Ruby on Rails） | 中国科学院大学跳蚤市场官方网站（自封） |

## 校园应用/课程评价社区

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [2654400439/UCAS-Course-Reviews](https://github.com/2654400439/UCAS-Course-Reviews) | 2021-11-27 09:59 | 2026-01-05 22:17 | TypeScript | TypeScript | Web应用（React+Vite） | 国科大课程评价静态站：支持搜索筛选、评分汇总、批量填写导出并通过问卷提交（隐私友好、无后端）。 |

## 疫情时期相关仓库

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [yusanshi/ucas-health-report](https://github.com/yusanshi/ucas-health-report) | 2022-05-06 12:53 | 2023-02-27 16:45 | Python | Python | 命令行脚本/工具 | 国科大健康码上传和报备小工具；用于国科大学生自动化上传健康码、申请出校报备。 |
| [JuntaoMa/UCAS-SIK](https://github.com/JuntaoMa/UCAS-SIK) | 2023-02-08 18:40 | 2023-02-08 20:37 | — | — | 命令行脚本/工具 | 国科大行程管理系统填报脚本，目前仅用于日常出校科研填报。；参考了 lizard1998myx 的 MultiBot，更改为本地脚本。主要改动有：更新了登录时密码 RSA 加密，不再使用 webdriver 获取 ehall cookies，更新申请表。 |
| [yorhaha/gkd-auto-report](https://github.com/yorhaha/gkd-auto-report) | 2022-09-12 13:03 | 2022-12-15 15:45 | Python | Python, GitHub Actions | 命令行脚本/工具 | UCAS 每日自动打卡。好用可以 star 😉 |
| [yuban01652/ucas-covid19](https://github.com/yuban01652/ucas-covid19) | 2020-04-15 18:28 | 2022-11-25 01:07 | Python | Python, Shell, GitHub Actions | 命令行脚本/工具 | ucas-covid19 国科大疫情防控每日填报助手，用于解决忘记填写企业微信中身体状况每日打卡的问题。 本人不对因为滥用此程序造成的后果负责， 请在合理且合法的范围内使用本程序 。 本程序仅用于解决忘记打卡这一问题，如果身体状况发生变化或者地点发生变化，请务必在程序运行之前手动打卡。 理论上来说本程序适用于 国内大多数高校 的每日打卡，只需要替换代码中的提交网址并完成其他的适配性工作即可，其他学校有需求的同学可以修改本代码，但请遵守 |
| [wuzhgit/ucas](https://github.com/wuzhgit/ucas) | 2022-06-19 13:18 | 2022-11-16 18:31 | Python | Python | 命令行脚本/工具 | 国科大疫情防控每日填报助手，用于解决忘记填写企业微信中身体状况每日打卡的问题。；本人不对因为滥用此程序造成的后果负责， 请在合理且合法的范围内使用本程序 。 |
| [SivanLaai/UCAS-COVID19-Check](https://github.com/SivanLaai/UCAS-COVID19-Check) | 2022-09-19 11:57 | 2022-10-04 10:51 | Python | Python | 命令行脚本/工具 | UCAS最新版本的国科大疫情防控打卡，2022-9-19更新 |
| [myetyet/ucas-jkrb](https://github.com/myetyet/ucas-jkrb) | 2022-09-27 16:06 | 2022-09-28 21:15 | — | — | 纯HTML | 疫情时期健康上报相关仓库 |
| [Edward-lyz/UCAS-checkhelper](https://github.com/Edward-lyz/UCAS-checkhelper) | 2022-09-20 10:08 | 2022-09-21 09:23 | Python | Python, HTML/CSS | 命令行脚本/工具 | 国科大每日疫情填报自动化脚本：携带 cookie 调用 app.ucas.ac.cn 健康打卡接口提交体温、位置等信息，结果经 pushplus 推送到微信 |
| [SimonLiu1999/covid_reporter](https://github.com/SimonLiu1999/covid_reporter) | 2022-09-16 14:08 | 2022-09-16 14:13 | Python | Python | 命令行脚本/工具 | ucas cronavirus report；适用于国科大企业微信平台的疫情每日打卡脚本。 |
| [barryZZJ/ucas_cronavirus_report](https://github.com/barryZZJ/ucas_cronavirus_report) | 2022-08-11 12:53 | 2022-09-06 12:20 | Python | Python | 命令行脚本/工具 | 国科大疫情自动打卡脚本，根据上次提交记录生成本次提交记录，可选择账号密码登录或cookies登录。 |
| [iscas-glm/auto_check-in-ucas](https://github.com/iscas-glm/auto_check-in-ucas) | 2022-08-31 22:48 | 2022-09-01 00:16 | Python | — | Selenium自动化 | Selenium 无头 Chrome 自动完成国科大 app.ucas.ac.cn 每日健康打卡：模拟 SEP 账号登录并进入疫情防控问卷，自动勾选校区等选项提交，可配 crontab 定时执行 |
| [LivXue/get-away-now](https://github.com/LivXue/get-away-now) | 2020-09-12 20:41 | 2022-08-24 11:22 | — | — | 纯HTML | 国科大疫情期间恶搞页面：纯HTML仿出校审批系统生成『出校信息表』与『人类高质量出校码』，展示部门、姓名、学号与出校时间。 |
| [yusanshi/ucas-checkin](https://github.com/yusanshi/ucas-checkin) | 2021-08-19 15:51 | 2022-07-18 23:54 | Python | Python, Shell | Selenium自动化 | 国科大每日健康打卡 中国科学院大学每日健康打卡脚本 Headless Browsers 版，中科大学生请勿使用。 背景 国科大每日健康打卡系统的字段经常变动，采用手动 POST 的思路时可能需要频繁更改代码，而采用 headless browsers 模拟前端操作的思路，当字段发生变化时，手动打卡一次即可，无需更改代码。 免责声明 1. 仅用于中国科学院大学每日健康打卡，其他高校（如中科大）学生请勿使用； 2. 本脚本仅用于辅助使用者减 |
| [xuzh-glhf/covid-19_220619](https://github.com/xuzh-glhf/covid-19_220619) | 2022-06-19 12:10 | 2022-06-19 12:20 | Python | Python | 命令行脚本/工具 | ucas-covid19 111；国科大疫情防控每日填报助手，用于解决忘记填写企业微信中身体状况每日打卡的问题。 |
| [SunShuoJia/ucas](https://github.com/SunShuoJia/ucas) | 2021-08-23 14:03 | 2022-05-20 22:01 | — | — | 命令行脚本/工具 | 可运行项目仓库，根目录包含 .github、requirements.txt、sub.py 等文件。 |
| [ZanderZhao/ucas-dk](https://github.com/ZanderZhao/ucas-dk) | 2021-10-02 19:07 | 2022-05-20 17:21 | Python | Python | 命令行脚本/工具 | 国科大疫情每日健康填报脚本（ucas-covid19 改版）：SEP 登录 app.ucas.ac.cn 自动提交企业微信健康表，GitHub Actions 定时运行，支持微信/邮件/Telegram 通知 |
| [WANNA959/ucas-covid19](https://github.com/WANNA959/ucas-covid19) | 2021-09-14 00:24 | 2022-02-09 17:38 | Python | Python, Shell, C#, GitHub Actions | 命令行脚本/工具 | ucas-covid19 国科大疫情防控每日填报助手，用于解决忘记填写企业微信中身体状况每日打卡的问题。 注意 本人不对因为滥用此程序造成的后果负责， 请在合理且合法的范围内使用本程序 。 本程序仅用于解决忘记打卡这一问题，如果填报表中任意情况发生变化，比如地点发生变化，处在居家隔离阶段等情况，请务必在程序运行之前手动打卡。由于各种已知的或未知的原因可能造成打卡信息不一定总是准确的，请经常人工查看企业微信里面的填报表信息是否正确 本程序 |
| [adonis704/ucas_checkin](https://github.com/adonis704/ucas_checkin) | 2021-09-01 00:31 | 2021-09-01 00:33 | Python | Python | 命令行脚本/工具 | 国科大疫情每日打卡脚本（手动 cookie 多人版）：CSV 一行一人配置 cookie，每日 0:05 定时请求 app.ucas.ac.cn 填报接口，失败邮件提醒 |
| [MrZhengXin/ucas-auto-daily-report](https://github.com/MrZhengXin/ucas-auto-daily-report) | 2021-08-28 07:37 | 2021-08-23 11:23 | Python | Python | 命令行脚本/工具 | ucas-auto-daily-report 中国科学院大学-自动每日打卡工具 |
| [RQsky/ucas_report](https://github.com/RQsky/ucas_report) | 2021-01-23 19:21 | 2021-01-23 20:39 | Python | Python, Shell, C# | 命令行脚本/工具 | 20分钟，配置国科大微信号自动疫情填报脚本 |

## 心理测评

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [zhan-nine/UCAS_Xinshang_auto](https://github.com/zhan-nine/UCAS_Xinshang_auto) | 2026-10-10 15:24 | 2026-10-16 15:16 | JavaScript | — | 用户脚本（油猴） | UCAS \| 国科大 \| 果壳 \| 心赏 自动心理测评心赏答题插件 |
| [tbjuechen/auto-mhec](https://github.com/tbjuechen/auto-mhec) | 2026-03-22 00:51 | 2026-03-22 01:50 | Vue | Vue | 用户脚本（油猴） | UCAS 心理健康测评系统（mhec.ucas.ac.cn）自动答题油猴脚本，支持多量表、多种答题策略 |

## 场馆预约

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [alphayangyang/UCASGA_Reservation_System](https://github.com/alphayangyang/UCASGA_Reservation_System) | 2026-08-08 21:27 | 2026-09-17 17:56 | Python | — | — | 果壳琴房预约 QQ Bot，面向果壳吉协琴房预约场景的可维护版本。 |
| [Chasing1020/UCAS-Badminton](https://github.com/Chasing1020/UCAS-Badminton) | 2024-04-10 22:26 | 2024-05-07 23:23 | Python | Python | 命令行脚本/工具 | A tool for automatically booking badminton courts of Yanqi Lake Campus of the UCAS \| 国科大雁栖湖校区羽毛球馆网上自动预约工具 |
| [AlonzoLAU/PCRA](https://github.com/AlonzoLAU/PCRA) | 2022-03-27 13:07 | 2022-04-27 13:13 | Python | Python | 命令行脚本/工具 | Program of Court Reservation of University of Chinese Academy of Sciences PCRA；中国科学院大学 雁栖湖校区 运动场地预约程序 |

## 果壳云中转

| 仓库 | 发布时间 | 最后更新 | 主要语言 | 主要技术栈 | 类别 | 仓库描述 |
|---|---|---|---|---|---|---|
| [aynls/UCAS_CloudApi](https://github.com/aynls/UCAS_CloudApi) | 2026-07-20 17:52 | 2026-11-09 18:19 | Go | — | Web应用（Go+React） | 国科大校内AI共享网关（基于AxonHub二次开发）：国科大邮箱注册并创建个人API Key，走OpenAI/Anthropic/Gemini兼容接口；同学捐赠渠道统一调度，配日/周有效Token额度、捐赠钱包与用量排行 |
| [shezchen/UCAS_CloudApi](https://github.com/shezchen/UCAS_CloudApi) | 2026-07-20 17:52 | 2026-11-09 18:19 | — | — | Web应用（Go） | 【果壳云中转仓库】AxonHub - All-in-one AI Development Platform；Use any SDK. Access any model. Zero code changes. |
