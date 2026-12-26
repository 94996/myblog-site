---
title: "专题合集"
layout: "single"
---

<div id="site-stats" class="site-stats">
  <p>我的小窝自上线以来已运行 <strong id="stat-days">—</strong> 天；目前已累计撰写 <strong id="stat-posts">—</strong> 篇文章。当前所在位置为 <strong id="stat-location">获取中…</strong>，今天的天气状况为 <strong id="stat-weather">获取中…</strong>。</p>
</div>

<script>
(function () {
  // 1. 运行天数（从 2026-09-16 起算）
  var start = new Date(2026, 8, 16);
  var days = Math.floor((new Date() - start) / 86400000);
  document.getElementById("stat-days").textContent = days;

  // 2. 位置与天气（免 Key 公开 API）
  fetch("https://ipinfo.io/json")
    .then(function (r) { return r.json(); })
    .then(function (loc) {
      document.getElementById("stat-location").textContent = loc.city || "未知";
      if (!loc.loc) return Promise.reject();
      var parts = loc.loc.split(",");
      return fetch(
        "https://api.open-meteo.com/v1/forecast?latitude=" + parts[0] +
        "&longitude=" + parts[1] + "&current=temperature_2m,weather_code"
      );
    })
    .then(function (r) { return r.json(); })
    .then(function (w) {
      var map = {
        0: "晴", 1: "晴间多云", 2: "多云", 3: "阴",
        45: "雾", 48: "雾凇", 51: "小毛毛雨", 53: "毛毛雨", 55: "大毛毛雨",
        61: "小雨", 63: "中雨", 65: "大雨", 71: "小雪", 73: "中雪", 75: "大雪",
        80: "小阵雨", 81: "阵雨", 82: "强阵雨", 95: "雷雨", 96: "雷雨伴冰雹", 99: "强雷雨伴冰雹"
      };
      var desc = map[w.current.weather_code] || "未知";
      document.getElementById("stat-weather").textContent = desc + " " + w.current.temperature_2m + "°C";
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
