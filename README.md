# mllb-strategi-
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MLBB Strategy Board — Papan Taktik Makro & Rotasi</title>
  <style>
    :root {
      --bg-main: #080d19;
      --bg-panel: #10192d;
      --bg-card: #16223c;
      --bg-soft: #1d2c4d;
      --border: rgba(148, 163, 184, 0.2);
      --border-strong: rgba(148, 163, 184, 0.36);
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --blue-team: #38bdf8;
      --blue-glow: rgba(56, 189, 248, 0.35);
      --red-team: #f87171;
      --red-glow: rgba(248, 113, 113, 0.35);
      --gold: #facc15;
      --emerald: #34d399;
      --amber: #fbbf24;
      --purple: #c084fc;
      --radius: 14px;
    }

    * {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100vw;
      overflow-x: hidden;
      background: radial-gradient(circle at top, #132242 0%, var(--bg-main) 62%);
      color: var(--text-main);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      line-height: 1.45;
    }

    .app-shell {
      max-width: 1440px;
      margin: 0 auto;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .topbar {
      background: linear-gradient(135deg, rgba(16, 25, 45, 0.96), rgba(22, 34, 60, 0.96));
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.35);
    }

    .brand h1 {
      margin: 0;
      font-size: 1.25rem;
      letter-spacing: 0.3px;
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .badge-id {
      font-size: 0.72rem;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.16);
      color: var(--blue-team);
      border: 1px solid rgba(56, 189, 248, 0.35);
    }

    .brand p {
      margin: 4px 0 0;
      font-size: 0.84rem;
      color: var(--text-muted);
    }

    .timer-cluster {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      background: rgba(8, 13, 25, 0.65);
      border: 1px solid var(--border);
      padding: 8px 12px;
      border-radius: 12px;
    }

    .timer-readout {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 1.35rem;
      font-weight: 800;
      color: var(--gold);
      min-width: 68px;
      text-align: center;
    }

    .phase-pill {
      font-size: 0.78rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(52, 211, 153, 0.14);
      color: var(--emerald);
      border: 1px solid rgba(52, 211, 153, 0.35);
    }

    .btn {
      appearance: none;
      border: 1px solid var(--border-strong);
      background: var(--bg-soft);
      color: var(--text-main);
      border-radius: 9px;
      padding: 7px 11px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.12s ease, background 0.15s ease, border-color 0.15s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
      user-select: none;
    }

    .btn:hover {
      background: #273b66;
      border-color: rgba(241, 245, 249, 0.35);
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: linear-gradient(135deg, #0284c7, #2563eb);
      border-color: rgba(125, 211, 252, 0.45);
      color: #fff;
    }

    .btn-primary:hover {
      background: linear-gradient(135deg, #0369a1, #1d4ed8);
    }

    .btn-success {
      background: rgba(16, 185, 129, 0.2);
      border-color: rgba(52, 211, 153, 0.45);
      color: #6ee7b7;
    }

    .btn-warning {
      background: rgba(245, 158, 11, 0.18);
      border-color: rgba(251, 191, 36, 0.45);
      color: #fde68a;
    }

    .btn-danger {
      background: rgba(239, 68, 68, 0.18);
      border-color: rgba(248, 113, 113, 0.45);
      color: #fca5a5;
    }

    .btn.active-mode {
      outline: 2px solid var(--gold);
      background: rgba(250, 204, 21, 0.2);
      color: #fef08a;
    }

    .main-grid {
      display: grid;
      grid-template-columns: 310px minmax(0, 1fr) 310px;
      gap: 14px;
      align-items: start;
    }

    .panel {
      background: var(--bg-panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 13px;
      display: flex;
      flex-direction: column;
      gap: 11px;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.25);
      min-width: 0;
    }

    .panel-title {
      margin: 0;
      font-size: 0.98rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
    }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .field-label {
      font-size: 0.78rem;
      color: var(--text-muted);
      font-weight: 600;
    }

    select, input[type="text"], textarea {
      width: 100%;
      background: var(--bg-main);
      color: var(--text-main);
      border: 1px solid var(--border-strong);
      border-radius: 9px;
      padding: 8px 10px;
      font-size: 0.84rem;
      font-family: inherit;
      outline: none;
    }

    select:focus, input[type="text"]:focus, textarea:focus {
      border-color: var(--blue-team);
    }

    textarea {
      min-height: 76px;
      resize: vertical;
    }

    .row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
    }

    .row-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }

    .map-card {
      background: var(--bg-panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.3);
      min-width: 0;
    }

    .map-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .toolbar-left, .toolbar-right {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
    }

    .arena-wrapper {
      position: relative;
      width: 100%;
      aspect-ratio: 16 / 10;
      min-height: 310px;
      border-radius: 12px;
      overflow: hidden;
      border: 2px solid rgba(148, 163, 184, 0.28);
      background: #091322;
      touch-action: none;
      user-select: none;
    }

    .arena-svg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
    }

    .tokens-layer {
      position: absolute;
      inset: 0;
      pointer-events: none;
    }

    .token {
      position: absolute;
      transform: translate(-50%, -50%);
      pointer-events: auto;
      cursor: grab;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      z-index: 4;
      touch-action: none;
      transition: filter 0.15s ease;
    }

    .token:active {
      cursor: grabbing;
      z-index: 12;
    }

    .token.selected .token-circle {
      box-shadow: 0 0 0 3px var(--gold), 0 0 16px rgba(250, 204, 21, 0.65);
      transform: scale(1.08);
    }

    .token-circle {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.74rem;
      font-weight: 800;
      color: #ffffff;
      border: 2px solid rgba(255, 255, 255, 0.85);
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    .token.blue .token-circle {
      background: radial-gradient(circle at 30% 30%, #7dd3fc, #0284c7);
      box-shadow: 0 4px 12px var(--blue-glow);
    }

    .token.red .token-circle {
      background: radial-gradient(circle at 30% 30%, #fca5a5, #dc2626);
      box-shadow: 0 4px 12px var(--red-glow);
    }

    .token.objective .token-circle {
      width: 38px;
      height: 38px;
      font-size: 0.68rem;
      letter-spacing: 0.2px;
    }

    .token.turtle .token-circle {
      background: radial-gradient(circle at 30% 30%, #6ee7b7, #059669);
      box-shadow: 0 4px 14px rgba(16, 185, 129, 0.45);
    }

    .token.lord .token-circle {
      background: radial-gradient(circle at 30% 30%, #e9d5ff, #7e22ce);
      box-shadow: 0 4px 16px rgba(168, 85, 247, 0.55);
    }

    .token-label {
      font-size: 0.68rem;
      font-weight: 700;
      padding: 1px 6px;
      border-radius: 999px;
      background: rgba(8, 13, 25, 0.88);
      color: #f8fafc;
      border: 1px solid rgba(148, 163, 184, 0.3);
      white-space: nowrap;
      max-width: 88px;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    @keyframes vanishAnim {
      0% {
        opacity: 1;
        transform: translate(-50%, -50%) scale(1);
      }
      100% {
        opacity: 0;
        transform: translate(-50%, -50%) scale(0.25) rotate(18deg);
      }
    }

    @keyframes appearAnim {
      0% {
        opacity: 0;
        transform: translate(-50%, -50%) scale(0.35);
      }
      70% {
        opacity: 1;
        transform: translate(-50%, -50%) scale(1.14);
      }
      100% {
        opacity: 1;
        transform: translate(-50%, -50%) scale(1);
      }
    }

    .token.captured-vanish {
      animation: vanishAnim 0.45s ease forwards;
      pointer-events: none;
    }

    .token.respawn-appear {
      animation: appearAnim 0.55s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .status-strip {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 8px;
    }

    .status-pill {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 10px;
      font-size: 0.78rem;
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .status-pill span {
      color: var(--text-muted);
      font-size: 0.7rem;
    }

    .status-pill strong {
      color: var(--text-main);
      font-size: 0.82rem;
    }

    .callout-banner {
      background: linear-gradient(90deg, rgba(37, 99, 235, 0.22), rgba(126, 34, 206, 0.22));
      border: 1px solid rgba(125, 211, 252, 0.35);
      border-radius: 10px;
      padding: 9px 12px;
      font-size: 0.83rem;
      color: #e2e8f0;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    .callout-tag {
      font-size: 0.72rem;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(250, 204, 21, 0.18);
      color: var(--gold);
      border: 1px solid rgba(250, 204, 21, 0.35);
    }

    .turret-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }

    .turret-box {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 9px;
      padding: 7px;
      text-align: center;
      cursor: pointer;
      transition: border-color 0.15s ease, transform 0.12s ease;
    }

    .turret-box:hover {
      border-color: var(--amber);
    }

    .turret-box.weakest {
      border-color: var(--red-team);
      background: rgba(248, 113, 113, 0.12);
    }

    .turret-lane {
      font-size: 0.72rem;
      font-weight: 700;
      color: var(--text-muted);
    }

    .turret-hp {
      font-size: 0.92rem;
      font-weight: 800;
      color: var(--text-main);
      margin: 2px 0;
    }

    .turret-tag {
      font-size: 0.65rem;
      font-weight: 700;
      color: var(--red-team);
      min-height: 14px;
    }

    .cmd-list {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .cmd-btn {
      width: 100%;
      text-align: left;
      justify-content: flex-start;
      background: var(--bg-card);
      border: 1px solid var(--border);
      padding: 8px 10px;
      border-radius: 9px;
      font-size: 0.79rem;
    }

    .tables-stack {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .table-panel {
      background: var(--bg-panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.24);
      min-width: 0;
    }

    .table-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      justify-content: space-between;
    }

    .table-controls-left {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      flex: 1 1 260px;
    }

    .table-controls-left > * {
      flex: 1 1 180px;
      min-width: 0;
    }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--bg-main);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      min-width: 640px;
      font-size: 0.82rem;
    }

    th, td {
      padding: 9px 11px;
      text-align: left;
      border-bottom: 1px solid rgba(148, 163, 184, 0.14);
      vertical-align: top;
    }

    th {
      background: var(--bg-card);
      color: #cbd5e1;
      font-weight: 700;
      font-size: 0.77rem;
      letter-spacing: 0.2px;
      white-space: nowrap;
    }

    tr:last-child td {
      border-bottom: none;
    }

    tr:hover td {
      background: rgba(30, 41, 59, 0.45);
    }

    .tier-badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 800;
      color: #09101d;
      white-space: nowrap;
    }

    .toast {
      position: fixed;
      bottom: 16px;
      right: 16px;
      background: rgba(15, 23, 42, 0.96);
      color: #f8fafc;
      border: 1px solid rgba(56, 189, 248, 0.5);
      padding: 10px 14px;
      border-radius: 10px;
      font-size: 0.82rem;
      font-weight: 600;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.45);
      z-index: 999;
      opacity: 0;
      transform: translateY(10px);
      pointer-events: none;
      transition: opacity 0.2s ease, transform 0.2s ease;
      max-width: min(360px, calc(100vw - 32px));
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }

    @media (max-width: 1120px) {
      .main-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 640px) {
      .app-shell {
        padding: 10px;
        gap: 10px;
      }
      .topbar {
        padding: 11px 12px;
      }
      .brand h1 {
        font-size: 1.08rem;
      }
      .timer-readout {
        font-size: 1.15rem;
      }
      .arena-wrapper {
        min-height: 255px;
      }
      .token-circle {
        width: 29px;
        height: 29px;
        font-size: 0.66rem;
      }
      .token.objective .token-circle {
        width: 33px;
        height: 33px;
        font-size: 0.6rem;
      }
      .token-label {
        font-size: 0.62rem;
        max-width: 72px;
      }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header class="topbar">
      <div class="brand">
        <h1>
          MLBB Strategy Board
          <span class="badge-id">Papan Makro &amp; Rotasi</span>
        </h1>
        <p>Simulasi rotasi pemain pro, jalur Lord ke menara terlemah, animasi objektif, serta panduan penetral &amp; peringkat.</p>
      </div>

      <div class="timer-cluster">
        <button type="button" class="btn" id="minus15Btn" title="Mundurkan 15 detik">-15d</button>
        <div class="timer-readout" id="timerDisplay">01:30</div>
        <button type="button" class="btn" id="plus15Btn" title="Majukan 15 detik">+15d</button>
        <button type="button" class="btn btn-primary" id="toggleTimerBtn">Mulai Waktu</button>
        <button type="button" class="btn" id="resetTimerBtn">Atur Ulang</button>
        <span class="phase-pill" id="phasePill">Fase Awal</span>
      </div>
    </header>

    <section class="panel" id="autoRotateBox">
      <div class="panel-title">
        <span>Rotasi Otomatis Pemain Pro</span>
        <span id="autoRotateBadge" style="font-size:0.75rem; color:var(--text-muted);">Siap Dijalankan</span>
      </div>

      <div class="table-controls">
        <div class="table-controls-left">
          <div class="field-group">
            <label class="field-label" for="macroPatternSelect">Pola Rotasi Makro</label>
            <select id="macroPatternSelect">
              <option value="tempo">Tempo Objektif &amp; Kontes Jalur</option>
              <option value="trap">Penyergapan Semak &amp; Penculikan</option>
              <option value="split">Tekanan Samping &amp; Dorong Terpisah</option>
              <option value="invade">Serbu Buff Awal &amp; Bola Salju</option>
            </select>
          </div>
          <div class="field-group">
            <label class="field-label" for="autoSpeedSelect">Kecepatan Simulasi</label>
            <select id="autoSpeedSelect">
              <option value="0.6">0.6x (Santai)</option>
              <option value="1" selected>1.0x (Normal)</option>
              <option value="1.8">1.8x (Cepat)</option>
            </select>
          </div>
        </div>

        <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:flex-end;">
          <button type="button" class="btn btn-success" id="toggleAutoRotateBtn">Jalankan Rotasi Pro</button>
          <button type="button" class="btn btn-danger" id="stopAutoRotateBtn">Hentikan</button>
        </div>
      </div>

      <div class="callout-banner">
        <div>
          <span class="callout-tag" id="calloutPhaseTag">Fokus Makro</span>
          <span id="calloutText" style="margin-left:6px;">Atur posisi jalur awal, pantau pergerakan Jungler, dan amankan visi semak sebelum objektif muncul.</span>
        </div>
        <span id="waypointInfo" style="font-size:0.75rem; color:var(--gold); font-weight:700;">Titik 1/4</span>
      </div>
    </section>

    <div class="main-grid">
      <aside class="panel">
        <h2 class="panel-title">
          <span>Kontrol Pion &amp; Objektif</span>
          <button type="button" class="btn btn-danger" id="deleteSelectedBtn" style="padding:4px 8px; font-size:0.74rem;">Hapus Pion</button>
        </h2>

        <div class="field-group">
          <label class="field-label" for="teamSelect">Pilih Tim</label>
          <select id="teamSelect">
            <option value="blue">Tim Biru (Kita)</option>
            <option value="red">Tim Merah (Lawan)</option>
          </select>
        </div>

        <div class="field-group">
          <label class="field-label" for="heroSelect">Tambah Pion Hero</label>
          <select id="heroSelect"></select>
        </div>

        <button type="button" class="btn btn-primary" id="addHeroBtn">+ Tambah Hero ke Peta</button>

        <div class="field-group">
          <span class="field-label">Objektif &amp; Animasi Tangkap</span>
          <div class="row-2">
            <button type="button" class="btn btn-success" id="captureTurtleBlueBtn">Biru Dapat Turtle</button>
            <button type="button" class="btn btn-danger" id="captureTurtleRedBtn">Merah Dapat Turtle</button>
          </div>
          <div class="row-2">
            <button type="button" class="btn btn-warning" id="captureLordBlueBtn">Biru Dapat Lord</button>
            <button type="button" class="btn btn-danger" id="captureLordRedBtn">Merah Dapat Lord</button>
          </div>
        </div>

        <div class="field-group">
          <span class="field-label">HP Menara Lawan (Klik untuk Ubah)</span>
          <
