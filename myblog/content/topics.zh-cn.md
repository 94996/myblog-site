---
title: "专题合集"
layout: "single"
---

<div id="site-stats" class="site-stats">
  <p>我的小窝自上线以来已运行 <strong id="stat-days">—</strong> 天；现已编辑 <strong id="stat-posts">—</strong> 篇文章，撰写了 <strong id="stat-words">—</strong> 字的内容。</p>
  <p>当前所在位置为 <strong id="stat-location">获取中…</strong>，今天的天气状况为 <strong id="stat-weather">获取中…</strong>。</p>
</div>

{{< stats >}}

<script>
(function () {
  // 1. 运行天数
  var start = new Date(2026, 8, 16); // 2026-09-16
  var now = new Date();
  var days = Math.floor((now - start) / 86400000);
  document.getElementById("stat-days").textContent = days;

  // 2. 文章数和字数从 shortcode 读
  var raw = document.querySelector(".site-stats") ? document.querySelector(".site-stats").innerText : "";
  var m = raw.match(/(\d+)\|(\d+)/);
  if (m) {
    document.getElementById("stat-posts").textContent = m[1];
    document.getElementById("stat-words").textContent = m[2];
  }

  // 3. 获取位置和天气
  fetch("https://ipinfo.io/json")
    .then(function (r) { return r.json(); })
    .then(function (loc) {
      var city = loc.city || "未知";
      document.getElementById("stat-location").textContent = city;

      if (!loc.loc) {
        document.getElementById("stat-weather").textContent = "暂无数据";
        return;
      }
      var parts = loc.loc.split(",");
      var lat = parts[0];
      var lon = parts[1];

      return fetch(
        "https://api.open-meteo.com/v1/forecast?latitude=" + lat +
        "&longitude=" + lon + "&current=temperature_2m,weather_code"
      );
    })
    .then(function (r) { return r ? r.json() : null; })
    .then(function (weather) {
      if (!weather || !weather.current) {
        document.getElementById("stat-weather").textContent = "暂无数据";
        return;
      }
      var code = weather.current.weather_code;
      var temp = weather.current.temperature_2m;
      var descMap = {
        0: "晴", 1: "晴间多云", 2: "多云", 3: "阴",
        45: "雾", 48: "雾凇",
        51: "小毛毛雨", 53: "毛毛雨", 55: "大毛毛雨",
        61: "小雨", 63: "中雨", 65: "大雨",
        71: "小雪", 73: "中雪", 75: "大雪",
        80: "小阵雨", 81: "阵雨", 82: "强阵雨",
        95: "雷雨", 96: "雷雨伴冰雹", 99: "强雷雨伴冰雹"
      };
      var desc = descMap[code] || "未知";
      document.getElementById("stat-weather").textContent = desc + " " + temp + "°C";
    })
    .catch(function () {
      document.getElementById("stat-location").textContent = "未知";
      document.getElementById("stat-weather").textContent = "获取失败";
    });
})();
</script>

## 专题列表

- **随笔与思考**：记录日常观察、阅读笔记与慢速写作的思考。
- **技术折腾**：整理博客搭建、Hugo、Markdown 与前端相关的实践记录。
- **[阅读书单](/books/)**：把值得反复阅读的书籍和摘录整理出来，持续更新。

## 网页小工具

- **[Markdown 编辑器](/markdown/)**：在线 Markdown 编辑器，支持实时预览、深浅色跟随与导入文件。
