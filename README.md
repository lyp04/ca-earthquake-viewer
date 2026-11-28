# 加州地震查看器

实时显示加州地震的网页：在地图上标出震中，估算各城市的摇晃程度（烈度），有新地震时自动跳转、响铃和弹出系统通知。

**在线打开：<https://lyp04.github.io/ca-earthquake-viewer/>**

![加州地震查看器截图](docs/screenshot.jpg)

## 功能

- **实时数据**：资料来自 [USGS](https://earthquake.usgs.gov/earthquakes/map/)。每 15 秒检查一次新地震，每 60 秒完整刷新一次。顶部时钟显示距离上次更新过了多久。
- **三个地区**：加州全境、洛杉矶周边、旧金山湾区。可以直接用链接打开：
  - 加州：[`#california`](https://lyp04.github.io/ca-earthquake-viewer/#california)
  - 洛杉矶：[`#los-angeles`](https://lyp04.github.io/ca-earthquake-viewer/#los-angeles)
  - 湾区：[`#bay-area`](https://lyp04.github.io/ca-earthquake-viewer/#bay-area)
- **烈度地图**：地图按城市分块（每块是离该城市最近的区域，不是官方市界），按估算烈度上色，并标出罗马数字。
- **地震情报和履历**：显示最新地震的时间、地点、震级、深度和海啸信息，下面列出最近的地震，点一下就切换过去。
- **地震活动**：所选时间范围内的地震次数、M3.0 以上次数、最大震级，以及震级随时间的分布图。
- **新地震提醒**：自动显示最新地震、提示音、系统通知（窗口在后台也会弹出），都可以在设置里开关。
- **设置**：最小震级（全部 / 1.0+ / 2.0+ / 2.5+ / 3.0+）、时间范围（24 小时 / 7 天 / 30 天）、时间显示（太平洋时间 / 本机时间）。设置保存在浏览器里。
- 手机上也能用，面板会移到地图下方。

## 烈度说明

烈度使用美国的**修正麦加利烈度（MMI）**，用罗马数字 I–X 表示，不是日本气象厅的震度（0–7）。

- USGS 发布了 [ShakeMap](https://earthquake.usgs.gov/data/shakemap/) 时，“最大烈度”使用 ShakeMap 的数值。
- 没有 ShakeMap 时（大多数小地震），显示“推定”，用 Atkinson & Wald (2007) 的加州公式，根据震级、距离和深度估算。
- 地图上各城市的烈度都是用这个公式估算的，**只供参考**。

## 本地运行

整个应用就是一个 `index.html`，不需要安装或编译。因为要从 USGS 抓数据，请用本地服务器打开，不要直接双击文件：

```bash
python3 -m http.server 8765
```

然后在浏览器打开 <http://localhost:8765>。需要联网（地图库、字体和地震数据都从网上加载）。

## 技术

- 单个 HTML 文件，原生 JavaScript
- [D3.js v7](https://d3js.org/) 画地图和图表，[TopoJSON](https://github.com/topojson/topojson-client) 处理地图边界
- 数据接口：
  - USGS FDSN 事件查询接口（完整刷新）
  - USGS “过去一小时”汇总数据（快速检查新地震）
- 部署在 GitHub Pages，推送到 `main` 分支后自动更新

## 数据来源

- 地震数据：[美国地质调查局（USGS）](https://earthquake.usgs.gov/)
- 城市名称、坐标和人口：[GeoNames](https://www.geonames.org/)（CC BY 4.0）。湾区另外补充了一些城市，人口为约数。

## 重要说明

- **这个页面不是地震预警。** USGS 一般在地震发生几分钟后才发布数据，摇晃时它来不及提醒你。要在摇晃前收到警报，请安装加州官方的 [MyShake](https://myshake.berkeley.edu/)（有手机版和 Mac 版），或打开手机自带的地震警报 / 紧急警报。
- 海啸信息以 [tsunami.gov](https://www.tsunami.gov/) 为准。
- 连不上 USGS 时，页面会显示加州历史大地震示例，并在页面上标明“不是实时数据”。
