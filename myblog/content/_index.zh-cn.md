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

    <div class="engine-wrap">
      <button type="button" class="engine" id="engineBtn" title="点击切换搜索引擎">百度</button>
    </div>

    <button type="submit" class="search-btn">Search</button>
  </form>
</div>

<style>
  .itab-search-wrap {
    --accent: #9f4335;
    --ink: #1f2329;
    --ink-2: #71685e;
    --line: #e3ddd2;
    --card: #fffefc;
    --search-shadow: 0 2px 10px rgba(0, 0, 0, 0.04);
    --search-focus-shadow: 0 4px 18px rgba(159, 67, 53, 0.12);

    width: 100%;
    margin: 14px 0 22px;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
      "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
  }

  html[data-theme="dark"] .itab-search-wrap {
    --ink: #e8eaed;
    --ink-2: #a09689;
    --line: #4a4d52;
    --card: #2d2f31;
    --search-shadow: 0 2px 12px rgba(0, 0, 0, 0.25);
    --search-focus-shadow: 0 4px 18px rgba(222, 122, 104, 0.16);
  }

  @media (prefers-color-scheme: dark) {
    html:not([data-theme="light"]) .itab-search-wrap {
      --ink: #e8eaed;
      --ink-2: #a09689;
      --line: #4a4d52;
      --card: #2d2f31;
      --search-shadow: 0 2px 12px rgba(0, 0, 0, 0.25);
      --search-focus-shadow: 0 4px 18px rgba(222, 122, 104, 0.16);
    }
  }

  .itab-search-wrap *,
  .itab-search-wrap *::before,
  .itab-search-wrap *::after {
    box-sizing: border-box;
  }

  /* 搜索框主体：高度降低为 42px */
  .itab-search-wrap .search {
    display: flex;
    align-items: center;
    width: 100%;
    height: 42px;
    padding: 0 6px 0 10px;
    background: var(--card) !important;
    border: 1px solid transparent !important;
    border-radius: 12px;
    box-shadow: var(--search-shadow);
    transition: all 0.25s ease;
  }

  .itab-search-wrap .search:focus-within {
    box-shadow: var(--search-focus-shadow);
    background: var(--card) !important;
  }

  /* 左侧站外 / 站内切换按钮 */
  .itab-search-wrap .mode-btn {
    flex: none;
    height: 26px;
    padding: 0 9px;
    border: none;
    border-radius: 6px;
    background: rgba(159, 67, 53, 0.1);
    color: var(--accent);
    font-size: 12px;
    font-weight: 600;
    line-height: 1;
    cursor: pointer;
    white-space: nowrap;
    transition: background 0.15s ease, color 0.15s ease;
  }

  .itab-search-wrap .mode-btn:hover {
    background: rgba(159, 67, 53, 0.16);
  }

  .itab-search-wrap .mode-btn.is-site {
    background: rgba(22, 119, 255, 0.12);
    color: #1677ff;
  }

  html[data-theme="dark"] .itab-search-wrap .mode-btn {
    background: rgba(222, 122, 104, 0.16);
    color: #de7a68;
  }

  html[data-theme="dark"] .itab-search-wrap .mode-btn.is-site {
    background: rgba(64, 150, 255, 0.16);
    color: #4096ff;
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
    color: var(--ink) !important;
  }

  .itab-search-wrap .search input::placeholder {
    color: var(--ink-2);
    opacity: 0.62;
  }

  /* 右侧搜索引擎切换 */
  .itab-search-wrap .engine-wrap {
    flex: none;
    display: flex;
    align-items: center;
    padding-left: 8px;
    border-left: 1px solid var(--line);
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
    transition: 0.15s;
  }

  .itab-search-wrap .engine:hover {
    color: var(--accent) !important;
    background: rgba(159, 67, 53, 0.1) !important;
  }

  html[data-theme="dark"] .itab-search-wrap .engine:hover {
    color: #de7a68 !important;
    background: rgba(222, 122, 104, 0.14) !important;
  }

  /* 苹果风 Search 按钮 */
  .itab-search-wrap .search-btn {
    flex: none;
    height: 26px;
    padding: 0 12px;
    margin-left: 4px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    border: 1px solid #c0c0c0 !important;
    border-radius: 6px;
    background: linear-gradient(to bottom, #ffffff 0%, #f2f2f2 100%) !important;
    color: #111111 !important;
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI",
      Roboto, Helvetica, Arial, sans-serif !important;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: -0.01em;
    cursor: pointer;
    box-shadow: inset 0 1px 0 #ffffff, 0 1px 2px rgba(0, 0, 0, 0.05) !important;
    transition: all 0.15s ease;
    white-space: nowrap;
  }

  .itab-search-wrap .search-btn:active {
    background: linear-gradient(to bottom, #e8e8e8 0%, #f2f2f2 100%) !important;
    box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.1) !important;
    transform: translateY(1px);
  }

  html[data-theme="dark"] .itab-search-wrap .search-btn {
    border-color: #555555 !important;
    background: linear-gradient(to bottom, #4a4a4a 0%, #333333 100%) !important;
    color: #e0e0e0 !important;
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1), 0 1px 2px rgba(0, 0, 0, 0.4) !important;
  }

  @media (prefers-color-scheme: dark) {
    html:not([data-theme="light"]) .itab-search-wrap .search-btn {
      border-color: #555555 !important;
      background: linear-gradient(to bottom, #4a4a4a 0%, #333333 100%) !important;
      color: #e0e0e0 !important;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1), 0 1px 2px rgba(0, 0, 0, 0.4) !important;
    }
  }

  @media (hover: hover) and (pointer: fine) {
    .itab-search-wrap .search-btn:hover {
      border-color: #a0a0a0 !important;
    }

    html[data-theme="dark"] .itab-search-wrap .search-btn:hover {
      border-color: #666666 !important;
    }
  }

  /* 手机端进一步压低高度 */
  @media (max-width: 768px) {
    .itab-search-wrap {
      margin: 12px 0 18px;
    }

    .itab-search-wrap .search {
      height: 38px;
      border-radius: 10px;
      padding: 0 5px 0 7px;
    }

    .itab-search-wrap .search input {
      font-size: 13px;
      padding: 0 6px;
    }

    .itab-search-wrap .mode-btn {
      height: 24px;
      padding: 0 7px;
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

  var mode = "web"; // 默认站外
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
    if (engineBtn) {
      engineBtn.textContent = EXTERNAL_ENGINES[externalIdx].name;
      engineBtn.style.opacity = isSite ? "0.45" : "1";
    }
  }

  function openSiteSearch(q) {
    var trigger = null;
    var candidates = document.querySelectorAll('button, a, [role="button"]');

    for (var i = 0; i < candidates.length; i++) {
      var el = candidates[i];
      if (el.closest("#itabSearch")) continue;
      var text = (
        (el.getAttribute("aria-label") || "") + " " +
        (el.getAttribute("title") || "") + " " +
        (el.id || "") + " " +
        String(el.className || "")
      ).toLowerCase();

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
