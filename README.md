<div align="center">

**简体中文** · [English](README_EN.md)

# 三星天气壁纸

**把三星天气主页的那套动态场景，搬到自己的桌面和锁屏。**

29 种天气 × 4 个时段 × 3 档温度 · AGSL 实时重绘 · 不需要 root

[![Release](https://img.shields.io/github/v/release/laobaibaibai-maker/SamsungWeatherWallpaper-Release?style=flat-square&color=1428A0)](https://github.com/laobaibaibai-maker/SamsungWeatherWallpaper-Release/releases/latest)
[![Android](https://img.shields.io/badge/Android-13%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#安装)
[![APK](https://img.shields.io/badge/APK-17.6%20MB-lightgrey?style=flat-square)](#安装)
[![Root](https://img.shields.io/badge/root-不需要-success?style=flat-square)](#安装)

<img src="docs/screenshots/1.jpg" width="32%" alt="实际画面" />

<sub>实际画面</sub>

<br />

<img src="docs/screenshots/2.jpg" width="29%" alt="实时天气" />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="docs/screenshots/3.jpg" width="29%" alt="任意场景" />

<sub>实时天气 · 任意场景</sub>

</div>

云在飘、雨在下、雷电会闪、雾会漫过草地、日月星按真实天文时间走 —— 全部用 One UI 8.5 三星天气壁纸的原始素材实时重绘，**人物是逐帧视频，不是贴图**。

跟随定位时，天气、日出日落、人物衣着都跟着真实数据变；也可以不联网，自己在 29 种天气里挑一个喜欢的固定住。

---

## 功能

### 实时天气

读三星天气自己的 ContentProvider，所以 App 里显示的天气和三星天气主页永远一致。三星 1.7.30 改过数据通道，两条都做了兼容；读不到时自动退到 Open-Meteo，断网也不至于一片空白。

定位、天气码、日出日落、温度、体感、最高最低、更新时间，全套跟着刷新。

### 任意场景

不装三星天气、不给定位权限，也能用。29 种天气场景（晴 / 晴间多云 / 多云 / 雾 / 中雨 / 阵雨 / 雷雨 / 飘雪 / 雪 / 雨夹雪 / 冰冻 / 炎热 / 寒冷 / 大风 / 沙尘 / 飓风 / 冰雹 / 大雪……）自己点，时段可选自动、日出、白天、日落、夜间。

### 人物

4 套人物随场景出现：棒球帽男生、雨衣女生、羽绒服男生、风衣女生。按温度换装，冬装 / 常服 / 夏装三档。

人物层是 MediaCodec 硬解的视频，8 秒不出帧会自己降级成静态图，然后按 1s / 3s / 10s 重试，不会卡成一个空洞。

### 自定义背景

天气场景铺在你自己的图上：相册选一张、或者直接抓当前的桌面 / 锁屏壁纸，裁剪支持「铺满」和「整张」两种。天气特效（雨雪云雾）叠在背景之上，天色和草地不动 —— 想看清照片就把特效透明度拖低。

另外两条滑杆管画面本身：**缩放**只做等比放大、人物大小不变；**画面高度**只动纵向比例，横向宽度不动，用来适配不同比例的屏幕。

### 主屏和锁屏各玩各的

两面用各自的快照，可以锁屏放雪景、桌面放晴天。选「两面」则保持一致。改了草稿不会影响桌面，点「设为壁纸」才生效。

### 液态玻璃界面

面板后面是实时模糊的场景，不是伪造的毛玻璃。主题色 7 套预设（极光绿 / 冰蓝 / 晨橙 / 樱粉 / 紫罗兰 / 青碧 / 流沙金）加一根自定义色相条，选中药丸、底栏、主按钮都跟着变色。

### 壁纸帧率三档

- **60 帧** —— 雨丝和人物走动最顺，持续重绘整屏 shader，费电
- **30 帧** —— 和三星主页一个观感，默认
- **省电 20 帧** —— 云和雾几乎看不出差别，适合常年挂着

### 降雨提醒

按未来两小时的分钟级降水预报，只在「现在没下、待会儿要下」的时候发一条，同一场雨不重复。判定刻意收窄，宁可少提醒也不天天误报。需要通知权限。

### 三星天气资源在线更新

三星天气每次升级都可能换掉画面素材，这个 App 能自动识别你手机上的三星天气版本，下载与之匹配的资源包 —— 不用等 App 更新。

资源清单走 Ed25519 签名校验，资源包本身校验 SHA-256 和大小，解压带路径越界防护。没有匹配的资源包时用内置画面，不会因为更新失败白屏。设置页可以看当前天气版本和当前画面版本，也能手动检查。

### 其它

- **长按图标** —— 任意场景 / 设置 / 立即同步，三个快捷方式
- **应用内检查更新** —— 下载后直接拉起安装
- **中英双语** —— 跟随系统语言，含港台回退
- **纯本地** —— 不联网也能跑，除天气和资源更新

<div align="center">
<img src="docs/screenshots/4.jpg" width="29%" alt="设置" />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="docs/screenshots/5.jpg" width="29%" alt="关于" />

<sub>设置 · 关于</sub>
</div>

---

## 安装

**[→ 下载最新版](https://github.com/laobaibaibai-maker/SamsungWeatherWallpaper-Release/releases/latest)**　装 `SamsungWeatherWallpaper.apk` 就行。

- **不需要 root** —— 不是 Magisk / LSPosed 模块，就是个普通 App
- **Android 13 及以上** —— AGSL 着色器是这个版本才有的
- **建议给定位权限** —— 不给就只能手选场景

装完在桌面长按：壁纸和样式 → 动态壁纸 → 三星天气壁纸。

---

## 说明

| 项 | 值 |
| --- | --- |
| 包名 | `com.laobai.samsungweather` |
| 当前版本 | 1.0.6（versionCode 8） |
| 最低系统 | Android 13（API 33） |
| 目标系统 | Android 16（API 36） |
| 体积 | 约 17.6 MB |
| 素材来源 | One UI 8.5 三星天气壁纸拆解，AGSL RuntimeShader 实时绘制 |

**已知限制**

- 画面素材版权归三星所有，本项目只做拆解研究与自用，**请勿商用**
- 非官方作品，与三星无任何关联
- 三星天气资源包依赖对应的三星天气版本，跨版本不通用
- 不给定位权限时，只能手选场景，没有实时天气

**版本记录**

- `1.0.6` —— 新增三星天气资源在线更新；全量中英双语（设置页、天气名、主题色名全部跟随系统语言）

---

作者：老白白白 · 酷安 / 小红书同名
