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
    <input id="q" type="text" spellcheck="false" placeholder="搜索站内文章、笔记…" aria-label="搜索" />
    <div class="engine-wrap">
      <button type="button" class="engine active" data-mode="site">站内</button>
      <button type="button" class="engine" data-mode="web">站外</button>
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
    --search-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
    --search-focus-shadow: 0 4px 20px rgba(159, 67, 53, 0.12);

    width: 100%;
    margin: 16px 0 24px;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
      "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
  }

  html[data-theme="dark"] .itab-search-wrap {
    --ink: #e8eaed;
    --ink-2: #a09689;
    --line: #4a4d52;
    --card: #2d2f31;
    --search-shadow: 0 2px 12px rgba(0, 0, 0, 0.25);
    --search-focus-shadow: 0 4px 20px rgba(222, 122, 104, 0.16);
  }

  @media (prefers-color-scheme: dark) {
    html:not([data-theme="light"]) .itab-search-wrap {
      --ink: #e8eaed;
      --ink-2: #a09689;
      --line: #4a4d52;
      --card: #2d2f31;
      --search-shadow: 0 2px 12px rgba(0, 0, 0, 0.25);
      --search-focus-shadow: 0 4px 20px rgba(222, 122, 104, 0.16);
    }
  }

  .itab-search-wrap *,
  .itab-search-wrap *::before,
  .itab-search-wrap *::after {
    box-sizing: border-box;
  }

  /* 搜索框主体：参考 iTab 的 50px 高 + 16px 圆角 + 柔光 */
  .itab-search-wrap .search {
    display: flex;
    align-items: center;
    width: 100%;
    height: 50px;
    padding: 0 8px 0 24px;
    background: var(--card) !important;
    border: 1px solid transparent !important;
    border-radius: 16px;
    box-shadow: var(--search-shadow);
    transition: all 0.3s ease;
  }

  .itab-search-wrap .search:focus-within {
    box-shadow: var(--search-focus-shadow);
    background: var(--card) !important;
  }

  .itab-search-wrap .search input {
    flex: 1;
    min-width: 0;
    height: 100%;
    border: none !important;
    box-shadow: none !important;
    outline: none;
    background: transparent !important;
    font-size: 15px;
    color: var(--ink) !important;
    padding: 0 8px 0 0;
  }

  .itab-search-wrap .search input::placeholder {
    color: var(--ink-2);
    opacity: 0.62;
  }

  /* 站内 / 站外模式切换：左侧分隔线 */
  .itab-search-wrap .engine-wrap {
    flex: none;
    display: flex;
    align-items: center;
    gap: 2px;
    padding-left: 12px;
    border-left: 1px solid var(--line);
  }

  .itab-search-wrap .engine {
    border: none;
    background: transparent;
    padding: 0 10px;
    height: 28px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 13px;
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

  .itab-search-wrap .engine.active {
    color: var(--accent) !important;
    background: rgba(159, 67, 53, 0.1) !important;
  }

  /* 苹果风 Search 按钮 */
  .itab-search-wrap .search-btn {
    flex: none;
    height: 28px;
    padding: 0 14px;
    margin-left: 6px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    border: 1px solid #c0c0c0 !important;
    border-radius: 6px;
    background: linear-gradient(to bottom, #ffffff 0%, #f2f2f2 100%) !important;
    color: #111111 !important;
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI",
      Roboto, Helvetica, Arial, sans-serif !important;
    font-size: 12.5px;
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

  /* 深色模式按钮与悬停 */
  html[data-theme="dark"] .itab-search-wrap .search-btn,
  html[data-theme="dark"] .itab-search-wrap .engine.active,
  html[data-theme="dark"] .itab-search-wrap .engine:hover {
    border-color: #555555 !important;
  }

  html[data-theme="dark"] .itab-search-wrap .search-btn {
    background: linear-gradient(to bottom, #4a4a4a 0%, #333333 100%) !important;
    color: #e0e0e0 !important;
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1), 0 1px 2px rgba(0, 0, 0, 0.4) !important;
  }

  html[data-theme="dark"] .itab-search-wrap .engine:hover,
  html[data-theme="dark"] .itab-search-wrap .engine.active {
    color: #de7a68 !important;
    background: rgba(222, 122, 104, 0.14) !important;
  }

  @media (prefers-color-scheme: dark) {
    html:not([data-theme="light"]) .itab-search-wrap .search-btn {
      border-color: #555555 !important;
      background: linear-gradient(to bottom, #4a4a4a 0%, #333333 100%) !important;
      color: #e0e0e0 !important;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1), 0 1px 2px rgba(0, 0, 0, 0.4) !important;
    }

    html:not([data-theme="light"]) .itab-search-wrap .engine:hover,
    html:not([data-theme="light"]) .itab-search-wrap .engine.active {
      color: #de7a68 !important;
      background: rgba(222, 122, 104, 0.14) !important;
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

  /* 手机端适配 */
  @media (max-width: 768px) {
    .itab-search-wrap {
      margin: 12px 0 20px;
    }

    .itab-search-wrap .search {
      height: 46px;
      border-radius: 12px;
      padding-left: 16px;
    }

    .itab-search-wrap .search input {
      font-size: 14px;
    }

    .itab-search-wrap .engine-wrap {
      padding-left: 8px;
    }

    .itab-search-wrap .engine {
      height: 26px;
      padding: 0 8px;
      font-size: 12px;
    }

    .itab-search-wrap .search-btn {
      height: 26px;
      padding: 0 10px;
      font-size: 12px;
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
  var modeBtns = root.querySelectorAll(".engine");
  var mode = "site";

  var EXTERNAL_ENGINES = [
    { name: "百度", url: "https://www.baidu.com/s?wd=" },
    { name: "必应", url: "https://www.bing.com/search?q=" },
    { name: "Google", url: "https://www.google.com/search?q=" }
  ];
  var externalIdx = 0;

  var PLACEHOLDERS = {
    site: "搜索站内文章、笔记…",
    web: "输入关键词，回车使用全网搜索…"
  };

  function setMode(next) {
    mode = next;
    modeBtns.forEach(function (btn) {
      btn.classList.toggle("active", btn.dataset.mode === next);
    });
    if (input) input.placeholder = PLACEHOLDERS[next] || "";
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

    // 输入网址或域名时直接跳转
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

  modeBtns.forEach(function (btn) {
    btn.addEventListener("click", function () {
      var target = btn.dataset.mode;
      if (target === "web" && mode === "web") {
        // 已在站外模式时再点一次“站外”，切换搜索引擎
        externalIdx = (externalIdx + 1) % EXTERNAL_ENGINES.length;
        btn.textContent = "站外·" + EXTERNAL_ENGINES[externalIdx].name;
      } else {
        setMode(target);
        if (target === "web") {
          btn.textContent = "站外·" + EXTERNAL_ENGINES[externalIdx].name;
        } else {
          var webBtn = root.querySelector('[data-mode="web"]');
          if (webBtn) webBtn.textContent = "站外";
        }
      }
      if (input) input.focus();
    });
  });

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

  setMode("site");
})();
</script>

### 这里会有些什么内容呢？

- **阅读笔记** — 读过的好书与摘录，阅之随心，于此留迹，对抗遗忘。
- **日常随笔** — 工作与生活的点滴记录，用来存放走过的痕迹。
- **技术折腾** — 折腾博客、网站，以及其他自己感兴趣的事物。
