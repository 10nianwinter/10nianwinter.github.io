# 10nianwinter.github.io
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>背股 - 短线复盘记忆App</title>
<style>
  :root {
    --bg: #0b0f14;
    --card: #141b24;
    --card-2: #1a232e;
    --border: #232f3e;
    --text: #e6edf3;
    --muted: #7d8da1;
    --red: #ff4d6d;
    --green: #28b485;
    --green-bg: #14352b;
    --green-text: #4cd4b0;
    --gold: #e5a952;
    --gold-bg: #362815;
    --btn-brown: #5a3e1b;
    --btn-brown-border: #8a6028;
  }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  body {
    margin: 0;
    background: #05080c;
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", Roboto, sans-serif;
    display: flex;
    justify-content: center;
    min-height: 100vh;
  }
  .app {
    width: 100%;
    max-width: 430px;
    background: var(--bg);
    min-height: 100vh;
    position: relative;
    padding-bottom: 74px;
    overflow-x: hidden;
  }
  .hidden { display: none !important; }

  /* 顶部栏 */
  .topbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 18px 16px 12px;
    position: sticky;
    top: 0;
    background: rgba(11, 15, 20, 0.94);
    backdrop-filter: blur(8px);
    z-index: 20;
  }
  .topbar h1 { margin: 0; font-size: 22px; font-weight: 800; letter-spacing: 0.5px; }
  .date-picker {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 14px;
    color: var(--muted);
  }
  .date-picker span { color: #9fb0c3; }
  .icon-btn {
    background: var(--card);
    border: 1px solid var(--border);
    color: var(--text);
    width: 30px; height: 30px;
    border-radius: 8px;
    display: inline-flex; align-items: center; justify-content: center;
    cursor: pointer;
  }

  /* 通用胶囊与卡片 */
  .section-pad { padding: 0 14px; }
  .pill-row {
    display: flex;
    gap: 8px;
    overflow-x: auto;
    padding: 4px 14px 10px;
    scrollbar-width: none;
  }
  .pill-row::-webkit-scrollbar { display: none; }
  .pill {
    background: var(--card);
    border: 1px solid var(--border);
    color: #9fb0c3;
    padding: 7px 14px;
    border-radius: 10px;
    font-size: 13px;
    white-space: nowrap;
    cursor: pointer;
    transition: 0.15s;
  }
  .pill.active {
    background: var(--green-bg);
    border-color: #236b54;
    color: var(--green-text);
    font-weight: 600;
  }
  .stat-box {
    margin: 6px 14px 12px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    padding: 14px 8px;
    text-align: center;
  }
  .stat-item .label { font-size: 12px; color: var(--muted); margin-bottom: 6px; }
  .stat-item .val { font-size: 20px; font-weight: 800; font-variant-numeric: tabular-nums; }
  .val.red { color: var(--red); }
  .val.gold { color: var(--gold); }

  /* 二级Tab */
  .seg-tabs {
    margin: 6px 14px;
    background: var(--card);
    border-radius: 10px;
    padding: 4px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    border: 1px solid var(--border);
  }
  .seg-tab {
    text-align: center;
    padding: 8px 0;
    font-size: 13px;
    color: var(--muted);
    border-radius: 8px;
    cursor: pointer;
  }
  .seg-tab.active {
    background: var(--green-bg);
    color: var(--green-text);
    font-weight: 600;
  }

  /* 筛选行 */
  .filter-row {
    display: flex;
    gap: 8px;
    padding: 8px 14px;
    align-items: center;
  }
  .select-box {
    flex: 1;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 10px 12px;
    font-size: 14px;
    color: var(--text);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .small-btn {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 10px 12px;
    font-size: 13px;
    color: #b8c7d9;
    white-space: nowrap;
    cursor: pointer;
  }

  /* 题材分组列表 */
  .group-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 14px 14px 8px;
    font-size: 16px;
    font-weight: 700;
  }
  .group-title {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .group-title::before {
    content: "";
    width: 4px; height: 16px;
    background: var(--green-text);
    border-radius: 2px;
  }
  .group-count { font-size: 12px; color: var(--muted); font-weight: 400; }

  .stock-list-card {
    margin: 0 14px 14px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    overflow: hidden;
  }
  .stock-row {
    padding: 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid #1e2835;
    cursor: pointer;
  }
  .stock-row:last-child { border-bottom: none; }
  .stock-row-left { width: 32%; }
  .stock-name { font-size: 16px; font-weight: 700; margin-bottom: 4px; }
  .stock-code { font-size: 12px; color: var(--muted); }
  .stock-row-mid { flex: 1; padding: 0 10px; }
  .tag-line { font-size: 12px; color: var(--green-text); margin-bottom: 4px; }
  .sub-line { font-size: 12px; color: #9fb0c3; line-height: 1.4; }
  .stock-row-right { text-align: right; display: flex; align-items: center; gap: 10px; }
  .lianban { color: var(--gold); font-weight: 700; font-size: 14px; }
  .plus-btn {
    width: 28px; height: 28px;
    border-radius: 8px;
    background: #1d2a36;
    border: 1px solid #2c3e50;
    color: var(--green-text);
    font-size: 18px;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer;
  }

  /* ================= 背股闪卡页 ================= */
  .back-header {
    padding: 16px 14px 6px;
  }
  .back-title-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
  }
  .back-title { font-size: 26px; font-weight: 800; }
  .top-actions { display: flex; gap: 8px; }
  .action-chip {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 7px 12px;
    border-radius: 10px;
    font-size: 13px;
    color: #c8d6e5;
    cursor: pointer;
  }
  .action-chip.active {
    background: var(--green-bg);
    border-color: #236b54;
    color: var(--green-text);
  }
  .sub-meta {
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    color: var(--muted);
    margin-bottom: 10px;
  }
  .progress-bar {
    height: 4px;
    background: #1b2430;
    border-radius: 2px;
    overflow: hidden;
    margin-bottom: 12px;
  }
  .progress-fill {
    height: 100%;
    background: var(--green-text);
    width: 20%;
    transition: width 0.25s;
  }

  /* 闪卡主体 */
  .flash-card {
    margin: 0 14px 14px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 16px;
  }
  .fc-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 8px;
  }
  .fc-name { font-size: 26px; font-weight: 800; }
  .fc-code { font-size: 13px; color: var(--muted); margin-left: 8px; font-weight: 400; }
  .badge-guxing {
    background: var(--gold-bg);
    border: 1px solid #6b4c1b;
    color: var(--gold);
    padding: 4px 10px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 600;
  }
  .badge-guxing.good {
    background: #3d2c12;
    border-color: #8a6028;
    color: #f3b65b;
  }
  .fc-price-row {
    display: flex;
    align-items: baseline;
    gap: 10px;
    margin-bottom: 14px;
  }
  .fc-price { font-size: 28px; font-weight: 800; color: var(--red); font-variant-numeric: tabular-nums; }
  .fc-change {
    background: #3a1822;
    color: var(--red);
    padding: 3px 8px;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 700;
  }
  .fc-change.plus10 { background: #471624; }

  .metrics-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    background: var(--card-2);
    border-radius: 12px;
    padding: 12px 8px;
    text-align: center;
    margin-bottom: 16px;
  }
  .m-label { font-size: 11px; color: var(--muted); margin-bottom: 4px; }
  .m-val { font-size: 15px; font-weight: 700; color: var(--green-text); font-variant-numeric: tabular-nums; }

  /* 卡片分节 */
  .fc-sec { margin-bottom: 16px; }
  .fc-sec:last-child { margin-bottom: 0; }
  .sec-title {
    font-size: 12px;
    color: var(--muted);
    display: flex;
    align-items: center;
    gap: 6px;
    margin-bottom: 10px;
  }
  .sec-title::before {
    content: "";
    width: 3px; height: 12px;
    background: var(--green-text);
    border-radius: 2px;
  }
  .kv-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 14px;
    margin-bottom: 8px;
    line-height: 1.45;
  }
  .kv-label { color: var(--muted); width: 76px; flex-shrink: 0; }
  .kv-val { flex: 1; color: #dbe6f0; }
  .shareholder-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 13px;
    margin-bottom: 7px;
  }
  .sh-left { display: flex; align-items: center; gap: 6px; }
  .prov-tag {
    background: var(--green-bg);
    color: var(--green-text);
    font-size: 11px;
    padding: 2px 6px;
    border-radius: 4px;
  }
  .sh-pct { font-weight: 700; font-variant-numeric: tabular-nums; }

  .concept-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px; }
  .c-tag {
    background: #112a2b;
    border: 1px solid #1e4947;
    color: var(--green-text);
    font-size: 12px;
    padding: 4px 10px;
    border-radius: 14px;
  }

  .metrics-4 {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 6px;
    background: var(--card-2);
    border-radius: 12px;
    padding: 12px 6px;
    text-align: center;
  }
  .metrics-4 .m-val { color: var(--text); font-size: 14px; }
  .metrics-4 .m-val.green { color: var(--green-text); }
  .metrics-4 .m-val.gold { color: var(--gold); }

  .score-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 12px;
    font-size: 12px;
  }
  .score-pill {
    background: var(--gold-bg);
    color: var(--gold);
    padding: 4px 10px;
    border-radius: 14px;
    font-weight: 600;
  }
  .dots { display: inline-flex; gap: 4px; margin-left: 8px; }
  .dot { width: 6px; height: 6px; border-radius: 50%; background: #2e3b4b; }
  .dot.on { background: var(--gold); }

  /* 挖空模式 */
  .cloze-active .blur-target {
    filter: blur(6px);
    cursor: pointer;
    transition: filter 0.2s;
    user-select: none;
  }
  .cloze-active .blur-target.revealed {
    filter: none;
  }

  /* 底部双按钮 */
  .bottom-actions {
    position: fixed;
    bottom: 64px;
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
    max-width: 430px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    padding: 0 14px 10px;
    background: linear-gradient(to top, var(--bg) 80%, transparent);
    z-index: 15;
  }
  .act-btn {
    border: none;
    border-radius: 14px;
    padding: 14px 0;
    font-size: 16px;
    font-weight: 800;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    transition: transform 0.1s;
  }
  .act-btn:active { transform: scale(0.97); }
  .btn-know {
    background: #13382c;
    color: var(--green-text);
    border: 1px solid #22634d;
  }
  .btn-unknown {
    background: var(--btn-brown);
    color: #f5c373;
    border: 1px solid var(--btn-brown-border);
  }

  /* 底部导航栏 */
  .bottom-nav {
    position: fixed;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
    max-width: 430px;
    height: 64px;
    background: #0e141b;
    border-top: 1px solid var(--border);
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    z-index: 30;
  }
  .nav-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 3px;
    font-size: 11px;
    color: #6c7c8f;
    cursor: pointer;
  }
  .nav-item svg { width: 20px; height: 20px; stroke: currentColor; fill: none; stroke-width: 1.8; }
  .nav-item.active { color: var(--green-text); font-weight: 600; }

  /* 简易空状态/其他页 */
  .placeholder-card {
    margin: 20px 14px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 24px 16px;
    text-align: center;
    color: var(--muted);
  }
</style>
</head>
<body>
<div class="app">

  <!-- ================= 1. 今日涨停页 ================= -->
  <div id="page-limitup">
    <div class="topbar">
      <h1>今日涨停</h1>
      <div class="date-picker">
        <span>2026-12-28</span>
      </div>
    </div>

    <div class="section-pad" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
      <div style="font-size:15px;font-weight:700;">最近收盘</div>
      <div class="date-picker">
        <button class="icon-btn">‹</button>
        <span style="color:var(--green-text);font-weight:600;">2026-12-28</span>
        <button class="icon-btn">›</button>
      </div>
    </div>

    <!-- 板块筛选 -->
    <div class="pill-row" id="board-pills">
      <div class="pill active" data-board="全部">全部 53</div>
      <div class="pill" data-board="主板">主板 47</div>
      <div class="pill" data-board="创业板">创业板 4</div>
      <div class="pill" data-board="科创板">科创板 2</div>
    </div>

    <!-- 统计面板 -->
    <div class="stat-box">
      <div class="stat-item"><div class="label">收盘涨停</div><div class="val red">53</div></div>
      <div class="stat-item"><div class="label">首板</div><div class="val">46</div></div>
      <div class="stat-item"><div class="label">连板</div><div class="val">7</div></div>
      <div class="stat-item"><div class="label">最高连板</div><div class="val gold">3 板</div></div>
    </div>

    <!-- 分组方式 -->
    <div class="seg-tabs">
      <div class="seg-tab active">按题材</div>
      <div class="seg-tab">连板梯队</div>
      <div class="seg-tab">首封时间</div>
    </div>

    <!-- 筛选行 -->
    <div class="filter-row">
      <div class="select-box"><span>所有题材</span><span>▾</span></div>
      <div class="small-btn">排除 ST</div>
      <div class="small-btn" onclick="switchTab('memorize')">练习本组</div>
    </div>

    <!-- 题材胶囊 -->
    <div class="pill-row" id="theme-pills">
      <div class="pill" data-theme="国企改革">国企改革 4</div>
      <div class="pill" data-theme="机器人">机器人 4</div>
      <div class="pill active" data-theme="量子科技">量子科技 4</div>
      <div class="pill" data-theme="股份回购">股份回购 3</div>
      <div class="pill" data-theme="跨境电商">跨境电商 2</div>
    </div>

    <div class="section-pad" style="font-size:12px;color:var(--muted);margin-bottom:4px;">
      按个人归类或来源首项分组，筛选含全部标签。点股票核对题材。
    </div>

    <div class="group-header">
      <div class="group-title" id="group-title-text">量子科技</div>
      <div class="group-count" id="group-count-text">4 只</div>
    </div>

    <div class="stock-list-card" id="limitup-list"></div>
  </div>

  <!-- ================= 2. 背股页 ================= -->
  <div id="page-memorize" class="hidden">
    <div class="back-header">
      <div class="back-title-row">
        <div class="back-title">背股</div>
        <div class="top-actions">
          <div class="action-chip" onclick="shuffleDeck()">⇄ 换一批</div>
          <div class="action-chip" id="cloze-toggle" onclick="toggleCloze()">👁 挖空自测</div>
        </div>
      </div>
      <div class="sub-meta">
        <span id="deck-meta">主板 · 非ST · 乱序 · 5 只</span>
        <span id="deck-stats">会了 0 · 还不够 0</span>
      </div>
      <div style="display:flex;justify-content:space-between;font-size:12px;color:var(--muted);margin-bottom:6px;">
        <span id="card-index">第 1 / 5 只</span>
        <span>点击挖空处可核对</span>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="progress-fill"></div></div>
    </div>

    <div class="flash-card" id="flash-card"></div>

    <!-- 底部掌握按钮 -->
    <div class="bottom-actions">
      <button class="act-btn btn-know" onclick="markCard(true)">会了 ✓</button>
      <button class="act-btn btn-unknown" onclick="markCard(false)">还不够 ✕</button>
    </div>
  </div>

  <!-- ================= 3. 题材库 ================= -->
  <div id="page-themes" class="hidden">
    <div class="topbar"><h1>题材库</h1></div>
    <div class="placeholder-card">
      <h3 style="color:var(--text);margin-top:0;">热门主线题材库</h3>
      <p>量子科技 · 国企改革 · 机器人 · 股份回购 · 跨境电商</p>
      <p style="font-size:12px;">可在此维护题材分类与核心中军/连板梯队。</p>
    </div>
  </div>

  <!-- ================= 4. 三年涨停 ================= -->
  <div id="page-history" class="hidden">
    <div class="topbar"><h1>三年涨停</h1></div>
    <div class="placeholder-card">
      <h3 style="color:var(--text);margin-top:0;">历史股性统计</h3>
      <p>记录个股近一年/三年涨停次数、封板率与次日平均溢价。</p>
    </div>
  </div>

  <!-- ================= 5. 竞价复盘 ================= -->
  <div id="page-auction" class="hidden">
    <div class="topbar"><h1>竞价复盘</h1></div>
    <div class="placeholder-card">
      <h3 style="color:var(--text);margin-top:0;">09:15 - 09:25 集合竞价</h3>
      <p>记录超预期高开、爆量弱转强标的。</p>
    </div>
  </div>

  <!-- 底部导航 -->
  <div class="bottom-nav">
    <div class="nav-item" data-tab="memorize" onclick="switchTab('memorize')">
      <svg viewBox="0 0 24 24"><rect x="4" y="3" width="16" height="18" rx="2"/><line x1="8" y1="8" x2="16" y2="8"/><line x1="8" y1="12" x2="16" y2="12"/></svg>
      <span>背股</span>
    </div>
    <div class="nav-item active" data-tab="limitup" onclick="switchTab('limitup')">
      <svg viewBox="0 0 24 24"><path d="M4 19h16"/><path d="M7 15l4-6 4 3 5-7"/></svg>
      <span>今日涨停</span>
    </div>
    <div class="nav-item" data-tab="themes" onclick="switchTab('themes')">
      <svg viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="2"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
      <span>题材库</span>
    </div>
    <div class="nav-item" data-tab="history" onclick="switchTab('history')">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><polyline points="12 7 12 12 15 15"/></svg>
      <span>三年涨停</span>
    </div>
    <div class="nav-item" data-tab="auction" onclick="switchTab('auction')">
      <svg viewBox="0 0 24 24"><path d="M4 20V10"/><path d="M10 20V4"/><path d="M16 20v-7"/><path d="M22 20H2"/></svg>
      <span>竞价复盘</span>
    </div>
  </div>
</div>

<script>
// ================= 模拟数据（还原截图） =================
const limitUpData = [
  {
    id: '600120', name: '浙江东方', board: '主板', theme: '量子科技',
    tags: ['量子科技', '金融控股', '浙江国资'],
    lianban: '2连板', firstTime: '09:30:05', price: '5.25',
    // 闪卡详细资料
    change: '+10.02%', limitUp: true,
    freeCap: '92.10亿', totalCap: '179.4亿', flowCap: '176.8亿',
    location: '浙江·杭州', controller: '浙江省国资委',
    shareholders: [
      { prov: '浙江', name: '浙江省国际贸易集团有限公司', pct: '41.52%' },
      { prov: '浙江', name: '浙江浙盐控股有限公司', pct: '5.12%' }
    ],
    industry: '多元金融', mainBiz: '主营金融股权投资、融资租赁、资产管理及量子通信相关参股投资。',
    concepts: ['量子科技', '金融控股', '浙江国资', '创投'],
    guxingLabel: '股性 · 好', score: '84.5分', stars: 5,
    metrics: [
      { l: '历史最高连板', v: '4板' },
      { l: '近一年涨停', v: '8次' },
      { l: '封板率', v: '81%', c: 'green' },
      { l: '次日平均溢价', v: '+3.8%', c: 'green' }
    ],
    extraNote: '封住 13/16 · 溢价 11次'
  },
  {
    id: '002235', name: '安妮股份', board: '主板', theme: '量子科技',
    tags: ['量子科技', '版权服务', '彩票印制', '防伪溯源'],
    lianban: '2连板', firstTime: '13:13:57', price: '7.99',
    change: '+10.05%', limitUp: true,
    freeCap: '42.30亿', totalCap: '46.3亿', flowCap: '44.1亿',
    location: '福建·厦门', controller: '无实控人',
    shareholders: [
      { prov: '福建', name: '林旭曦', pct: '8.34%' },
      { prov: '北京', name: '北京中科量子相关基金', pct: '4.15%' }
    ],
    industry: '造纸印刷 · 版权服务', mainBiz: '主营数字版权服务、防伪溯源、商务信息纸品及量子加密版权存证合作。',
    concepts: ['量子科技', '版权服务', '防伪溯源', '数据要素'],
    guxingLabel: '股性 · 较好', score: '76.2分', stars: 4,
    metrics: [
      { l: '历史最高连板', v: '5板' },
      { l: '近一年涨停', v: '11次' },
      { l: '封板率', v: '72%', c: 'green' },
      { l: '次日平均溢价', v: '+2.4%', c: 'green' }
    ],
    extraNote: '封住 8/11 · 溢价 7次'
  },
  {
    id: '002474', name: '榕基软件', board: '主板', theme: '量子科技',
    tags: ['量子科技', '数据要素', '信息安全', '智能政务一体机'],
    lianban: '2连板', firstTime: '09:42:18', price: '8.65',
    change: '+9.98%', limitUp: true,
    freeCap: '38.90亿', totalCap: '53.8亿', flowCap: '51.2亿',
    location: '福建·福州', controller: '鲁峰',
    shareholders: [
      { prov: '福建', name: '鲁峰', pct: '19.68%' },
      { prov: '福建', name: '福建榕基投资', pct: '6.20%' }
    ],
    industry: '软件开发 · 信息安全', mainBiz: '主营电子政务、信息安全、大数据平台及抗量子密码应用适配。',
    concepts: ['量子科技', '数据要素', '信息安全', '政务软件'],
    guxingLabel: '股性 · 较好', score: '73.0分', stars: 4,
    metrics: [
      { l: '历史最高连板', v: '3板' },
      { l: '近一年涨停', v: '9次' },
      { l: '封板率', v: '69%', c: 'green' },
      { l: '次日平均溢价', v: '+2.1%', c: 'green' }
    ],
    extraNote: '封住 9/13 · 溢价 8次'
  },
  {
    id: '600738', name: '丽尚国潮', board: '主板', theme: '量子科技',
    tags: ['西部大开发', '央国企改革', '新零售', '跨境电商'],
    lianban: '首板', firstTime: '10:15:22', price: '8.42',
    change: '+3.06%', limitUp: false,
    freeCap: '18.40亿', totalCap: '44.60亿', flowCap: '41.20亿',
    location: '甘肃·兰州', controller: '丽水经济技术开发区管理委员会', controllerTag: '浙江丽水',
    shareholders: [
      { prov: '浙江', name: '浙江元明控股有限公司', pct: '25.33%' },
      { prov: '浙江', name: '红楼集团有限公司', pct: '12.13%' },
      { prov: '浙江', name: '开化利锦科技有限公司', pct: '5.78%' },
      { prov: '浙江', name: '洪一丹', pct: '4.13%' },
      { prov: '浙江', name: '朱宝良', pct: '1.36%' }
    ],
    industry: '一般零售', mainBiz: '主要经营业务为专业市场管理、商贸百货零售和新消费新零售业务。',
    concepts: ['西部大开发', '央国企改革', '新零售', '跨境电商'],
    guxingLabel: '股性 · 好', score: '86.0分', stars: 6,
    metrics: [
      { l: '历史最高连板', v: '3板', c: 'gold' },
      { l: '近一年涨停', v: '6次' },
      { l: '封板率', v: '83%', c: 'green' },
      { l: '次日平均溢价', v: '+4.2%', c: 'green' }
    ],
    extraNote: '历史股性 好 · 样本 6次'
  },
  {
    id: '002212', name: '天融信', board: '主板', theme: '国企改革',
    tags: ['物联网', '智能电网', '智慧城市', '网络安全'],
    lianban: '首板', firstTime: '09:48:10', price: '9.32',
    change: '+10.04%', limitUp: true,
    freeCap: '108.75亿', totalCap: '109.93亿', flowCap: '108.75亿',
    location: '广东·汕头', controller: '无',
    shareholders: [
      { prov: '天津', name: '元科(天津)网络信息科技合伙企业(有限合伙)', pct: '4.92%' }
    ],
    industry: '软件开发 · 横向通用软件', mainBiz: '以网络安全为核心、大数据为基础、云服务为交付模式，形成全面感知、智能协同、动态防御体系。',
    concepts: ['物联网', '智能电网', '智慧城市', '网络安全', '信创'],
    guxingLabel: '股性 · 较好', score: '72.1分', stars: 5,
    metrics: [
      { l: '首板封板率', v: '64.3%', c: 'green' },
      { l: '首板次日溢价', v: '+2.91%', c: 'green' },
      { l: '近一年涨停', v: '12次' },
      { l: '最高连板', v: '3板', c: 'gold' }
    ],
    extraNote: '封住 9/14 · 溢价 9次'
  }
];

// 状态管理
let currentBoard = '全部';
let currentTheme = '量子科技';
let deck = [...limitUpData];
let currentIndex = 0;
let knowCount = 0;
let unknownCount = 0;
let clozeMode = false;

// ================= 渲染今日涨停列表 =================
function renderLimitUp() {
  const filtered = limitUpData.filter(item => {
    const boardOk = currentBoard === '全部' || item.board === currentBoard;
    const themeOk = item.theme === currentTheme || item.tags.includes(currentTheme);
    return boardOk && themeOk;
  });

  document.getElementById('group-title-text').textContent = currentTheme;
  document.getElementById('group-count-text').textContent = `${filtered.length} 只`;

  const container = document.getElementById('limitup-list');
  if (!filtered.length) {
    container.innerHTML = `<div style="padding:24px;text-align:center;color:var(--muted);">该分类下暂无数据</div>`;
    return;
  }

  container.innerHTML = filtered.map(item => `
    <div class="stock-row" onclick="jumpToCard('${item.id}')">
      <div class="stock-row-left">
        <div class="stock-name">${item.name}</div>
        <div class="stock-code">${item.id} · ${item.board === '主板' ? '沪主板' : item.board}</div>
      </div>
      <div class="stock-row-mid">
        <div class="tag-line">我的 ${item.tags.join(' · ')}</div>
        <div class="sub-line">首封 ${item.firstTime} · ${item.price} 元</div>
      </div>
      <div class="stock-row-right">
        <div class="lianban">${item.lianban}</div>
        <div class="plus-btn" onclick="event.stopPropagation();jumpToCard('${item.id}')">+</div>
      </div>
    </div>
  `).join('');
}

// ================= 渲染背股闪卡 =================
function renderFlashCard() {
  if (!deck.length) return;
  if (currentIndex >= deck.length) {
    currentIndex = 0;
  }
  const item = deck[currentIndex];
  const card = document.getElementById('flash-card');

  card.className = 'flash-card' + (clozeMode ? ' cloze-active' : '');

  // 判断是否显示类似天融信的“首板与股性”或丽尚国潮的“涨停·股性”
  const isFirstBoardStyle = item.id === '002212';
  const metricsLabels = item.metrics;

  card.innerHTML = `
    <div class="fc-top">
      <div>
        <span class="fc-name">${item.name}</span>
        <span class="fc-code">${item.id} · ${item.board}</span>
      </div>
      <div class="badge-guxing ${item.score >= 80 ? 'good' : ''}">${item.guxingLabel}</div>
    </div>

    <div class="fc-price-row">
      <div class="fc-price">${item.price}</div>
      <div class="fc-change ${item.change.includes('10') ? 'plus10' : ''}">${item.change}</div>
    </div>

    <div class="metrics-3">
      <div>
        <div class="m-label">${isFirstBoardStyle ? '自由流通估值' : '自由流通'}</div>
        <div class="m-val blur-target" onclick="revealEl(this)">${item.freeCap}</div>
      </div>
      <div>
        <div class="m-label">总市值</div>
        <div class="m-val blur-target" onclick="revealEl(this)" style="color:var(--text);">${item.totalCap}</div>
      </div>
      <div>
        <div class="m-label">流通市值</div>
        <div class="m-val blur-target" onclick="revealEl(this)" style="color:var(--text);">${item.flowCap}</div>
      </div>
    </div>

    <div class="fc-sec">
      <div class="sec-title">股权穿透</div>
      <div class="kv-row">
        <span class="kv-label">注册地</span>
        <span class="kv-val blur-target" onclick="revealEl(this)">${item.location}</span>
      </div>
      <div class="kv-row">
        <span class="kv-label">实控人</span>
        <span class="kv-val blur-target" onclick="revealEl(this)">
          ${item.controller}
          ${item.controllerTag ? `<span class="prov-tag">${item.controllerTag}</span>` : ''}
        </span>
      </div>
      ${item.shareholders.map(sh => `
        <div class="shareholder-row blur-target" onclick="revealEl(this)">
          <div class="sh-left">
            <span class="prov-tag">${sh.prov}</span>
            <span>${sh.name}</span>
          </div>
          <div class="sh-pct">${sh.pct}</div>
        </div>
      `).join('')}
    </div>

    <div class="fc-sec">
      <div class="sec-title">业务与概念</div>
      <div class="kv-row">
        <span class="kv-label">行业</span>
        <span class="kv-val blur-target" onclick="revealEl(this)">${item.industry}</span>
      </div>
      <div class="kv-row" style="align-items:flex-start;">
        <span class="kv-label">主营</span>
        <span class="kv-val blur-target" onclick="revealEl(this)">${item.mainBiz}</span>
      </div>
      <div class="kv-row" style="align-items:flex-start;margin-bottom:0;">
        <span class="kv-label">概念</span>
        <div class="concept-tags" style="flex:1;">
          ${item.concepts.map(c => `<span class="c-tag blur-target" onclick="revealEl(this)">${c}</span>`).join('')}
        </div>
      </div>
    </div>

    <div class="fc-sec">
      <div class="sec-title">${isFirstBoardStyle ? '首板与股性' : '涨停 · 股性'}</div>
      <div class="metrics-4">
        ${metricsLabels.map(m => `
          <div>
            <div class="m-label">${m.l}</div>
            <div class="m-val blur-target ${m.c || ''}" onclick="revealEl(this)">${m.v}</div>
          </div>
        `).join('')}
      </div>
      <div class="score-row">
        <div>
          <span class="score-pill">${item.guxingLabel.split('·')[1]?.trim() || '较好'} · ${item.score}</span>
          <span class="dots">
            ${[1,2,3,4,5,6].map(n => `<span class="dot ${n <= item.stars ? 'on' : ''}"></span>`).join('')}
          </span>
        </div>
        <div style="color:var(--muted);">${item.extraNote}</div>
      </div>
    </div>
  `;

  // 更新顶部计数与进度条
  document.getElementById('card-index').textContent = `第 ${currentIndex + 1} / ${deck.length} 只`;
  document.getElementById('deck-stats').textContent = `会了 ${knowCount} · 还不够 ${unknownCount}`;
  const pct = Math.round(((currentIndex) / deck.length) * 100);
  document.getElementById('progress-fill').style.width = `${Math.max(8, pct)}%`;
}

function revealEl(el) {
  if (clozeMode) {
    el.classList.toggle('revealed');
  }
}

function toggleCloze() {
  clozeMode = !clozeMode;
  const btn = document.getElementById('cloze-toggle');
  btn.classList.toggle('active', clozeMode);
  btn.textContent = clozeMode ? '👁 挖空中(点击揭晓)' : '👁 挖空自测';
  renderFlashCard();
}

function markCard(isKnown) {
  if (isKnown) knowCount++;
  else unknownCount++;

  // 若“还不够”，将其放到队列后方复习；若“会了”，推进
  const current = deck[currentIndex];
  if (!isKnown) {
    deck.push(current);
  }
  currentIndex++;
  if (currentIndex >= deck.length) {
    currentIndex = 0;
  }
  renderFlashCard();
}

function shuffleDeck() {
  deck = [...deck].sort(() => Math.random() - 0.5);
  currentIndex = 0;
  renderFlashCard();
}

function jumpToCard(stockId) {
  const idx = deck.findIndex(x => x.id === stockId);
  if (idx >= 0) currentIndex = idx;
  else {
    const target = limitUpData.find(x => x.id === stockId);
    if (target) { deck.unshift(target); currentIndex = 0; }
  }
  switchTab('memorize');
}

// ================= 导航与筛选事件 =================
function switchTab(tab) {
  ['limitup', 'memorize', 'themes', 'history', 'auction'].forEach(t => {
    document.getElementById('page-' + t).classList.toggle('hidden', t !== tab);
  });
  document.querySelectorAll('.nav-item').forEach(el => {
    el.classList.toggle('active', el.dataset.tab === tab);
  });
  if (tab === 'memorize') renderFlashCard();
}

document.querySelectorAll('#board-pills .pill').forEach(pill => {
  pill.addEventListener('click', () => {
    document.querySelectorAll('#board-pills .pill').forEach(p => p.classList.remove('active'));
    pill.classList.add('active');
    currentBoard = pill.dataset.board;
    renderLimitUp();
  });
});

document.querySelectorAll('#theme-pills .pill').forEach(pill => {
  pill.addEventListener('click', () => {
    document.querySelectorAll('#theme-pills .pill').forEach(p => p.classList.remove('active'));
    pill.classList.add('active');
    currentTheme = pill.dataset.theme;
    renderLimitUp();
  });
});

// 初始化
renderLimitUp();
renderFlashCard();
</script>
</body>
</html>
