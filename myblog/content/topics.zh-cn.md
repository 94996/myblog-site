---
title: "专题合集"
layout: "single"
---

<div id="site-stats" class="site-stats">
  <p>我的小窝自上线以来已运行 <strong id="stat-days">—</strong> 天；现已编辑 <strong id="stat-posts">—</strong> 篇文章，撰写了 <strong id="stat-words">—</strong> 字的内容。当前所在位置为 <strong id="stat-location">获取中…</strong>，今天的天气状况为 <strong id="stat-weather">获取中…</strong>，温度为 <strong id="stat-temp">获取中…</strong>，当前使用的设备为 <strong id="stat-device">获取中…</strong>。</p>
</div>

<script>
(function () {
  // 1. 运行天数：从 2026-09-16 起算
  var start = new Date(2026, 8, 16);
  var days = Math.floor((new Date() - start) / 86400000);
  var daysEl = document.getElementById("stat-days");
  if (daysEl) daysEl.textContent = days;

  // 2. 文章数量和字数（由 Hugo 注入）
  var postsEl = document.getElementById("stat-posts");
  var wordsEl = document.getElementById("stat-words");
  if (postsEl) postsEl.textContent = (typeof window.__SITE_POST_COUNT__ === "number") ? window.__SITE_POST_COUNT__ : 1;
  if (wordsEl) wordsEl.textContent = (typeof window.__SITE_WORD_COUNT__ === "number") ? window.__SITE_WORD_COUNT__ : 0;

  // 3. 当前设备
  function getDevice() {
    var ua = navigator.userAgent || "";
    var os = "未知设备";
    if (/Windows NT 10\.0/i.test(ua)) os = "Windows 10/11";
    else if (/Windows NT/i.test(ua)) os = "Windows";
    else if (/iPhone/i.test(ua)) os = "iPhone";
    else if (/iPad/i.test(ua)) os = "iPad";
    else if (/Android/i.test(ua)) os = "Android";
    else if (/HarmonyOS/i.test(ua)) os = "HarmonyOS";
    else if (/Mac OS X/i.test(ua)) os = "macOS";
    else if (/Linux/i.test(ua)) os = "Linux";

    var browser = "未知浏览器";
    if (/MicroMessenger/i.test(ua)) browser = "微信";
    else if (/Edg\//i.test(ua)) browser = "Edge";
    else if (/QQ\//i.test(ua)) browser = "QQ浏览器";
    else if (/Quark/i.test(ua)) browser = "夸克";
    else if (/UCBrowser/i.test(ua)) browser = "UC浏览器";
    else if (/Chrome\//i.test(ua) && !/Edg|OPR/i.test(ua)) browser = "Chrome";
    else if (/Firefox\//i.test(ua)) browser = "Firefox";
    else if (/Safari\//i.test(ua)) browser = "Safari";

    return os + " · " + browser;
  }
  var deviceEl = document.getElementById("stat-device");
  if (deviceEl) deviceEl.textContent = getDevice();

  // 4. 位置和天气
  var cityMap = {
    Shanghai: "上海", Beijing: "北京", Tianjin: "天津", Chongqing: "重庆",
    Guangzhou: "广州", Shenzhen: "深圳", Hangzhou: "杭州", Nanjing: "南京",
    Suzhou: "苏州", Chengdu: "成都", Wuhan: "武汉", Changsha: "长沙",
    Xiamen: "厦门", Qingdao: "青岛", Zhengzhou: "郑州", Shenyang: "沈阳",
    Harbin: "哈尔滨", "Xi'an": "西安", Hefei: "合肥", Kunming: "昆明",
    Guiyang: "贵阳", Nanning: "南宁", Haikou: "海口", Lanzhou: "兰州",
    Urumqi: "乌鲁木齐", "Hong Kong": "香港", Macau: "澳门", Taipei: "台北",
    Tokyo: "东京", Seoul: "首尔", Singapore: "新加坡", London: "伦敦",
    "New York": "纽约", Paris: "巴黎", "San Francisco": "旧金山"
  };

  function setLocation(text) {
    var el = document.getElementById("stat-location");
    if (el) el.textContent = text || "未知";
  }

  function fetchWeatherByCoords(lat, lon) {
    return fetch("https://api.open-meteo.com/v1/forecast?latitude=" + lat + "&longitude=" + lon + "&current=temperature_2m,weather_code")
      .then(function (r) { return r.json(); });
  }

  function renderWeather(w) {
    if (!w || !w.current) return;
    var map = {
      0: "晴", 1: "晴间多云", 2: "多云", 3: "阴",
      45: "雾", 48: "雾凇", 51: "小毛毛雨", 53: "毛毛雨", 55: "大毛毛雨",
      61: "小雨", 63: "中雨", 65: "大雨", 71: "小雪", 73: "中雪", 75: "大雪",
      80: "小阵雨", 81: "阵雨", 82: "强阵雨", 95: "雷雨", 96: "雷雨伴冰雹", 99: "强雷雨伴冰雹"
    };
    var desc = map[w.current.weather_code] || "未知";
    var temp = w.current.temperature_2m;
    var weatherEl = document.getElementById("stat-weather");
    var tempEl = document.getElementById("stat-temp");
    if (weatherEl) weatherEl.textContent = desc;
    if (tempEl) tempEl.textContent = (temp !== undefined && temp !== null ? temp : "—") + "°C";
  }

  Promise.all([
    fetch("https://ipinfo.io/json").then(function (r) { return r.json(); }).catch(function () { return null; }),
    fetch("https://ip.useragentinfo.com/json").then(function (r) { return r.json(); }).catch(function () { return null; })
  ]).then(function (res) {
    var ipinfo = res[0];
    var cninfo = res[1];

    var city = "";
    if (cninfo && (cninfo.city || cninfo.province)) {
      city = cninfo.city || cninfo.province;
    } else if (ipinfo && ipinfo.city) {
      city = cityMap[ipinfo.city] || ipinfo.city;
    }
    setLocation(city || "未知");

    if (ipinfo && ipinfo.loc) {
      var parts = ipinfo.loc.split(",");
      return fetchWeatherByCoords(parts[0], parts[1]);
    }
    if (city) {
      return fetch("https://geocoding-api.open-meteo.com/v1/search?name=" + encodeURIComponent(city) + "&count=1&language=zh")
        .then(function (r) { return r.json(); })
        .then(function (g) {
          if (g && g.results && g.results[0]) {
            return fetchWeatherByCoords(g.results[0].latitude, g.results[0].longitude);
          }
        });
    }
  }).then(function (weather) {
    if (weather) renderWeather(weather);
    else {
      var wEl = document.getElementById("stat-weather");
      var tEl = document.getElementById("stat-temp");
      if (wEl) wEl.textContent = "未知";
      if (tEl) tEl.textContent = "未知";
    }
  }).catch(function () {
    setLocation("未知");
    var wEl = document.getElementById("stat-weather");
    var tEl = document.getElementById("stat-temp");
    if (wEl) wEl.textContent = "未知";
    if (tEl) tEl.textContent = "未知";
  });
})();
</script>

## 专题列表

- **[主题介绍](/about/)**：关于 Inkstone 主题的细节介绍。
- **[主题演示](/shortcodes-demo/)**：Inkstone 内置全部 shortcode 的实时演示。
- **[标签分类](/taxonomy/)**：把全站所有分类和标签汇总起来，方便浏览。
- **[阅读书单](/books/)**：把值得反复阅读的书籍和摘录整理出来，持续更新。

## 网页小工具

- **[Markdown 编辑器](/markdown/)**：在线 Markdown 编辑器，支持实时预览、深浅色跟随与导入文件。
