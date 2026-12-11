<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>兒童語言治療平板互動出題系統</title>
<style>
  :root {
    --bg: #F8FAFC;
    --card: #FFFFFF;
    --text: #1E293B;
    --muted: #64748B;
    --primary: #2563EB;
    --success: #16A34A;
    --danger: #DC2626;
    --border: #E2E8F0;
    --font-kai: "BiauKai", "DFKai-SB", "標楷體", "Noto Serif TC", serif;
    --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", "Microsoft JhengHei", sans-serif;
  }
  * { box-sizing: border-box; user-select: none; -webkit-tap-highlight-color: transparent; }
  body {
    margin: 0; padding: 0;
    background: var(--bg); color: var(--text);
    font-family: var(--font-sans);
    height: 100vh; width: 100vw;
    overflow: hidden;
    display: flex; flex-direction: column;
  }

  /* 頂部左右切換分頁列 */
  header.top-nav {
    height: 54px;
    background: #FFFFFF;
    border-bottom: 1px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    gap: 16px;
    padding: 0 64px;
    flex-shrink: 0;
    z-index: 20;
  }
  .nav-tab {
    padding: 8px 24px;
    border-radius: 12px;
    border: 2px solid transparent;
    background: #F1F5F9;
    color: var(--muted);
    font-size: 16px; font-weight: 700;
    cursor: pointer;
    transition: all 0.15s;
  }
  .nav-tab.active {
    background: #EFF6FF;
    color: var(--primary);
    border-color: var(--primary);
  }

  /* 右上角設定齒輪 */
  #gear-btn {
    position: fixed; top: 8px; right: 14px; z-index: 50;
    width: 38px; height: 38px; border-radius: 50%;
    background: #FFFFFF; border: 1px solid var(--border);
    color: #64748B; font-size: 19px; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 2px 6px rgba(0,0,0,0.06);
  }
  #gear-btn:active { transform: scale(0.94); }

  main {
    flex: 1; display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    width: 100%; height: calc(100vh - 54px);
    overflow: hidden;
    position: relative;
  }
  .hidden { display: none !important; }

  /* ================= 左邊分頁：純淨注音拼讀 ================= */
  #view-zhuyin {
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    width: 100%; height: 100%; gap: 28px; padding: 20px;
  }
  .zhuyin-card {
    background: var(--card);
    border: 3px solid #CBD5E1;
    border-radius: 28px;
    padding: 44px 56px;
    min-width: 68vw; max-width: 92vw;
    min-height: 46vh;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    box-shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
    position: relative;
  }
  .zhuyin-row {
    display: flex; flex-direction: row; align-items: center; justify-content: center;
    gap: 28px; flex-wrap: wrap;
  }
  .syllable-box {
    display: flex; flex-direction: row; align-items: center; justify-content: center;
    position: relative; padding: 6px 10px;
  }
  .bopomofo-col {
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    font-size: clamp(46px, 7.5vw, 76px);
    font-weight: 700; line-height: 1.05; color: #0F172A;
  }
  .tone-mark {
    font-size: clamp(32px, 5vw, 52px);
    font-weight: 700; color: #0F172A; margin-left: 2px; line-height: 1;
  }
  .tone-neutral {
    font-size: clamp(28px, 4.5vw, 44px);
    font-weight: 700; color: #0F172A; margin-bottom: 4px; line-height: 0.6;
  }
  .hanzi-hint {
    margin-top: 24px;
    font-family: var(--font-kai);
    font-size: clamp(28px, 4vw, 42px);
    color: #475569; letter-spacing: 6px;
  }
  .pass-stamp {
    position: absolute;
    border: 5px solid var(--success);
    color: var(--success);
    font-size: 36px; font-weight: 900;
    padding: 8px 24px; border-radius: 14px;
    transform: rotate(-10deg) scale(1.1);
    background: rgba(255, 255, 255, 0.94);
    box-shadow: 0 6px 18px rgba(22, 163, 74, 0.25);
    pointer-events: none;
    animation: popIn 0.22s ease-out;
  }
  @keyframes popIn {
    0% { transform: rotate(-10deg) scale(1.6); opacity: 0; }
    100% { transform: rotate(-10deg) scale(1.1); opacity: 1; }
  }
  .slp-controls {
    display: flex; gap: 36px; align-items: center; justify-content: center;
  }
  .btn-judge {
    width: 76px; height: 76px; border-radius: 50%;
    border: 2px solid var(--border); background: var(--card);
    font-size: 32px; font-weight: bold; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 4px 12px rgba(0,0,0,0.06);
  }
  .btn-judge:active { transform: scale(0.92); }
  .btn-wrong { color: #94A3B8; border-color: #CBD5E1; }
  .btn-wrong:active { background: #FEE2E2; color: var(--danger); border-color: var(--danger); }
  .btn-right { color: var(--success); border-color: #BBF7D0; }
  .btn-right:active { background: #DCFCE7; border-color: var(--success); }

  /* ================= 右邊分頁：第一版九字認字互動 ================= */
  #view-recog {
    width: 100%; height: 100%;
    display: flex; flex-direction: column;
    padding: 12px 20px; gap: 12px;
  }
  .recog-toolbar {
    display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between;
    background: #FFFFFF; border: 1px solid var(--border); border-radius: 14px;
    padding: 8px 16px; gap: 10px; flex-shrink: 0;
  }
  .sub-tabs { display: flex; gap: 8px; }
  .sub-tab {
    padding: 6px 14px; border-radius: 8px; border: 1.5px solid var(--border);
    background: #F8FAFC; font-size: 14px; font-weight: 700; cursor: pointer; color: var(--text);
  }
  .sub-tab.active {
    background: #2563EB; color: #FFFFFF; border-color: #2563EB;
  }
  .tool-options { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; font-size: 14px; }
  .tool-options label { display: flex; align-items: center; gap: 4px; cursor: pointer; font-weight: 600; }
  .btn-mini {
    padding: 6px 12px; border-radius: 8px; border: 1px solid #CBD5E1;
    background: #F1F5F9; font-size: 13px; font-weight: 700; cursor: pointer; color: #334155;
  }
  .btn-mini:active { transform: scale(0.95); }

  /* 2A 圖字配對樂 */
  #sub-match {
    flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center;
    width: 100%; max-width: 880px; margin: 0 auto;
  }
  .match-board {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 18px 64px; width: 100%;
  }
  .match-col { display: flex; flex-direction: column; gap: 14px; }
  .match-item {
    background: #FFFFFF; border: 3px solid #CBD5E1; border-radius: 18px;
    height: 104px; display: flex; align-items: center; justify-content: center; gap: 10px;
    cursor: pointer; box-shadow: 0 4px 10px rgba(0,0,0,0.04); transition: all 0.15s;
  }
  .match-item.selected { border-color: var(--primary); background: #EFF6FF; transform: scale(1.02); }
  .match-item.matched { border-color: var(--success); background: #F0FDF4; opacity: 0.45; pointer-events: none; }
  .match-item.shake { animation: shake 0.35s; border-color: var(--danger); background: #FEF2F2; }
  @keyframes shake {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-8px); }
    75% { transform: translateX(8px); }
  }
  .match-hanzi { font-family: var(--font-kai); font-size: 58px; font-weight: bold; color: #0F172A; }
  .match-zhuyin { font-size: 20px; font-weight: 700; color: #475569; writing-mode: vertical-rl; }
  .match-visual svg { width: 80px; height: 80px; }

  /* 2B 網頁版九字大尋寶（含下方計數面板） */
  #sub-hunt {
    flex: 1; display: flex; flex-direction: column; gap: 10px; width: 100%; min-height: 0;
  }
  .hunt-top-bar {
    display: flex; align-items: center; justify-content: center; gap: 14px;
    background: #FFFFFF; border: 1px solid var(--border); border-radius: 12px;
    padding: 6px 16px; flex-shrink: 0;
  }
  .hunt-target-badge {
    font-family: var(--font-kai); font-size: 32px; font-weight: bold;
    color: var(--primary); background: #EFF6FF; padding: 2px 16px; border-radius: 10px;
    border: 2px solid #BFDBFE;
  }
  .hunt-canvas {
    flex: 1; position: relative; width: 100%;
    background: #FFFFFF; border: 2px solid #CBD5E1; border-radius: 18px;
    overflow: hidden; min-height: 0;
  }
  .hunt-char {
    position: absolute; font-family: var(--font-kai); font-weight: bold;
    cursor: pointer; line-height: 1; padding: 6px;
  }
  .hunt-char.stamped::after {
    content: "★";
    position: absolute; top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    font-size: 0.95em; color: rgba(239, 68, 68, 0.72);
    border: 3px solid rgba(239, 68, 68, 0.75);
    border-radius: 50%; width: 1.25em; height: 1.25em;
    display: flex; align-items: center; justify-content: center;
    pointer-events: none;
  }
  .hunt-char.wrong-tap { animation: shake 0.3s; }

  .hunt-counter-bar {
    display: grid; grid-template-columns: repeat(9, 1fr); gap: 6px;
    flex-shrink: 0;
  }
  .counter-cell {
    background: #FFFFFF; border: 1.5px solid #CBD5E1; border-radius: 10px;
    padding: 4px 2px; text-align: center;
    display: flex; flex-direction: column; align-items: center;
  }
  .counter-cell.done { background: #DCFCE7; border-color: #22C55E; }
  .counter-char { font-family: var(--font-kai); font-size: 22px; font-weight: bold; line-height: 1.1; }
  .counter-num { font-size: 13px; font-weight: 700; color: #475569; }

  /* ================= 治療師設定抽屜 ================= */
  #drawer-backdrop {
    position: fixed; inset: 0; background: rgba(15, 23, 42, 0.45);
    z-index: 90; display: none;
  }
  #drawer {
    position: fixed; top: 0; right: -420px; width: 390px; max-width: 92vw; height: 100vh;
    background: #FFFFFF; z-index: 100;
    box-shadow: -8px 0 24px rgba(0,0,0,0.15);
    transition: right 0.25s ease;
    display: flex; flex-direction: column;
    padding: 20px; overflow-y: auto;
  }
  #drawer.open { right: 0; }
  .drawer-header {
    display: flex; justify-content: space-between; align-items: center;
    border-bottom: 1px solid var(--border); padding-bottom: 12px; margin-bottom: 16px;
  }
  .drawer-header h2 { margin: 0; font-size: 18px; color: #0F172A; }
  .close-btn { background: none; border: none; font-size: 24px; cursor: pointer; color: var(--muted); }
  .sec-title {
    font-size: 13px; font-weight: 700; color: var(--muted);
    margin: 14px 0 8px; letter-spacing: 0.5px;
  }
  .stage-grid { display: grid; grid-template-columns: 1fr; gap: 8px; }
  .stage-btn {
    padding: 10px 14px; border-radius: 10px; border: 1.5px solid var(--border);
    background: #F8FAFC; text-align: left; font-size: 15px; font-weight: 600;
    cursor: pointer; color: var(--text);
  }
  .stage-btn.active { border-color: var(--primary); background: #EFF6FF; color: var(--primary); }
  .toggle-row {
    display: flex; justify-content: space-between; align-items: center;
    padding: 10px 0; border-bottom: 1px solid #F1F5F9; font-size: 15px;
  }
  .stat-box {
    background: #F8FAFC; border: 1px solid var(--border); border-radius: 12px;
    padding: 12px; margin-top: 8px; font-size: 14px; line-height: 1.7;
  }
  .stat-row { display: flex; justify-content: space-between; }
  .action-btn {
    width: 100%; padding: 11px; border-radius: 10px; border: none;
    background: var(--primary); color: white; font-size: 15px; font-weight: 600;
    cursor: pointer; margin-top: 10px;
  }
  .action-btn.secondary { background: #E2E8F0; color: #334155; }
</style>
</head>
<body>

<header class="top-nav">
  <button class="nav-tab active" id="tab-zhuyin">注音拼讀出題</button>
  <button class="nav-tab" id="tab-recog">九字認字互動</button>
</header>

<button id="gear-btn" title="治療師設定與統計">⚙</button>

<main>
  <!-- 左邊頁面：乾淨的注音拼讀出題 -->
  <section id="view-zhuyin">
    <div class="zhuyin-card">
      <div class="zhuyin-row" id="zhuyin-display"></div>
      <div class="hanzi-hint hidden" id="hanzi-hint"></div>
      <div class="pass-stamp hidden" id="pass-stamp">可以出牌了！</div>
    </div>
    <div class="slp-controls">
      <button class="btn-judge btn-wrong" id="btn-wrong" aria-label="錯誤">✕</button>
      <button class="btn-judge btn-right" id="btn-right" aria-label="正確">✓</button>
    </div>
  </section>

  <!-- 右邊頁面：第一版認字互動（圖字配對樂 + 網頁版國字大尋寶） -->
  <section id="view-recog" class="hidden">
    <div class="recog-toolbar">
      <div class="sub-tabs">
        <button class="sub-tab active" id="btn-sub-match">2A 圖字配對樂</button>
        <button class="sub-tab" id="btn-sub-hunt">2B 網頁版國字大尋寶</button>
      </div>

      <!-- 配對專用選項 -->
      <div class="tool-options" id="opts-match">
        <label><input type="checkbox" id="chk-mnemonic" checked> 象形/身體筆畫提示</label>
        <label><input type="checkbox" id="chk-match-zhuyin"> 顯示注音</label>
        <button class="btn-mini" id="btn-new-match">換一組題目</button>
      </div>

      <!-- 尋寶專用選項 -->
      <div class="tool-options hidden" id="opts-hunt">
        <label>玩法：
          <select id="sel-hunt-mode" style="padding:4px 8px; border-radius:6px; border:1px solid #CBD5E1; font-weight:600;">
            <option value="target">指定尋寶模式</option>
            <option value="free">自由全找蓋印章</option>
          </select>
        </label>
        <button class="btn-mini" id="btn-new-hunt">重新散落洗牌</button>
      </div>
    </div>

    <!-- 2A 圖字配對面板 -->
    <div id="sub-match">
      <div class="match-board">
        <div class="match-col" id="match-left"></div>
        <div class="match-col" id="match-right"></div>
      </div>
    </div>

    <!-- 2B 網頁版大尋寶面板 -->
    <div id="sub-hunt" class="hidden">
      <div class="hunt-top-bar" id="hunt-prompt-bar">
        <span style="font-weight:700; font-size:16px;">請找出所有的：</span>
        <span class="hunt-target-badge" id="hunt-target-char">水</span>
        <span id="hunt-progress-text" style="font-size:15px; font-weight:700; color:#475569;"></span>
      </div>
      <div class="hunt-canvas" id="hunt-canvas"></div>
      <div class="hunt-counter-bar" id="hunt-counter-bar"></div>
    </div>
  </section>
</main>

<!-- 治療師後台抽屜 -->
<div id="drawer-backdrop"></div>
<aside id="drawer">
  <div class="drawer-header">
    <h2>治療師設定與紀錄後台</h2>
    <button class="close-btn" id="close-drawer">✕</button>
  </div>

  <div class="sec-title">1. 注音拼讀題庫階段（各 50 題）</div>
  <div class="stage-grid">
    <button class="stage-btn active" data-stage="z2">階段一：2字詞（50題）</button>
    <button class="stage-btn" data-stage="z34">階段二：3～4字短句（50題）</button>
    <button class="stage-btn" data-stage="z5">階段三：5字短句（50題）</button>
  </div>

  <div class="sec-title">2. 注音出題輔助設定</div>
  <div class="toggle-row">
    <span>顯示國字提示（注音下方）</span>
    <input type="checkbox" id="opt-hanzi">
  </div>
  <div class="toggle-row">
    <span>連對 5 題自動進階下一階段</span>
    <input type="checkbox" id="opt-auto">
  </div>

  <div class="sec-title">3. 各字數階段正確率統計（僅治療師可見）</div>
  <div class="stat-box" id="stat-box"></div>
  <button class="action-btn" id="btn-copy-report">複製紀錄文字（貼入病歷）</button>
  <button class="action-btn secondary" id="btn-reset-stats">歸零重新計算</button>
</aside>

<script>
// ==================== 150 題生活化注音題庫 ====================
const DB_Z2 = [
  {w:"汽車",z:["ㄑㄧˋ","ㄔㄜ"]},{w:"火車",z:["ㄏㄨㄛˇ","ㄔㄜ"]},{w:"公車",z:["ㄍㄨㄥ","ㄔㄜ"]},{w:"飛機",z:["ㄈㄟ","ㄐㄧ"]},{w:"小船",z:["ㄒㄧㄠˇ","ㄔㄨㄢˊ"]},
  {w:"蘋果",z:["ㄆㄧㄥˊ","ㄍㄨㄛˇ"]},{w:"香蕉",z:["ㄒㄧㄤ","ㄐㄧㄠ"]},{w:"西瓜",z:["ㄒㄧ","ㄍㄨㄚ"]},{w:"草莓",z:["ㄘㄠˇ","ㄇㄟˊ"]},{w:"葡萄",z:["ㄆㄨˊ","ㄊㄠˊ"]},
  {w:"牛奶",z:["ㄋㄧㄡˊ","ㄋㄞˇ"]},{w:"麵包",z:["ㄇㄧㄢˋ","ㄅㄠ"]},{w:"餅乾",z:["ㄅㄧㄥˇ","ㄍㄢ"]},{w:"糖果",z:["ㄊㄤˊ","ㄍㄨㄛˇ"]},{w:"喝水",z:["ㄏㄜ","ㄕㄨㄟˇ"]},
  {w:"吃飯",z:["ㄔ","ㄈㄢˋ"]},{w:"睡覺",z:["ㄕㄨㄟˋ","ㄐㄧㄠˋ"]},{w:"刷牙",z:["ㄕㄨㄚ","ㄧㄚˊ"]},{w:"洗臉",z:["ㄒㄧˇ","ㄌㄧㄢˇ"]},{w:"洗手",z:["ㄒㄧˇ","ㄕㄡˇ"]},
  {w:"小狗",z:["ㄒㄧㄠˇ","ㄍㄡˇ"]},{w:"小貓",z:["ㄒㄧㄠˇ","ㄇㄠ"]},{w:"兔子",z:["ㄊㄨˋ","ㄗ˙"]},{w:"大象",z:["ㄉㄚˋ","ㄒㄧㄤˋ"]},{w:"老虎",z:["ㄌㄠˇ","ㄏㄨˇ"]},
  {w:"猴子",z:["ㄏㄡˊ","ㄗ˙"]},{w:"小鳥",z:["ㄒㄧㄠˇ","ㄋㄧㄠˇ"]},{w:"金魚",z:["ㄐㄧㄣ","ㄩˊ"]},{w:"烏龜",z:["ㄨ","ㄍㄨㄟ"]},{w:"青蛙",z:["ㄑㄧㄥ","ㄨㄚ"]},
  {w:"太陽",z:["ㄊㄞˋ","ㄧㄤˊ"]},{w:"月亮",z:["ㄩㄝˋ","ㄌㄧㄤˋ"]},{w:"星星",z:["ㄒㄧㄥ","ㄒㄧㄥ"]},{w:"白雲",z:["ㄅㄞˊ","ㄩㄣˊ"]},{w:"下雨",z:["ㄒㄧㄚˋ","ㄩˇ"]},
  {w:"大樹",z:["ㄉㄚˋ","ㄕㄨˋ"]},{w:"小花",z:["ㄒㄧㄠˇ","ㄏㄨㄚ"]},{w:"小草",z:["ㄒㄧㄠˇ","ㄘㄠˇ"]},{w:"高山",z:["ㄍㄠ","ㄕㄢ"]},{w:"大海",z:["ㄉㄚˋ","ㄏㄞˇ"]},
  {w:"爸爸",z:["ㄅㄚˋ","ㄅㄚ˙"]},{w:"媽媽",z:["ㄇㄚ","ㄇㄚ˙"]},{w:"老師",z:["ㄌㄠˇ","ㄕ"]},{w:"同學",z:["ㄊㄨㄥˊ","ㄒㄩㄝˊ"]},{w:"朋友",z:["ㄆㄥˊ","ㄧㄡˇ"]},
  {w:"積木",z:["ㄐㄧ","ㄇㄨˋ"]},{w:"畫畫",z:["ㄏㄨㄚˋ","ㄏㄨㄚˋ"]},{w:"唱歌",z:["ㄔㄤˋ","ㄍㄜ"]},{w:"跑步",z:["ㄆㄠˇ","ㄅㄨˋ"]},{w:"開心",z:["ㄎㄞ","ㄒㄧㄣ"]}
];

const DB_Z34 = [
  {w:"開汽車",z:["ㄎㄞ","ㄑㄧˋ","ㄔㄜ"]},{w:"搭公車",z:["ㄉㄚ","ㄍㄨㄥ","ㄔㄜ"]},{w:"坐火車",z:["ㄗㄨㄛˋ","ㄏㄨㄛˇ","ㄔㄜ"]},{w:"看飛機",z:["ㄎㄢˋ","ㄈㄟ","ㄐㄧ"]},{w:"騎單車",z:["ㄑㄧˊ","ㄉㄢ","ㄔㄜ"]},
  {w:"吃蘋果",z:["ㄔ","ㄆㄧㄥˊ","ㄍㄨㄛˇ"]},{w:"剝香蕉",z:["ㄅㄛ","ㄒㄧㄤ","ㄐㄧㄠ"]},{w:"切西瓜",z:["ㄑㄧㄝ","ㄒㄧ","ㄍㄨㄚ"]},{w:"喝牛奶",z:["ㄏㄜ","ㄋㄧㄡˊ","ㄋㄞˇ"]},{w:"吃麵包",z:["ㄔ","ㄇㄧㄢˋ","ㄅㄠ"]},
  {w:"愛喝水",z:["ㄞˋ","ㄏㄜ","ㄕㄨㄟˇ"]},{w:"去刷牙",z:["ㄑㄩˋ","ㄕㄨㄚ","ㄧㄚˊ"]},{w:"洗洗手",z:["ㄒㄧˇ","ㄒㄧˇ","ㄕㄡˇ"]},{w:"去睡覺",z:["ㄑㄩˋ","ㄕㄨㄟˋ","ㄐㄧㄠˋ"]},{w:"穿鞋子",z:["ㄔㄨㄢ","ㄒㄧㄝˊ","ㄗ˙"]},
  {w:"堆積木",z:["ㄉㄨㄟ","ㄐㄧ","ㄇㄨˋ"]},{w:"拍皮球",z:["ㄆㄞ","ㄆㄧˊ","ㄑㄧㄡˊ"]},{w:"溜滑梯",z:["ㄌㄧㄡ","ㄏㄨㄚˊ","ㄊㄧ"]},{w:"盪鞦韆",z:["ㄉㄤˋ","ㄑㄧㄡ","ㄑㄧㄢ"]},{w:"吹泡泡",z:["ㄔㄨㄟ","ㄆㄠˋ","ㄆㄠˋ"]},
  {w:"看故事書",z:["ㄎㄢˋ","ㄍㄨˋ","ㄕˋ","ㄕㄨ"]},{w:"去動物園",z:["ㄑㄩˋ","ㄉㄨㄥˋ","ㄨˋ","ㄩㄢˊ"]},{w:"去遊樂園",z:["ㄑㄩˋ","ㄧㄡˊ","ㄌㄜˋ","ㄩㄢˊ"]},{w:"去超級市場",z:["ㄑㄩˋ","ㄔㄠ","ㄐㄧˊ","ㄕˋ"]},
  {w:"小狗汪汪",z:["ㄒㄧㄠˇ","ㄍㄡˇ","ㄨㄤ","ㄨㄤ"]},{w:"小貓喵喵",z:["ㄒㄧㄠˇ","ㄇㄠ","ㄇㄧㄠ","ㄇㄧㄠ"]},{w:"小鳥飛飛",z:["ㄒㄧㄠˇ","ㄋㄧㄠˇ","ㄈㄟ","ㄈㄟ"]},{w:"魚兒游水",z:["ㄩˊ","ㄦˊ","ㄧㄡˊ","ㄕㄨㄟˇ"]},{w:"青蛙跳跳",z:["ㄑㄧㄥ","ㄨㄚ","ㄊㄧㄠˋ","ㄊㄧㄠˋ"]},
  {w:"太陽出來",z:["ㄊㄞˋ","ㄧㄤˊ","ㄔㄨ","ㄌㄞˊ"]},{w:"下雨天了",z:["ㄒㄧㄚˋ","ㄩˇ","ㄊㄧㄢ","ㄌㄜ˙"]},{w:"月亮彎彎",z:["ㄩㄝˋ","ㄌㄧㄤˋ","ㄨㄢ","ㄨㄢ"]},{w:"星星眨眼",z:["ㄒㄧㄥ","ㄒㄧㄥ","ㄓㄚˇ","ㄧㄢˇ"]},{w:"風兒吹吹",z:["ㄈㄥ","ㄦˊ","ㄔㄨㄟ","ㄔㄨㄟ"]},
  {w:"我愛爸爸",z:["ㄨㄛˇ","ㄞˋ","ㄅㄚˋ","ㄅㄚ˙"]},{w:"我愛媽媽",z:["ㄨㄛˇ","ㄞˋ","ㄇㄚ","ㄇㄚ˙"]},{w:"謝謝老師",z:["ㄒㄧㄝˋ","ㄒㄧㄝ˙","ㄌㄠˇ","ㄕ"]},{w:"早安你好",z:["ㄗㄠˇ","ㄢ","ㄋㄧˇ","ㄏㄠˇ"]},{w:"大家一起",z:["ㄉㄚˋ","ㄐㄧㄚ","ㄧˋ","ㄑㄧˇ"]},
  {w:"玩具收好",z:["ㄨㄢˊ","ㄐㄩˋ","ㄕㄡ","ㄏㄠˇ"]},{w:"椅子坐好",z:["ㄧˇ","ㄗ˙","ㄗㄨㄛˋ","ㄏㄠˇ"]},{w:"大聲唸出",z:["ㄉㄚˋ","ㄕㄥ","ㄋㄧㄢˋ","ㄔㄨ"]},{w:"輪到我了",z:["ㄌㄨㄣˊ","ㄉㄠˋ","ㄨㄛˇ","ㄌㄜ˙"]},{w:"好棒好棒",z:["ㄏㄠˇ","ㄅㄤˋ","ㄏㄠˇ","ㄅㄤˋ"]},
  {w:"紅色汽車",z:["ㄏㄨㄥˊ","ㄙㄜˋ","ㄑㄧˋ","ㄔㄜ"]},{w:"藍色大海",z:["ㄌㄢˊ","ㄙㄜˋ","ㄉㄚˋ","ㄏㄞˇ"]},{w:"黃色香蕉",z:["ㄏㄨㄤˊ","ㄙㄜˋ","ㄒㄧㄤ","ㄐㄧㄠ"]},{w:"綠色小草",z:["ㄌㄩˋ","ㄙㄜˋ","ㄒㄧㄠˇ","ㄘㄠˇ"]},{w:"白色雲朵",z:["ㄅㄞˊ","ㄙㄜˋ","ㄩㄣˊ","ㄉㄨㄛˇ"]},
  {w:"我會拼讀",z:["ㄨㄛˇ","ㄏㄨㄟˋ","ㄆㄧㄣ","ㄉㄨˊ"]}
];

const DB_Z5 = [
  {w:"我喜歡開車",z:["ㄨㄛˇ","ㄒㄧˇ","ㄏㄨㄢ","ㄎㄞ","ㄔㄜ"]},{w:"爸爸開汽車",z:["ㄅㄚˋ","ㄅㄚ˙","ㄎㄞ","ㄑㄧˋ","ㄔㄜ"]},{w:"媽媽買蘋果",z:["ㄇㄚ","ㄇㄚ˙","ㄇㄞˇ","ㄆㄧㄥˊ","ㄍㄨㄛˇ"]},{w:"我愛吃西瓜",z:["ㄨㄛˇ","ㄞˋ","ㄔ","ㄒㄧ","ㄍㄨㄚ"]},{w:"弟弟喝牛奶",z:["ㄉㄧˋ","ㄉㄧ˙","ㄏㄜ","ㄋㄧㄡˊ","ㄋㄞˇ"]},
  {w:"妹妹吃麵包",z:["ㄇㄟˋ","ㄇㄟ˙","ㄔ","ㄇㄧㄢˋ","ㄅㄠ"]},{w:"哥哥去跑步",z:["ㄍㄜ","ㄍㄜ˙","ㄑㄩˋ","ㄆㄠˇ","ㄅㄨˋ"]},{w:"姊姊愛唱歌",z:["ㄐㄧㄝˇ","ㄐㄧㄝ˙","ㄞˋ","ㄔㄤˋ","ㄍㄜ"]},{w:"大家一起玩",z:["ㄉㄚˋ","ㄐㄧㄚ","ㄧˋ","ㄑㄧˇ","ㄨㄢˊ"]},{w:"我們去公園",z:["ㄨㄛˇ","ㄇㄣ˙","ㄑㄩˋ","ㄍㄨㄥ","ㄩㄢˊ"]},
  {w:"小狗跑很快",z:["ㄒㄧㄠˇ","ㄍㄡˇ","ㄆㄠˇ","ㄏㄣˇ","ㄎㄨㄞˋ"]},{w:"小貓愛睡覺",z:["ㄒㄧㄠˇ","ㄇㄠ","ㄞˋ","ㄕㄨㄟˋ","ㄐㄧㄠˋ"]},{w:"小鳥在唱歌",z:["ㄒㄧㄠˇ","ㄋㄧㄠˇ","ㄗㄞˋ","ㄔㄤˋ","ㄍㄜ"]},{w:"魚在水裡游",z:["ㄩˊ","ㄗㄞˋ","ㄕㄨㄟˇ","ㄌㄧˇ","ㄧㄡˊ"]},{w:"兔子吃紅果",z:["ㄊㄨˋ","ㄗ˙","ㄔ","ㄏㄨㄥˊ","ㄍㄨㄛˇ"]},
  {w:"太陽公公笑",z:["ㄊㄞˋ","ㄧㄤˊ","ㄍㄨㄥ","ㄍㄨㄥ˙","ㄒㄧㄠˋ"]},{w:"天上有白雲",z:["ㄊㄧㄢ","ㄕㄤˋ","ㄧㄡˇ","ㄅㄞˊ","ㄩㄣˊ"]},{w:"下雨要撐傘",z:["ㄒㄧㄚˋ","ㄩˇ","ㄧㄠˋ","ㄔㄥ","ㄙㄢˇ"]},{w:"晚上看月亮",z:["ㄨㄢˇ","ㄕㄤˋ","ㄎㄢˋ","ㄩㄝˋ","ㄌㄧㄤˋ"]},{w:"草地綠油油",z:["ㄘㄠˇ","ㄉㄧˋ","ㄌㄩˋ","ㄧㄡˊ","ㄧㄡˊ"]},
  {w:"我會自己吃",z:["ㄨㄛˇ","ㄏㄨㄟˋ","ㄗˋ","ㄐㄧˇ","ㄔ"]},{w:"飯前要洗手",z:["ㄈㄢˋ","ㄑㄧㄢˊ","ㄧㄠˋ","ㄒㄧˇ","ㄕㄡˇ"]},{w:"睡前要刷牙",z:["ㄕㄨㄟˋ","ㄑㄧㄢˊ","ㄧㄠˋ","ㄕㄨㄚ","ㄧㄚˊ"]},{w:"水杯放桌上",z:["ㄕㄨㄟˇ","ㄅㄟ","ㄈㄤˋ","ㄓㄨㄛ","ㄕㄤˋ"]},{w:"鞋子排整齊",z:["ㄒㄧㄝˊ","ㄗ˙","ㄆㄞˊ","ㄓㄥˇ","ㄑㄧˊ"]},
  {w:"我在玩積木",z:["ㄨㄛˇ","ㄗㄞˋ","ㄨㄢˊ","ㄐㄧ","ㄇㄨˋ"]},{w:"這張牌給我",z:["ㄓㄜˋ","ㄓㄤ","ㄆㄞˊ","ㄍㄟˇ","ㄨㄛˇ"]},{w:"輪到我出牌",z:["ㄌㄨㄣˊ","ㄉㄠˋ","ㄨㄛˇ","ㄔㄨ","ㄆㄞˊ"]},{w:"我唸對了喔",z:["ㄨㄛˇ","ㄋㄧㄢˋ","ㄉㄨㄟˋ","ㄌㄜ˙","ㄛ"]},{w:"今天真開心",z:["ㄐㄧㄣ","ㄊㄧㄢ","ㄓㄣ","ㄎㄞ","ㄒㄧㄣ"]},
  {w:"大象鼻子長",z:["ㄉㄚˋ","ㄒㄧㄤˋ","ㄅㄧˊ","ㄗ˙","ㄔㄤˊ"]},{w:"猴子愛吃果",z:["ㄏㄡˊ","ㄗ˙","ㄞˋ","ㄔ","ㄍㄨㄛˇ"]},{w:"青蛙跳下水",z:["ㄑㄧㄥ","ㄨㄚ","ㄊㄧㄠˋ","ㄒㄧㄚˋ","ㄕㄨㄟˇ"]},{w:"烏龜慢慢爬",z:["ㄨ","ㄍㄨㄟ","ㄇㄢˋ","ㄇㄢ˙","ㄆㄚˊ"]},{w:"蝴蝶飛過來",z:["ㄏㄨˊ","ㄉㄧㄝˊ","ㄈㄟ","ㄍㄨㄛˋ","ㄌㄞˊ"]},
  {w:"早上去上學",z:["ㄗㄠˇ","ㄕㄤˋ","ㄑㄩˋ","ㄕㄤˋ","ㄒㄩㄝˊ"]},{w:"老師說你好",z:["ㄌㄠˇ","ㄕ","ㄕㄨㄛ","ㄋㄧˇ","ㄏㄠˇ"]},{w:"同學一起笑",z:["ㄊㄨㄥˊ","ㄒㄩㄝˊ","ㄧˋ","ㄑㄧˇ","ㄒㄧㄠˋ"]},{w:"我會看時鐘",z:["ㄨㄛˇ","ㄏㄨㄟˋ","ㄎㄢˋ","ㄕˊ","ㄓㄨㄥ"]},{w:"回家找媽媽",z:["ㄏㄨㄟˊ","ㄐㄧㄚ","ㄓㄠˇ","ㄇㄚ","ㄇㄚ˙"]},
  {w:"紅色大蘋果",z:["ㄏㄨㄥˊ","ㄙㄜˋ","ㄉㄚˋ","ㄆㄧㄥˊ","ㄍㄨㄛˇ"]},{w:"黃色小鴨子",z:["ㄏㄨㄤˊ","ㄙㄜˋ","ㄒㄧㄠˇ","ㄧㄚ","ㄗ˙"]},{w:"藍色小汽車",z:["ㄌㄢˊ","ㄙㄜˋ","ㄒㄧㄠˇ","ㄑㄧˋ","ㄔㄜ"]},{w:"綠色大西瓜",z:["ㄌㄩˋ","ㄙㄜˋ","ㄉㄚˋ","ㄒㄧ","ㄍㄨㄚ"]},{w:"白色小兔子",z:["ㄅㄞˊ","ㄙㄜˋ","ㄒㄧㄠˇ","ㄊㄨˋ","ㄗ˙"]},
  {w:"山上有很多",z:["ㄕㄢ","ㄕㄤˋ","ㄧㄡˇ","ㄏㄣˇ","ㄉㄨㄛ"]},{w:"田裡有大魚",z:["ㄊㄧㄢˊ","ㄌㄧˇ","ㄧㄡˇ","ㄉㄚˋ","ㄩˊ"]},{w:"張開大嘴巴",z:["ㄓㄤ","ㄎㄞ","ㄉㄚˋ","ㄗㄨㄟˇ","ㄅㄚ"]},{w:"手舉高高的",z:["ㄕㄡˇ","ㄐㄩˇ","ㄍㄠ","ㄍㄠ","ㄉㄜ˙"]},{w:"全部都唸對",z:["ㄑㄩㄢˊ","ㄅㄨˋ","ㄉㄡ","ㄋㄧㄢˋ","ㄉㄨㄟˋ"]}
];

// ==================== 核心九字視覺向量圖庫 ====================
const NINE_CHARS = [
  { char: "水", zhuyin: "ㄕㄨㄟˇ", svg: `<svg viewBox="0 0 100 100"><path d="M20,30 Q35,15 50,30 T80,30 M15,52 Q35,37 50,52 T85,52 M22,74 Q35,59 50,74 T78,74" fill="none" stroke="#0284C7" stroke-width="7" stroke-linecap="round"/><text x="50" y="72" font-size="68" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(15,23,42,0.25)" class="mnem">水</text></svg>` },
  { char: "口", zhuyin: "ㄎㄡˇ", svg: `<svg viewBox="0 0 100 100"><path d="M22,32 Q50,18 78,32 Q85,55 75,72 Q50,84 25,72 Q15,55 22,32 Z" fill="#FCA5A5" stroke="#DC2626" stroke-width="5"/><path d="M30,45 Q50,52 70,45" fill="none" stroke="#FFF" stroke-width="5" stroke-linecap="round"/><text x="50" y="74" font-size="68" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(15,23,42,0.28)" class="mnem">口</text></svg>` },
  { char: "田", zhuyin: "ㄊㄧㄢˊ", svg: `<svg viewBox="0 0 100 100"><rect x="18" y="20" width="64" height="60" rx="6" fill="#BBF7D0" stroke="#15803D" stroke-width="6"/><line x1="50" y1="20" x2="50" y2="80" stroke="#15803D" stroke-width="6"/><line x1="18" y1="50" x2="82" y2="50" stroke="#15803D" stroke-width="6"/><text x="50" y="74" font-size="68" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(15,23,42,0.22)" class="mnem">田</text></svg>` },
  { char: "魚", zhuyin: "ㄩˊ", svg: `<svg viewBox="0 0 100 100"><path d="M18,50 Q42,20 72,42 L88,28 L84,50 L88,72 L72,58 Q42,80 18,50 Z" fill="#FDE047" stroke="#CA8A04" stroke-width="5"/><circle cx="32" cy="46" r="4" fill="#0F172A"/><text x="50" y="74" font-size="68" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(15,23,42,0.28)" class="mnem">魚</text></svg>` },
  { char: "大", zhuyin: "ㄉㄚˋ", svg: `<svg viewBox="0 0 100 100"><circle cx="50" cy="22" r="10" fill="#64748B"/><path d="M16,42 L84,42 M50,32 L50,56 L26,84 M50,56 L74,84" stroke="#334155" stroke-width="7" stroke-linecap="round" fill="none"/><text x="50" y="78" font-size="74" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(239,68,68,0.38)" class="mnem">大</text></svg>` },
  { char: "中", zhuyin: "ㄓㄨㄥ", svg: `<svg viewBox="0 0 100 100"><circle cx="50" cy="18" r="9" fill="#64748B"/><rect x="30" y="34" width="40" height="26" rx="4" fill="none" stroke="#334155" stroke-width="6"/><line x1="50" y1="26" x2="50" y2="86" stroke="#334155" stroke-width="7" stroke-linecap="round"/><text x="50" y="78" font-size="74" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(239,68,68,0.38)" class="mnem">中</text></svg>` },
  { char: "小", zhuyin: "ㄒㄧㄠˇ", svg: `<svg viewBox="0 0 100 100"><circle cx="50" cy="22" r="9" fill="#64748B"/><line x1="50" y1="32" x2="50" y2="82" stroke="#334155" stroke-width="7" stroke-linecap="round"/><path d="M34,46 L24,66 M66,46 L76,66" stroke="#334155" stroke-width="6" stroke-linecap="round"/><text x="50" y="78" font-size="74" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(239,68,68,0.38)" class="mnem">小</text></svg>` },
  { char: "上", zhuyin: "ㄕㄤˋ", svg: `<svg viewBox="0 0 100 100"><line x1="16" y1="78" x2="84" y2="78" stroke="#334155" stroke-width="7" stroke-linecap="round"/><line x1="50" y1="24" x2="50" y2="78" stroke="#334155" stroke-width="7" stroke-linecap="round"/><line x1="50" y1="48" x2="76" y2="48" stroke="#334155" stroke-width="7" stroke-linecap="round"/><circle cx="68" cy="28" r="8" fill="#EF4444"/><text x="50" y="78" font-size="74" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(239,68,68,0.35)" class="mnem">上</text></svg>` },
  { char: "下", zhuyin: "ㄒㄧㄚˋ", svg: `<svg viewBox="0 0 100 100"><line x1="16" y1="24" x2="84" y2="24" stroke="#334155" stroke-width="7" stroke-linecap="round"/><line x1="50" y1="24" x2="50" y2="78" stroke="#334155" stroke-width="7" stroke-linecap="round"/><line x1="50" y1="46" x2="74" y2="56" stroke="#334155" stroke-width="7" stroke-linecap="round"/><circle cx="68" cy="72" r="8" fill="#EF4444"/><text x="50" y="80" font-size="74" font-family="BiauKai,serif" text-anchor="middle" fill="rgba(239,68,68,0.35)" class="mnem">下</text></svg>` }
];

// ==================== 狀態管理 ====================
let zStage = "z2";
let queues = { z2: [], z34: [], z5: [] };
let streak = 0;

let stats = {
  z2: { right: 0, total: 0 },
  z34: { right: 0, total: 0 },
  z5: { right: 0, total: 0 }
};

const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
function playTone(freq, type = "sine", dur = 0.15) {
  if (audioCtx.state === "suspended") audioCtx.resume();
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = type; osc.frequency.value = freq;
  gain.gain.setValueAtTime(0.15, audioCtx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
  osc.connect(gain); gain.connect(audioCtx.destination);
  osc.start(); osc.stop(audioCtx.currentTime + dur);
}
function soundSuccess() {
  playTone(523.25, "sine", 0.12);
  setTimeout(() => playTone(659.25, "sine", 0.2), 90);
}
function soundGentle() { playTone(260, "triangle", 0.15); }

// ==================== 頂部左右分頁切換 ====================
const tabZhuyin = document.getElementById("tab-zhuyin");
const tabRecog = document.getElementById("tab-recog");
const viewZhuyin = document.getElementById("view-zhuyin");
const viewRecog = document.getElementById("view-recog");

tabZhuyin.onclick = () => {
  tabZhuyin.classList.add("active");
  tabRecog.classList.remove("active");
  viewZhuyin.classList.remove("hidden");
  viewRecog.classList.add("hidden");
};
tabRecog.onclick = () => {
  tabRecog.classList.add("active");
  tabZhuyin.classList.remove("active");
  viewRecog.classList.remove("hidden");
  viewZhuyin.classList.add("hidden");
  if (!document.getElementById("sub-hunt").classList.contains("hidden")) {
    loadHuntRound();
  }
};

// ==================== 左邊：注音拼讀逻辑 ====================
function nextZhuyinItem(stage) {
  if (queues[stage].length === 0) {
    const src = stage === "z2" ? DB_Z2 : (stage === "z34" ? DB_Z34 : DB_Z5);
    queues[stage] = [...src].sort(() => Math.random() - 0.5);
  }
  return queues[stage].pop();
}

function renderSyllable(syl) {
  const tones = ["ˊ", "ˇ", "ˋ", "˙"];
  let tone = "", base = syl;
  for (let t of tones) {
    if (syl.includes(t)) { tone = t; base = syl.replace(t, ""); break; }
  }
  const box = document.createElement("div");
  box.className = "syllable-box";
  const col = document.createElement("div");
  col.className = "bopomofo-col";
  if (tone === "˙") {
    const dot = document.createElement("span");
    dot.className = "tone-neutral"; dot.textContent = "˙";
    col.appendChild(dot);
  }
  base.split("").forEach(c => {
    const sp = document.createElement("span"); sp.textContent = c; col.appendChild(sp);
  });
  box.appendChild(col);
  if (tone && tone !== "˙") {
    const tm = document.createElement("span");
    tm.className = "tone-mark"; tm.textContent = tone;
    box.appendChild(tm);
  }
  return box;
}

function loadZhuyinCard() {
  const item = nextZhuyinItem(zStage);
  const display = document.getElementById("zhuyin-display");
  display.innerHTML = "";
  item.z.forEach(s => display.appendChild(renderSyllable(s)));

  const hint = document.getElementById("hanzi-hint");
  hint.textContent = item.w;
  hint.classList.toggle("hidden", !document.getElementById("opt-hanzi").checked);
  document.getElementById("pass-stamp").classList.add("hidden");
}

document.getElementById("btn-right").onclick = () => {
  stats[zStage].right++; stats[zStage].total++; streak++;
  soundSuccess();
  document.getElementById("pass-stamp").classList.remove("hidden");
  setTimeout(() => {
    if (document.getElementById("opt-auto").checked && streak >= 5) {
      streak = 0;
      if (zStage === "z2") setZStage("z34");
      else if (zStage === "z34") setZStage("z5");
      else loadZhuyinCard();
    } else {
      loadZhuyinCard();
    }
  }, 650);
};

document.getElementById("btn-wrong").onclick = () => {
  stats[zStage].total++; streak = 0;
  soundGentle();
  loadZhuyinCard();
};

function setZStage(st) {
  zStage = st; streak = 0;
  document.querySelectorAll(".stage-btn").forEach(b => b.classList.toggle("active", b.dataset.stage === st));
  loadZhuyinCard();
}

// ==================== 右邊：第一版九字認字互動 ====================
const btnSubMatch = document.getElementById("btn-sub-match");
const btnSubHunt = document.getElementById("btn-sub-hunt");
const subMatch = document.getElementById("sub-match");
const subHunt = document.getElementById("sub-hunt");
const optsMatch = document.getElementById("opts-match");
const optsHunt = document.getElementById("opts-hunt");

btnSubMatch.onclick = () => {
  btnSubMatch.classList.add("active"); btnSubHunt.classList.remove("active");
  subMatch.classList.remove("hidden"); subHunt.classList.add("hidden");
  optsMatch.classList.remove("hidden"); optsHunt.classList.add("hidden");
};
btnSubHunt.onclick = () => {
  btnSubHunt.classList.add("active"); btnSubMatch.classList.remove("active");
  subHunt.classList.remove("hidden"); subMatch.classList.add("hidden");
  optsHunt.classList.remove("hidden"); optsMatch.classList.add("hidden");
  loadHuntRound();
};

// 2A 圖字配對樂
let selLeft = null, selRight = null, matchedCount = 0;
function loadMatchRound() {
  selLeft = null; selRight = null; matchedCount = 0;
  const pool = [...NINE_CHARS].sort(() => Math.random() - 0.5).slice(0, 4);
  const leftList = [...pool].sort(() => Math.random() - 0.5);
  const rightList = [...pool].sort(() => Math.random() - 0.5);

  const leftCol = document.getElementById("match-left");
  const rightCol = document.getElementById("match-right");
  leftCol.innerHTML = ""; rightCol.innerHTML = "";

  const showMnem = document.getElementById("chk-mnemonic").checked;
  const showZhuyin = document.getElementById("chk-match-zhuyin").checked;

  leftList.forEach(item => {
    const div = document.createElement("div");
    div.className = "match-item match-visual";
    div.dataset.char = item.char;
    div.innerHTML = item.svg;
    if (!showMnem) div.querySelectorAll(".mnem").forEach(el => el.style.display = "none");
    div.onclick = () => handleMatchClick("left", div);
    leftCol.appendChild(div);
  });

  rightList.forEach(item => {
    const div = document.createElement("div");
    div.className = "match-item";
    div.dataset.char = item.char;
    div.innerHTML = `<span class="match-hanzi">${item.char}</span>` +
      (showZhuyin ? `<span class="match-zhuyin">${item.zhuyin}</span>` : "");
    div.onclick = () => handleMatchClick("right", div);
    rightCol.appendChild(div);
  });
}

function handleMatchClick(side, el) {
  if (el.classList.contains("matched")) return;
  if (side === "left") {
    if (selLeft) selLeft.classList.remove("selected");
    selLeft = el; el.classList.add("selected");
  } else {
    if (selRight) selRight.classList.remove("selected");
    selRight = el; el.classList.add("selected");
  }
  if (selLeft && selRight) {
    if (selLeft.dataset.char === selRight.dataset.char) {
      soundSuccess();
      selLeft.classList.remove("selected"); selRight.classList.remove("selected");
      selLeft.classList.add("matched"); selRight.classList.add("matched");
      selLeft = null; selRight = null;
      matchedCount++;
      if (matchedCount === 4) setTimeout(loadMatchRound, 650);
    } else {
      soundGentle();
      const l = selLeft, r = selRight;
      l.classList.add("shake"); r.classList.add("shake");
      setTimeout(() => { l.classList.remove("selected","shake"); r.classList.remove("selected","shake"); }, 350);
      selLeft = null; selRight = null;
    }
  }
}

document.getElementById("chk-mnemonic").onchange = loadMatchRound;
document.getElementById("chk-match-zhuyin").onchange = loadMatchRound;
document.getElementById("btn-new-match").onclick = loadMatchRound;

// 2B 網頁版國字大尋寶（含下方九字即時數量計數）
let huntCounts = {};
let huntFound = {};
let huntTarget = "水";

function loadHuntRound() {
  const canvas = document.getElementById("hunt-canvas");
  canvas.innerHTML = "";
  const mode = document.getElementById("sel-hunt-mode").value;
  const chars = NINE_CHARS.map(c => c.char);

  huntCounts = {}; huntFound = {};
  chars.forEach(c => { huntCounts[c] = 0; huntFound[c] = 0; });

  // 隨機產生各字 2~5 個不等（總共約 32 字）
  const items = [];
  chars.forEach(c => {
    const n = 2 + Math.floor(Math.random() * 4);
    for (let i = 0; i < n; i++) items.push(c);
  });
  items.sort(() => Math.random() - 0.5);

  huntTarget = chars[Math.floor(Math.random() * chars.length)];
  const promptBar = document.getElementById("hunt-prompt-bar");
  promptBar.classList.toggle("hidden", mode === "free");
  document.getElementById("hunt-target-char").textContent = huntTarget;

  const cw = canvas.clientWidth || (window.innerWidth - 44);
  const ch = canvas.clientHeight || (window.innerHeight - 230);
  const placed = [];

  items.forEach(c => {
    huntCounts[c]++;
    const size = 30 + Math.floor(Math.random() * 30);
    const rot = -35 + Math.floor(Math.random() * 70);
    const colors = ["#0F172A", "#1E293B", "#334155", "#475569"];
    const color = colors[Math.floor(Math.random() * colors.length)];

    let x = 20, y = 20, tries = 0;
    while (tries < 60) {
      x = 20 + Math.random() * Math.max(40, cw - size - 44);
      y = 20 + Math.random() * Math.max(40, ch - size - 44);
      const overlap = placed.some(p => Math.hypot(p.x - x, p.y - y) < (p.size + size) * 0.62);
      if (!overlap) break;
      tries++;
    }
    placed.push({ x, y, size });

    const span = document.createElement("span");
    span.className = "hunt-char";
    span.textContent = c;
    span.style.left = x + "px";
    span.style.top = y + "px";
    span.style.fontSize = size + "px";
    span.style.color = color;
    span.style.transform = `rotate(${rot}deg)`;

    span.onclick = () => {
      if (span.classList.contains("stamped")) return;
      const curMode = document.getElementById("sel-hunt-mode").value;
      if (curMode === "free" || c === huntTarget) {
        soundSuccess();
        span.classList.add("stamped");
        huntFound[c]++;
        updateHuntCounters();
        if (curMode === "target" && huntFound[huntTarget] >= huntCounts[huntTarget]) {
          setTimeout(() => {
            // 自動換下一個還沒找完的字
            const remainChars = chars.filter(chItem => huntFound[chItem] < huntCounts[chItem]);
            if (remainChars.length > 0) {
              huntTarget = remainChars[Math.floor(Math.random() * remainChars.length)];
              document.getElementById("hunt-target-char").textContent = huntTarget;
              updateHuntCounters();
            } else {
              loadHuntRound();
            }
          }, 550);
        }
      } else {
        soundGentle();
        span.classList.add("wrong-tap");
        setTimeout(() => span.classList.remove("wrong-tap"), 300);
      }
    };
    canvas.appendChild(span);
  });

  updateHuntCounters();
}

function updateHuntCounters() {
  const bar = document.getElementById("hunt-counter-bar");
  bar.innerHTML = "";
  NINE_CHARS.forEach(item => {
    const c = item.char;
    const isDone = huntFound[c] === huntCounts[c] && huntCounts[c] > 0;
    const cell = document.createElement("div");
    cell.className = "counter-cell" + (isDone ? " done" : "");
    cell.innerHTML = `<span class="counter-char">${c}</span><span class="counter-num">${huntFound[c]} / ${huntCounts[c]}</span>`;
    bar.appendChild(cell);
  });
  document.getElementById("hunt-progress-text").textContent =
    `（已找到 ${huntFound[huntTarget]} / ${huntCounts[huntTarget]} 個）`;
}

document.getElementById("sel-hunt-mode").onchange = loadHuntRound;
document.getElementById("btn-new-hunt").onclick = loadHuntRound;

// ==================== 治療師設定與統計後台 ====================
const drawer = document.getElementById("drawer");
const backdrop = document.getElementById("drawer-backdrop");

function updateStatBox() {
  const fmt = (obj) => obj.total === 0 ? "尚未練習" : `${obj.right} / ${obj.total} 題（${Math.round((obj.right / obj.total) * 100)}%）`;
  document.getElementById("stat-box").innerHTML = `
    <div class="stat-row"><span>2字詞注音拼讀：</span><b>${fmt(stats.z2)}</b></div>
    <div class="stat-row"><span>3~4字短句拼讀：</span><b>${fmt(stats.z34)}</b></div>
    <div class="stat-row"><span>5字短句拼讀：</span><b>${fmt(stats.z5)}</b></div>
  `;
}

document.getElementById("gear-btn").onclick = () => {
  updateStatBox();
  drawer.classList.add("open");
  backdrop.style.display = "block";
};
function closeDrawer() {
  drawer.classList.remove("open");
  backdrop.style.display = "none";
}
document.getElementById("close-drawer").onclick = closeDrawer;
backdrop.onclick = closeDrawer;

document.querySelectorAll(".stage-btn").forEach(btn => {
  btn.onclick = () => {
    setZStage(btn.dataset.stage);
    tabZhuyin.click();
    closeDrawer();
  };
});

document.getElementById("opt-hanzi").onchange = (e) => {
  document.getElementById("hanzi-hint").classList.toggle("hidden", !e.target.checked);
};

document.getElementById("btn-copy-report").onclick = () => {
  const fmt = (obj) => obj.total === 0 ? "0/0 (0%)" : `${obj.right}/${obj.total} (${Math.round((obj.right/obj.total)*100)}%)`;
  const text = `【平板注音拼讀訓練紀錄】\n- 2字詞注音拼讀：${fmt(stats.z2)}\n- 3~4字短句拼讀：${fmt(stats.z34)}\n- 5字短句拼讀：${fmt(stats.z5)}`;
  navigator.clipboard.writeText(text).then(() => alert("已複製統計紀錄，可直接貼進治療紀錄！"));
};

document.getElementById("btn-reset-stats").onclick = () => {
  stats = { z2:{right:0,total:0}, z34:{right:0,total:0}, z5:{right:0,total:0} };
  updateStatBox();
};

// 初始化
loadZhuyinCard();
loadMatchRound();
</script>
</body>
</html>
