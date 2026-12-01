# 电信直播（dxzb-tv）

陕西电信 IPTV 直播 App，仿运营商机顶盒界面，遥控器操作，Android TV / 电视盒子通用（minSdk 17）。

## 功能

- 直播：左侧分类（全部 / 央视 / 卫视 / 新闻 / 本地 / 高清 / 体育 / 专业 / 购物）+ 频道列表 + 当前/即将播出节目
- 回看：9 天节目单（节目单来自 EPG 接口）
- 遥控：↑↓ 换台 · 确定 打开频道列表 · 菜单 更多（回看 / 设置 / 退出）· 返回 退出
- **设置里可切换 内置默认源 / 自定义源**
- **内网浏览器编辑节目源**：App 启动后在电视上开 8090 端口，手机或电脑浏览器打开 `http://电视IP:8090` 就能看和改直播源，支持 **txt** 与 **m3u** 两种格式，保存后电视端立即使用新源
- **编辑地址出二维码**：设置里点到「编辑地址」一行按确定，电视上直接弹出这个地址的二维码，手机连同一 WiFi 扫一下就进编辑页
- **开机启动开关**：打开后开机自动进入直播界面
- **节目单源（EPG）可切换**：设置里「节目单源」一行，默认用内网 NAS 的 phpepg（与碎戏电视直播同源，`http://192.168.50.53:5678/index.php`），按确定可切到陕西电信官方外网源 `http://e.v1iptv.com/t.xml`
- **节目单手动刷新**：设置里「节目单」一行按确定，重新拉取 EPG，成功后提示频道数，失败提示具体原因
- **检测版本**：设置里「检测版本」一行按确定，联网比对 version.json，提示「发现新版」或「已是最新」

## 下载

| 文件 | 说明 |
| --- | --- |
| `dxzb-1.1.3.apk` | versionCode 5 / versionName 1.1.3（当前版本） |
| `dxzb-1.1.2.apk` | versionCode 4 / versionName 1.1.2 |
| `dxzb-1.1.1.apk` | versionCode 3 / versionName 1.1.1 |
| `dxzb-1.1.0.apk` | versionCode 2 / versionName 1.1.0 |

安装：U 盘拷到电视安装，或 `adb install -r dxzb-1.1.3.apk`。

## 更新记录

- 1.1.3：设置面板整体缩小（宽 0.66→0.54、高 0.87→0.60，行高与字号同步压小，一屏更清爽）；「编辑地址」按确定弹出 8090 地址二维码（内置自绘二维码，无第三方库），手机扫码直接打开源编辑页
- 1.1.2：设置新增「节目单源」（EPG，默认沿用碎戏直播的内网 phpepg，可切到 e.v1iptv.com）、「节目单」手动刷新、「检测版本」
- 1.1.1：设置里的开发者信息改为「就是喜欢你」，其余功能与 1.1.0 一致
- 1.1.0：菜单新增「设置」；直播源支持内网浏览器编辑（txt / m3u）；开机启动开关

## 版本检测

App 依次读取三个地址拿 version.json，任一成功即判断：

- `https://cdn.jsdelivr.net/gh/jiushixihuanni/dxzb-tv@main/version.json`
- `https://raw.githubusercontent.com/jiushixihuanni/dxzb-tv/main/version.json`
- `https://jiushixihuanni.github.io/dxzb-tv/version.json`（需在仓库 Settings → Pages 启用后才生效）

version.json 格式：

```
{"versionCode":4,"versionName":"1.1.2","apk":"dxzb-1.1.2.apk","note":"更新说明"}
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
