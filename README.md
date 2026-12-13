# 电信直播（dxzb-tv）

陕西电信 IPTV 直播 App，仿运营商机顶盒界面，遥控器操作，Android TV / 电视盒子通用（minSdk 17）。

## 功能

- 直播：左侧分类（全部 / 央视 / 卫视 / 新闻 / 本地 / 高清 / 4K / 体育 / 专业 / 购物）+ 频道列表 + 当前/即将播出节目
- 回看：9 天节目单（节目单来自 EPG 接口）
- **换台信息条**：换台后 2 秒，画面下方浮出半透明信息条——台号 + 台名、当前时间、正在播出节目与进度条、下一档，到点淡出；打开频道列表 / 设置 / 回看时立即隐藏
- **信息条三项可调**：设置里可改大小（0.50 / 0.62 / 0.76W）、位置（贴底 0.014H / 稍上 0.055H / 中下 0.16H，水平居中）、显示时长（3 / 5 / 8 秒）
- **屏幕比例可调**：设置里「屏幕比例」——自适应（原比例）/ 铺满（等比放大到盖住整屏、多出的边裁掉，不变形也不留黑边）/ 铺满放大 108% / 116%；个别台不满屏就往下切一档，换台立即生效
- **界面三开关**：设置里可分别取消台号（001 / 027 这种编号，1.2.3 起**默认已取消**）、隐藏分类栏（列表自动左移加宽）、取消回看入口（菜单只剩设置 / 退出）
- 遥控：↑↓ 换台（设置第 9 行「上下换台」可反转方向）· 确定 打开频道列表 · 菜单 更多（回看 / 设置 / 退出）· 返回 退出
- **设置里可切换 内置默认源 / 自定义源**
- **内网浏览器编辑节目源**：App 启动后在电视上开 8090 端口，手机或电脑浏览器打开 `http://电视IP:8090` 就能看和改直播源，支持 **txt** 与 **m3u** 两种格式，保存后电视端立即使用新源
- **编辑地址出二维码**：设置里点到「编辑地址」一行按确定，电视上直接弹出这个地址的二维码，手机连同一 WiFi 扫一下就进编辑页
- **开机启动开关**：打开后开机自动进入直播界面
- **节目单源（EPG）可切换**：设置里「节目单源」一行，默认用内网 NAS 的 phpepg（与碎戏电视直播同源，`http://192.168.50.53:5678/index.php`），按确定可切到陕西电信官方外网源 `http://e.v1iptv.com/t.xml.gz`（gz 858KB，比明文 t.xml 的 5.7MB 快很多；gz 失败会自动退回明文）
- **节目单手动刷新**：设置里「节目单」一行按确定，重新拉取 EPG，成功后提示频道数，失败提示具体原因
- **检测版本 + App 内一键更新**：设置里「检测版本」一行按确定，**10 条 GitHub 镜像线路并发测速**（见下），谁先答应用谁；发现新版后**再按一次确定就直接下载 APK**，下载前先测 64KB 头挑最快线路，失败自动换下一条，下完自动调起系统安装器。首次使用会跳到「允许安装未知应用」授权页，允许后返回再按一次确定即可

## 下载

| 文件 | 说明 |
| --- | --- |
| `dxzb-1.2.5.apk` | versionCode 17 / versionName 1.2.5（当前版本，设置面板收窄 + 上下换台可反转） |
| `dxzb-1.2.4.apk` | versionCode 16 / versionName 1.2.4（换台信息条水平居中贴最下） |
| `dxzb-1.2.3.apk` | versionCode 15 / versionName 1.2.3（台号编号默认不显示） |
| `dxzb-1.2.2.apk` | versionCode 14 / versionName 1.2.2（屏幕比例可调 + 信息条大小 / 位置 / 时长可调） |
| `dxzb-1.2.1.apk` | versionCode 13 / versionName 1.2.1（设置加台号 / 分类栏 / 回看三个开关） |
| `dxzb-1.2.0.apk` | versionCode 12 / versionName 1.2.0（换台后 2 秒浮出台名 + 当前节目单信息条） |
| `dxzb-1.1.9.apk` | versionCode 11 / versionName 1.1.9（内置节目单换成碎戏直播那份：449 个频道、7 天） |
| `dxzb-1.1.8.apk` | versionCode 10 / versionName 1.1.8（内置源新增「4K」分类，14 个 4K 台） |
| `dxzb-1.1.7.apk` | versionCode 9 / versionName 1.1.7（检测更新改为 GitHub 十路镜像自动测速） |
| `dxzb-1.1.6.apk` | versionCode 8 / versionName 1.1.6（修复官方源 EPG 拉取超时） |
| `dxzb-1.1.5.apk` | versionCode 7 / versionName 1.1.5（App 内一键更新实测通过） |
| `dxzb-1.1.4.apk` | versionCode 6 / versionName 1.1.4 |
| `dxzb-1.1.3.apk` | versionCode 5 / versionName 1.1.3 |
| `dxzb-1.1.2.apk` | versionCode 4 / versionName 1.1.2 |
| `dxzb-1.1.1.apk` | versionCode 3 / versionName 1.1.1 |
| `dxzb-1.1.0.apk` | versionCode 2 / versionName 1.1.0 |

安装：U 盘拷到电视安装，或 `adb install -r dxzb-1.2.5.apk`。装好一次之后，后续版本都能在 App 设置里「检测版本」里直接下载安装。

## 更新记录

- 1.2.5：设置面板收窄——卡片 0.58W × 0.86H → 0.46W × 0.88H（1080p 约 883 × 950），标签列 0.155W → 0.125W，字号 0.019 → 0.018，长文案精简，行数 15 → 16 仍一屏放下；新增设置第 9 行「上下换台」——按确定可在「正常（↑ 上一台）」与「反转（↑ 下一台）」之间切换，全屏换台、列表移光标、分类栏换分类、遥控器 频道+ / 频道- 一起跟随，存 iptvbox 重启记得住
- 1.2.4：换台信息条改为**水平居中 + 贴画面最下边**（默认底距 0.014H，原来贴左 0.035W、底距 0.105H）；设置第 11 行「信息条位置」三档同步改成 贴底（0.014H）/ 稍上（0.055H）/ 中下（0.16H），默认贴底；大小、显示时长、屏幕比例、台号等设置全部沿用 1.2.3
- 1.2.3：台号（001 / 027 编号）改为**默认不显示**——频道列表、回看列表、换台信息条一装就只显示台名，界面更干净；想要编号回来进设置第 6 行「台号」按确定切回「显示（001、027…）」，切换即时生效、重启记得住；屏幕比例、信息条大小 / 位置 / 时长等设置全部沿用 1.2.2
- 1.2.2：设置新增「屏幕比例」——自适应（原比例）/ 铺满（等比放大到盖住整屏、多出的边裁掉，不变形也不留黑边）/ 铺满放大 108% / 116%，专治个别 4:3 或分辨率奇怪的台不满屏，换台立即按新比例重算；换台信息条的大小（0.50 / 0.62 / 0.76W）、位置（底距 0.045 / 0.105 / 0.30H）、显示时长（3 / 5 / 8 秒）三项也能在设置里调；设置面板 11 行 → 15 行（0.58W × 0.86H，行高 0.045H），四项存 iptvbox，升级、重启都记得住
- 1.2.1：设置新增三个开关——台号（关掉后频道列表、回看列表、换台信息条都不再带 001 / 027 编号）、分类栏（隐藏后列表自动左移加宽，按 ← 提示「分类栏已在设置里隐藏」）、回看（取消后菜单只剩设置 / 退出，EPG 照常拉取缓存）
- 1.2.0：换台后 2 秒，画面下方浮出换台信息条——台号 + 台名、当前时间、正在播出节目与进度条、下一档；底色 0xBF0B1016（约 75% 不透明）、2px 白描边、圆角、宽 0.62W，打开列表 / 设置 / 回看时立即隐藏
- 1.1.9：内置节目单换成碎戏直播用的同一份（飞牛 phpepg 当天数据，449 个频道、7 天），开机不用联网就有节目名和后面几天的节目；联网后照旧从 NAS 刷新，两个 App 节目单一致
- 1.1.8：内置源新增「4K」分类，收录 14 个 4K 超高清台（CCTV4K-超高清、湖南 / 浙江 / 江苏 / 东方 / 山东 / 天津 / 四川 / 重庆 / 贵州 / 辽宁 / 江西 / 深圳 / 广东卫视 4K），全部实测有画面；分类栏由 9 格变 10 格，行高按格数自动算，不再溢出；「高清」分类仍包含 4K 台
- 1.1.7：检测更新升级为「GitHub 镜像源 · 自动测速」——version.json 和 APK 同时并发探测 10 条线路（raw、GitHub Pages、jsDelivr 的 cdn / gcore / fastly / testingcf、gh-proxy、ghfast、cdn.gh-proxy、gh.catmak），谁先答应用谁，失败自动按快慢顺序往后兜；多条线路命中不同 CDN 缓存时取 versionCode 最大的那份，不会被旧缓存挡回去
- 1.1.6：修节目单拉取——官方源改拉 `t.xml.gz`（858 KB，约 7 秒；原来明文 5.7 MB 要 26 秒，正好撞 25 秒读超时），读超时放到 45 秒；解压判断认响应头 / 后缀 / 文件头魔数三种；gz 失败自动退回明文；老设置里存的 `t.xml` 启动时自动换 gz；解析不足 5 个频道判失败，不再把空节目单写进缓存
- 1.1.5：真机（小米 MiTV-ANSP0 / Android 9）实测一键更新闭环：检测 → 发现新版 → 按确定下载 → 自动调起安装器 → 安装成功 → 再检测显示已是最新；功能与 1.1.4 相同
- 1.1.4：设置里的「检测版本」升级为 App 内一键更新——发现新版后按确定直接下载 APK，下完自动调起系统安装器；首次需允许「安装未知应用」
- 1.1.3：设置面板整体缩小（宽 0.66→0.54、高 0.87→0.60，行高与字号同步压小，一屏更清爽）；「编辑地址」按确定弹出 8090 地址二维码（内置自绘二维码，无第三方库），手机扫码直接打开源编辑页
- 1.1.2：设置新增「节目单源」（EPG，默认沿用碎戏直播的内网 phpepg，可切到 e.v1iptv.com）、「节目单」手动刷新、「检测版本」
- 1.1.1：设置里的开发者信息改为「就是喜欢你」，其余功能与 1.1.0 一致
- 1.1.0：菜单新增「设置」；直播源支持内网浏览器编辑（txt / m3u）；开机启动开关

## 版本检测（GitHub 镜像源 · 自动测速）

「检查更新」和「下载」都会**同时并发敲十来条线路，谁先答应用谁**，失败自动按快慢顺序往后兜，所以哪条被封、哪条抽风都不影响更新。

version.json 的 10 条候选（同一份文件的不同入口）：

- `https://raw.githubusercontent.com/jiushixihuanni/dxzb-tv/main/version.json`
- `https://cdn.jsdelivr.net/gh/jiushixihuanni/dxzb-tv@main/version.json`
- `https://gcore.jsdelivr.net/gh/jiushixihuanni/dxzb-tv@main/version.json`
- `https://fastly.jsdelivr.net/gh/jiushixihuanni/dxzb-tv@main/version.json`
- `https://testingcf.jsdelivr.net/gh/jiushixihuanni/dxzb-tv@main/version.json`
- `https://jiushixihuanni.github.io/dxzb-tv/version.json`
- `https://gh-proxy.com/https://raw.githubusercontent.com/jiushixihuanni/dxzb-tv/main/version.json`
- `https://ghfast.top/https://raw.githubusercontent.com/jiushixihuanni/dxzb-tv/main/version.json`
- `https://cdn.gh-proxy.com/https://raw.githubusercontent.com/jiushixihuanni/dxzb-tv/main/version.json`
- `https://gh.catmak.name/https://raw.githubusercontent.com/jiushixihuanni/dxzb-tv/main/version.json`

APK 候选是上面这 10 条换成 APK 文件名，再加 GitHub Releases 直链（`releases/latest/download/dxzb-1.2.5.apk`）与同样的反代前缀。

细节：jsDelivr 这类 CDN 会缓存旧的 version.json（最长 12 小时），所以 App 不是只认最快的那一条，而是**把命中的几份都解析、取 versionCode 最大的那份**，旧缓存挡不回新版本。

version.json 格式：

```
{"versionCode":17,"versionName":"1.2.5","apk":"dxzb-1.2.5.apk","note":"更新说明"}
```

## 自定义源格式

保存时自动识别格式，两种都支持。

m3u：

```
#EXTM3U
#EXTINF:-1 group-title="央视",CCTV1-综合
http://192.168.50.202:4022/udp/239.112.205.59:5140
```

txt（每行「台名,地址」，逗号或空格都行）：

```
CCTV1-综合,http://192.168.50.202:4022/udp/239.112.205.59:5140
陕西卫视,http://111.20.33.93/live/...
```

txt 没写分组时，App 会按台名猜分类（CCTV→央视、xx卫视→卫视、陕西/西安/咸阳…→本地）。

## 开发者

就是喜欢你
