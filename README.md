# Hydraulics-Interactive-Problems
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="color-scheme" content="light" />
  <title>PROBLEM 28: Ultimate Heights in a U-Tube Manometer — CE Hub</title>

  <link rel="preconnect" href="https://cdn.jsdelivr.net" crossorigin />
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css"
    crossorigin="anonymous"
  />
  <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js" crossorigin="anonymous"></script>
  <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js" crossorigin="anonymous"></script>

  <style>
    /* =====================================================================
       COLOR PALETTE — Matched to Reference (CE Hub Navy & Gold Theme)
       ===================================================================== */
    :root {
      --navy: #0a192f;            /* Primary Deep Navy (Header, result cards) */
      --navy-light: #112240;      /* Secondary Navy */
      --primary: #1e56a0;         /* Engineering Blue (Step badges & accents) */
      --primary-soft: #eff6ff;    /* Soft Blue Tint */
      --primary-border: #bfdbfe;  /* Soft Blue Border */
      --gold: #facc15;            /* Highlight Gold/Yellow */
      --gold-dark: #eab308;       /* Hover Gold */
      --gold-soft: #fefce8;       /* Soft Yellow Tint */
      --gold-border: #fde047;     /* Soft Yellow Border */
      --bg: #eef2f6;              /* Page Background */
      --surface: #ffffff;         /* Card Surface */
      --surface-alt: #f8fafc;     /* Inner Panel Surface */
      --border: #e2e8f0;          /* Standard Border */
      --text: #0f172a;            /* Primary Text */
      --muted: #64748b;           /* Secondary / Unit Text */
      --safe-bg: #ecfdf5;         /* Valid Banner Fill */
      --safe-border: #a7f3d0;     /* Valid Banner Border */
      --safe-text: #065f46;       /* Valid Banner Text */
      --err-bg: #fef2f2;
      --err-border: #ef4444;
      --err-text: #991b1b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.55;
      min-height: 100vh;
    }

    /* Sticky Top Header (Matches CE Hub Reference) */
    .site-header {
      background: var(--navy);
      color: #ffffff;
      border-bottom: 4px solid var(--gold);
      padding: 14px 20px;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 4px 16px rgba(10, 25, 47, 0.18);
    }

    .header-inner {
      max-width: 1140px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .brand-group {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .brand-badge {
      background: var(--gold);
      color: var(--navy);
      font-weight: 800;
      font-size: 0.85rem;
      padding: 4px 12px;
      border-radius: 999px;
      letter-spacing: 0.02em;
    }

    .topic-pill {
      background: rgba(255, 255, 255, 0.12);
      color: #e2e8f0;
      border: 1px solid rgba(255, 255, 255, 0.22);
      font-weight: 700;
      font-size: 0.78rem;
      padding: 4px 12px;
      border-radius: 999px;
    }

    .header-title {
      font-family: Georgia, "Times New Roman", serif;
      font-size: 1.38rem;
      font-weight: 700;
      color: #ffffff;
      letter-spacing: 0.01em;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .nav-btn {
      background: rgba(255, 255, 255, 0.12);
      color: #ffffff;
      text-decoration: none;
      font-weight: 700;
      padding: 6px 13px;
      border-radius: 999px;
      font-size: 0.8rem;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      transition: background 0.15s, transform 0.12s;
      border: 1px solid rgba(255, 255, 255, 0.18);
    }

    .nav-btn:hover {
      background: rgba(255, 255, 255, 0.22);
    }

    .nav-btn.primary {
      background: var(--gold);
      color: var(--navy);
      border-color: var(--gold);
    }

    .nav-btn.primary:hover {
      background: var(--gold-dark);
    }

    /* Main Container */
    .page-wrap {
      max-width: 1140px;
      margin: 28px auto 48px;
      padding: 0 16px;
    }

    .solver-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-top: 4px solid var(--navy);
      border-radius: 16px;
      box-shadow: 0 10px 28px rgba(10, 25, 47, 0.07);
      overflow: hidden;
    }

    .card-top {
      padding: 22px 28px 16px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
    }

    .card-top h2 {
      font-size: 1.32rem;
      font-weight: 800;
      color: var(--navy);
      margin-bottom: 6px;
    }

    .source-tag {
      display: inline-block;
      background: var(--primary-soft);
      color: var(--primary);
      border: 1px solid var(--primary-border);
      font-size: 0.76rem;
      font-weight: 700;
      padding: 3px 10px;
      border-radius: 999px;
    }

    .convention-tag {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--gold-soft);
      color: var(--navy);
      border: 1px solid var(--gold-border);
      font-size: 0.76rem;
      font-weight: 800;
      padding: 5px 12px;
      border-radius: 999px;
    }

    /* Dynamic Problem Statement */
    .problem-box {
      margin: 18px 28px 0;
      padding: 14px 18px;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-left: 4px solid var(--primary);
      border-radius: 10px;
      font-size: 0.94rem;
      color: #334155;
    }

    .live-val {
      display: inline-block;
      background: var(--primary-soft);
      color: var(--primary);
      font-weight: 700;
      padding: 0 6px;
      border-radius: 5px;
      border: 1px solid var(--primary-border);
    }

    /* Two-Column Workspace */
    .workspace-grid {
      display: grid;
      grid-template-columns: 385px 1fr;
      gap: 24px;
      padding: 22px 28px;
      align-items: start;
    }

    @media (max-width: 960px) {
      .workspace-grid {
        grid-template-columns: 1fr;
        padding: 18px;
      }
      .card-top,
      .section-block {
        padding-left: 18px;
        padding-right: 18px;
      }
      .problem-box {
        margin: 16px 18px 0;
      }
    }

    .sub-panel {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
    }

    .section-label {
      font-size: 0.82rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--navy);
      margin-bottom: 14px;
      padding-bottom: 8px;
      border-bottom: 2px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .section-label span.sub {
      color: var(--muted);
      font-weight: 600;
      text-transform: none;
      letter-spacing: 0;
      font-size: 0.76rem;
    }

    /* Controls */
    .param-group {
      margin-bottom: 14px;
    }

    .param-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 5px;
      gap: 8px;
    }

    .param-header label {
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--navy);
    }

    .param-unit-hint {
      font-size: 0.74rem;
      font-weight: 600;
      color: var(--muted);
      white-space: nowrap;
    }

    .control-row {
      display: grid;
      grid-template-columns: 1fr 114px;
      gap: 10px;
      align-items: center;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--primary);
      cursor: pointer;
    }

    .num-wrap {
      display: flex;
      align-items: stretch;
    }

    .num-wrap input[type="number"] {
      width: 100%;
      padding: 6px 8px;
      font-size: 0.89rem;
      font-weight: 700;
      color: var(--navy);
      background: #ffffff;
      border: 1px solid #cbd5e1;
      border-right: none;
      border-radius: 8px 0 0 8px;
      outline: none;
    }

    .num-wrap input[type="number"]:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 2px rgba(30, 86, 160, 0.16);
      position: relative;
      z-index: 1;
    }

    .unit-pill {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0 8px;
      font-size: 0.74rem;
      font-weight: 700;
      color: var(--navy);
      background: #e2e8f0;
      border: 1px solid #cbd5e1;
      border-radius: 0 8px 8px 0;
      white-space: nowrap;
    }

    .preset-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 6px;
    }

    .preset-btn {
      font-size: 0.73rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid #cbd5e1;
      background: #ffffff;
      color: var(--navy);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .preset-btn:hover {
      background: var(--navy);
      border-color: var(--navy);
      color: var(--gold);
    }

    .btn-reset {
      width: 100%;
      margin-top: 10px;
      padding: 10px 14px;
      font-size: 0.86rem;
      font-weight: 800;
      color: var(--navy);
      background: var(--gold);
      border: none;
      border-radius: 999px;
      cursor: pointer;
      transition: background 0.15s ease;
    }

    .btn-reset:hover {
      background: var(--gold-dark);
    }

    .error-box {
      display: none;
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 10px;
      background: var(--err-bg);
      border: 1px solid var(--err-border);
      color: var(--err-text);
      font-size: 0.83rem;
    }

    .error-box.visible {
      display: block;
    }

    .error-box ul {
      margin: 4px 0 0 18px;
    }

    /* Diagram Container */
    .diagram-panel {
      background: #ffffff;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
    }

    .diagram-panel svg {
      width: 100%;
      height: auto;
      display: block;
    }

    .diagram-note {
      margin-top: 10px;
      font-size: 0.79rem;
      color: var(--muted);
      text-align: center;
    }

    /* Full-Width Content Sections */
    .section-block {
      padding: 0 28px 24px;
    }

    /* Formulas Grid */
    .formulas-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    @media (max-width: 860px) {
      .formulas-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 560px) {
      .formulas-grid {
        grid-template-columns: 1fr;
      }
    }

    .formula-card {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-top: 3px solid var(--navy);
      border-radius: 10px;
      padding: 12px 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .formula-name {
      font-size: 0.74rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--primary);
      margin-bottom: 6px;
    }

    .formula-eq {
      font-size: 0.98rem;
      color: var(--navy);
      margin: 6px 0;
      overflow-x: auto;
    }

    .formula-note {
      font-size: 0.76rem;
      color: var(--muted);
      margin-top: 4px;
    }

    /* Status Banner */
    .status-banner {
      margin-top: 14px;
      padding: 12px 16px;
      border-radius: 10px;
      font-size: 0.86rem;
      font-weight: 700;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: var(--safe-bg);
      border: 1px solid var(--safe-border);
      color: var(--safe-text);
    }

    .status-banner.invalid {
      background: var(--err-bg);
      border-color: var(--err-border);
      color: var(--err-text);
    }

    /* Step-by-Step Cards (Matches Reference Screenshot) */
    .steps-grid {
      display: flex;
      flex-direction: column;
      gap: 14px;
      list-style: none;
    }

    .step-card {
      background: #ffffff;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px 20px;
      box-shadow: 0 2px 6px rgba(10, 25, 47, 0.03);
    }

    .step-head {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 8px;
    }

    .step-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 3px 11px;
      border-radius: 999px;
      background: var(--primary-soft);
      color: var(--primary);
      border: 1px solid var(--primary-border);
      font-size: 0.73rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      flex-shrink: 0;
    }

    .step-badge--yellow {
      background: var(--gold-soft);
      color: var(--navy);
      border-color: var(--gold-border);
    }

    .step-title {
      font-size: 0.96rem;
      font-weight: 700;
      color: var(--navy);
    }

    .step-body {
      padding: 4px 0 2px;
      overflow-x: auto;
      font-size: 0.97rem;
      color: var(--text);
    }

    .step-body .katex-display {
      margin: 0.55em 0;
    }

    /* Final Dark Navy Result Cards (Matches Reference Bottom Cards) */
    .final-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
      margin-bottom: 18px;
    }

    @media (max-width: 860px) {
      .final-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 480px) {
      .final-grid {
        grid-template-columns: 1fr;
      }
    }

    .result-box {
      background: var(--navy);
      color: #ffffff;
      border: 1px solid #1e3a5f;
      border-bottom: 3px solid var(--gold);
      border-radius: 12px;
      padding: 16px 18px;
      box-shadow: 0 6px 18px rgba(10, 25, 47, 0.14);
    }

    .result-label {
      display: block;
      font-size: 0.78rem;
      font-weight: 700;
      color: #cbd5e1;
      margin-bottom: 6px;
    }

    .result-value {
      display: block;
      font-size: 1.48rem;
      font-weight: 800;
      color: var(--gold);
      line-height: 1.25;
    }

    .result-note {
      display: block;
      font-size: 0.78rem;
      color: #e2e8f0;
      margin-top: 5px;
    }

    /* Summary Table */
    .final-answers-box {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px 20px;
    }

    .final-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.87rem;
      background: #ffffff;
      border-radius: 8px;
      overflow: hidden;
      border: 1px solid var(--border);
    }

    .final-table th,
    .final-table td {
      text-align: left;
      padding: 9px 12px;
      border-bottom: 1px solid var(--border);
    }

    .final-table th {
      font-size: 0.74rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--navy);
      background: #f1f5f9;
    }

    .final-table td.val-cell {
      font-weight: 700;
      color: var(--navy);
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    }

    .final-table tr.main-row td {
      background: var(--gold-soft);
      color: var(--navy);
      font-weight: 800;
    }

    .rounding-note {
      margin-top: 12px;
      font-size: 0.8rem;
      color: var(--muted);
      background: #ffffff;
      border: 1px solid var(--border);
      border-left: 3px solid var(--gold);
      border-radius: 8px;
      padding: 9px 12px;
    }

    /* Bottom Navigation Bar */
    .bottom-nav-box {
      padding: 16px 20px;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .bottom-nav-box .nav-btn {
      background: var(--navy);
      color: #ffffff;
      border-color: var(--navy);
    }

    .bottom-nav-box .nav-btn:hover {
      background: var(--navy-light);
    }

    .bottom-nav-box .nav-btn.primary {
      background: var(--gold);
      color: var(--navy);
      border-color: var(--gold);
    }

    .footer-bar {
      text-align: center;
      margin-top: 20px;
      font-size: 0.8rem;
      color: var(--muted);
    }
  </style>
</head>
<body>

  <!-- Top Sticky Header Banner -->
  <header class="site-header">
    <div class="header-inner">
      <div class="brand-group">
        <span class="brand-badge">CE Hub</span>
        <span class="topic-pill">Hydraulics</span>
        <h1 class="header-title">U-Tube Manometer Ultimate Heights</h1>
      </div>
      <div class="header-actions">
        <a href="3105-multiple-reservoir-p30-calaque.html" class="nav-btn">&larr; Prev (P30)</a>
        <a href="index.html#hydraulics" class="nav-btn primary">&larr; Back to Folder</a>
        <a href="3105-rotating-vessels-p29-calaque.html" class="nav-btn">Next (P29) &rarr;</a>
      </div>
    </div>
  </header>

  <main class="page-wrap">
    <section class="solver-card" id="solver-p1" aria-labelledby="p1-heading">
      <!-- Card Title -->
      <div class="card-top">
        <div>
          <h2 id="p1-heading">Problem 28: Ultimate Fluid Heights in a U-Tube Manometer</h2>
          <span class="source-tag">Fluid Mechanics and Hydraulics &bull; Gillesania, D.I.T. (Problem 2-31)</span>
        </div>
        <span class="convention-tag">SI Units (mm, cm, mL, kPa)</span>
      </div>

      <!-- Dynamic Problem Statement -->
      <div class="problem-box">
        <strong>Problem Statement:</strong> A U-tube <span class="live-val" id="p1-stmt-d">10 mm</span> in diameter with a
        <span class="live-val" id="p1-stmt-b">120 mm</span> horizontal base initially contains
        <span class="live-val" id="p1-stmt-h0">120 mm</span> of mercury ($SG = $ <span class="live-val" id="p1-stmt-sgm">13.6</span>)
        in each vertical leg. If <span class="live-val" id="p1-stmt-V">12 mL</span> of water
        ($SG = $ <span class="live-val" id="p1-stmt-sgp">1.00</span>) is poured into the right-hand leg,
        what are the ultimate heights in the left-hand leg ($h_L$) and right-hand leg ($h_R$)?
      </div>

      <!-- Two-Column Workspace -->
      <div class="workspace-grid">
        <aside class="sub-panel">
          <div class="section-label">
            <span>Interactive Parameters</span>
            <span class="sub">Edit or Drag</span>
          </div>

          <!-- Tube Diameter (d) -->
          <div class="param-group">
            <div class="param-header">
              <label for="p1-d">Tube Inner Diameter ($d$)</label>
              <span class="param-unit-hint" id="p1-hint-d">A = 0.785 cm&sup2;</span>
            </div>
            <div class="control-row">
              <input type="range" id="p1-d-slider" min="5" max="30" step="0.5" value="10" aria-label="Tube diameter slider" />
              <div class="num-wrap">
                <input type="number" id="p1-d" value="10" step="0.5" min="1" />
                <span class="unit-pill">mm</span>
              </div>
            </div>
          </div>

          <!-- Initial Height per Leg (h0) -->
          <div class="param-group">
            <div class="param-header">
              <label for="p1-h0">Initial Height in Each Leg ($h_0$)</label>
              <span class="param-unit-hint" id="p1-hint-h0">2h<sub>0</sub> = 240 mm</span>
            </div>
            <div class="control-row">
              <input type="range" id="p1-h0-slider" min="30" max="250" step="5" value="120" aria-label="Initial height slider" />
              <div class="num-wrap">
                <input type="number" id="p1-h0" value="120" step="5" min="1" />
                <span class="unit-pill">mm</span>
              </div>
            </div>
          </div>

          <!-- Horizontal Base Length (b) -->
          <div class="param-group">
            <div class="param-header">
              <label for="p1-b">Horizontal Base Length ($b$)</label>
              <span class="param-unit-hint" id="p1-hint-b">Total L = 360 mm</span>
            </div>
            <div class="control-row">
              <input type="range" id="p1-b-slider" min="40" max="250" step="5" value="120" aria-label="Horizontal base length slider" />
              <div class="num-wrap">
                <input type="number" id="p1-b" value="120" step="5" min="1" />
                <span class="unit-pill">mm</span>
              </div>
            </div>
          </div>

          <!-- Volume of Poured Liquid (V) -->
          <div class="param-group">
            <div class="param-header">
              <label for="p1-V">Volume of Poured Liquid ($V$)</label>
              <span class="param-unit-hint" id="p1-hint-V">= 12.0 cm&sup3;</span>
            </div>
            <div class="control-row">
              <input type="range" id="p1-V-slider" min="1" max="60" step="0.5" value="12" aria-label="Poured liquid volume slider" />
              <div class="num-wrap">
                <input type="number" id="p1-V" value="12" step="0.5" min="0.1" />
                <span class="unit-pill">mL</span>
              </div>
            </div>
          </div>

          <!-- SG of Manometer Fluid (SG_m) -->
          <div class="param-group">
            <div class="param-header">
              <label for="p1-sgm">Specific Gravity Bottom ($SG_m$)</label>
              <span class="param-unit-hint" id="p1-hint-sgm">Mercury</span>
            </div>
            <div class="control-row">
              <input type="range" id="p1-sgm-slider" min="1.1" max="15.0" step="0.1" value="13.6" aria-label="Manometer fluid specific gravity slider" />
              <div class="num-wrap">
                <input type="number" id="p1-sgm" value="13.6" step="0.1" min="0.1" />
                <span class="unit-pill">SG</span>
              </div>
            </div>
            <div class="preset-row">
              <button type="button" class="preset-btn sgm-preset" data-sgm="13.6">Mercury (13.6)</button>
              <button type="button" class="preset-btn sgm-preset" data-sgm="1.59">CCl&#x2084; (1.59)</button>
              <button type="button" class="preset-btn sgm-preset" data-sgm="1.26">Glycerin (1.26)</button>
            </div>
          </div>

          <!-- SG of Poured Fluid (SG_p) -->
          <div class="param-group">
            <div class="param-header">
              <label for="p1-sgp">Specific Gravity Poured ($SG_p$)</label>
              <span class="param-unit-hint" id="p1-hint-sgp">Water</span>
            </div>
            <div class="control-row">
              <input type="range" id="p1-sgp-slider" min="0.5" max="2.0" step="0.01" value="1.00" aria-label="Poured fluid specific gravity slider" />
              <div class="num-wrap">
                <input type="number" id="p1-sgp" value="1.00" step="0.01" min="0.01" />
                <span class="unit-pill">SG</span>
              </div>
            </div>
            <div class="preset-row">
              <button type="button" class="preset-btn sgp-preset" data-sgp="1.00">Water (1.00)</button>
              <button type="button" class="preset-btn sgp-preset" data-sgp="0.85">Oil (0.85)</button>
              <button type="button" class="preset-btn sgp-preset" data-sgp="1.03">Seawater (1.03)</button>
            </div>
          </div>

          <button type="button" class="btn-reset" id="p1-reset-btn">
            Reset to Default Values (Problem 28)
          </button>

          <div class="error-box" id="p1-error" role="alert" aria-live="polite"></div>
        </aside>

        <!-- Live Side-by-Side SVG Diagram -->
        <div class="diagram-panel">
          <div class="section-label">
            <span>Live U-Tube Cross-Section: Figure (a) &amp; Figure (b)</span>
            <span class="sub">Proportional Scale</span>
          </div>
          <svg viewBox="0 0 660 365" role="img" aria-label="Side-by-side U-tube diagrams showing initial mercury level in Figure (a) and final mercury and water levels in Figure (b)">
            <defs>
              <marker id="p1-dim-end" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto">
                <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#0a192f" />
              </marker>
              <marker id="p1-dim-start" viewBox="0 0 10 10" refX="2" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto">
                <path d="M 10 1.5 L 1 5 L 10 8.5 z" fill="#0a192f" />
              </marker>
              <marker id="p1-accent-end" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto">
                <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#1e56a0" />
              </marker>
              <marker id="p1-accent-start" viewBox="0 0 10 10" refX="2" refY="5" markerWidth="5.5" markerHeight="5.5" orient="auto">
                <path d="M 10 1.5 L 1 5 L 10 8.5 z" fill="#1e56a0" />
              </marker>
              <pattern id="p1-water-dots" width="6" height="6" patternUnits="userSpaceOnUse">
                <circle cx="1.5" cy="1.5" r="0.7" fill="#1e56a0" fill-opacity="0.45" />
                <circle cx="4.5" cy="4.5" r="0.7" fill="#1e56a0" fill-opacity="0.45" />
              </pattern>
            </defs>

            <!-- Center Panel Divider -->
            <line x1="312" y1="16" x2="312" y2="352" stroke="#e2e8f0" stroke-width="1.5" stroke-dasharray="5,5" />

            <!-- FIGURE (a) -->
            <text x="155" y="22" text-anchor="middle" font-size="11" font-weight="800" fill="#0a192f">
              INITIAL STATE (EQUAL LEGS)
            </text>

            <path id="p1-fa-hg" d="" fill="#334155" />
            <path id="p1-fa-tube" d="" fill="none" stroke="#0a192f" stroke-width="2" stroke-linejoin="round" />

            <line id="p1-fa-d-ext-l" x1="86" y1="44" x2="86" y2="57" stroke="#64748b" stroke-width="1" />
            <line id="p1-fa-d-ext-r" x1="98" y1="44" x2="98" y2="57" stroke="#64748b" stroke-width="1" />
            <line id="p1-fa-d-line" x1="76" y1="49" x2="108" y2="49" stroke="#0a192f" stroke-width="1.2" />
            <text id="p1-fa-d-lbl" x="112" y="53" font-size="10.2" font-weight="700" fill="#0a192f">10 mm &Oslash;</text>

            <line id="p1-fa-hg-ptr" x1="126" y1="252" x2="102" y2="274" stroke="#64748b" stroke-width="1.1" />
            <text id="p1-fa-hg-lbl" x="129" y="255" font-size="10.2" font-weight="700" fill="#334155">Mercury</text>

            <line id="p1-fa-hl-ext" x1="56" y1="196" x2="84" y2="196" stroke="#64748b" stroke-width="1" stroke-dasharray="2,2" />
            <line id="p1-fa-hl-bot" x1="56" y1="286" x2="84" y2="286" stroke="#64748b" stroke-width="1" stroke-dasharray="2,2" />
            <line id="p1-fa-hl-line" x1="63" y1="198" x2="63" y2="284" stroke="#0a192f" stroke-width="1.3"
                  marker-start="url(#p1-dim-start)" marker-end="url(#p1-dim-end)" />
            <text id="p1-fa-hl-lbl" x="51" y="241" text-anchor="middle" font-size="10.4" font-weight="700" fill="#0a192f" transform="rotate(-90 51 241)">120 mm</text>

            <line id="p1-fa-hr-ext" x1="226" y1="196" x2="254" y2="196" stroke="#64748b" stroke-width="1" stroke-dasharray="2,2" />
            <line id="p1-fa-hr-bot" x1="226" y1="286" x2="254" y2="286" stroke="#64748b" stroke-width="1" stroke-dasharray="2,2" />
            <line id="p1-fa-hr-line" x1="247" y1="198" x2="247" y2="284" stroke="#0a192f" stroke-width="1.3"
                  marker-start="url(#p1-dim-start)" marker-end="url(#p1-dim-end)" />
            <text id="p1-fa-hr-lbl" x="260" y="241" text-anchor="middle" font-size="10.4" font-weight="700" fill="#0a192f" transform="rotate(-90 260 241)">120 mm</text>

            <line id="p1-fa-b-ext-l" x1="91" y1="292" x2="91" y2="318" stroke="#64748b" stroke-width="1" />
            <line id="p1-fa-b-ext-r" x1="219" y1="292" x2="219" y2="318" stroke="#64748b" stroke-width="1" />
            <line id="p1-fa-b-line" x1="94" y1="311" x2="216" y2="311" stroke="#0a192f" stroke-width="1.3"
                  marker-start="url(#p1-dim-start)" marker-end="url(#p1-dim-end)" />
            <rect x="122" y="302" width="66" height="16" fill="#ffffff" />
            <text id="p1-fa-b-lbl" x="155" y="314" text-anchor="middle" font-size="10.5" font-weight="700" fill="#0a192f">120 mm</text>

            <text x="155" y="346" text-anchor="middle" font-size="11.5" font-weight="800" fill="#0a192f">Figure (a)</text>

            <!-- FIGURE (b) -->
            <text x="486" y="22" text-anchor="middle" font-size="11" font-weight="800" fill="#0a192f">
              FINAL STATE (AFTER POURING)
            </text>

            <path id="p1-fb-hg" d="" fill="#334155" />
            <rect id="p1-fb-water" x="544" y="86" width="12" height="114" fill="#93c5fd" />
            <rect id="p1-fb-water-pat" x="544" y="86" width="12" height="114" fill="url(#p1-water-dots)" />
            <line id="p1-fb-wtop" x1="544" y1="86" x2="556" y2="86" stroke="#1e56a0" stroke-width="1.8" />
            <line id="p1-fb-mleft" x1="416" y1="192" x2="428" y2="192" stroke="#0a192f" stroke-width="1.8" />

            <path id="p1-fb-tube" d="" fill="none" stroke="#0a192f" stroke-width="2" stroke-linejoin="round" />

            <line id="p1-fb-datum" x1="388" y1="200" x2="582" y2="200" stroke="#d97706" stroke-width="1.4" stroke-dasharray="4,3" />

            <text id="p1-fb-pt1" x="536" y="90" text-anchor="end" font-size="10.2" font-weight="800" fill="#1e56a0">1</text>
            <text id="p1-fb-pt2r" x="536" y="196" text-anchor="end" font-size="10" font-weight="800" fill="#d97706">2</text>
            <text id="p1-fb-pt2l" x="435" y="213" font-size="10" font-weight="800" fill="#d97706">2</text>
            <text id="p1-fb-pt3" x="435" y="191" font-size="10.2" font-weight="800" fill="#0a192f">3</text>

            <line id="p1-fb-d-ext-l" x1="416" y1="44" x2="416" y2="57" stroke="#64748b" stroke-width="1" />
            <line id="p1-fb-d-ext-r" x1="428" y1="44" x2="428" y2="57" stroke="#64748b" stroke-width="1" />
            <line id="p1-fb-d-line" x1="406" y1="49" x2="438" y2="49" stroke="#0a192f" stroke-width="1.2" />
            <text id="p1-fb-d-lbl" x="442" y="53" font-size="10.2" font-weight="700" fill="#0a192f">10 mm &Oslash;</text>

            <line id="p1-fb-wptr" x1="513" y1="142" x2="542" y2="142" stroke="#1e56a0" stroke-width="1.2" />
            <text id="p1-fb-wlbl" x="510" y="145" text-anchor="end" font-size="10" font-weight="700" fill="#1e56a0">Water</text>
            <line id="p1-fb-hg-ptr" x1="458" y1="252" x2="432" y2="274" stroke="#64748b" stroke-width="1.1" />
            <text id="p1-fb-hg-lbl" x="461" y="255" font-size="10.2" font-weight="700" fill="#334155">Mercury</text>

            <line id="p1-fb-R-line" x1="392" y1="192" x2="392" y2="200" stroke="#d97706" stroke-width="1.6" />
            <line id="p1-fb-R-ext" x1="386" y1="192" x2="414" y2="192" stroke="#d97706" stroke-width="1" stroke-dasharray="2,2" />
            <text id="p1-fb-R-lbl" x="392" y="182" text-anchor="middle" font-size="9.8" font-weight="800" fill="#b45309">R = 11.2 mm</text>

            <line id="p1-fb-xl-bot" x1="342" y1="286" x2="414" y2="286" stroke="#64748b" stroke-width="1" stroke-dasharray="2,2" />
            <line id="p1-fb-xl-line" x1="392" y1="202" x2="392" y2="284" stroke="#0a192f" stroke-width="1.3"
                  marker-start="url(#p1-dim-start)" marker-end="url(#p1-dim-end)" />
            <text id="p1-fb-xl-lbl" x="380" y="243" text-anchor="middle" font-size="9.6" font-weight="700" fill="#0a192f" transform="rotate(-90 380 243)">x = 114.4</text>

            <line id="p1-fb-hL-ext" x1="342" y1="192" x2="385" y2="192" stroke="#1e56a0" stroke-width="1" stroke-dasharray="2,2" />
            <line id="p1-fb-hL-line" x1="350" y1="194" x2="350" y2="284" stroke="#1e56a0" stroke-width="1.6"
                  marker-start="url(#p1-accent-start)" marker-end="url(#p1-accent-end)" />
            <text id="p1-fb-hL-lbl" x="338" y="239" text-anchor="middle" font-size="10.2" font-weight="800" fill="#1e56a0" transform="rotate(-90 338 239)">h_L = 125.6</text>

            <line id="p1-fb-h-ext" x1="558" y1="86" x2="626" y2="86" stroke="#1e56a0" stroke-width="1" stroke-dasharray="2,2" />
            <line id="p1-fb-hr-bot" x1="558" y1="286" x2="626" y2="286" stroke="#64748b" stroke-width="1" stroke-dasharray="2,2" />

            <line id="p1-fb-h-line" x1="581" y1="88" x2="581" y2="198" stroke="#1e56a0" stroke-width="1.4"
                  marker-start="url(#p1-dim-start)" marker-end="url(#p1-dim-end)" />
            <text id="p1-fb-h-lbl" x="593" y="143" text-anchor="middle" font-size="9.8" font-weight="700" fill="#1e56a0" transform="rotate(-90 593 143)">h = 152.8</text>

            <line id="p1-fb-xr-line" x1="581" y1="202" x2="581" y2="284" stroke="#0a192f" stroke-width="1.3"
                  marker-start="url(#p1-dim-start)" marker-end="url(#p1-dim-end)" />
            <text id="p1-fb-xr-lbl" x="593" y="243" text-anchor="middle" font-size="9.6" font-weight="700" fill="#0a192f" transform="rotate(-90 593 243)">x = 114.4</text>

            <line id="p1-fb-hR-line" x1="618" y1="88" x2="618" y2="284" stroke="#1e56a0" stroke-width="1.6"
                  marker-start="url(#p1-accent-start)" marker-end="url(#p1-accent-end)" />
            <text id="p1-fb-hR-lbl" x="632" y="186" text-anchor="middle" font-size="10.4" font-weight="800" fill="#1e56a0" transform="rotate(-90 632 186)">h_R = 267.2</text>

            <line id="p1-fb-b-ext-l" x1="422" y1="292" x2="422" y2="318" stroke="#64748b" stroke-width="1" />
            <line id="p1-fb-b-ext-r" x1="550" y1="292" x2="550" y2="318" stroke="#64748b" stroke-width="1" />
            <line id="p1-fb-b-line" x1="425" y1="311" x2="547" y2="311" stroke="#0a192f" stroke-width="1.3"
                  marker-start="url(#p1-dim-start)" marker-end="url(#p1-dim-end)" />
            <rect x="453" y="302" width="66" height="16" fill="#ffffff" />
            <text id="p1-fb-b-lbl" x="486" y="314" text-anchor="middle" font-size="10.5" font-weight="700" fill="#0a192f">120 mm</text>

            <text x="486" y="346" text-anchor="middle" font-size="11.5" font-weight="800" fill="#0a192f">Figure (b)</text>
          </svg>
          <div class="diagram-note">
            Datum line <strong>2&ndash;2</strong> passes horizontally through the interface between the poured liquid and the bottom fluid. Both figures share the same vertical scale.
          </div>
        </div>
      </div>

      <!-- FORMULAS TO BE USED (Proper KaTeX Fractions) -->
      <div class="section-block">
        <div class="section-label">
          <span>Formulas to be Used</span>
          <span class="sub">Governing Manometer &amp; Volume Conservation Equations</span>
        </div>

        <div class="formulas-grid">
          <div class="formula-card">
            <div class="formula-name">1. Poured Liquid Height ($h$)</div>
            <div class="formula-eq">$$V = \frac{\pi}{4} d^2 h \implies h = \frac{V}{A}$$</div>
            <div class="formula-note">$1\text{ mL} = 1\text{ cm}^3 = 1{,}000\text{ mm}^3$</div>
          </div>

          <div class="formula-card">
            <div class="formula-name">2. Bottom Fluid Conservation</div>
            <div class="formula-eq">$$2h_0 + b = (R + x) + b + x$$</div>
            <div class="formula-note">Simplifies to Eq. (1): $R + 2x = 2h_0$</div>
          </div>

          <div class="formula-card">
            <div class="formula-name">3. Pressure Head Sum ($1 \to 3$)</div>
            <div class="formula-eq">$$\frac{p_1}{\gamma_w} + h\,SG_p - R\,SG_m = \frac{p_3}{\gamma_w}$$</div>
            <div class="formula-note">Open to atmosphere: $p_1 = p_3 = 0$</div>
          </div>

          <div class="formula-card">
            <div class="formula-name">4. Differential Rise ($R$)</div>
            <div class="formula-eq">$$R = h \left(\frac{SG_p}{SG_m}\right)$$</div>
            <div class="formula-note">Bottom fluid rise above datum 2&ndash;2 (mm)</div>
          </div>

          <div class="formula-card">
            <div class="formula-name">5. Interface Height ($x$)</div>
            <div class="formula-eq">$$x = \frac{2h_0 - R}{2}$$</div>
            <div class="formula-note">Height of datum 2&ndash;2 above tube base (mm)</div>
          </div>

          <div class="formula-card">
            <div class="formula-name">6. Ultimate Leg Heights</div>
            <div class="formula-eq">$$h_R = h + x, \qquad h_L = R + x$$</div>
            <div class="formula-note">Measured vertically from U-tube base (mm)</div>
          </div>
        </div>

        <div class="status-banner" id="p1-status-banner">
          <span id="p1-status-text">&#10003; EQUILIBRIUM &amp; VOLUME VERIFIED &mdash; Bottom fluid remains in both legs</span>
          <span id="p1-status-extra">p&#x2082; = 1.499 kPa (152.79 mm H&#x2082;O)</span>
        </div>
      </div>

      <!-- STEP-BY-STEP SOLUTION (Matches Reference Card Style + Stacked Fractions) -->
      <div class="section-block">
        <div class="section-label">
          <span>Step-by-Step Hydraulic Analysis</span>
          <span class="sub">Formula &rarr; Live Substitution &rarr; Result</span>
        </div>
        <ol class="steps-grid" id="p1-steps"></ol>
      </div>

      <!-- FINAL ANSWERS (Dark Navy & Gold Cards) -->
      <div class="section-block">
        <div class="section-label">
          <span>Final Answers</span>
          <span class="sub">Verified SI Summary</span>
        </div>

        <div class="final-grid">
          <div class="result-box">
            <span class="result-label">1. Right-Hand Leg ($h_R$)</span>
            <strong id="p1-out-hR" class="result-value">267.17 mm</strong>
            <span id="p1-out-hR-sub" class="result-note">26.72 cm (0.2672 m)</span>
          </div>

          <div class="result-box">
            <span class="result-label">2. Left-Hand Leg ($h_L$)</span>
            <strong id="p1-out-hL" class="result-value">125.62 mm</strong>
            <span id="p1-out-hL-sub" class="result-note">12.56 cm (0.1256 m)</span>
          </div>

          <div class="result-box">
            <span class="result-label">3. Poured Column ($h$)</span>
            <strong id="p1-out-h" class="result-value">152.79 mm</strong>
            <span id="p1-out-h-sub" class="result-note">15.28 cm in right leg</span>
          </div>

          <div class="result-box">
            <span class="result-label">4. Differential Rise ($R$)</span>
            <strong id="p1-out-R" class="result-value">11.23 mm</strong>
            <span id="p1-out-x-sub" class="result-note">Interface x = 114.38 mm</span>
          </div>
        </div>

        <div class="final-answers-box">
          <table class="final-table">
            <thead>
              <tr>
                <th>Quantity</th>
                <th>Symbol</th>
                <th>Computed Value (mm)</th>
                <th>Equivalent Value (cm / m / kPa)</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Poured Fluid Column Height</td>
                <td>$h$</td>
                <td class="val-cell" id="p1-fin-h">152.79 mm</td>
                <td class="val-cell" id="p1-fin-h-alt">15.28 cm (0.1528 m)</td>
              </tr>
              <tr>
                <td>Bottom Fluid Rise Above Datum 2&ndash;2</td>
                <td>$R$</td>
                <td class="val-cell" id="p1-fin-R">11.23 mm</td>
                <td class="val-cell" id="p1-fin-R-alt">1.12 cm (p&#x2082; = 1.499 kPa)</td>
              </tr>
              <tr>
                <td>Interface Level Above Base</td>
                <td>$x$</td>
                <td class="val-cell" id="p1-fin-x">114.38 mm</td>
                <td class="val-cell" id="p1-fin-x-alt">Drop from h&#x2080;: 5.62 mm</td>
              </tr>
              <tr class="main-row">
                <td>Right-Hand Leg Ultimate Height (Final Answer 1)</td>
                <td>$h_R$</td>
                <td class="val-cell" id="p1-fin-hR-row">267.17 mm</td>
                <td class="val-cell" id="p1-fin-hR-alt">26.72 cm (0.2672 m)</td>
              </tr>
              <tr class="main-row">
                <td>Left-Hand Leg Ultimate Height (Final Answer 2)</td>
                <td>$h_L$</td>
                <td class="val-cell" id="p1-fin-hL-row">125.62 mm</td>
                <td class="val-cell" id="p1-fin-hL-alt">12.56 cm (0.1256 m)</td>
              </tr>
            </tbody>
          </table>

          <div class="rounding-note" id="p1-rounding-note">
            <strong>Precision note:</strong> This solver retains full floating-point precision through every step. Gage pressure at datum 2&ndash;2 uses $\gamma_w = 9{,}810\text{ N/m}^3$.
          </div>
        </div>
      </div>

      <!-- Bottom Navigation Controls -->
      <div class="section-block">
        <div class="bottom-nav-box">
          <a href="index.html" class="nav-btn">&larr; Back to Home Page</a>
          <a href="index.html#hydraulics" class="nav-btn">Back to Hydraulics Folder</a>
          <a href="3105-rotating-vessels-p29-calaque.html" class="nav-btn primary">Proceed to Problem 29 &rarr;</a>
        </div>
      </div>
    </section>

    <div class="footer-bar">
      CE 3105 Hydraulics &bull; Problem 28 &bull; Standalone Interactive Solver (SI Units)
    </div>
  </main>

  <script>
    (function () {
      const DEFAULTS = { d: 10, h0: 120, b: 120, V: 12, sgm: 13.6, sgp: 1.00 };
      const GAMMA_W = 9810; // N/m^3

      const KATEX_OPTIONS = {
        delimiters: [
          { left: "$$", right: "$$", display: true },
          { left: "$", right: "$", display: false }
        ],
        ignoredTags: ["script", "noscript", "style", "textarea", "pre", "code", "svg"],
        throwOnError: false
      };

      function renderMath(targetEl) {
        if (targetEl && typeof window.renderMathInElement === "function") {
          window.renderMathInElement(targetEl, KATEX_OPTIONS);
        }
      }

      function scheduleMathHydration() {
        let attempts = 0;
        const tick = () => {
          if (typeof window.renderMathInElement === "function") {
            renderMath(document.body);
            return;
          }
          if (attempts < 25) {
            attempts += 1;
            window.setTimeout(tick, 80);
          }
        };
        tick();
      }

      // Inputs & Sliders
      const elD = document.getElementById("p1-d");
      const elH0 = document.getElementById("p1-h0");
      const elB = document.getElementById("p1-b");
      const elV = document.getElementById("p1-V");
      const elSgm = document.getElementById("p1-sgm");
      const elSgp = document.getElementById("p1-sgp");

      const slD = document.getElementById("p1-d-slider");
      const slH0 = document.getElementById("p1-h0-slider");
      const slB = document.getElementById("p1-b-slider");
      const slV = document.getElementById("p1-V-slider");
      const slSgm = document.getElementById("p1-sgm-slider");
      const slSgp = document.getElementById("p1-sgp-slider");

      // Statement spans & hints
      const stmtD = document.getElementById("p1-stmt-d");
      const stmtB = document.getElementById("p1-stmt-b");
      const stmtH0 = document.getElementById("p1-stmt-h0");
      const stmtSgm = document.getElementById("p1-stmt-sgm");
      const stmtV = document.getElementById("p1-stmt-V");
      const stmtSgp = document.getElementById("p1-stmt-sgp");

      const hintD = document.getElementById("p1-hint-d");
      const hintH0 = document.getElementById("p1-hint-h0");
      const hintB = document.getElementById("p1-hint-b");
      const hintV = document.getElementById("p1-hint-V");
      const hintSgm = document.getElementById("p1-hint-sgm");
      const hintSgp = document.getElementById("p1-hint-sgp");

      // Final Navy Cards
      const outHR = document.getElementById("p1-out-hR");
      const outHRSub = document.getElementById("p1-out-hR-sub");
      const outHL = document.getElementById("p1-out-hL");
      const outHLSub = document.getElementById("p1-out-hL-sub");
      const outH = document.getElementById("p1-out-h");
      const outHSub = document.getElementById("p1-out-h-sub");
      const outR = document.getElementById("p1-out-R");
      const outXSub = document.getElementById("p1-out-x-sub");

      // Final Summary Table
      const finH = document.getElementById("p1-fin-h");
      const finHAlt = document.getElementById("p1-fin-h-alt");
      const finR = document.getElementById("p1-fin-R");
      const finRAlt = document.getElementById("p1-fin-R-alt");
      const finX = document.getElementById("p1-fin-x");
      const finXAlt = document.getElementById("p1-fin-x-alt");
      const finHRRow = document.getElementById("p1-fin-hR-row");
      const finHRAlt = document.getElementById("p1-fin-hR-alt");
      const finHLRow = document.getElementById("p1-fin-hL-row");
      const finHLAlt = document.getElementById("p1-fin-hL-alt");
      const roundingNote = document.getElementById("p1-rounding-note");

      // Alerts & Steps
      const elError = document.getElementById("p1-error");
      const elBanner = document.getElementById("p1-status-banner");
      const elStatusText = document.getElementById("p1-status-text");
      const elStatusExtra = document.getElementById("p1-status-extra");
      const elSteps = document.getElementById("p1-steps");
      const elReset = document.getElementById("p1-reset-btn");

      // SVG Elements
      const faHg = document.getElementById("p1-fa-hg");
      const faTube = document.getElementById("p1-fa-tube");
      const faDExtL = document.getElementById("p1-fa-d-ext-l");
      const faDExtR = document.getElementById("p1-fa-d-ext-r");
      const faDLine = document.getElementById("p1-fa-d-line");
      const faDLbl = document.getElementById("p1-fa-d-lbl");
      const faHgPtr = document.getElementById("p1-fa-hg-ptr");
      const faHlExt = document.getElementById("p1-fa-hl-ext");
      const faHlLine = document.getElementById("p1-fa-hl-line");
      const faHlLbl = document.getElementById("p1-fa-hl-lbl");
      const faHrExt = document.getElementById("p1-fa-hr-ext");
      const faHrLine = document.getElementById("p1-fa-hr-line");
      const faHrLbl = document.getElementById("p1-fa-hr-lbl");
      const faBLbl = document.getElementById("p1-fa-b-lbl");

      const fbHg = document.getElementById("p1-fb-hg");
      const fbWater = document.getElementById("p1-fb-water");
      const fbWaterPat = document.getElementById("p1-fb-water-pat");
      const fbWTop = document.getElementById("p1-fb-wtop");
      const fbMLeft = document.getElementById("p1-fb-mleft");
      const fbTube = document.getElementById("p1-fb-tube");
      const fbDatum = document.getElementById("p1-fb-datum");
      const fbPt1 = document.getElementById("p1-fb-pt1");
      const fbPt2r = document.getElementById("p1-fb-pt2r");
      const fbPt2l = document.getElementById("p1-fb-pt2l");
      const fbPt3 = document.getElementById("p1-fb-pt3");
      const fbDExtL = document.getElementById("p1-fb-d-ext-l");
      const fbDExtR = document.getElementById("p1-fb-d-ext-r");
      const fbDLine = document.getElementById("p1-fb-d-line");
      const fbDLbl = document.getElementById("p1-fb-d-lbl");
      const fbWPtr = document.getElementById("p1-fb-wptr");
      const fbWLbl = document.getElementById("p1-fb-wlbl");
      const fbHgPtr = document.getElementById("p1-fb-hg-ptr");
      const fbRLine = document.getElementById("p1-fb-R-line");
      const fbRExt = document.getElementById("p1-fb-R-ext");
      const fbRLbl = document.getElementById("p1-fb-R-lbl");
      const fbXlLine = document.getElementById("p1-fb-xl-line");
      const fbXlLbl = document.getElementById("p1-fb-xl-lbl");
      const fbHLExt = document.getElementById("p1-fb-hL-ext");
      const fbHLLine = document.getElementById("p1-fb-hL-line");
      const fbHLLbl = document.getElementById("p1-fb-hL-lbl");
      const fbHExt = document.getElementById("p1-fb-h-ext");
      const fbHLine = document.getElementById("p1-fb-h-line");
      const fbHLbl = document.getElementById("p1-fb-h-lbl");
      const fbXrLine = document.getElementById("p1-fb-xr-line");
      const fbXrLbl = document.getElementById("p1-fb-xr-lbl");
      const fbHRLine = document.getElementById("p1-fb-hR-line");
      const fbHRLbl = document.getElementById("p1-fb-hR-lbl");
      const fbBLbl = document.getElementById("p1-fb-b-lbl");

      function fmt(num, dec) {
        return num.toLocaleString("en-US", {
          minimumFractionDigits: dec,
          maximumFractionDigits: dec
        });
      }

      function parseNum(el) {
        const s = el.value.trim();
        if (s === "") return NaN;
        const n = Number(s);
        return Number.isFinite(n) ? n : NaN;
      }

      function syncSlider(slider, val) {
        if (!Number.isFinite(val)) return;
        const min = Number(slider.min);
        const max = Number(slider.max);
        slider.value = Math.min(max, Math.max(min, val));
      }

      function fluidName(sg, isBottom) {
        if (Math.abs(sg - 13.6) < 0.05) return "Mercury";
        if (Math.abs(sg - 1.59) < 0.02) return "CCl₄";
        if (Math.abs(sg - 1.26) < 0.02) return "Glycerin";
        if (Math.abs(sg - 1.00) < 0.005) return "Water";
        if (Math.abs(sg - 0.85) < 0.02) return "Oil";
        if (Math.abs(sg - 1.03) < 0.005) return "Seawater";
        return isBottom ? "Bottom fluid" : "Poured fluid";
      }

      function buildTubePath(xL, xR, tw, bh, yTop, yBase) {
        const half = tw / 2;
        const lOut = xL - half;
        const lIn = xL + half;
        const rIn = xR - half;
        const rOut = xR + half;
        const yInFloor = yBase - bh;
        return `M ${lOut.toFixed(1)},${yTop} L ${lOut.toFixed(1)},${yBase} L ${rOut.toFixed(1)},${yBase} L ${rOut.toFixed(1)},${yTop} ` +
               `M ${lIn.toFixed(1)},${yTop} L ${lIn.toFixed(1)},${yInFloor.toFixed(1)} L ${rIn.toFixed(1)},${yInFloor.toFixed(1)} L ${rIn.toFixed(1)},${yTop}`;
      }

      function buildHgPath(xL, xR, tw, bh, yLeft, yRight, yBase) {
        const half = tw / 2;
        const lOut = xL - half;
        const lIn = xL + half;
        const rIn = xR - half;
        const rOut = xR + half;
        const yInFloor = yBase - bh;
        return `M ${lOut.toFixed(1)},${yLeft.toFixed(1)} L ${lOut.toFixed(1)},${yBase} L ${rOut.toFixed(1)},${yBase} ` +
               `L ${rOut.toFixed(1)},${yRight.toFixed(1)} L ${rIn.toFixed(1)},${yRight.toFixed(1)} ` +
               `L ${rIn.toFixed(1)},${yInFloor.toFixed(1)} L ${lIn.toFixed(1)},${yInFloor.toFixed(1)} L ${lIn.toFixed(1)},${yLeft.toFixed(1)} Z`;
      }

      function setInvalid(errors) {
        elError.innerHTML =
          "<strong>Invalid Input Detected:</strong><ul>" +
          errors.map((e) => `<li>${e}</li>`).join("") +
          "</ul>";
        elError.classList.add("visible");

        [
          outHR, outHRSub, outHL, outHLSub, outH, outHSub, outR, outXSub,
          finH, finHAlt, finR, finRAlt, finX, finXAlt,
          finHRRow, finHRAlt, finHLRow, finHLAlt
        ].forEach((el) => {
          el.textContent = "—";
        });

        elBanner.classList.add("invalid");
        elStatusText.textContent = "⚠ INVALID GEOMETRY OR FLUID DENSITY — CHECK CONSTRAINTS ON THE LEFT";
        elStatusExtra.textContent = "Calculation paused";

        elSteps.innerHTML = `
          <li class="step-card">
            <div class="step-head">
              <span class="step-badge step-badge--yellow">Warning</span>
              <span class="step-title">Waiting for Valid SI Inputs</span>
            </div>
            <div class="step-body">Ensure $d > 0$, $h_0 > 0$, $b > 0$, $V > 0$, $SG_m > SG_p > 0$, and $x > 0\\text{ mm}$ so the bottom fluid stays in both vertical legs.</div>
          </li>
        `;
        renderMath(elSteps);

        faHlLbl.textContent = "—";
        faHrLbl.textContent = "—";
        fbRLbl.textContent = "R = —";
        fbXlLbl.textContent = "x = —";
        fbHLLbl.textContent = "h_L = —";
        fbHLbl.textContent = "h = —";
        fbXrLbl.textContent = "x = —";
        fbHRLbl.textContent = "h_R = —";
      }

      function updateSVG(d_mm, h0, b_mm, h, R, x, hL, hR) {
        const yTop = 62;
        const yBase = 286;
        const usableH = 200;
        const maxH = Math.max(h0 * 1.15, hL, hR, 1);
        const scale = usableH / maxH;

        const tw = Math.max(10, Math.min(22, 10 + (d_mm - 10) * 0.45));
        const half = tw / 2;
        const bh = Math.max(8, Math.min(15, tw * 0.8));

        const yH0 = yBase - h0 * scale;
        const yL = yBase - hL * scale;
        const yX = yBase - x * scale;
        const yRTop = yBase - hR * scale;

        // Figure (a)
        const faL = 91;
        const faR = 219;
        faHg.setAttribute("d", buildHgPath(faL, faR, tw, bh, yH0, yH0, yBase));
        faTube.setAttribute("d", buildTubePath(faL, faR, tw, bh, yTop, yBase));

        faDExtL.setAttribute("x1", (faL - half).toFixed(1));
        faDExtL.setAttribute("x2", (faL - half).toFixed(1));
        faDExtR.setAttribute("x1", (faL + half).toFixed(1));
        faDExtR.setAttribute("x2", (faL + half).toFixed(1));
        faDLine.setAttribute("x1", (faL - half - 8).toFixed(1));
        faDLine.setAttribute("x2", (faL + half + 8).toFixed(1));
        faDLbl.setAttribute("x", (faL + half + 12).toFixed(1));
        faDLbl.textContent = `${fmt(d_mm, d_mm % 1 === 0 ? 0 : 1)} mm Ø`;

        const faHlMid = (yH0 + yBase) / 2;
        faHlExt.setAttribute("y1", yH0.toFixed(1));
        faHlExt.setAttribute("y2", yH0.toFixed(1));
        faHlExt.setAttribute("x2", (faL - half - 2).toFixed(1));
        faHlLine.setAttribute("y1", (yH0 + 2).toFixed(1));
        faHlLbl.setAttribute("y", faHlMid.toFixed(1));
        faHlLbl.setAttribute("transform", `rotate(-90 51 ${faHlMid.toFixed(1)})`);
        faHlLbl.textContent = `${fmt(h0, 0)} mm`;

        faHrExt.setAttribute("y1", yH0.toFixed(1));
        faHrExt.setAttribute("y2", yH0.toFixed(1));
        faHrExt.setAttribute("x1", (faR + half + 2).toFixed(1));
        faHrLine.setAttribute("y1", (yH0 + 2).toFixed(1));
        faHrLbl.setAttribute("y", faHlMid.toFixed(1));
        faHrLbl.setAttribute("transform", `rotate(-90 260 ${faHlMid.toFixed(1)})`);
        faHrLbl.textContent = `${fmt(h0, 0)} mm`;

        faHgPtr.setAttribute("x2", (faL + half - 1).toFixed(1));
        faBLbl.textContent = `${fmt(b_mm, 0)} mm`;

        // Figure (b)
        const fbL = 422;
        const fbR = 550;
        fbHg.setAttribute("d", buildHgPath(fbL, fbR, tw, bh, yL, yX, yBase));

        const wHeight = Math.max(1, yX - yRTop);
        [fbWater, fbWaterPat].forEach((r) => {
          r.setAttribute("x", (fbR - half).toFixed(1));
          r.setAttribute("y", yRTop.toFixed(1));
          r.setAttribute("width", tw.toFixed(1));
          r.setAttribute("height", wHeight.toFixed(1));
        });

        fbWTop.setAttribute("x1", (fbR - half).toFixed(1));
        fbWTop.setAttribute("x2", (fbR + half).toFixed(1));
        fbWTop.setAttribute("y1", yRTop.toFixed(1));
        fbWTop.setAttribute("y2", yRTop.toFixed(1));

        fbMLeft.setAttribute("x1", (fbL - half).toFixed(1));
        fbMLeft.setAttribute("x2", (fbL + half).toFixed(1));
        fbMLeft.setAttribute("y1", yL.toFixed(1));
        fbMLeft.setAttribute("y2", yL.toFixed(1));

        fbTube.setAttribute("d", buildTubePath(fbL, fbR, tw, bh, yTop, yBase));
        fbDatum.setAttribute("y1", yX.toFixed(1));
        fbDatum.setAttribute("y2", yX.toFixed(1));

        fbPt1.setAttribute("x", (fbR - half - 5).toFixed(1));
        fbPt1.setAttribute("y", (yRTop + 5).toFixed(1));
        fbPt2r.setAttribute("x", (fbR - half - 5).toFixed(1));
        fbPt2r.setAttribute("y", (yX - 4).toFixed(1));
        fbPt2l.setAttribute("x", (fbL + half + 5).toFixed(1));
        fbPt2l.setAttribute("y", (yX + 12).toFixed(1));
        fbPt3.setAttribute("x", (fbL + half + 5).toFixed(1));
        fbPt3.setAttribute("y", (yL - 2).toFixed(1));

        fbDExtL.setAttribute("x1", (fbL - half).toFixed(1));
        fbDExtL.setAttribute("x2", (fbL - half).toFixed(1));
        fbDExtR.setAttribute("x1", (fbL + half).toFixed(1));
        fbDExtR.setAttribute("x2", (fbL + half).toFixed(1));
        fbDLine.setAttribute("x1", (fbL - half - 8).toFixed(1));
        fbDLine.setAttribute("x2", (fbL + half + 8).toFixed(1));
        fbDLbl.setAttribute("x", (fbL + half + 12).toFixed(1));
        fbDLbl.textContent = `${fmt(d_mm, d_mm % 1 === 0 ? 0 : 1)} mm Ø`;

        const wMidY = (yRTop + yX) / 2;
        const wLblY = Math.max(yRTop + 14, Math.min(yX - 16, wMidY));
        fbWPtr.setAttribute("y1", wLblY.toFixed(1));
        fbWPtr.setAttribute("y2", wLblY.toFixed(1));
        fbWPtr.setAttribute("x2", (fbR - half - 2).toFixed(1));
        fbWLbl.setAttribute("y", (wLblY + 3).toFixed(1));
        fbHgPtr.setAttribute("x2", (fbL + half - 1).toFixed(1));

        fbRLine.setAttribute("y1", yL.toFixed(1));
        fbRLine.setAttribute("y2", yX.toFixed(1));
        fbRExt.setAttribute("y1", yL.toFixed(1));
        fbRExt.setAttribute("y2", yL.toFixed(1));
        fbRExt.setAttribute("x2", (fbL - half - 2).toFixed(1));
        fbRLbl.setAttribute("y", Math.max(76, yL - 8).toFixed(1));
        fbRLbl.textContent = `R = ${fmt(R, 1)}`;

        const xMidY = (yX + yBase) / 2;
        fbXlLine.setAttribute("y1", (Math.min(yBase - 4, yX + 2)).toFixed(1));
        fbXlLine.setAttribute("y2", (yBase - 2).toFixed(1));
        fbXlLbl.setAttribute("y", xMidY.toFixed(1));
        fbXlLbl.setAttribute("transform", `rotate(-90 380 ${xMidY.toFixed(1)})`);
        fbXlLbl.textContent = yBase - yX >= 42 ? `x = ${fmt(x, 1)}` : "x";

        const hLMidY = (yL + yBase) / 2;
        fbHLExt.setAttribute("y1", yL.toFixed(1));
        fbHLExt.setAttribute("y2", yL.toFixed(1));
        fbHLLine.setAttribute("y1", (yL + 2).toFixed(1));
        fbHLLbl.setAttribute("y", hLMidY.toFixed(1));
        fbHLLbl.setAttribute("transform", `rotate(-90 338 ${hLMidY.toFixed(1)})`);
        fbHLLbl.textContent = `h_L = ${fmt(hL, 1)}`;

        fbHExt.setAttribute("y1", yRTop.toFixed(1));
        fbHExt.setAttribute("y2", yRTop.toFixed(1));
        fbHExt.setAttribute("x1", (fbR + half + 2).toFixed(1));

        fbHLine.setAttribute("y1", (yRTop + 2).toFixed(1));
        fbHLine.setAttribute("y2", (Math.max(yRTop + 4, yX - 2)).toFixed(1));
        fbHLbl.setAttribute("y", wMidY.toFixed(1));
        fbHLbl.setAttribute("transform", `rotate(-90 593 ${wMidY.toFixed(1)})`);
        fbHLbl.textContent = yX - yRTop >= 42 ? `h = ${fmt(h, 1)}` : "h";

        fbXrLine.setAttribute("y1", (Math.min(yBase - 4, yX + 2)).toFixed(1));
        fbXrLine.setAttribute("y2", (yBase - 2).toFixed(1));
        fbXrLbl.setAttribute("y", xMidY.toFixed(1));
        fbXrLbl.setAttribute("transform", `rotate(-90 593 ${xMidY.toFixed(1)})`);
        fbXrLbl.textContent = yBase - yX >= 42 ? `x = ${fmt(x, 1)}` : "x";

        const hRMidY = (yRTop + yBase) / 2;
        fbHRLine.setAttribute("y1", (yRTop + 2).toFixed(1));
        fbHRLbl.setAttribute("y", hRMidY.toFixed(1));
        fbHRLbl.setAttribute("transform", `rotate(-90 632 ${hRMidY.toFixed(1)})`);
        fbHRLbl.textContent = `h_R = ${fmt(hR, 1)}`;

        fbBLbl.textContent = `${fmt(b_mm, 0)} mm`;
      }

      function solveP1() {
        const d_mm = parseNum(elD);
        const h0 = parseNum(elH0);
        const b_mm = parseNum(elB);
        const V_mL = parseNum(elV);
        const sgm = parseNum(elSgm);
        const sgp = parseNum(elSgp);

        stmtD.textContent = Number.isFinite(d_mm) ? `${fmt(d_mm, d_mm % 1 === 0 ? 0 : 1)} mm` : "— mm";
        stmtB.textContent = Number.isFinite(b_mm) ? `${fmt(b_mm, b_mm % 1 === 0 ? 0 : 1)} mm` : "— mm";
        stmtH0.textContent = Number.isFinite(h0) ? `${fmt(h0, h0 % 1 === 0 ? 0 : 1)} mm` : "— mm";
        stmtV.textContent = Number.isFinite(V_mL) ? `${fmt(V_mL, V_mL % 1 === 0 ? 0 : 1)} mL` : "— mL";
        stmtSgm.textContent = Number.isFinite(sgm) ? fmt(sgm, 2).replace(/\.00$/, "") : "—";
        stmtSgp.textContent = Number.isFinite(sgp) ? fmt(sgp, 2) : "—";

        hintD.textContent = Number.isFinite(d_mm) && d_mm > 0 ? `A = ${fmt((Math.PI / 4) * Math.pow(d_mm / 10, 2), 3)} cm²` : "A = — cm²";
        hintH0.textContent = Number.isFinite(h0) ? `2h₀ = ${fmt(2 * h0, 0)} mm` : "2h₀ = — mm";
        hintB.textContent = Number.isFinite(h0) && Number.isFinite(b_mm) ? `Total L = ${fmt(2 * h0 + b_mm, 0)} mm` : "Total L = — mm";
        hintV.textContent = Number.isFinite(V_mL) ? `= ${fmt(V_mL, 1)} cm³` : "= — cm³";
        hintSgm.textContent = Number.isFinite(sgm) ? fluidName(sgm, true) : "—";
        hintSgp.textContent = Number.isFinite(sgp) ? fluidName(sgp, false) : "—";

        const errors = [];
        if (!Number.isFinite(d_mm) || d_mm <= 0) errors.push("Tube diameter (d) must be greater than 0 mm.");
        if (!Number.isFinite(h0) || h0 <= 0) errors.push("Initial height per leg (h₀) must be greater than 0 mm.");
        if (!Number.isFinite(b_mm) || b_mm <= 0) errors.push("Horizontal base length (b) must be greater than 0 mm.");
        if (!Number.isFinite(V_mL) || V_mL <= 0) errors.push("Poured fluid volume (V) must be greater than 0 mL.");
        if (!Number.isFinite(sgm) || sgm <= 0) errors.push("Bottom fluid specific gravity (SGₘ) must be greater than 0.");
        if (!Number.isFinite(sgp) || sgp <= 0) errors.push("Poured fluid specific gravity (SGₚ) must be greater than 0.");
        if (Number.isFinite(sgm) && Number.isFinite(sgp) && sgm > 0 && sgp > 0 && sgp >= sgm) {
          errors.push("Poured fluid must be lighter than the bottom manometer fluid (SGₘ > SGₚ) so it floats on top.");
        }

        if (errors.length > 0) {
          setInvalid(errors);
          return;
        }

        const d_cm = d_mm / 10;
        const A_cm2 = (Math.PI / 4) * d_cm * d_cm;
        const h_cm = V_mL / A_cm2;
        const h = h_cm * 10;
        const R = h * (sgp / sgm);
        const twoH0 = 2 * h0;
        const L_total = twoH0 + b_mm;
        const x = (twoH0 - R) / 2;

        if (x <= 0) {
          setInvalid([
            `Poured liquid column (R = ${fmt(R, 2)} mm) exceeds 2h₀ (${fmt(twoH0, 1)} mm), pushing all bottom fluid past the bottom bend of the right-hand leg (x = ${fmt(x, 2)} mm). Reduce V, increase d, increase h₀, or increase SGₘ.`
          ]);
          return;
        }

        elError.classList.remove("visible");
        elError.innerHTML = "";

        const hR = h + x;
        const hL = R + x;
        const dropRight = h0 - x;
        const riseLeft = hL - h0;
        const head_mm_w = h * sgp;
        const p2_kPa = ((head_mm_w / 1000) * GAMMA_W) / 1000;

        // Final Navy Cards
        outHR.textContent = `${fmt(hR, 2)} mm`;
        outHRSub.textContent = `${fmt(hR / 10, 2)} cm (${fmt(hR / 1000, 4)} m)`;
        outHL.textContent = `${fmt(hL, 2)} mm`;
        outHLSub.textContent = `${fmt(hL / 10, 2)} cm (${fmt(hL / 1000, 4)} m)`;
        outH.textContent = `${fmt(h, 2)} mm`;
        outHSub.textContent = `${fmt(h_cm, 2)} cm poured column`;
        outR.textContent = `${fmt(R, 2)} mm`;
        outXSub.textContent = `Interface x = ${fmt(x, 2)} mm`;

        elBanner.classList.remove("invalid");
        elStatusText.textContent = `✓ EQUILIBRIUM & VOLUME VERIFIED — Right leg dropped ${fmt(dropRight, 2)} mm, left leg rose ${fmt(riseLeft, 2)} mm (x = ${fmt(x, 2)} mm > 0)`;
        elStatusExtra.textContent = `p₂ = ${fmt(p2_kPa, 3)} kPa (${fmt(head_mm_w, 2)} mm H₂O)`;

        // Summary Table
        finH.textContent = `${fmt(h, 2)} mm`;
        finHAlt.textContent = `${fmt(h_cm, 2)} cm (${fmt(h / 1000, 4)} m)`;
        finR.textContent = `${fmt(R, 2)} mm`;
        finRAlt.textContent = `${fmt(R / 10, 2)} cm (p₂ = ${fmt(p2_kPa, 3)} kPa)`;
        finX.textContent = `${fmt(x, 2)} mm`;
        finXAlt.textContent = `Drop from h₀: ${fmt(dropRight, 2)} mm`;
        finHRRow.textContent = `${fmt(hR, 2)} mm`;
        finHRAlt.textContent = `${fmt(hR / 10, 2)} cm (${fmt(hR / 1000, 4)} m)`;
        finHLRow.textContent = `${fmt(hL, 2)} mm`;
        finHLAlt.textContent = `${fmt(hL / 10, 2)} cm (${fmt(hL / 1000, 4)} m)`;

        const hR_rd = Number(h.toFixed(1));
        const R_rd = Number((hR_rd * (sgp / sgm)).toFixed(2));
        const x_rd = (twoH0 - R_rd) / 2;
        roundingNote.innerHTML =
          `<strong>Precision note:</strong> This solver retains full floating-point precision through every step ` +
          `(giving $h_R = ${fmt(hR, 2)}\\text{ mm}$ and $h_L = ${fmt(hL, 2)}\\text{ mm}$). ` +
          `Rounding intermediate values to $h = ${fmt(hR_rd, 1)}\\text{ mm}$ and $R = ${fmt(R_rd, 2)}\\text{ mm}$ by hand gives ` +
          `$x = ${fmt(x_rd, 2)}\\text{ mm}$, $h_R = ${fmt(hR_rd + x_rd, 2)}\\text{ mm}$, and ` +
          `$h_L = ${fmt(R_rd + x_rd, 2)}\\text{ mm}$. Datum 2&ndash;2 pressure uses $\\gamma_w = 9{,}810\\text{ N/m}^3$.`;

        // Live 5-Step Solution with KaTeX Stacked Fractions (NO SLASHES)
        const fBot = fluidName(sgm, true).toLowerCase();
        const fTop = fluidName(sgp, false).toLowerCase();
        const dMmStr = fmt(d_mm, 1);
        const vStr = fmt(V_mL, 2);
        const aCm2Str = fmt(A_cm2, 4);
        const hCmStr = fmt(h_cm, 4);
        const hStr = fmt(h, 2);
        const hExactStr = fmt(h, 4);
        const h0Str = fmt(h0, 1);
        const bStr = fmt(b_mm, 1);
        const twoH0Str = fmt(twoH0, 1);
        const lTotalStr = fmt(L_total, 1);
        const sgpStr = fmt(sgp, 2);
        const sgmStr = fmt(sgm, 2);
        const headStr = fmt(head_mm_w, 2);
        const rStr = fmt(R, 2);
        const rExactStr = fmt(R, 4);
        const diffStr = fmt(twoH0 - R, 2);
        const xStr = fmt(x, 2);
        const xExactStr = fmt(x, 4);
        const hRStr = fmt(hR, 2);
        const hLStr = fmt(hL, 2);
        const checkLenStr = fmt(hL + b_mm + x, 2);

        elSteps.innerHTML = `
          <li class="step-card">
            <div class="step-head">
              <span class="step-badge">Step 1</span>
              <span class="step-title">Height of Poured ${fluidName(sgp, false)} Column in Right-Hand Leg ($h$)</span>
            </div>
            <div class="step-body">
              $$V = \\frac{\\pi}{4}\\left(\\frac{d}{10}\\right)^2 h \\implies h = \\frac{V}{A}, \\qquad A = \\frac{\\pi}{4}\\left(\\frac{${dMmStr}}{10}\\right)^2 = ${aCm2Str}\\text{ cm}^2$$
              $$h = \\frac{${vStr}\\text{ cm}^3}{${aCm2Str}\\text{ cm}^2} = ${hCmStr}\\text{ cm} = ${hStr}\\text{ mm} \\quad (\\text{exact: } ${hExactStr}\\text{ mm})$$
            </div>
          </li>

          <li class="step-card">
            <div class="step-head">
              <span class="step-badge step-badge--yellow">Step 2</span>
              <span class="step-title">Conservation of ${fluidName(sgm, true)} Volume &mdash; Eq. (1)</span>
            </div>
            <div class="step-body">
              $$h_0 + b + h_0 = (R + x) + b + x \\implies R + 2x = 2h_0$$
              $${h0Str} + ${bStr} + ${h0Str} = R + x + ${bStr} + x \\quad (L_{\\text{total}} = ${lTotalStr}\\text{ mm of ${fBot}})$$
              $$\\text{Eq. (1):} \\qquad R + 2x = ${twoH0Str}\\text{ mm}$$
            </div>
          </li>

          <li class="step-card">
            <div class="step-head">
              <span class="step-badge">Step 3</span>
              <span class="step-title">Pressure Head Sum from Point 1 to Point 3 (mm of Water)</span>
            </div>
            <div class="step-body">
              $$\\frac{p_1}{\\gamma_w} + h\\,SG_p - R\\,SG_m = \\frac{p_3}{\\gamma_w} \\qquad (p_1 = p_3 = 0\\text{ gage})$$
              $$0 + (${hStr})(${sgpStr}) - R(${sgmStr}) = 0 \\implies R = \\frac{${headStr}}{${sgmStr}} = ${rStr}\\text{ mm} \\quad (\\text{exact: } ${rExactStr}\\text{ mm})$$
            </div>
          </li>

          <li class="step-card">
            <div class="step-head">
              <span class="step-badge step-badge--yellow">Step 4</span>
              <span class="step-title">Substitute $R$ into Eq. (1) to Solve for $x$</span>
            </div>
            <div class="step-body">
              $$R + 2x = 2h_0 \\implies x = \\frac{2h_0 - R}{2} = \\frac{${twoH0Str} - ${rStr}}{2} = \\frac{${diffStr}}{2}$$
              $$x = ${xStr}\\text{ mm} \\quad (\\text{exact: } ${xExactStr}\\text{ mm; ${fTop}–${fBot} interface height})$$
            </div>
          </li>

          <li class="step-card">
            <div class="step-head">
              <span class="step-badge">Step 5</span>
              <span class="step-title">Ultimate Fluid Heights in Both Legs ($h_R$ and $h_L$)</span>
            </div>
            <div class="step-body">
              $$h_R = h + x = ${hStr} + ${xStr} = ${hRStr}\\text{ mm}$$
              $$h_L = R + x = ${rStr} + ${xStr} = ${hLStr}\\text{ mm} \\qquad \\left(\\text{Check: } ${hLStr} + ${bStr} + ${xStr} = ${checkLenStr}\\text{ mm}\\right)$$
            </div>
          </li>
        `;

        [elSteps, roundingNote].forEach(renderMath);
        updateSVG(d_mm, h0, b_mm, h, R, x, hL, hR);
      }

      function bindPair(numEl, sliderEl) {
        numEl.addEventListener("input", () => {
          syncSlider(sliderEl, parseNum(numEl));
          solveP1();
        });
        sliderEl.addEventListener("input", () => {
          numEl.value = sliderEl.value;
          solveP1();
        });
      }

      bindPair(elD, slD);
      bindPair(elH0, slH0);
      bindPair(elB, slB);
      bindPair(elV, slV);
      bindPair(elSgm, slSgm);
      bindPair(elSgp, slSgp);

      document.querySelectorAll(".sgm-preset").forEach((btn) => {
        btn.addEventListener("click", () => {
          elSgm.value = btn.dataset.sgm;
          syncSlider(slSgm, Number(btn.dataset.sgm));
          solveP1();
        });
      });

      document.querySelectorAll(".sgp-preset").forEach((btn) => {
        btn.addEventListener("click", () => {
          elSgp.value = btn.dataset.sgp;
          syncSlider(slSgp, Number(btn.dataset.sgp));
          solveP1();
        });
      });

      elReset.addEventListener("click", () => {
        elD.value = DEFAULTS.d; syncSlider(slD, DEFAULTS.d);
        elH0.value = DEFAULTS.h0; syncSlider(slH0, DEFAULTS.h0);
        elB.value = DEFAULTS.b; syncSlider(slB, DEFAULTS.b);
        elV.value = DEFAULTS.V; syncSlider(slV, DEFAULTS.V);
        elSgm.value = DEFAULTS.sgm; syncSlider(slSgm, DEFAULTS.sgm);
        elSgp.value = DEFAULTS.sgp.toFixed(2); syncSlider(slSgp, DEFAULTS.sgp);
        solveP1();
      });

      window.solveP1 = solveP1;
      solveP1();
      scheduleMathHydration();
    })();
  </script>
</body>
</html>
