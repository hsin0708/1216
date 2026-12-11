<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>兒童語言治療互動系統</title>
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

  /* 右上角極簡設定按鈕（僅治療師辨識用） */
  #gear-btn {
    position: fixed; top: 14px; right: 14px; z-index: 50;
    width: 40px; height: 40px; border-radius: 50%;
    background: rgba(255,255,255,0.85); border: 1px solid var(--border);
    color: #94A3B8; font-size: 20px; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 2px 6px rgba(0,0,0,0.05);
  }
  #gear-btn:active { transform: scale(0.94); color: var(--text); }

  /* 主畫面容器：純淨個案視角 */
  main {
    flex: 1; display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    padding: 20px; width: 100%; height: 100%;
    position: relative;
  }

  /* ================= 模式一：UNO 注音拼讀 ================= */
  #view-zhuyin {
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    width: 100%; height: 100%; gap: 28px;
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
  /* 直排注音單元 */
  .syllable-box {
    display: flex; flex-direction: row; align-items: center; justify-content: center;
    position: relative; padding: 6px 10px;
  }
  .bopomofo-col {
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    font-size: clamp(46px, 7.5vw, 76px);
    font-weight: 700;
    line-height: 1.05;
    color: #0F172A; /* 統一純黑高對比，無聲調顏色提示 */
  }
  .tone-mark {
    font-size: clamp(32px, 5vw, 52px);
    font-weight: 700;
    color: #0F172A;
    margin-left: 2px;
    line-height: 1;
  }
  .tone-neutral {
    font-size: clamp(28px, 4.5vw, 44px);
    font-weight: 700;
    color: #0F172A;
    margin-bottom: 4px;
    line-height: 0.6;
  }
  .hanzi-hint {
    margin-top: 24px;
    font-family: var(--font-kai);
    font-size: clamp(28px, 4vw, 42px);
    color: #475569;
    letter-spacing: 6px;
  }
  .hidden { display: none !important; }

  /* 過關印章動畫 */
  .pass-stamp {
    position: absolute;
    border: 5px solid var(--success);
    color: var(--success);
    font-size: 36px; font-weight: 900;
    padding: 8px 24px; border-radius: 14px;
    transform: rotate(-10deg) scale(1.1);
    background: rgba(2
