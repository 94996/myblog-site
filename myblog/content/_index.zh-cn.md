---
title: " "
description: "极简双语 Hugo 写作模板，为长读、慢写而生"
---

{{< random-quote >}}
行动是破除恐惧的唯一方式
完成比完美更重要
慢慢来，比较快
先写下来，再谈意义
记录本身，就是对遗忘的抵抗
日拱一卒，功不唐捐
把时间花在长期有价值的事上
想都是问题，做才是答案
阅读是随身携带的避难所
用输出倒逼输入
保持好奇，持续记录
但行好事，莫问前程
写作是思考的延长线
种一棵树最好的时间是十年前，其次是现在
不驰于空想，不骛于虚声
认真生活，顺手记录
在长读与慢写里，安放注意力
把复杂的事做简单，把简单的事做长久
允许自己慢慢来，但不要停下来
每一次记录，都在为未来存档
长期主义者的日常：读一点，写一点
{{< /random-quote >}}

<div class="itab-search-wrap" id="itabSearch">
<form class="search" id="searchForm" autocomplete="off">
<button type="button" class="mode-btn" id="modeBtn" aria-label="切换站内外搜索">站外</button>
<input id="q" type="text" spellcheck="false" placeholder="搜索全网内容…" aria-label="搜索" />
<div class="engine-wrap" id="engineWrap">
<button type="button" class="engine" id="engineBtn" title="点击切换搜索引擎">百度</button>
</div>
<button type="submit" class="search-btn">Search</button>
</form>
</div>

<style>
  .itab-search-wrap {
    --accent: #9f4335;
    --web-soft: rgba(59, 130, 246, 0.22);
    --web-color: #ffffff;
    --site-soft: rgba(62, 92, 71, 0.24);
    --site-color: #ffffff;
    --ink: #24211d;
    --ink-strong: #141210;
    --ink-2: #71685e;
    --faint: #978d80;
    --line: #d9d2c7;
    --line-focus: #c7bfb2;
    --card: #fffefc;
    --btn-bg: #f3ede3;
    --btn-border: #cfc6b8;
    --btn-text: #24211d;
    --white-glow: 0 0 6px rgba(255, 255, 255, 0.95), inset 0 0 1px rgba(0, 0, 0, 0.06);
    --white-glow-focus: 0 0 9px rgba(255, 255, 255, 1), inset 0 0 1px rgba(0, 0, 0, 0.08);
    width: 100%;
    margin: 14px 0 22px;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
  }
  html[data-theme="dark"] .itab-search-wrap {
    --accent: #de7a68;
    --web-soft: rgba(96, 165, 250, 0.24);
    --web-color: #ffffff;
    --site-soft: rgba(143, 179, 154, 0.24);
    --site-color: #ffffff;
    --ink: #e6dfd5;
    --ink-strong: #f3eee7;
    --ink-2: #a09689;
    --faint: #7f7569;
    --line: rgba(255, 255, 255, 0.16);
    --line-focus: rgba(255, 255, 255, 0.32);
    --card: #26221e;
    --btn-bg: #332e28;
    --btn-border: #4c443b;
    --btn-text: #d8d1c7;
    --white-glow: 0 0 8px rgba(255, 255, 255, 0.14), inset 0 0 1px rgba(255, 255, 255, 0.20);
    --white-glow-focus: 0 0 12px rgba(255, 255, 255, 0.22), inset 0 0 1px rgba(255, 255, 255, 0.32);
  }
  @media (prefers-color-scheme: dark) {
    html:not([data-theme="light"]) .itab-search-wrap {
      --accent: #de7a68;
      --web-soft: rgba(96, 165, 250, 0.24);
      --web-color: #ffffff;
      --site-soft: rgba(143, 179, 154, 0.24);
      --site-color: #ffffff;
      --ink: #e6dfd5;
      --ink-strong: #f3eee7;
      --ink-2: #a09689;
      --faint: #7f7569;
      --line: rgba(255, 255, 255, 0.16);
      --line-focus: rgba(255, 255, 255, 0.32);
      --card: #26221e;
      --btn-bg: #332e28;
      --btn-border: #4c443b;
      --btn-text: #d8d1c7;
      --white-glow: 0 0 8px rgba(255, 255, 255, 0.14), inset 0 0 1px rgba(255, 255, 255, 0.20);
      --white-glow-focus: 0 0 12px rgba(255, 255, 255, 0.22), inset 0 0 1px rgba(255, 255, 255, 0.32);
    }
  }
  .itab-search-wrap *,
  .itab-search-wrap *::before,
  .itab-search-wrap *::after {
    box-sizing: border-box;
  }
  .itab-search-wrap .search {
    display: flex;
    align-items: center;
    width: 100%;
    height: 42px;
    padding: 0 6px 0 10px;
    background: var(--card) !important;
    border: 1px solid var(--line) !important;
    border-radius: 10px;
    box-shadow: var(--white-glow) !important;
    transition: border-color 0.16s ease, box-shadow 0.16s ease, background 0.16s ease;
  }
  .itab-search-wrap .search:focus-within {
    border-color: var(--line-focus) !important;
    box-shadow: var(--white-glow-focus) !important;
    background: var(--card) !important;
  }
  /* 站外/站内：粗体方正白字 + 淡蓝/淡绿底 */
  .itab-search-wrap .mode-btn {
    flex: none;
    height: 26px;
    padding: 0 10px;
    border: 1px solid transparent;
    border-radius: 6px;
    background: var(--web-soft);
    color: var(--web-color);
    font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "HarmonyOS Sans SC", "Microsoft YaHei", "Noto Sans SC", sans-serif;
    font-size: 12.5px;
    font-weight: 800;
    line-height: 1;
    letter-spacing: 0.02em;
    cursor: pointer;
    white-space: nowrap;
    box-shadow: none;
    text-shadow: 0 1px 1px rgba(0, 0, 0, 0.18);
    transition: background 0.15s ease, filter 0.15s ease;
  }
  .itab-search-wrap .mode-btn:hover {
    filter: brightness(1.08);
  }
  .itab-search-wrap .mode-btn.is-site {
    background: var(--site-soft);
    color: var(--site-color);
  }
  .itab-search-wrap .search input {
    flex: 1;
    min-width: 0;
    height: 100%;
    padding: 0 8px;
    border: none !important;
    box-shadow: none !important;
    outline: none;
    background: transparent !important;
    font-size: 14px;
    color: var(--ink-strong) !important;
  }
  .itab-search-wrap .search input::placeholder {
    color: var(--faint);
    opacity: 0.9;
  }
  .itab-search-wrap .engine-wrap {
    flex: none;
    display: flex;
    align-items: center;
    padding-left: 8px;
    border-left: 1px solid var(--line);
  }
  .itab-search-wrap .engine-wrap[hidden] {
    display: none !important;
  }
  .itab-search-wrap .engine {
    border: none;
    background: transparent;
    padding: 0 8px;
    height: 26px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    font-weight: 600;
    color: var(--ink-2) !important;
    cursor: pointer;
    border-radius: 6px;
    white-space: nowrap;
    box-shadow: none;
    transition: background 0.15s ease, color 0.15s ease;
  }
  .itab-search-wrap .engine:hover {
    color: var(--ink-strong) !important;
    background: var(--btn-bg) !important;
  }
  /* Search 按钮：与外边框一致的微弱白光 */
  .itab-search-wrap .search-btn {
    flex: none;
    height: 26px;
    padding: 0 12px;
    margin-left: 4px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    border: 1px solid var(--btn-border) !important;
    border-radius: 6px;
    background: var(--btn-bg) !important;
    color: var(--btn-text) !important;
    font-family: inherit !important;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: -0.01em;
    cursor: pointer;
    box-shadow: var(--white-glow) !important;
    transition: background 0.15s ease, border-color 0.15s ease, color 0.15s ease, box-shadow 0.15s ease;
    white-space: nowrap;
  }
  .itab-search-wrap .search-btn:hover {
    border-color: var(--accent) !important;
    color: var(--accent) !important;
    box-shadow: var(--white-glow-focus) !important;
  }
  .itab-search-wrap .search-btn:active {
    background: var(--line) !important;
  }
  @media (max-width: 768px) {
    .itab-search-wrap {
      margin: 12px 0 18px;
    }
    .itab-search-wrap .search {
      height: 38px;
      border-radius: 8px;
      padding: 0 5px 0 7px;
    }
    .itab-search-wrap .search input {
      font-size: 13px;
      padding: 0 6px;
    }
    .itab-search-wrap .mode-btn {
      height: 24px;
      padding: 0 8px;
      font-size: 11.5px;
    }
    .itab-search-wrap .engine-wrap {
      padding-left: 6px;
    }
    .itab-search-wrap .engine {
      height: 24px;
      padding: 0 6px;
      font-size: 11.5px;
    }
    .itab-search-wrap .search-btn {
      height: 24px;
      padding: 0 9px;
      font-size: 11.5px;
      margin-left: 3px;
    }
  }
</style>

<script>
(function () {
  "use strict";
  var root = document.getElementById("itabSearch");
  if (!root || root.dataset.hsInit === "1") return;
  root.dataset.hsInit = "1";
  var form = document.getElementById("searchForm");
  var input = document.getElementById("q");
  var modeBtn = document.getElementById("modeBtn");
  var engineBtn = document.getElementById("engineBtn");
  var engineWrap = document.getElementById("engineWrap");
  var mode = "web";
  var externalIdx = 0;
  var EXTERNAL_ENGINES = [
    { name: "百度", url: "https://www.baidu.com/s?wd=" },
    { name: "必应", url: "https://www.bing.com/search?q=" },
    { name: "Google", url: "https://www.google.com/search?q=" }
  ];
  var PLACEHOLDERS = {
    web: "搜索全网内容…",
    site: "搜索站内文章、笔记…"
  };
  function syncUI() {
    if (!modeBtn) return;
    var isSite = mode === "site";
    modeBtn.textContent = isSite ? "站内" : "站外";
    modeBtn.classList.toggle("is-site", isSite);
    if (input) input.placeholder = PLACEHOLDERS[mode];
    if (engineWrap) engineWrap.hidden = isSite;
    if (engineBtn) {
      engineBtn.textContent = EXTERNAL_ENGINES[externalIdx].name;
    }
  }
  function openSiteSearch(q) {
    var trigger = null;
    var candidates = document.querySelectorAll('button, a, [role="button"]');
    for (var i = 0; i < candidates.length; i++) {
      var el = candidates[i];
      if (el.closest("#itabSearch")) continue;
      var text = ((el.getAttribute("aria-label") || "") + " " + (el.getAttribute("title") || "") + " " + (el.id || "") + " " + String(el.className || "")).toLowerCase();
      if (text.indexOf("search") !== -1 || text.indexOf("搜索") !== -1) {
        trigger = el;
        break;
      }
    }
    if (trigger) {
      trigger.click();
      var tries = 0;
      var timer = setInterval(function () {
        tries++;
        var modalInput = null;
        var inputs = document.querySelectorAll('input[type="search"], input[type="text"], input:not([type])');
        for (var j = 0; j < inputs.length; j++) {
          var inp = inputs[j];
          if (inp.closest("#itabSearch")) continue;
          if (inp.offsetParent !== null) {
            modalInput = inp;
            break;
          }
        }
        if (modalInput) {
          clearInterval(timer);
          modalInput.value = q;
          modalInput.dispatchEvent(new Event("input", { bubbles: true }));
          modalInput.focus();
        } else if (tries >= 12) {
          clearInterval(timer);
          window.location.href = "/search/?q=" + encodeURIComponent(q);
        }
      }, 50);
      return;
    }
    window.location.href = "/search/?q=" + encodeURIComponent(q);
  }
  function submitSearch() {
    var q = (input && input.value || "").trim();
    if (!q) {
      if (input) input.focus();
      return;
    }
    if (/^https?:\/\//i.test(q) || /^[\w-]+(\.[\w-]+)+([/?#].*)?$/.test(q)) {
      window.open(/^https?:\/\//i.test(q) ? q : "https://" + q, "_blank", "noopener,noreferrer");
      return;
    }
    if (mode === "web") {
      window.open(EXTERNAL_ENGINES[externalIdx].url + encodeURIComponent(q), "_blank", "noopener,noreferrer");
    } else {
      openSiteSearch(q);
    }
  }
  if (modeBtn) {
    modeBtn.addEventListener("click", function () {
      mode = mode === "web" ? "site" : "web";
      syncUI();
      if (input) input.focus();
    });
  }
  if (engineBtn) {
    engineBtn.addEventListener("click", function () {
      externalIdx = (externalIdx + 1) % EXTERNAL_ENGINES.length;
      syncUI();
    });
  }
  if (form) {
    form.addEventListener("submit", function (e) {
      e.preventDefault();
      submitSearch();
    });
  }
  if (input) {
    input.addEventListener("keydown", function (e) {
      if (e.key === "Escape") {
        input.value = "";
        input.blur();
      }
    });
  }
  syncUI();
})();
</script>

### 这里会有些什么内容呢？

- **阅读笔记** — 读过的好书与摘录，阅之随心，于此留迹，对抗遗忘。
- **日常随笔** — 工作与生活的点滴记录，用来存放走过的痕迹。
- **技术折腾** — 折腾博客、网站，以及其他自己感兴趣的事物。
