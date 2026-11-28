<div align="center">

# 加州地震查看器 · California Quake Viewer

实时地震情报 · 推定烈度地图 · 新地震提醒<br>
Live earthquake bulletins · Estimated intensity map · New-quake alerts

### [▶ 在线打开 / Open live site](https://lyp04.github.io/ca-earthquake-viewer/)

[加州 California](https://lyp04.github.io/ca-earthquake-viewer/#california) ·
[洛杉矶 Los Angeles](https://lyp04.github.io/ca-earthquake-viewer/#los-angeles) ·
[湾区 Bay Area](https://lyp04.github.io/ca-earthquake-viewer/#bay-area)

![加州地震查看器截图 / Screenshot](docs/screenshot.jpg)

</div>

---

## 简介 · Overview

一个参考日本地震情报画面风格设计的网页：深色地图、左侧情报卡片、按城市标出推定烈度、红色 ✕ 标出震源。数据来自 USGS，打开就自动更新。

A web page styled after Japanese earthquake bulletins: dark map, info cards on the left, estimated intensity badges for each city, and a red ✕ at the epicenter. Data comes from the USGS and updates automatically while the page is open.

## 功能 · Features

| | 中文 | English |
|---|---|---|
| ⏱ | **实时数据**：每 15 秒检查新地震，每 60 秒完整刷新；顶部时钟显示上次更新是几秒前 | **Live data**: checks for new quakes every 15 s, full refresh every 60 s; the top clock shows how long ago data was updated |
| 🗾 | **三个地区**：加州全境、洛杉矶周边、旧金山湾区 | **Three regions**: all of California, Los Angeles area, SF Bay Area |
| 🟥 | **推定烈度地图**：地图按城市分块，按烈度上色并标出罗马数字 | **Intensity map**: the map is split by nearest city, colored and labeled by estimated intensity |
| 📋 | **地震情报 / 履历**：时间、地点、震级、深度、海啸信息，以及最近的地震列表 | **Bulletin & history**: time, place, magnitude, depth, tsunami info, plus a list of recent quakes |
| 📈 | **地震活动**：次数统计和震级随时间分布图 | **Activity**: counts and a magnitude-over-time chart |
| 🔔 | **新地震提醒**：自动跳到最新地震、提示音、系统通知（窗口在后台也会弹出） | **Alerts**: jumps to the newest quake, plays a chime, and shows a system notification even in the background |
| ⚙️ | **设置**：最小震级（所有地区共用）、时间范围、太平洋时间 / 本机时间 | **Settings**: minimum magnitude (shared by all regions), time range, Pacific / local time |
| 📱 | 手机上也能用 | Works on phones |

## 烈度说明 · Intensity scale

画面是日式风格，但烈度用的是**美国修正麦加利烈度（MMI，I–X）**，不是日本气象厅震度（0–7）。

The look is Japanese, but intensity uses the **US Modified Mercalli Intensity (MMI, I–X)**, not the JMA shindo scale (0–7).

![II](https://img.shields.io/badge/II-微有感_Weak-2f8fc6)
![III](https://img.shields.io/badge/III-轻微_Weak-38c2a0)
![IV](https://img.shields.io/badge/IV-轻_Light-f4d35e)
![V](https://img.shields.io/badge/V-中等_Moderate-f59b3c)
![VI](https://img.shields.io/badge/VI-强_Strong-e4502e)
![VII](https://img.shields.io/badge/VII-很强_Very_strong-c11f2d)
![VIII+](https://img.shields.io/badge/VIII%2B-严重_Severe-a01a7d)

- **最大烈度 / Max intensity**：USGS 有 [ShakeMap](https://earthquake.usgs.gov/data/shakemap/) 时用实测值；没有时标“推定”，用 Atkinson & Wald (2007) 加州公式按震级、距离、深度估算。
  Uses the ShakeMap value when the USGS has one; otherwise it is marked “estimated” and computed with the Atkinson & Wald (2007) California equation from magnitude, distance and depth.
- **城市烈度 / City intensities**：全部是公式估算，只供参考。
  All estimated with the same equation; for reference only.
- **大致对照 / Rough comparison**：日本震度 4 ≈ MMI V–VI，震度 5 弱 ≈ MMI VII。
  JMA shindo 4 ≈ MMI V–VI, shindo 5-lower ≈ MMI VII.

## 本地运行 · Run locally

整个应用就是一个 `index.html`，不用安装或编译。请用本地服务器打开（需要联网）：

The whole app is one `index.html`, with nothing to install or build. Serve it locally (internet connection needed):

```bash
python3 -m http.server 8765
```

然后打开 / Then open <http://localhost:8765>

> 设置保存在浏览器里，并且按网址分开保存：本地版和 GitHub 版各有一份自己的设置。
> Settings are saved in the browser per address, so the local copy and the GitHub copy each keep their own.

## 技术 · Tech

- 单个 HTML 文件，原生 JavaScript / Single HTML file, plain JavaScript
- [D3.js v7](https://d3js.org/) + [TopoJSON](https://github.com/topojson/topojson-client)
- USGS FDSN 事件接口（完整刷新）+ “过去一小时”汇总数据（快速检查）
  USGS FDSN event API (full refresh) + “past hour” summary feed (fast check)
- GitHub Pages：推送到 `main` 后约一分钟自动更新 / redeploys about a minute after a push to `main`

## 数据来源 · Data sources

- 地震 / Earthquakes：[USGS](https://earthquake.usgs.gov/)
- 城市名称、坐标、人口 / City names, coordinates, population：[GeoNames](https://www.geonames.org/)（CC BY 4.0）。湾区补充了一些城市，人口为约数 / Some extra Bay Area towns were added with approximate populations.

## 重要说明 · Important

> [!WARNING]
> **这不是地震预警。** USGS 一般在地震后几分钟才发布数据。要在摇晃前收到警报，请安装 [MyShake](https://myshake.berkeley.edu/)（手机 / Mac），或打开手机的地震警报 / 紧急警报。
>
> **This is not an earthquake early warning.** The USGS usually publishes data a few minutes after a quake. For alerts before shaking arrives, install [MyShake](https://myshake.berkeley.edu/) (phone / Mac) or turn on your phone’s earthquake / emergency alerts.

- 海啸信息以 [tsunami.gov](https://www.tsunami.gov/) 为准 / For tsunami information, follow [tsunami.gov](https://www.tsunami.gov/).
- 连不上 USGS 时，页面显示加州历史大地震示例，并标明不是实时数据。
  If the USGS can’t be reached, the page shows past California quakes, clearly marked as not live.

## 许可证 · License

代码使用 [MIT 许可证](LICENSE)。内嵌的城市数据仍遵循 GeoNames 的 CC BY 4.0 许可；地震数据来自 USGS。

Code is released under the [MIT License](LICENSE). Embedded city data remains under GeoNames’ CC BY 4.0 license; earthquake data comes from the USGS.
