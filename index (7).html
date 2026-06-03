<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>אבטחת איכות מעבדה – ניר עציון</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Heebo:wght@300;400;500;600;700;800&display=swap');

  :root {
    --green: #2d7a4f;
    --green-light: #e8f5ee;
    --green-mid: #3d9960;
    --red: #c0392b;
    --red-light: #fdf0ee;
    --orange: #e67e22;
    --orange-light: #fef5ec;
    --gray: #6b7280;
    --gray-light: #f3f4f6;
    --white: #ffffff;
    --border: #e5e7eb;
    --text: #1a1a2e;
    --shadow: 0 2px 12px rgba(0,0,0,0.08);
    --shadow-lg: 0 8px 32px rgba(0,0,0,0.12);
    --radius: 14px;
    --radius-sm: 8px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Heebo', sans-serif;
    background: #f0f4f8;
    color: var(--text);
    min-height: 100vh;
    direction: rtl;
  }

  /* ── HEADER ── */
  .app-header {
    background: linear-gradient(135deg, #1a472a 0%, #2d7a4f 60%, #3d9960 100%);
    color: white;
    padding: 20px 24px 16px;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 4px 20px rgba(45,122,79,0.35);
  }
  .header-top {
    display: flex;
    align-items: center;
    gap: 14px;
    margin-bottom: 10px;
  }
  .logo-circle {
    width: 48px; height: 48px;
    background: rgba(255,255,255,0.2);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 22px;
    border: 2px solid rgba(255,255,255,0.35);
    flex-shrink: 0;
  }
  .header-title { font-size: 18px; font-weight: 800; line-height: 1.2; }
  .header-sub { font-size: 12px; opacity: 0.8; font-weight: 400; }

  /* progress bar in header */
  .header-progress {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .progress-bar-wrap {
    flex: 1;
    height: 6px;
    background: rgba(255,255,255,0.25);
    border-radius: 3px;
    overflow: hidden;
  }
  .progress-bar-fill {
    height: 100%;
    background: #fff;
    border-radius: 3px;
    transition: width 0.4s ease;
    width: 0%;
  }
  .progress-label {
    font-size: 12px;
    font-weight: 600;
    opacity: 0.9;
    white-space: nowrap;
  }

  /* ── SCREENS ── */
  .screen { display: none; }
  .screen.active { display: block; }

  /* ── COVER SCREEN ── */
  #screen-cover {
    padding: 24px 20px;
  }
  .cover-card {
    background: white;
    border-radius: var(--radius);
    padding: 28px 24px;
    box-shadow: var(--shadow);
    margin-bottom: 16px;
  }
  .cover-card h2 {
    font-size: 20px;
    font-weight: 800;
    color: var(--green);
    margin-bottom: 18px;
    padding-bottom: 12px;
    border-bottom: 2px solid var(--green-light);
  }
  .field-group { margin-bottom: 16px; }
  .field-label {
    font-size: 13px;
    font-weight: 600;
    color: var(--gray);
    margin-bottom: 6px;
    display: block;
  }
  .field-input {
    width: 100%;
    padding: 12px 14px;
    border: 1.5px solid var(--border);
    border-radius: var(--radius-sm);
    font-size: 15px;
    font-family: 'Heebo', sans-serif;
    color: var(--text);
    background: var(--gray-light);
    transition: border-color 0.2s, background 0.2s;
    direction: rtl;
  }
  .field-input:focus {
    outline: none;
    border-color: var(--green);
    background: white;
  }
  .meals-checkboxes {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 4px;
  }
  .meal-chip {
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 8px 14px;
    border: 1.5px solid var(--border);
    border-radius: 20px;
    cursor: pointer;
    font-size: 13px;
    font-weight: 500;
    background: var(--gray-light);
    transition: all 0.2s;
    user-select: none;
  }
  .meal-chip input { display: none; }
  .meal-chip.selected {
    background: var(--green-light);
    border-color: var(--green);
    color: var(--green);
    font-weight: 700;
  }
  .start-btn {
    width: 100%;
    padding: 16px;
    background: linear-gradient(135deg, var(--green), var(--green-mid));
    color: white;
    border: none;
    border-radius: var(--radius);
    font-size: 17px;
    font-weight: 800;
    font-family: 'Heebo', sans-serif;
    cursor: pointer;
    box-shadow: 0 4px 16px rgba(45,122,79,0.35);
    transition: transform 0.15s, box-shadow 0.15s;
    letter-spacing: 0.5px;
  }
  .start-btn:active { transform: scale(0.98); }

  /* ── NAV PILLS ── */
  .section-nav {
    padding: 14px 20px 0;
    overflow-x: auto;
    white-space: nowrap;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: none;
  }
  .section-nav::-webkit-scrollbar { display: none; }
  .nav-pills {
    display: inline-flex;
    gap: 8px;
    padding-bottom: 4px;
  }
  .nav-pill {
    padding: 7px 14px;
    border-radius: 20px;
    border: 1.5px solid var(--border);
    background: white;
    font-size: 12px;
    font-weight: 600;
    font-family: 'Heebo', sans-serif;
    cursor: pointer;
    transition: all 0.2s;
    white-space: nowrap;
    color: var(--gray);
    position: relative;
  }
  .nav-pill.active {
    background: var(--green);
    border-color: var(--green);
    color: white;
  }
  .nav-pill.done:not(.active) {
    background: var(--green-light);
    border-color: var(--green);
    color: var(--green);
  }
  .nav-pill .pill-dot {
    display: inline-block;
    width: 6px; height: 6px;
    border-radius: 50%;
    background: currentColor;
    margin-left: 5px;
    vertical-align: middle;
    opacity: 0.6;
  }

  /* ── SECTIONS ── */
  .sections-wrap {
    padding: 16px 20px 120px;
  }
  .section-card {
    background: white;
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    margin-bottom: 16px;
    overflow: hidden;
    display: none;
  }
  .section-card.active { display: block; }

  .section-header {
    padding: 16px 20px 14px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .section-icon {
    width: 40px; height: 40px;
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px;
    flex-shrink: 0;
  }
  .section-title-wrap { flex: 1; }
  .section-title { font-size: 16px; font-weight: 800; color: var(--text); }
  .section-score-badge {
    padding: 4px 12px;
    border-radius: 12px;
    font-size: 14px;
    font-weight: 800;
    background: var(--gray-light);
    color: var(--gray);
    transition: background 0.3s, color 0.3s;
  }
  .section-score-badge.high { background: var(--green-light); color: var(--green); }
  .section-score-badge.mid { background: var(--orange-light); color: var(--orange); }
  .section-score-badge.low { background: var(--red-light); color: var(--red); }

  /* items */
  .items-list { padding: 8px 0; }
  .item-row {
    padding: 12px 20px;
    border-bottom: 1px solid #f3f4f6;
    display: flex;
    align-items: flex-start;
    gap: 10px;
  }
  .item-row:last-of-type { border-bottom: none; }
  .item-text {
    flex: 1;
    font-size: 13.5px;
    line-height: 1.5;
    color: var(--text);
    padding-top: 2px;
  }
  .item-controls {
    display: flex;
    gap: 6px;
    flex-shrink: 0;
  }
  .status-btn {
    padding: 6px 11px;
    border-radius: 8px;
    border: 1.5px solid var(--border);
    background: white;
    font-size: 11px;
    font-weight: 700;
    font-family: 'Heebo', sans-serif;
    cursor: pointer;
    transition: all 0.15s;
    white-space: nowrap;
  }
  .status-btn[data-val="תקין"].selected { background: var(--green); border-color: var(--green); color: white; }
  .status-btn[data-val="תקין חלקי"].selected { background: var(--orange); border-color: var(--orange); color: white; }
  .status-btn[data-val="לא תקין"].selected { background: var(--red); border-color: var(--red); color: white; }
  .status-btn[data-val="לא נבדק"].selected { background: #64748b; border-color: #64748b; color: white; }

  /* notes + photo */
  .section-footer {
    padding: 14px 20px 18px;
    border-top: 1px solid #f3f4f6;
    background: #fafafa;
  }
  .notes-label {
    font-size: 12px;
    font-weight: 700;
    color: var(--gray);
    margin-bottom: 7px;
    display: flex;
    align-items: center;
    gap: 5px;
  }
  .notes-textarea {
    width: 100%;
    min-height: 70px;
    padding: 10px 12px;
    border: 1.5px solid var(--border);
    border-radius: var(--radius-sm);
    font-size: 13px;
    font-family: 'Heebo', sans-serif;
    resize: vertical;
    direction: rtl;
    color: var(--text);
    background: white;
    transition: border-color 0.2s;
  }
  .notes-textarea:focus { outline: none; border-color: var(--green); }

  .photo-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-top: 12px;
  }
  .photo-btn {
    display: flex;
    align-items: center;
    gap: 7px;
    padding: 9px 16px;
    background: white;
    border: 1.5px solid var(--border);
    border-radius: var(--radius-sm);
    font-size: 13px;
    font-weight: 600;
    font-family: 'Heebo', sans-serif;
    cursor: pointer;
    color: var(--gray);
    transition: all 0.2s;
  }
  .photo-btn:hover { border-color: var(--green); color: var(--green); }
  .photo-btn.has-photo { border-color: var(--green); color: var(--green); background: var(--green-light); }
  .photo-count { font-size: 11px; color: var(--gray); }

  .photo-thumbs {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 10px;
  }
  .photo-thumb-wrap {
    position: relative;
    width: 64px; height: 64px;
  }
  .photo-thumb {
    width: 64px; height: 64px;
    object-fit: cover;
    border-radius: 8px;
    border: 1.5px solid var(--border);
  }
  .thumb-del {
    position: absolute;
    top: -5px; left: -5px;
    width: 20px; height: 20px;
    background: var(--red);
    border: none;
    border-radius: 50%;
    color: white;
    font-size: 12px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-weight: 700;
    line-height: 1;
  }

  /* nav buttons */
  .nav-buttons {
    position: fixed;
    bottom: 0; right: 0; left: 0;
    padding: 14px 20px;
    background: white;
    border-top: 1px solid var(--border);
    display: flex;
    gap: 10px;
    z-index: 99;
    box-shadow: 0 -4px 20px rgba(0,0,0,0.08);
  }
  .nav-btn {
    flex: 1;
    padding: 14px;
    border-radius: var(--radius-sm);
    border: none;
    font-size: 15px;
    font-weight: 700;
    font-family: 'Heebo', sans-serif;
    cursor: pointer;
    transition: all 0.15s;
  }
  .nav-btn.prev {
    background: var(--gray-light);
    color: var(--gray);
  }
  .nav-btn.next {
    background: var(--green);
    color: white;
    box-shadow: 0 3px 12px rgba(45,122,79,0.3);
  }
  .nav-btn.finish {
    background: linear-gradient(135deg, #1a472a, var(--green));
    color: white;
    box-shadow: 0 3px 14px rgba(45,122,79,0.4);
  }

  /* ── SUMMARY SCREEN ── */
  #screen-summary {
    padding: 20px;
    padding-bottom: 100px;
  }
  .summary-hero {
    background: linear-gradient(135deg, #1a472a, var(--green-mid));
    border-radius: var(--radius);
    padding: 28px 24px;
    color: white;
    text-align: center;
    margin-bottom: 16px;
    box-shadow: var(--shadow-lg);
  }
  .summary-score-num {
    font-size: 72px;
    font-weight: 800;
    line-height: 1;
    margin-bottom: 4px;
  }
  .summary-score-label { font-size: 16px; opacity: 0.85; font-weight: 500; }
  .summary-station { font-size: 14px; margin-top: 10px; opacity: 0.75; }

  .summary-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 16px;
  }
  .summary-item {
    background: white;
    border-radius: var(--radius-sm);
    padding: 14px 16px;
    box-shadow: var(--shadow);
  }
  .si-label { font-size: 11px; color: var(--gray); font-weight: 600; margin-bottom: 6px; }
  .si-score {
    font-size: 22px;
    font-weight: 800;
  }
  .si-score.high { color: var(--green); }
  .si-score.mid { color: var(--orange); }
  .si-score.low { color: var(--red); }
  .si-name { font-size: 12px; color: var(--text); font-weight: 600; margin-top: 3px; }

  .exec-card {
    background: white;
    border-radius: var(--radius);
    padding: 20px;
    box-shadow: var(--shadow);
    margin-bottom: 16px;
  }
  .exec-card h3 {
    font-size: 15px;
    font-weight: 800;
    color: var(--green);
    margin-bottom: 12px;
    padding-bottom: 10px;
    border-bottom: 2px solid var(--green-light);
  }
  .exec-textarea {
    width: 100%;
    min-height: 100px;
    padding: 12px;
    border: 1.5px solid var(--border);
    border-radius: var(--radius-sm);
    font-size: 14px;
    font-family: 'Heebo', sans-serif;
    resize: vertical;
    direction: rtl;
    color: var(--text);
  }
  .exec-textarea:focus { outline: none; border-color: var(--green); }

  .pdf-btn {
    width: 100%;
    padding: 17px;
    background: linear-gradient(135deg, #1a472a, var(--green-mid));
    color: white;
    border: none;
    border-radius: var(--radius);
    font-size: 17px;
    font-weight: 800;
    font-family: 'Heebo', sans-serif;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    box-shadow: 0 4px 18px rgba(45,122,79,0.38);
    transition: transform 0.15s;
    margin-bottom: 12px;
  }
  .pdf-btn:active { transform: scale(0.98); }

  .new-btn {
    width: 100%;
    padding: 14px;
    background: white;
    color: var(--green);
    border: 2px solid var(--green);
    border-radius: var(--radius);
    font-size: 15px;
    font-weight: 700;
    font-family: 'Heebo', sans-serif;
    cursor: pointer;
  }

  /* toast */
  .toast {
    position: fixed;
    bottom: 90px; right: 20px; left: 20px;
    background: #1a1a2e;
    color: white;
    padding: 13px 18px;
    border-radius: var(--radius-sm);
    font-size: 14px;
    font-weight: 600;
    text-align: center;
    z-index: 999;
    opacity: 0;
    transform: translateY(10px);
    transition: all 0.3s;
    pointer-events: none;
  }
  .toast.show { opacity: 1; transform: translateY(0); }

  /* PDF hidden render */
  #pdf-render {
    position: fixed;
    left: -9999px;
    top: 0;
    width: 794px;
    direction: rtl;
    background: white;
    font-family: 'Heebo', sans-serif;
    padding: 40px;
    box-sizing: border-box;
  }
  .pdf-title { font-size: 26px; font-weight: 800; color: #1a472a; text-align: center; margin-bottom: 4px; }
  .pdf-sub { font-size: 14px; color: #666; text-align: center; margin-bottom: 24px; }
  .pdf-meta-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 20px; }
  .pdf-meta-item { background: #f8f9fa; border-radius: 8px; padding: 12px 16px; }
  .pdf-meta-label { font-size: 11px; color: #888; font-weight: 700; margin-bottom: 4px; }
  .pdf-meta-value { font-size: 15px; font-weight: 700; }
  .pdf-total { background: #1a472a; color: white; border-radius: 10px; padding: 16px 20px; text-align: center; margin-bottom: 24px; }
  .pdf-total-score { font-size: 48px; font-weight: 800; line-height: 1; }
  .pdf-total-label { font-size: 14px; opacity: 0.8; }
  .pdf-exec { background: #e8f5ee; border-radius: 8px; padding: 16px; margin-bottom: 20px; }
  .pdf-exec-title { font-size: 14px; font-weight: 800; color: #1a472a; margin-bottom: 8px; }
  .pdf-exec-text { font-size: 13px; line-height: 1.6; }
  .pdf-section { margin-bottom: 18px; page-break-inside: avoid; }
  .pdf-sec-header { display: flex; justify-content: space-between; align-items: center; background: #f0f4f8; border-radius: 6px; padding: 10px 14px; margin-bottom: 8px; }
  .pdf-sec-name { font-size: 14px; font-weight: 800; }
  .pdf-sec-score { font-size: 16px; font-weight: 800; }
  .pdf-sec-score.high { color: #2d7a4f; }
  .pdf-sec-score.mid { color: #e67e22; }
  .pdf-sec-score.low { color: #c0392b; }
  .pdf-item-row { display: flex; justify-content: space-between; padding: 6px 14px; border-bottom: 1px solid #f0f0f0; font-size: 12px; }
  .pdf-item-status { font-weight: 700; }
  .pdf-item-status.תקין { color: #2d7a4f; }
  .pdf-item-status.partial { color: #e67e22; }
  .pdf-item-status.bad { color: #c0392b; }
  .pdf-item-status.na { color: #64748b; }
  .pdf-notes { padding: 8px 14px; font-size: 12px; color: #555; background: #fafafa; border-radius: 4px; margin-top: 4px; }
  .pdf-photo { width: 100%; max-height: 180px; object-fit: cover; border-radius: 6px; margin-top: 8px; }
</style>
</head>
<body>

<!-- HEADER -->
<div class="app-header" id="app-header">
  <div class="header-top">
    <div class="logo-circle">🏭</div>
    <div>
      <div class="header-title">אבטחת איכות מעבדה</div>
      <div class="header-sub">ניר עציון</div>
    </div>
  </div>
  <div class="header-progress" id="header-progress" style="display:none">
    <div class="progress-bar-wrap">
      <div class="progress-bar-fill" id="progress-fill"></div>
    </div>
    <span class="progress-label" id="progress-label">0 / 10</span>
  </div>
</div>

<!-- SECTION NAV (hidden on cover) -->
<div class="section-nav" id="section-nav" style="display:none">
  <div class="nav-pills" id="nav-pills"></div>
</div>

<!-- ── SCREEN: COVER ── -->
<div id="screen-cover" class="screen active">
  <div class="cover-card">
    <h2>📋 פרטי ביקורת</h2>

    <div class="field-group">
      <label class="field-label">שם מבצע הביקורת</label>
      <input type="text" class="field-input" id="inspector-name" placeholder="הכנס שם...">
    </div>
    <div class="field-group">
      <label class="field-label">ביקורת בתחנה</label>
      <input type="text" class="field-input" id="station-name" placeholder="שם התחנה / מספר חדר...">
    </div>
    <div class="field-group">
      <label class="field-label">שם מנהל התחנה</label>
      <input type="text" class="field-input" id="manager-name" placeholder="שם המנהל...">
    </div>
    <div class="field-group">
      <label class="field-label">תאריך</label>
      <input type="date" class="field-input" id="visit-date">
    </div>
    <div class="field-group">
      <label class="field-label">שעה</label>
      <input type="time" class="field-input" id="visit-time">
    </div>
    <div class="field-group">
      <label class="field-label">ארוחות מוגשות בתחנה</label>
      <div class="meals-checkboxes">
        <label class="meal-chip" id="chip-breakfast"><input type="checkbox" value="ארוחת בוקר"> 🌅 ארוחת בוקר</label>
        <label class="meal-chip" id="chip-lunch"><input type="checkbox" value="ארוחת צהריים"> 🌞 ארוחת צהריים</label>
        <label class="meal-chip" id="chip-dinner"><input type="checkbox" value="ארוחת ערב"> 🌙 ארוחת ערב</label>
      </div>
    </div>
  </div>
  <button class="start-btn" onclick="startInspection()">▶ התחל ביקורת</button>
</div>

<!-- ── SCREEN: SECTIONS ── -->
<div id="screen-sections" class="screen">
  <div class="sections-wrap" id="sections-wrap"></div>
  <div class="nav-buttons" id="nav-buttons">
    <button class="nav-btn prev" id="btn-prev" onclick="goPrev()">→ הקודם</button>
    <button class="nav-btn next" id="btn-next" onclick="goNext()">הבא ←</button>
  </div>
</div>

<!-- ── SCREEN: SUMMARY ── -->
<div id="screen-summary" class="screen">
  <div class="summary-hero">
    <div class="summary-score-num" id="sum-score">—</div>
    <div class="summary-score-label">ציון כולל</div>
    <div class="summary-station" id="sum-station"></div>
  </div>
  <div class="summary-grid" id="summary-grid"></div>

  <div class="exec-card">
    <h3>📝 תקציר מנהלים</h3>
    <textarea class="exec-textarea" id="exec-summary" placeholder="הזן תקציר מנהלים..."></textarea>
  </div>

  <button class="pdf-btn" onclick="generatePDF()">
    <span>📄</span> ייצא דוח PDF
  </button>
  <button class="new-btn" onclick="newInspection()">+ ביקורת חדשה</button>
</div>

<div class="toast" id="toast"></div>

<!-- PDF RENDER AREA -->
<div id="pdf-render"></div>

<script>
// ══════════════════════════════════════════════
// DATA STRUCTURE
// ══════════════════════════════════════════════
const SECTIONS = [
  {
    id: 'env', icon: '🏢', title: 'סביבת המפעל ואזור הכניסה', color: '#2196F3',
    items: [
      'חצר ואזור כניסה נקי ומסודר (ללא קרטונים וציודים)',
      'האם קיימת הפרדה בין כניסת מזון מוכן וחו"ג גולמי?',
      'האם קירות, תקרה ורצפה שלמים וחלקים?',
      'האם קירות, תקרה ורצפה ברי ניקוי בקלות?',
      'האם קיימים רשתות בחלונות/דלתות?',
      'האם קיים מיזוג אוויר באזורי הטיפול במזון וחדר האוכל?',
      'האם נצפו מוקדי מים עומדים? נזילות/סתימות?'
    ]
  },
  {
    id: 'cold', icon: '❄️', title: 'נפחי אחסון קירור והקפאה', color: '#00BCD4',
    items: [
      'האם המקררים/מקפיאים משולטים וממוספרים כנדרש?',
      'האם תקינים? ויזואלית ומכנית? (ללא שבר, חלודה, גומיות קרועות, טמפ\' תקינה)',
      'קיים מד טמפ\' תקין?',
      'האם המקרר/מקפיא נקי ומסודר? (גוף+דלת, גומיות, מדפים, מאוורר וכד\')',
      'קיימת הפרדה בין גולמי למוכן לאכילה?',
      'מילוי טפסי בקרת טמפ\' במקררים ומקפיאים 2 פעמים ביום כנדרש ובאופן רציף?'
    ]
  },
  {
    id: 'eggs', icon: '🥚', title: 'אחסון ביצים טריות', color: '#FF9800',
    items: [
      'האם מאוחסנות במקרר ייעודי?',
      'אחסון מתבצע בקופסאות נקיות ומכוסות? (איסור לאחסן באריזת קרטון מקורית)',
      'האם העובדים פועלים ע"פ ההנחיות בעבודה עם ביצים טריות? (מדור נפרד, כפפות, שטיפת ידיים)'
    ]
  },
  {
    id: 'storage', icon: '📦', title: 'מחסן ואזורי אחסון', color: '#795548',
    items: [
      'האם המחסן מסודר ונקי?',
      'האם האחסון מתבצע בהגבהה? תוך הפרדה בין מוצרי אריזה ומוצרי מזון?',
      'האם המזון/אריזה ארוזים בצורה איכותית?',
      'מוצרי ניקוי מרוכזים במקום אחד בנפרד? נעולים בארון נפרד?',
      'בדיקת פגי תוקף, עבודה לפי FEFO?'
    ]
  },
  {
    id: 'food', icon: '🍳', title: 'עיבוד וטיפול במזון', color: '#F44336',
    items: [
      'האם המטבח מחולק למדורי עבודה?',
      'האם מתבצע תהליך הפשרה ב.ע.ד בתחנה?',
      'האם קיים מקרר ייעודי להפשרה?',
      'האם נוהל הפשרה ידוע ומוכר לצוות העובדים?',
      'האם תזרים העבודה הוא תקין?',
      'האם מתקיימת עבודה ע"פ קוד צבעים הנהוג בניר עציון?',
      'קיים שילוט של קוד הצבעים בתחנה?',
      'האם קיים ברז וכיור + אמצעי היגיינה (סבון, חיטוי ונייר ניגוב) זמינים, תקינים ומלאים?',
      'האם נשמרות דוגמאות מזון ולמשך הזמן הנדרש?',
      'האם קיים מד טמפ\' דקר תקין בתחנה?',
      'האם עובדי התחנה מבצעים מעקב טמפ\' של המזון לאורך התהליך? האם קיים תיעוד רציף?',
      'האם התבלינים/קטניות מאוחסנים בצורה תקינה (שם, תאריך פתיחה ותוקף)?',
      'האם תנורי החימום תקינים ונקיים?',
      'האם ארון החימום תקין ונקי?'
    ]
  },
  {
    id: 'veggies', icon: '🥬', title: 'שטיפה וחיטוי ירקות', color: '#4CAF50',
    items: [
      'האם נוהל החיטוי מוכר וידוע לכל העובדים?',
      'חיטוי מתבצע בפיילה/כיור',
      'האם כמות המים ידועה ומסומנת (על גבי הכיור)?',
      'עבודה עם טבליות חיטוי/נוזל חיטוי',
      'האם תהליך החיטוי מתועד בטופס?',
      'האם מכינים סלטים בתחנה?',
      'האם הכנת הסלטים באזור מופרד מאזור החיטוי?',
      'האם סלטים מוכנים מאוחסנים בקירור עד לזמן ההגשה?'
    ]
  },
  {
    id: 'serving', icon: '🍽️', title: 'אזור ההגשה + פסי ההגשה', color: '#9C27B0',
    items: [
      'האם פסי ההגשה חם/קר תקינים? (ללא שבר, טמפ\' תקינה)',
      'האם פסי ההגשה, פלנצ\'ה, צ\'יפסרים נקיים?',
      'שמן הטיגון בצ\'יפסר נקי?',
      'האם קיים תיעוד של החלפת שמן הטיגון בטופס?',
      'האם נוהל החלפת שמן טיגון ידוע ומוכר לעובדים?'
    ]
  },
  {
    id: 'wash', icon: '🚿', title: 'חדר שטיפת כלים', color: '#607D8B',
    items: [
      'התרשמות כללית',
      'האם החדר נקי ומסודר?',
      'האם הציוד והכלים נקיים בצורה נאותה?',
      'האם חומרי הניקוי מאוחסנים בהגבהה? פקוקים?',
      'האם חומרי הניקוי בתוקף?'
    ]
  },
  {
    id: 'diningroom', icon: '🪑', title: 'חדר אוכל', color: '#FF5722',
    items: [
      'האם חדר האוכל נקי ומסודר?',
      'האם הכלים והציוד נקיים ושלמים? (מגשים, כסאות, שולחנות, מפות, מתקן מפיות, מלח/פלפל)',
      'האם מכונת השתייה תקינה ונקייה?'
    ]
  },
  {
    id: 'workers', icon: '👷', title: 'עובדים', color: '#3F51B5',
    items: [
      'האם העובדים לובשים בגדי עבודה נקיים? נעלי עבודה?',
      'האם לעובדים יש כיסוי ראש?',
      'האם העובדים מעשנים בשטח המטבח וחדר האוכל?',
      'האם קיים תיעוד בטופס היגיינת עובדים?',
      'התרשמות כללית – האם העובדים מודעים לדרישות והנחיות ופועלים על פיהם?'
    ]
  }
];

const STATUS_OPTIONS = ['תקין', 'תקין חלקי', 'לא תקין', 'לא נבדק'];

// State
let state = {
  inspector: '', station: '', manager: '', date: '', time: '', meals: [],
  sections: {},
  currentSection: 0,
  execSummary: ''
};

// Initialize sections state
SECTIONS.forEach(sec => {
  state.sections[sec.id] = {
    items: sec.items.map(() => ''),
    notes: '',
    photos: []  // base64 strings
  };
});

// ══════════════════════════════════════════════
// COVER
// ══════════════════════════════════════════════
document.addEventListener('DOMContentLoaded', () => {
  const now = new Date();
  document.getElementById('visit-date').value = now.toISOString().split('T')[0];
  document.getElementById('visit-time').value = now.toTimeString().slice(0,5);

  document.querySelectorAll('.meal-chip').forEach(chip => {
    chip.addEventListener('click', () => {
      chip.classList.toggle('selected');
    });
  });
});

function startInspection() {
  state.inspector = document.getElementById('inspector-name').value.trim();
  state.station   = document.getElementById('station-name').value.trim();
  state.manager   = document.getElementById('manager-name').value.trim();
  state.date      = document.getElementById('visit-date').value;
  state.time      = document.getElementById('visit-time').value;
  state.meals     = [...document.querySelectorAll('.meal-chip.selected')]
                      .map(c => c.querySelector('input').value);

  if (!state.inspector || !state.station) {
    showToast('נא למלא שם מבצע ביקורת ושם תחנה');
    return;
  }

  buildSections();
  showScreen('sections');
  document.getElementById('header-progress').style.display = 'flex';
  document.getElementById('section-nav').style.display = 'block';
  buildNavPills();
  goToSection(0);
}

// ══════════════════════════════════════════════
// BUILD SECTIONS UI
// ══════════════════════════════════════════════
function buildSections() {
  const wrap = document.getElementById('sections-wrap');
  wrap.innerHTML = '';

  SECTIONS.forEach((sec, si) => {
    const card = document.createElement('div');
    card.className = 'section-card';
    card.id = `sec-card-${si}`;

    // header
    card.innerHTML = `
      <div class="section-header">
        <div class="section-icon" style="background:${sec.color}22">${sec.icon}</div>
        <div class="section-title-wrap">
          <div class="section-title">${sec.title}</div>
        </div>
        <div class="section-score-badge" id="score-badge-${si}">—</div>
      </div>
      <div class="items-list" id="items-${si}"></div>
      <div class="section-footer">
        <div class="notes-label">💬 הערות</div>
        <textarea class="notes-textarea" id="notes-${si}" placeholder="הוסף הערות לקטגוריה זו..." oninput="saveNotes(${si}, this.value)"></textarea>
        <div class="photo-row">
          <button class="photo-btn" id="photo-btn-${si}" onclick="triggerPhoto(${si})">📷 צרף תמונה</button>
          <span class="photo-count" id="photo-count-${si}"></span>
          <input type="file" accept="image/*" capture="environment" style="display:none" id="file-input-${si}" onchange="handlePhoto(${si}, event)">
        </div>
        <div class="photo-thumbs" id="thumbs-${si}"></div>
      </div>
    `;

    // items
    const itemsList = card.querySelector(`#items-${si}`);
    sec.items.forEach((item, ii) => {
      const row = document.createElement('div');
      row.className = 'item-row';
      row.innerHTML = `
        <div class="item-text">${item}</div>
        <div class="item-controls" id="ctrl-${si}-${ii}">
          ${STATUS_OPTIONS.map(s => `<button class="status-btn" data-val="${s}" data-si="${si}" data-ii="${ii}" onclick="setStatus(${si},${ii},'${s}')">${shortLabel(s)}</button>`).join('')}
        </div>
      `;
      itemsList.appendChild(row);
    });

    wrap.appendChild(card);
  });
}

function shortLabel(s) {
  if (s === 'תקין') return '✓';
  if (s === 'תקין חלקי') return '~';
  if (s === 'לא תקין') return '✗';
  if (s === 'לא נבדק') return 'N/A';
  return s;
}

// ══════════════════════════════════════════════
// NAV PILLS
// ══════════════════════════════════════════════
function buildNavPills() {
  const pills = document.getElementById('nav-pills');
  pills.innerHTML = '';
  SECTIONS.forEach((sec, i) => {
    const p = document.createElement('button');
    p.className = 'nav-pill';
    p.id = `pill-${i}`;
    p.innerHTML = `${sec.icon} ${sec.title}`;
    p.onclick = () => goToSection(i);
    pills.appendChild(p);
  });
}

function updatePills() {
  SECTIONS.forEach((sec, i) => {
    const p = document.getElementById(`pill-${i}`);
    if (!p) return;
    p.className = 'nav-pill';
    if (i === state.currentSection) p.classList.add('active');
    else if (isSectionDone(i)) p.classList.add('done');
  });
  // scroll active pill into view
  const activePill = document.getElementById(`pill-${state.currentSection}`);
  if (activePill) activePill.scrollIntoView({ behavior: 'smooth', inline: 'center', block: 'nearest' });
}

function isSectionDone(si) {
  return state.sections[SECTIONS[si].id].items.every(v => v !== '');
}

// ══════════════════════════════════════════════
// NAVIGATION
// ══════════════════════════════════════════════
function goToSection(si) {
  // hide all
  document.querySelectorAll('.section-card').forEach(c => c.classList.remove('active'));
  const card = document.getElementById(`sec-card-${si}`);
  if (card) card.classList.add('active');

  state.currentSection = si;

  // restore notes
  const notesEl = document.getElementById(`notes-${si}`);
  if (notesEl) notesEl.value = state.sections[SECTIONS[si].id].notes;

  // restore photos
  renderThumbs(si);

  // restore status buttons
  SECTIONS[si].items.forEach((_, ii) => {
    const val = state.sections[SECTIONS[si].id].items[ii];
    const btns = document.querySelectorAll(`#ctrl-${si}-${ii} .status-btn`);
    btns.forEach(b => {
      b.classList.toggle('selected', b.dataset.val === val);
    });
  });

  // update nav buttons
  document.getElementById('btn-prev').style.display = si === 0 ? 'none' : 'flex';
  const isLast = si === SECTIONS.length - 1;
  const nextBtn = document.getElementById('btn-next');
  nextBtn.textContent = isLast ? '✅ סיום ביקורת' : 'הבא ←';
  nextBtn.className = 'nav-btn ' + (isLast ? 'finish' : 'next');

  updateProgress();
  updatePills();
  updateSectionScore(si);
}

function goPrev() {
  if (state.currentSection > 0) goToSection(state.currentSection - 1);
}
function goNext() {
  if (state.currentSection < SECTIONS.length - 1) {
    goToSection(state.currentSection + 1);
  } else {
    finishInspection();
  }
}

function updateProgress() {
  const answered = SECTIONS.reduce((tot, sec, si) => {
    return tot + state.sections[sec.id].items.filter(v => v !== '').length;
  }, 0);
  const total = SECTIONS.reduce((t, s) => t + s.items.length, 0);
  const pct = total ? Math.round(answered / total * 100) : 0;
  document.getElementById('progress-fill').style.width = pct + '%';
  document.getElementById('progress-label').textContent = `${pct}%`;
}

// ══════════════════════════════════════════════
// STATUS
// ══════════════════════════════════════════════
function setStatus(si, ii, val) {
  const secId = SECTIONS[si].id;
  state.sections[secId].items[ii] = val;
  const btns = document.querySelectorAll(`#ctrl-${si}-${ii} .status-btn`);
  btns.forEach(b => b.classList.toggle('selected', b.dataset.val === val));
  updateSectionScore(si);
  updateProgress();
  updatePills();
}

function saveNotes(si, val) {
  state.sections[SECTIONS[si].id].notes = val;
}

function sectionScore(si) {
  const items = state.sections[SECTIONS[si].id].items;
  const relevant = items.filter(v => v !== '' && v !== 'לא נבדק');
  if (!relevant.length) return null;
  const ok = relevant.filter(v => v === 'תקין').length;
  const partial = relevant.filter(v => v === 'תקין חלקי').length;
  return Math.round(((ok + partial * 0.5) / relevant.length) * 100);
}

function updateSectionScore(si) {
  const score = sectionScore(si);
  const badge = document.getElementById(`score-badge-${si}`);
  if (!badge) return;
  if (score === null) { badge.textContent = '—'; badge.className = 'section-score-badge'; return; }
  badge.textContent = score;
  badge.className = 'section-score-badge ' + (score >= 90 ? 'high' : score >= 70 ? 'mid' : 'low');
}

// ══════════════════════════════════════════════
// PHOTOS
// ══════════════════════════════════════════════
function triggerPhoto(si) {
  document.getElementById(`file-input-${si}`).click();
}
function handlePhoto(si, event) {
  const files = event.target.files;
  const secId = SECTIONS[si].id;
  Array.from(files).forEach(file => {
    const reader = new FileReader();
    reader.onload = e => {
      state.sections[secId].photos.push(e.target.result);
      renderThumbs(si);
    };
    reader.readAsDataURL(file);
  });
  event.target.value = '';
}
function renderThumbs(si) {
  const secId = SECTIONS[si].id;
  const photos = state.sections[secId].photos;
  const wrap = document.getElementById(`thumbs-${si}`);
  const btn = document.getElementById(`photo-btn-${si}`);
  const cnt = document.getElementById(`photo-count-${si}`);
  if (!wrap) return;
  wrap.innerHTML = '';
  photos.forEach((src, pi) => {
    const w = document.createElement('div');
    w.className = 'photo-thumb-wrap';
    w.innerHTML = `<img class="photo-thumb" src="${src}"><button class="thumb-del" onclick="removePhoto(${si},${pi})">×</button>`;
    wrap.appendChild(w);
  });
  btn.className = 'photo-btn' + (photos.length ? ' has-photo' : '');
  cnt.textContent = photos.length ? `${photos.length} תמונה/ות` : '';
}
function removePhoto(si, pi) {
  const secId = SECTIONS[si].id;
  state.sections[secId].photos.splice(pi, 1);
  renderThumbs(si);
}

// ══════════════════════════════════════════════
// SUMMARY
// ══════════════════════════════════════════════
function finishInspection() {
  // calc total score
  const scores = SECTIONS.map((_, si) => sectionScore(si)).filter(s => s !== null);
  const total = scores.length ? Math.round(scores.reduce((a,b)=>a+b,0)/scores.length) : 0;

  document.getElementById('sum-score').textContent = total;
  document.getElementById('sum-station').textContent =
    `${state.station}  ·  ${state.inspector}  ·  ${formatDate(state.date)}`;

  // grid
  const grid = document.getElementById('summary-grid');
  grid.innerHTML = '';
  SECTIONS.forEach((sec, si) => {
    const sc = sectionScore(si);
    const cls = sc === null ? '' : sc >= 90 ? 'high' : sc >= 70 ? 'mid' : 'low';
    grid.innerHTML += `
      <div class="summary-item">
        <div class="si-label">${sec.icon}</div>
        <div class="si-score ${cls}">${sc !== null ? sc : '—'}</div>
        <div class="si-name">${sec.title}</div>
      </div>`;
  });

  showScreen('summary');
  document.getElementById('section-nav').style.display = 'none';
  document.getElementById('header-progress').style.display = 'none';
}

// ══════════════════════════════════════════════
// PDF
// ══════════════════════════════════════════════
async function generatePDF() {
  showToast('מייצר דוח PDF...');
  const execSummary = document.getElementById('exec-summary').value;

  const scores = SECTIONS.map((_, si) => sectionScore(si)).filter(s => s !== null);
  const total = scores.length ? Math.round(scores.reduce((a,b)=>a+b,0)/scores.length) : 0;

  const render = document.getElementById('pdf-render');

  let html = `
    <div class="pdf-title">אבטחת איכות מעבדה – ניר עציון</div>
    <div class="pdf-sub">דוח ביקורת</div>
    <div class="pdf-meta-grid">
      <div class="pdf-meta-item"><div class="pdf-meta-label">מבצע הביקורת</div><div class="pdf-meta-value">${state.inspector}</div></div>
      <div class="pdf-meta-item"><div class="pdf-meta-label">תחנה</div><div class="pdf-meta-value">${state.station}</div></div>
      <div class="pdf-meta-item"><div class="pdf-meta-label">מנהל התחנה</div><div class="pdf-meta-value">${state.manager || '—'}</div></div>
      <div class="pdf-meta-item"><div class="pdf-meta-label">תאריך ושעה</div><div class="pdf-meta-value">${formatDate(state.date)} ${state.time}</div></div>
      ${state.meals.length ? `<div class="pdf-meta-item" style="grid-column:1/-1"><div class="pdf-meta-label">ארוחות</div><div class="pdf-meta-value">${state.meals.join(' | ')}</div></div>` : ''}
    </div>
    <div class="pdf-total">
      <div class="pdf-total-score">${total}</div>
      <div class="pdf-total-label">ציון כולל</div>
    </div>`;

  if (execSummary) {
    html += `<div class="pdf-exec"><div class="pdf-exec-title">📝 תקציר מנהלים</div><div class="pdf-exec-text">${execSummary.replace(/\n/g,'<br>')}</div></div>`;
  }

  SECTIONS.forEach((sec, si) => {
    const sc = sectionScore(si);
    const cls = sc === null ? '' : sc >= 90 ? 'high' : sc >= 70 ? 'mid' : 'low';
    html += `<div class="pdf-section">
      <div class="pdf-sec-header">
        <span class="pdf-sec-name">${sec.icon} ${sec.title}</span>
        <span class="pdf-sec-score ${cls}">${sc !== null ? sc : '—'}</span>
      </div>`;

    sec.items.forEach((item, ii) => {
      const val = state.sections[sec.id].items[ii];
      if (!val) return;
      const valClass = val === 'תקין' ? 'תקין' : val === 'תקין חלקי' ? 'partial' : val === 'לא תקין' ? 'bad' : 'na';
      html += `<div class="pdf-item-row"><span>${item}</span><span class="pdf-item-status ${valClass}">${val}</span></div>`;
    });

    const notes = state.sections[sec.id].notes;
    if (notes) html += `<div class="pdf-notes">💬 ${notes}</div>`;

    const photos = state.sections[sec.id].photos;
    if (photos.length) {
      html += photos.map(p => `<img class="pdf-photo" src="${p}">`).join('');
    }

    html += `</div>`;
  });

  render.innerHTML = html;

  // slight delay for images to load
  await new Promise(r => setTimeout(r, 400));

  try {
    const { jsPDF } = window.jspdf;
    const pdf = new jsPDF({ orientation: 'p', unit: 'mm', format: 'a4' });
    const canvas = await html2canvas(render, { scale: 1.5, useCORS: true, logging: false });
    const imgData = canvas.toDataURL('image/jpeg', 0.85);
    const pdfW = pdf.internal.pageSize.getWidth();
    const pdfH = pdf.internal.pageSize.getHeight();
    const ratio = canvas.width / canvas.height;
    const imgH = pdfW / ratio;
    let y = 0;
    let remaining = imgH;
    while (remaining > 0) {
      if (y > 0) pdf.addPage();
      pdf.addImage(imgData, 'JPEG', 0, -y, pdfW, imgH);
      y += pdfH;
      remaining -= pdfH;
    }
    const fname = `ביקורת_${state.station}_${state.date}.pdf`;
    pdf.save(fname);
    showToast('✅ הדוח נוצר בהצלחה!');
  } catch (e) {
    showToast('שגיאה ביצירת PDF');
    console.error(e);
  }
}

// ══════════════════════════════════════════════
// HELPERS
// ══════════════════════════════════════════════
function showScreen(name) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(`screen-${name}`).classList.add('active');
}

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2800);
}

function formatDate(d) {
  if (!d) return '';
  const [y,m,day] = d.split('-');
  return `${day}/${m}/${y}`;
}

function newInspection() {
  if (!confirm('להתחיל ביקורת חדשה? הנתונים הנוכחיים יימחקו.')) return;
  location.reload();
}
</script>
</body>
</html>
