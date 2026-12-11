<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>CODE'CREMENTAL // Terminal Automation OS v1.0</title>
<style>
  :root {
    --bg-void: #050d0e;
    --bg-main: #081517;
    --bg-panel: #0e2024;
    --bg-panel-alt: #13292e;
    --bg-inset: #061012;
    --bg-hover: #18343b;

    --border-dim: #1d3f47;
    --border-neon: #00e676;
    --border-neon-soft: rgba(0, 230, 118, 0.35);
    --glow-neon: 0 0 12px rgba(0, 230, 118, 0.22);

    --text-primary: #d8f3ec;
    --text-secondary: #8ab4ac;
    --text-muted: #527972;
    --text-neon: #00ff88;
    --text-amber: #ffbe3d;
    --text-danger: #ff4d6d;
    --text-cyan: #38bdf8;

    --rar-common: #94a3b8;
    --rar-uncommon: #22c55e;
    --rar-rare: #38bdf8;
    --rar-epic: #c084fc;
    --rar-legendary: #fbbf24;
    --rar-mythic: #f43f5e;

    --font-mono: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', 'Consolas', monospace;
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  html, body {
    height: 100%;
    background-color: var(--bg-void);
    color: var(--text-primary);
    font-family: var(--font-mono);
    font-size: 13px;
    line-height: 1.45;
    overflow: hidden;
    user-select: none;
  }

  /* Subtle CRT Scanlines & Industrial Grid */
  body::before {
    content: "";
    position: fixed;
    inset: 0;
    background:
      linear-gradient(rgba(0, 255, 136, 0.025) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0, 255, 136, 0.025) 1px, transparent 1px);
    background-size: 28px 28px;
    pointer-events: none;
    z-index: 9998;
  }

  body::after {
    content: "";
    position: fixed;
    inset: 0;
    background: repeating-linear-gradient(
      0deg,
      rgba(0, 0, 0, 0.14) 0px,
      rgba(0, 0, 0, 0.14) 1px,
      transparent 1px,
      transparent 3px
    );
    pointer-events: none;
    z-index: 9999;
  }

  /* Scrollbars */
  ::-webkit-scrollbar {
    width: 7px;
    height: 7px;
  }
  ::-webkit-scrollbar-track {
    background: var(--bg-inset);
  }
  ::-webkit-scrollbar-thumb {
    background: #234952;
    border: 1px solid #0b191c;
  }
  ::-webkit-scrollbar-thumb:hover {
    background: var(--border-neon);
  }

  /* Layout Shell */
  #app {
    display: grid;
    grid-template-rows: 58px 1fr;
    height: 100vh;
    width: 100vw;
    background: radial-gradient(circle at 20% 20%, #0b1e21 0%, var(--bg-void) 80%);
  }

  /* TOP STATUS BAR */
  #top-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: linear-gradient(180deg, #13282d 0%, #0b191c 100%);
    border-bottom: 1px solid var(--border-neon);
    box-shadow: var(--glow-neon);
    padding: 0 14px;
    gap: 12px;
    z-index: 20;
  }

  .brand-box {
    display: flex;
    align-items: center;
    gap: 10px;
    padding-right: 14px;
    border-right: 1px solid var(--border-dim);
  }

  .brand-logo {
    width: 32px;
    height: 32px;
    border: 1px solid var(--border-neon);
    background: var(--bg-inset);
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--text-neon);
    font-weight: 800;
    font-size: 14px;
    box-shadow: inset 0 0 8px rgba(0, 230, 118, 0.25);
  }

  .brand-title {
    font-size: 15px;
    font-weight: 800;
    letter-spacing: 1.5px;
    color: var(--text-neon);
    text-shadow: 0 0 8px rgba(0, 255, 136, 0.35);
  }

  .brand-sub {
    font-size: 10px;
    color: var(--text-secondary);
    letter-spacing: 0.8px;
  }

  .stats-strip {
    display: flex;
    align-items: center;
    gap: 10px;
    flex: 1;
    overflow-x: auto;
  }

  .stat-cell {
    background: var(--bg-inset);
    border: 1px solid var(--border-dim);
    padding: 5px 12px;
    min-width: 132px;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .stat-cell.highlight {
    border-color: var(--border-neon-soft);
  }

  .stat-label {
    font-size: 9px;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: var(--text-secondary);
  }

  .stat-val {
    font-size: 15px;
    font-weight: 700;
    color: var(--text-primary);
  }

  .stat-val.neon {
    color: var(--text-neon);
  }

  .stat-val.cyan {
    color: var(--text-cyan);
  }

  .stat-val.amber {
    color: var(--text-amber);
  }

  .status-pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-size: 12px;
    font-weight: 700;
  }

  .status-dot {
    width: 8px;
    height: 8px;
    border-radius: 1px;
    background: var(--text-muted);
  }

  .status-running .status-dot {
    background: var(--text-neon);
    box-shadow: 0 0 8px var(--text-neon);
    animation: pulse 1.2s infinite;
  }
  .status-running { color: var(--text-neon); }

  .status-paused .status-dot { background: var(--text-amber); }
  .status-paused { color: var(--text-amber); }

  .status-inactive .status-dot { background: var(--text-muted); }
  .status-inactive { color: var(--text-secondary); }

  .status-error .status-dot {
    background: var(--text-danger);
    box-shadow: 0 0 8px var(--text-danger);
  }
  .status-error { color: var(--text-danger); }

  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.35; }
  }

  .top-actions {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  /* MAIN WORKSPACE GRID */
  #workspace {
    display: grid;
    grid-template-columns: 205px 1fr 350px;
    height: calc(100vh - 58px);
    overflow: hidden;
  }

  /* LEFT SIDEBAR NAVIGATION */
  #sidebar {
    background: var(--bg-panel);
    border-right: 1px solid var(--border-dim);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 10px 8px;
    overflow-y: auto;
  }

  .nav-group {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }

  .nav-section-title {
    font-size: 10px;
    color: var(--text-muted);
    letter-spacing: 1.2px;
    padding: 6px 8px 2px;
    text-transform: uppercase;
  }

  .nav-btn {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    padding: 10px 10px;
    background: var(--bg-inset);
    border: 1px solid var(--border-dim);
    color: var(--text-secondary);
    font-family: var(--font-mono);
    font-size: 12px;
    font-weight: 600;
    text-align: left;
    cursor: pointer;
    transition: all 0.14s ease;
  }

  .nav-btn:hover {
    background: var(--bg-hover);
    color: var(--text-primary);
    border-color: var(--border-neon-soft);
  }

  .nav-btn.active {
    background: linear-gradient(90deg, rgba(0, 230, 118, 0.16) 0%, var(--bg-panel-alt) 100%);
    border-color: var(--border-neon);
    color: var(--text-neon);
    box-shadow: inset 3px 0 0 var(--border-neon);
  }

  .nav-badge {
    background: var(--bg-panel-alt);
    border: 1px solid var(--border-dim);
    color: var(--text-primary);
    font-size: 10px;
    padding: 1px 6px;
  }

  .nav-btn.active .nav-badge {
    border-color: var(--border-neon);
    color: var(--text-neon);
  }

  .sidebar-footer {
    border-top: 1px solid var(--border-dim);
    padding-top: 10px;
    display: flex;
    flex-direction: column;
    gap: 6px;
    font-size: 11px;
    color: var(--text-secondary);
  }

  .mini-meter {
    background: var(--bg-inset);
    border: 1px solid var(--border-dim);
    padding: 7px 8px;
  }

  .progress-track {
    width: 100%;
    height: 6px;
    background: #040a0b;
    border: 1px solid var(--border-dim);
    margin-top: 5px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: var(--border-neon);
    width: 0%;
    transition: width 0.15s linear;
  }

  /* CENTER MAIN STAGE */
  #main-stage {
    display: flex;
    flex-direction: column;
    background: var(--bg-main);
    overflow: hidden;
    position: relative;
  }

  /* Tutorial Banner */
  #tutorial-bar {
    background: linear-gradient(90deg, #0d2b24 0%, #102a30 100%);
    border-bottom: 1px solid var(--border-neon);
    padding: 9px 14px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    flex-shrink: 0;
  }

  #tutorial-bar.hidden {
    display: none;
  }

  .tut-step-tag {
    background: var(--border-neon);
    color: #04100b;
    font-weight: 800;
    font-size: 10px;
    padding: 2px 7px;
    letter-spacing: 0.8px;
    flex-shrink: 0;
  }

  .tut-text {
    font-size: 12px;
    color: var(--text-primary);
    flex: 1;
  }

  #view-container {
    flex: 1;
    overflow-y: auto;
    padding: 16px;
  }

  /* VIEW HEADERS & COMMON CONTROLS */
  .view-header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding-bottom: 12px;
    margin-bottom: 14px;
    border-bottom: 1px solid var(--border-dim);
  }

  .view-title {
    font-size: 18px;
    font-weight: 800;
    color: var(--text-neon);
    letter-spacing: 1px;
    text-transform: uppercase;
  }

  .view-desc {
    font-size: 12px;
    color: var(--text-secondary);
    margin-top: 2px;
  }

  .btn {
    background: linear-gradient(180deg, #19363d 0%, #102429 100%);
    border: 1px solid var(--border-dim);
    color: var(--text-primary);
    font-family: var(--font-mono);
    font-size: 12px;
    font-weight: 600;
    padding: 7px 12px;
    cursor: pointer;
    transition: all 0.12s ease;
    display: inline-flex;
    align-items: center;
    gap: 6px;
  }

  .btn:hover:not(:disabled) {
    border-color: var(--border-neon);
    color: var(--text-neon);
    background: #1d3f47;
  }

  .btn:active:not(:disabled) {
    transform: translateY(1px);
  }

  .btn:disabled {
    opacity: 0.42;
    cursor: not-allowed;
  }

  .btn-primary {
    background: linear-gradient(180deg, #0d4a31 0%, #083120 100%);
    border-color: var(--border-neon);
    color: var(--text-neon);
  }

  .btn-primary:hover:not(:disabled) {
    background: linear-gradient(180deg, #126342 0%, #0b422b 100%);
    box-shadow: var(--glow-neon);
  }

  .btn-amber {
    background: linear-gradient(180deg, #47330e 0%, #2e2008 100%);
    border-color: var(--text-amber);
    color: var(--text-amber);
  }

  .btn-danger {
    background: linear-gradient(180deg, #47121d 0%, #2d0a12 100%);
    border-color: var(--text-danger);
    color: var(--text-danger);
  }

  .btn-sm {
    padding: 4px 8px;
    font-size: 11px;
  }

  input[type="text"], select {
    background: var(--bg-inset);
    border: 1px solid var(--border-dim);
    color: var(--text-primary);
    font-family: var(--font-mono);
    font-size: 12px;
    padding: 6px 10px;
    outline: none;
  }

  input[type="text"]:focus, select:focus {
    border-color: var(--border-neon);
  }

  /* RARITY STYLING */
  .rar-Common { border-color: var(--rar-common) !important; }
  .rar-Uncommon { border-color: var(--rar-uncommon) !important; }
  .rar-Rare { border-color: var(--rar-rare) !important; box-shadow: inset 0 0 10px rgba(56, 189, 248, 0.12); }
  .rar-Epic { border-color: var(--rar-epic) !important; box-shadow: inset 0 0 12px rgba(192, 132, 252, 0.16); }
  .rar-Legendary { border-color: var(--rar-legendary) !important; box-shadow: 0 0 10px rgba(251, 191, 36, 0.22); }
  .rar-Mythic { border-color: var(--rar-mythic) !important; box-shadow: 0 0 14px rgba(244, 63, 94, 0.3); }

  .tag-rar-Common { color: var(--rar-common); border-color: var(--rar-common); }
  .tag-rar-Uncommon { color: var(--rar-uncommon); border-color: var(--rar-uncommon); }
  .tag-rar-Rare { color: var(--rar-rare); border-color: var(--rar-rare); }
  .tag-rar-Epic { color: var(--rar-epic); border-color: var(--rar-epic); }
  .tag-rar-Legendary { color: var(--rar-legendary); border-color: var(--rar-legendary); }
  .tag-rar-Mythic { color: var(--rar-mythic); border-color: var(--rar-mythic); }

  .badge {
    display: inline-block;
    font-size: 10px;
    font-weight: 700;
    padding: 1px 6px;
    border: 1px solid var(--border-dim);
    background: var(--bg-inset);
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  /* CARDS GRID */
  .cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(265px, 1fr));
    gap: 12px;
  }

  .snippet-card {
    background: var(--bg-panel);
    border: 1px solid var(--border-dim);
    padding: 11px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 8px;
    transition: transform 0.12s ease, background 0.12s ease;
    position: relative;
  }

  .snippet-card:hover {
    background: var(--bg-panel-alt);
    transform: translateY(-1px);
  }

  .snippet-card.new-rare-drop {
    animation: dropFlash 0.8s ease;
  }

  @keyframes dropFlash {
    0% { transform: scale(0.95); filter: brightness(1.8); }
    100% { transform: scale(1); filter: brightness(1); }
  }

  .card-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    flex-wrap: wrap;
  }

  .card-code-box {
    background: var(--bg-inset);
    border: 1px solid var(--border-dim);
    padding: 7px 9px;
    font-size: 12px;
    color: var(--text-neon);
    font-weight: 700;
    overflow-x: auto;
    white-space: nowrap;
  }

  .card-desc {
    font-size: 11px;
    color: var(--text-secondary);
  }

  .card-stats {
    font-size: 11px;
    color: var(--text-primary);
    background: rgba(5, 13, 14, 0.55);
    padding: 5px 8px;
    border-left: 2px solid var(--border-neon);
  }

  .card-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 2px;
  }

  /* PROGRAM BUILDER */
  .builder-layout {
    display: grid;
    grid-template-columns: 270px 1fr;
    gap: 14px;
    align-items: start;
  }

  .builder-palette {
    background: var(--bg-panel);
    border: 1px solid var(--border-dim);
    padding: 10px;
    max-height: calc(100vh - 210px);
    overflow-y: auto;
  }

  .palette-item {
    background: var(--bg-inset);
    border: 1px solid var(--border-dim);
    padding: 8px;
    margin-bottom: 7px;
    cursor: grab;
    transition: border-color 0.12s;
  }

  .palette-item:hover {
    border-color: var(--border-neon);
  }

  .builder-canvas {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .analyzer-box {
    background: var(--bg-panel);
    border: 1px solid var(--border-neon-soft);
    padding: 12px;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(145px, 1fr));
    gap: 10px;
  }

  .analyzer-metric {
    background: var(--bg-inset);
    border: 1px solid var(--border-dim);
    padding: 7px 10px;
  }

  .error-banner {
    background: rgba(255, 77, 109, 0.14);
    border: 1px solid var(--text-danger);
    color: #ffb3c1;
    padding: 8px 12px;
    font-size: 12px;
  }

  .bus-section, .pipeline-section {
    background: var(--bg-panel);
    border: 1px solid var(--border-dim);
    padding: 12px;
  }

  .section-hdr {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 10px;
    font-size: 12px;
    font-weight: 700;
    color: var(--text-neon);
    text-transform: uppercase;
    letter-spacing: 0.8px;
  }

  .bus-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 10px;
  }

  .program-slot {
    background: var(--bg-inset);
    border: 1px dashed #2b5863;
    padding: 10px;
    min-height: 76px;
    transition: all 0.12s ease;
  }

  .program-slot.drag-over {
    border-color: var(--border-neon);
    background: rgba(0, 230, 118, 0.08);
  }

  .program-slot.filled {
    border-style: solid;
    background: #0b1b1e;
  }

  .pipeline-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .nested-zone {
    margin-top: 9px;
    padding-left: 14px;
    border-left: 2px solid var(--border-neon-soft);
    display: flex;
    flex-direction: column;
    gap: 7px;
  }

  .nested-slot {
    background: #061113;
    border: 1px dashed #264d57;
    padding: 8px;
    font-size: 11px;
  }

  .nested-slot.filled {
    border-style: solid;
    border-color: var(--border-dim);
  }

  /* UPGRADES & PRESTIGE */
  .upg-tabs {
    display: flex;
    gap: 6px;
    margin-bottom: 14px;
    flex-wrap: wrap;
  }

  .upg-card {
    background: var(--bg-panel);
    border: 1px solid var(--border-dim);
    padding: 12px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 8px;
  }

  .upg-card.maxed {
    border-color: var(--border-neon-soft);
    opacity: 0.85;
  }

  .prestige-box {
    background: var(--bg-panel);
    border: 1px solid var(--text-amber);
    padding: 16px;
    margin-bottom: 16px;
  }

  .compare-table {
    width: 100%;
    border-collapse: collapse;
    margin: 12px 0;
    font-size: 12px;
  }

  .compare-table th, .compare-table td {
    border: 1px solid var(--border-dim);
    padding: 8px 10px;
    text-align: left;
  }

  .compare-table th {
    background: var(--bg-inset);
    color: var(--text-neon);
  }

  /* RIGHT TERMINAL PANEL */
  #terminal-panel {
    background: #060f11;
    border-left: 1px solid var(--border-dim);
    display: flex;
    flex-direction: column;
    height: 100%;
    overflow: hidden;
  }

  .term-header {
    background: var(--bg-panel);
    border-bottom: 1px solid var(--border-dim);
    padding: 8px 10px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
  }

  .term-title {
    font-size: 12px;
    font-weight: 700;
    color: var(--text-neon);
    letter-spacing: 1px;
  }

  .term-controls {
    background: #09171a;
    border-bottom: 1px solid var(--border-dim);
    padding: 6px 8px;
    display: flex;
    align-items: center;
    gap: 6px;
    flex-wrap: wrap;
  }

  #terminal-output {
    flex: 1;
    overflow-y: auto;
    padding: 10px;
    font-size: 11.5px;
    line-height: 1.5;
    user-select: text;
  }

  .term-line {
    margin-bottom: 3px;
    word-break: break-word;
  }

  .t-time { color: var(--text-muted); margin-right: 5px; }
  .t-SYSTEM { color: #38bdf8; }
  .t-PRINT { color: #a7f3d0; }
  .t-LOOP { color: #c084fc; }
  .t-FUNC { color: #60a5fa; }
  .t-COND { color: #fbbf24; }
  .t-VAR { color: #f472b6; }
  .t-ARRAY { color: #2dd4bf; }
  .t-OUTPUT { color: #00ff88; font-weight: 700; }
  .t-DROP { color: #fbbf24; }
  .t-WARN { color: #fb923c; }
  .t-ERROR { color: #ff4d6d; font-weight: 700; }

  /* MODAL */
  #modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(2, 8, 9, 0.82);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 500;
    padding: 16px;
  }

  #modal-backdrop.hidden {
    display: none;
  }

  .modal-window {
    background: var(--bg-panel);
    border: 1px solid var(--border-neon);
    box-shadow: 0 0 28px rgba(0, 230, 118, 0.25);
    max-width: 560px;
    width: 100%;
    max-height: 85vh;
    display: flex;
    flex-direction: column;
  }

  .modal-hdr {
    padding: 10px 14px;
    background: var(--bg-inset);
    border-bottom: 1px solid var(--border-dim);
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-weight: 700;
    color: var(--text-neon);
  }

  .modal-body {
    padding: 14px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .modal-ftr {
    padding: 10px 14px;
    border-top: 1px solid var(--border-dim);
    display: flex;
    justify-content: flex-end;
    gap: 8px;
  }

  textarea.save-box {
    width: 100%;
    height: 110px;
    background: var(--bg-inset);
    border: 1px solid var(--border-dim);
    color: var(--text-neon);
    font-family: var(--font-mono);
    font-size: 11px;
    padding: 8px;
    resize: none;
  }

  /* RESPONSIVE MOBILE / TABLET */
  #mobile-term-toggle {
    display: none;
  }

  @media (max-width: 1080px) {
    #workspace {
      grid-template-columns: 175px 1fr;
    }
    #terminal-panel {
      position: fixed;
      right: 0;
      top: 58px;
      bottom: 0;
      width: 340px;
      max-width: 92vw;
      z-index: 100;
      transform: translateX(100%);
      transition: transform 0.2s ease;
      box-shadow: -8px 0 24px rgba(0, 0, 0, 0.7);
    }
    #terminal-panel.open {
      transform: translateX(0);
    }
    #mobile-term-toggle {
      display: inline-flex;
    }
  }

  @media (max-width: 740px) {
    #workspace {
      grid-template-columns: 1fr;
      grid-template-rows: auto 1fr;
    }
    #sidebar {
      flex-direction: row;
      overflow-x: auto;
      border-right: none;
      border-bottom: 1px solid var(--border-dim);
      padding: 6px;
    }
    .nav-group {
      flex-direction: row;
    }
    .nav-section-title, .sidebar-footer {
      display: none;
    }
    .nav-btn {
      white-space: nowrap;
      padding: 7px 10px;
    }
    .builder-layout {
      grid-template-columns: 1fr;
    }
  }
</style>
</head>
<body>
<div id="app">
  <!-- TOP STATUS BAR -->
  <header id="top-bar">
    <div class="brand-box">
      <div class="brand-logo">&gt;_</div>
      <div>
        <div class="brand-title">CODE'CREMENTAL</div>
        <div class="brand-sub">SYS.OS // BUILD 1.0</div>
      </div>
    </div>

    <div class="stats-strip">
      <div class="stat-cell highlight">
        <span class="stat-label">Code (Spendable)</span>
        <span class="stat-val neon" id="top-code">0</span>
      </div>
      <div class="stat-cell">
        <span class="stat-label">Total Output</span>
        <span class="stat-val cyan" id="top-output">0</span>
      </div>
      <div class="stat-cell">
        <span class="stat-label">Output / Sec</span>
        <span class="stat-val" id="top-cps">0/s</span>
      </div>
      <div class="stat-cell">
        <span class="stat-label">Program Status</span>
        <span class="stat-val" id="top-status">
          <span class="status-pill status-inactive"><span class="status-dot"></span>INACTIVE</span>
        </span>
      </div>
      <div class="stat-cell" id="top-shards-cell" style="display:none;">
        <span class="stat-label">Core Shards</span>
        <span class="stat-val amber" id="top-shards">0</span>
      </div>
    </div>

    <div class="top-actions">
      <button class="btn btn-primary btn-sm" id="btn-run-toggle" onclick="toggleProgramRun()">▶ RUN</button>
      <button class="btn btn-sm" id="mobile-term-toggle" onclick="toggleMobileTerminal()">TERMINAL</button>
    </div>
  </header>

  <!-- WORKSPACE -->
  <div id="workspace">
    <!-- SIDEBAR -->
    <aside id="sidebar">
      <div class="nav-group">
        <div class="nav-section-title">Workstation</div>
        <button class="nav-btn active" data-view="incoming" onclick="switchView('incoming')">
          <span>INCOMING CODE</span>
          <span class="nav-badge" id="badge-incoming">0/4</span>
        </button>
        <button class="nav-btn" data-view="storage" onclick="switchView('storage')">
          <span>STORAGE</span>
          <span class="nav-badge" id="badge-storage">0</span>
        </button>
        <button class="nav-btn" data-view="builder" onclick="switchView('builder')">
          <span>PROGRAM BUILDER</span>
          <span class="nav-badge" id="badge-builder">0/3</span>
        </button>
        <button class="nav-btn" data-view="upgrades" onclick="switchView('upgrades')">
          <span>UPGRADES</span>
          <span class="nav-badge" id="badge-upgrades">UPG</span>
        </button>
        <div class="nav-section-title">Kernel</div>
        <button class="nav-btn" data-view="recompile" onclick="switchView('recompile')">
          <span>RECOMPILE</span>
          <span class="nav-badge" id="badge-recompile">LOCKED</span>
        </button>
        <button class="nav-btn" data-view="codex" onclick="switchView('codex')">
          <span>INDEX &amp; GOALS</span>
          <span class="nav-badge" id="badge-codex">0%</span>
        </button>
      </div>

      <div class="sidebar-footer">
        <div class="mini-meter">
          <div style="display:flex;justify-content:space-between;">
            <span>NEXT SNIPPET</span>
            <span id="side-scan-txt">0.0s</span>
          </div>
          <div class="progress-track"><div class="progress-fill" id="side-scan-bar"></div></div>
        </div>
        <div class="mini-meter">
          <div style="display:flex;justify-content:space-between;">
            <span>CYCLE PROGRESS</span>
            <span id="side-exec-txt">IDLE</span>
          </div>
          <div class="progress-track"><div class="progress-fill" id="side-exec-bar"></div></div>
        </div>
        <div style="display:flex;justify-content:space-between;padding:2px 4px;font-size:10px;">
          <span id="save-status">AUTO-SAVE: READY</span>
          <span style="color:var(--text-neon);cursor:pointer;" onclick="saveGame(true)">[SAVE]</span>
        </div>
      </div>
    </aside>

    <!-- MAIN VIEWPORT -->
    <main id="main-stage">
      <div id="tutorial-bar">
        <span class="tut-step-tag" id="tut-tag">GUIDE 1/7</span>
        <span class="tut-text" id="tut-msg">Welcome to Code'cremental! Download the incoming Binary snippet into Storage.</span>
        <button class="btn btn-sm" onclick="skipTutorial()">Skip Tutorial</button>
      </div>
      <div id="view-container"></div>
    </main>

    <!-- DEDICATED TERMINAL -->
    <section id="terminal-panel">
      <div class="term-header">
        <span class="term-title">// EXECUTION TERMINAL</span>
        <button class="btn btn-sm" onclick="clearTerminal()">CLEAR</button>
      </div>
      <div class="term-controls">
        <select id="term-filter" onchange="renderTerminal()">
          <option value="ALL">ALL LOGS</option>
          <option value="OUTPUT">OUTPUT</option>
          <option value="PRINT">PRINT</option>
          <option value="SYSTEM">SYSTEM</option>
          <option value="ERROR">ERRORS</option>
        </select>
        <button class="btn btn-sm" id="btn-term-scroll" onclick="toggleTermAutoScroll()">AUTO-SCROLL: ON</button>
        <button class="btn btn-sm" id="btn-term-pause" onclick="toggleTermPause()">LOG: LIVE</button>
      </div>
      <div id="terminal-output"></div>
    </section>
  </div>
</div>

<!-- MODAL DIALOG -->
<div id="modal-backdrop" class="hidden" onclick="if(event.target===this) closeModal()">
  <div class="modal-window">
    <div class="modal-hdr">
      <span id="modal-title">SYSTEM DIALOG</span>
      <button class="btn btn-sm" onclick="closeModal()">X</button>
    </div>
    <div class="modal-body" id="modal-body"></div>
    <div class="modal-ftr" id="modal-ftr"></div>
  </div>
</div>

<script>
/* ============================================================================
   1. CENTRALIZED GAME CONFIGURATION & BALANCE TABLES
   ============================================================================ */
const SAVE_KEY = 'codecremental_save_v1';
const SAVE_VERSION = 1;

const CONFIG = {
  tickMs: 100,
  autoSaveIntervalSec: 15,
  maxTerminalLogs: 140,
  baseScanIntervalSec: 6.0,
  manualScanCooldownSec: 1.5,
  baseQueueSize: 4,
  baseMainSlots: 3,
  maxDataBusSlots: 3,
  maxOfflineHours: 8,
  baseOfflineEfficiency: 0.70,
  prestigeUnlockOutput: 100000, // 100K Total Output to unlock Recompile
  pityRareThreshold: 8,
  pityEpicThreshold: 22,
  duplicateUpgradeBaseCopies: 2,
  duplicateUpgradeBaseCode: 25
};

const RARITIES = {
  Common:    { name: 'Common',    weight: 56.0, mult: 1.0,  salvage: 4   },
  Uncommon:  { name: 'Uncommon',  weight: 26.0, mult: 1.5,  salvage: 12  },
  Rare:      { name: 'Rare',      weight: 11.5, mult: 2.4,  salvage: 35  },
  Epic:      { name: 'Epic',      weight: 4.5,  mult: 4.0,  salvage: 110 },
  Legendary: { name: 'Legendary', weight: 1.6,  mult: 7.0,  salvage: 400 },
  Mythic:    { name: 'Mythic',    weight: 0.4,  mult: 13.0, salvage: 1500 }
};

const RARITY_ORDER = ['Common', 'Uncommon', 'Rare', 'Epic', 'Legendary', 'Mythic'];

const FAMILIES = {
  BINARY: {
    id: 'BINARY',
    name: 'Binary',
    familyRarity: 'Common',
    weight: 34,
    unlockCost: 0,
    desc: 'Raw bit sequences. Decode manually or automatically to generate foundational Code.'
  },
  PRINT: {
    id: 'PRINT',
    name: 'Print',
    familyRarity: 'Common',
    weight: 30,
    unlockCost: 0,
    desc: 'Core production statements that output Code each program execution cycle.'
  },
  LOOP: {
    id: 'LOOP',
    name: 'Loop',
    familyRarity: 'Uncommon',
    weight: 15,
    unlockCost: 60,
    desc: 'Iteration blocks that execute an attached operation multiple times per cycle.'
  },
  CONDITION: {
    id: 'CONDITION',
    name: 'Condition',
    familyRarity: 'Rare',
    weight: 9,
    unlockCost: 450,
    desc: 'Logic gates that amplify attached operations when runtime conditions are satisfied.'
  },
  FUNCTION: {
    id: 'FUNCTION',
    name: 'Function',
    familyRarity: 'Rare',
    weight: 6,
    unlockCost: 2200,
    desc: 'Modular subroutines that group multiple snippets with synergy bonuses and lower overhead.'
  },
  VARIABLE: {
    id: 'VARIABLE',
    name: 'Variable',
    familyRarity: 'Epic',
    weight: 3.5,
    unlockCost: 12000,
    desc: 'Stored registers on the Data Bus that multiply Prints and scale across cycles.'
  },
  ARRAY: {
    id: 'ARRAY',
    name: 'Array',
    familyRarity: 'Epic',
    weight: 2.5,
    unlockCost: 65000,
    desc: 'Indexed collections on the Data Bus that empower Prints, Loops, and Functions.'
  }
};

const FAMILY_ORDER = ['BINARY', 'PRINT', 'LOOP', 'CONDITION', 'FUNCTION', 'VARIABLE', 'ARRAY'];

/* Deterministic Snippet Catalog */
const SNIPPET_CATALOG = [
  // BINARY
  { id: 'bin_0', family: 'BINARY', rarity: 'Common', name: 'Zero Bit', code: '0', decodeValue: 6, execTime: 0, desc: 'Single low-voltage bit.', special: 'Decodes instantly into 6 base Code.' },
  { id: 'bin_1', family: 'BINARY', rarity: 'Common', name: 'High Bit', code: '1', decodeValue: 14, execTime: 0, desc: 'Active signal bit.', special: 'Decodes into 14 base Code.' },
  { id: 'bin_10', family: 'BINARY', rarity: 'Uncommon', name: 'Two-Bit Pair', code: '10', decodeValue: 36, execTime: 0, desc: 'Paired binary nibble.', special: 'Decodes into 36 base Code.' },
  { id: 'bin_101', family: 'BINARY', rarity: 'Rare', name: 'Parity Triad', code: '101', decodeValue: 110, execTime: 0, desc: 'Balanced 3-bit packet.', special: 'Decodes for 110 Code + grants 10s of +15% cycle speed.' },
  { id: 'bin_10011', family: 'BINARY', rarity: 'Epic', name: 'Prime Frame', code: '10011', decodeValue: 340, execTime: 0, desc: 'Dense 5-bit instruction word.', special: 'Decodes for 340 Code + grants 15s of +30% global output.' },
  { id: 'bin_qbit', family: 'BINARY', rarity: 'Legendary', name: 'Quantum Register', code: '0xQBIT_1101', decodeValue: 1600, execTime: 0, desc: 'Superpositioned bit cluster.', special: 'Decodes for 1,600 Code + permanently adds +2% Binary yield.' },

  // PRINT
  { id: 'print_hw', family: 'PRINT', rarity: 'Common', name: 'Hello World', code: 'print("Hello World")', baseOutput: 2, execTime: 1.0, desc: 'Classic inaugural output statement.', special: '+20% output when placed in Slot #1 of the pipeline.' },
  { id: 'print_code', family: 'PRINT', rarity: 'Common', name: 'Emit Code', code: 'print("Code")', baseOutput: 3, execTime: 1.05, desc: 'Direct token emitter.', special: '+12% output for each unique Print snippet in the program.' },
  { id: 'print_online', family: 'PRINT', rarity: 'Uncommon', name: 'System Online', code: 'print("System Online")', baseOutput: 7, execTime: 1.1, desc: 'Broadcasts active kernel telemetry.', special: '+30% output when 2 or more code families are active.' },
  { id: 'print_trace', family: 'PRINT', rarity: 'Rare', name: 'Stack Trace', code: 'print(sys.trace())', baseOutput: 18, execTime: 1.15, desc: 'Dumps execution frames into Code.', special: 'Every 4th cycle produces 2.5x output.' },
  { id: 'print_stream', family: 'PRINT', rarity: 'Epic', name: 'Stdout Stream', code: 'stdout.write(BUFFER)', baseOutput: 45, execTime: 1.2, desc: 'High-throughput buffered output.', special: '+25% output per Variable or Array equipped on the Data Bus.' },
  { id: 'print_root', family: 'PRINT', rarity: 'Legendary', name: 'Root Override', code: 'print(sudo::ROOT_KEY)', baseOutput: 120, execTime: 1.25, desc: 'Unrestricted kernel-level print call.', special: '+60% base output and +15% bonus per equipped Function.' },
  { id: 'print_omega', family: 'PRINT', rarity: 'Mythic', name: 'Singularity Echo', code: 'print(∞ :: OMEGA)', baseOutput: 340, execTime: 1.3, desc: 'Transcendent recursive output.', special: 'Multiplies output by +15% per total snippet level in your active program.' },

  // LOOP
  { id: 'loop_2', family: 'LOOP', rarity: 'Common', name: 'Dual Loop', code: 'loop(x2)', repeat: 2, bonusMult: 1.0, execTime: 0.35, desc: 'Repeats an attached operation 2 times.', special: 'Adds +0.35s cycle overhead.' },
  { id: 'loop_3', family: 'LOOP', rarity: 'Uncommon', name: 'Triple Loop', code: 'loop(x3)', repeat: 3, bonusMult: 1.05, execTime: 0.55, desc: 'Repeats an attached operation 3 times.', special: '+5% iteration efficiency (+0.55s overhead).' },
  { id: 'loop_5', family: 'LOOP', rarity: 'Rare', name: 'Batch Loop', code: 'for(i<5)', repeat: 5, bonusMult: 1.15, execTime: 0.85, desc: 'Repeats an attached operation 5 times.', special: '+15% iteration bonus (+0.85s overhead).' },
  { id: 'loop_10', family: 'LOOP', rarity: 'Epic', name: 'Unrolled Loop', code: 'unroll(x10)', repeat: 10, bonusMult: 1.30, execTime: 1.35, desc: 'Repeats an attached operation 10 times.', special: '+30% iteration bonus (+1.35s overhead).' },
  { id: 'loop_25', family: 'LOOP', rarity: 'Legendary', name: 'Parallel Kernel Loop', code: 'parallel_for(x25)', repeat: 25, bonusMult: 1.55, execTime: 2.1, desc: 'Massive 25x vectorized execution loop.', special: '+55% iteration bonus (+2.1s overhead).' },
  { id: 'loop_64', family: 'LOOP', rarity: 'Mythic', name: 'Hyper-Thread Loop', code: 'hyperLoop(x64)', repeat: 64, bonusMult: 2.0, execTime: 3.2, desc: '64-core simultaneous iteration engine.', special: '2.0x iteration bonus (+3.2s overhead).' },

  // CONDITION
  { id: 'cond_5th', family: 'CONDITION', rarity: 'Common', name: 'Modulo Pulse', code: 'if (cycle % 5 == 0)', condType: 'MOD5', mult: 3.0, execTime: 0.15, desc: 'Triggers on every 5th execution cycle.', special: 'Grants 3.0x output to attached snippet when triggered.' },
  { id: 'cond_fam3', family: 'CONDITION', rarity: 'Uncommon', name: 'Synergy Gate', code: 'if (families >= 3)', condType: 'FAM3', mult: 1.75, execTime: 0.15, desc: 'Active whenever 3+ families are in your program.', special: 'Continuous 1.75x multiplier on attached operation.' },
  { id: 'cond_var2', family: 'CONDITION', rarity: 'Rare', name: 'Threshold Check', code: 'if (var >= 2.0)', condType: 'VAR2', mult: 2.35, execTime: 0.2, desc: 'Triggers when any Data Bus Variable is >= 2.0.', special: 'Grants 2.35x multiplier on attached operation.' },
  { id: 'cond_arr', family: 'CONDITION', rarity: 'Epic', name: 'Collection Ready', code: 'if (hasArray())', condType: 'HAS_ARRAY', mult: 2.9, execTime: 0.2, desc: 'Triggers whenever an Array is slotted on Data Bus.', special: 'Continuous 2.9x multiplier on attached operation.' },
  { id: 'cond_prime', family: 'CONDITION', rarity: 'Legendary', name: 'Prime Harmonic', code: 'if (isPrime(cycle))', condType: 'PRIME', mult: 4.8, execTime: 0.25, desc: 'Triggers on prime-numbered cycles (2, 3, 5, 7...).', special: 'Grants massive 4.8x output on prime cycles.' },

  // FUNCTION
  { id: 'func_main', family: 'FUNCTION', rarity: 'Common', name: 'Main Routine', code: 'fn main() [2 Slots]', slots: 2, mult: 1.25, speedMult: 0.90, execTime: 0.25, desc: 'Groups 2 snippets into a reusable block.', special: '+25% output to contained snippets & 10% faster execution.' },
  { id: 'func_opt', family: 'FUNCTION', rarity: 'Uncommon', name: 'Optimizer Block', code: 'fn optimize() [3 Slots]', slots: 3, mult: 1.45, speedMult: 0.85, execTime: 0.3, desc: 'Groups 3 snippets with streamlined overhead.', special: '+45% contained output & 15% faster execution.' },
  { id: 'func_async', family: 'FUNCTION', rarity: 'Rare', name: 'Async Pipeline', code: 'async fn pipe() [3 Slots]', slots: 3, mult: 1.75, speedMult: 0.82, execTime: 0.35, desc: 'Non-blocking 3-slot subroutine.', special: '+75% output +15% per unique family inside the function.' },
  { id: 'func_kernel', family: 'FUNCTION', rarity: 'Epic', name: 'Kernel Module', code: 'mod kernel() [4 Slots]', slots: 4, mult: 2.2, speedMult: 0.78, execTime: 0.4, desc: '4-slot high-priority system module.', special: '2.2x contained output & 22% faster execution.' },
  { id: 'func_overdrive', family: 'FUNCTION', rarity: 'Legendary', name: 'Core Overdrive', code: '__overdrive() [5 Slots]', slots: 5, mult: 3.0, speedMult: 0.72, execTime: 0.5, desc: '5-slot flagship architectural block.', special: '3.0x contained output +25% per unique family inside.' },

  // VARIABLE
  { id: 'var_mult', family: 'VARIABLE', rarity: 'Common', name: 'Static Multiplier', code: 'let mult = 1.6', varMode: 'STATIC', startVal: 1.6, step: 0, maxVal: 1.6, execTime: 0.1, desc: 'Constant register held in Data Bus.', special: 'Multiplies all Print outputs by 1.6x.' },
  { id: 'var_acc', family: 'VARIABLE', rarity: 'Uncommon', name: 'Cycle Accumulator', code: 'let acc += 0.06', varMode: 'GROW', startVal: 1.0, step: 0.06, maxVal: 2.8, execTime: 0.1, desc: 'Increments every cycle up to 2.8x.', special: 'Grows +0.06x per execution up to 2.8x.' },
  { id: 'var_flux', family: 'VARIABLE', rarity: 'Rare', name: 'Flux Capacitor', code: 'let flux += 0.15', varMode: 'GROW', startVal: 1.2, step: 0.15, maxVal: 4.5, execTime: 0.12, desc: 'Rapidly charging multiplier register.', special: 'Grows +0.15x per cycle up to 4.5x; grants +15% speed at max.' },
  { id: 'var_expo', family: 'VARIABLE', rarity: 'Epic', name: 'Recursive Scalar', code: 'let idx *= 1.05', varMode: 'COMPOUND', startVal: 1.2, step: 1.05, maxVal: 7.5, execTime: 0.15, desc: 'Compounds +5% each cycle up to 7.5x.', special: 'Compounds multiplicatively every cycle up to 7.5x.' },
  { id: 'var_omega', family: 'VARIABLE', rarity: 'Legendary', name: 'Omega Constant', code: 'const OMEGA = 12.0', varMode: 'STATIC', startVal: 12.0, step: 0, maxVal: 12.0, execTime: 0.15, desc: 'Immutable high-energy constant.', special: '12.0x Print multiplier & +25% Condition power.' },

  // ARRAY
  { id: 'arr_msg', family: 'ARRAY', rarity: 'Common', name: 'Greeting Array', code: '["Hello","World","!"]', elements: 3, printBonus: 1.45, loopBonus: 1.25, execTime: 0.15, desc: '3-element string vector.', special: '+45% Print output; boosts active Loops by +25%.' },
  { id: 'arr_primes', family: 'ARRAY', rarity: 'Uncommon', name: 'Prime Vector', code: '[2, 3, 5, 7, 11]', elements: 5, printBonus: 1.85, loopBonus: 1.4, execTime: 0.18, desc: '5-element prime number table.', special: '+85% Print output; boosts active Loops by +40%.' },
  { id: 'arr_matrix', family: 'ARRAY', rarity: 'Rare', name: 'Transform Matrix', code: 'Matrix<4x4>', elements: 16, printBonus: 2.5, loopBonus: 1.65, execTime: 0.22, desc: '16-cell transformation grid.', special: '2.5x Print output & 1.65x Loop power.' },
  { id: 'arr_tensor', family: 'ARRAY', rarity: 'Epic', name: 'Neural Tensor', code: 'Tensor[64]', elements: 64, printBonus: 3.8, loopBonus: 2.1, execTime: 0.25, desc: '64-node high-density tensor.', special: '3.8x Print output & raises Variable max caps by +30%.' },
  { id: 'arr_akashic', family: 'ARRAY', rarity: 'Mythic', name: 'Akashic Chronicle', code: 'HyperArray[∞]', elements: 256, printBonus: 6.5, loopBonus: 3.0, execTime: 0.3, desc: 'Infinite-dimensional data manifold.', special: '6.5x Print output, 3.0x Loop power, +15% cycle speed.' }
];

const SNIPPET_MAP = Object.fromEntries(SNIPPET_CATALOG.map(s => [s.id, s]));

/* Standard Code Upgrades */
const UPGRADES = [
  // PROCESSOR
  { id: 'proc_clock', cat: 'PROCESSOR', name: 'Overclock CPU', max: 25, baseCost: 15, costMult: 1.55, desc: 'Reduces program execution time by 6% per level.' },
  { id: 'proc_slots', cat: 'PROCESSOR', name: 'Expand Pipeline Bus', max: 5, baseCost: 120, costMult: 4.5, desc: 'Adds +1 Main Program Slot in Program Builder.' },
  { id: 'proc_efficiency', cat: 'PROCESSOR', name: 'Zero-Latency Cache', max: 15, baseCost: 300, costMult: 2.1, desc: 'Reduces Loop & Function processing overhead by 8% per level.' },

  // DISCOVERY
  { id: 'disc_freq', cat: 'DISCOVERY', name: 'Packet Sniffer Boost', max: 20, baseCost: 20, costMult: 1.65, desc: 'Incoming Code arrives 8% faster per level.' },
  { id: 'disc_queue', cat: 'DISCOVERY', name: 'Incoming Buffer Size', max: 8, baseCost: 45, costMult: 2.2, desc: 'Increases Incoming Code queue capacity by +1 slot.' },
  { id: 'disc_luck', cat: 'DISCOVERY', name: 'Heuristic Rarity Filter', max: 15, baseCost: 180, costMult: 2.3, desc: 'Improves Uncommon+ snippet drop chances and reduces Pity thresholds.' },

  // PRODUCTION
  { id: 'prod_global', cat: 'PRODUCTION', name: 'Compiler Optimization', max: 30, baseCost: 25, costMult: 1.6, desc: 'Multiplies all Program Code output by +20% per level.' },
  { id: 'prod_print', cat: 'PRODUCTION', name: 'Stdout Amplifier', max: 20, baseCost: 80, costMult: 1.85, desc: 'Increases base output of all Print snippets by +25% per level.' },
  { id: 'prod_binary', cat: 'PRODUCTION', name: 'Bitwise Decoder', max: 15, baseCost: 35, costMult: 1.75, desc: 'Increases Code gained from decoding Binary snippets by +40% per level.' },
  { id: 'prod_synergy', cat: 'PRODUCTION', name: 'Cross-Family Linker', max: 12, baseCost: 1500, costMult: 2.6, desc: 'Grants +12% output per unique snippet family active in your program.' },

  // AUTOMATION
  { id: 'auto_binary', cat: 'AUTOMATION', name: 'Auto-Decode Daemon', max: 1, baseCost: 150, costMult: 1, desc: 'Automatically decodes Binary snippets in Storage every second.' },
  { id: 'auto_collect', cat: 'AUTOMATION', name: 'Auto-Ingest Daemon', max: 1, baseCost: 600, costMult: 1, desc: 'Automatically downloads Incoming Code into Storage when queue fills.' },
  { id: 'auto_salvage', cat: 'AUTOMATION', name: 'Auto-Salvage Surplus', max: 1, baseCost: 5000, costMult: 1, desc: 'Automatically salvages Common drops when Incoming Queue is full.' }
];

/* Prestige Core Shard Upgrades */
const PRESTIGE_UPGRADES = [
  { id: 'p_output', name: 'Quantum Core Multiplier', max: 25, baseCost: 1, costMult: 1.8, desc: '+50% global Code production per level (multiplicative).' },
  { id: 'p_luck', name: 'Deep Packet Intuition', max: 10, baseCost: 2, costMult: 2.2, desc: '+15% Rare/Epic/Legendary/Mythic drop weight per level.' },
  { id: 'p_speed', name: 'Hyper-Clocked Kernel', max: 10, baseCost: 2, costMult: 2.1, desc: '+12% faster program execution & discovery speed per level.' },
  { id: 'p_starter', name: 'Warm Boot Protocol', max: 5, baseCost: 3, costMult: 2.5, desc: 'Start every Recompile with 500x Code and Loop/Condition unlocked.' },
  { id: 'p_offline', name: 'Cryo-Stasis Generator', max: 6, baseCost: 2, costMult: 2.0, desc: '+5% offline production efficiency per level (up to 100%).' }
];

/* Achievements */
const ACHIEVEMENTS = [
  { id: 'ach_first_exec', name: 'First Execution', desc: 'Run your first automated program cycle.', rewardText: '+10% Global Output', check: s => s.stats.totalExecutions >= 1 },
  { id: 'ach_100_code', name: 'Hello World!', desc: 'Generate 100 Lifetime Output.', rewardText: '+15% Print Output', check: s => s.lifetimeOutput >= 100 },
  { id: 'ach_collector_10', name: 'Code Scavenger', desc: 'Discover 10 unique snippets.', rewardText: '+10% Discovery Speed', check: s => Object.keys(s.discovered).length >= 10 },
  { id: 'ach_collector_22', name: 'Snippet Archivist', desc: 'Discover 22 unique snippets.', rewardText: '+15% Rarity Luck', check: s => Object.keys(s.discovered).length >= 22 },
  { id: 'ach_unlock_loop', name: 'Iterative Thinker', desc: 'Unlock the Loop family.', rewardText: '+10% Loop Efficiency', check: s => s.unlockedFamilies.includes('LOOP') },
  { id: 'ach_unlock_func', name: 'Modular Architect', desc: 'Unlock the Function family.', rewardText: '+15% Function Output', check: s => s.unlockedFamilies.includes('FUNCTION') },
  { id: 'ach_cps_1k', name: 'Kilobyte Stream', desc: 'Reach 1,000 Output per second.', rewardText: '+20% Global Output', check: s => s.stats.bestCps >= 1000 },
  { id: 'ach_rare_find', name: 'Rare Syntax', desc: 'Discover a Rare or higher snippet.', rewardText: '+10% Rarity Luck', check: s => s.stats.rarePlusFound >= 1 },
  { id: 'ach_legendary', name: 'Mythos in the Machine', desc: 'Discover a Legendary or Mythic snippet.', rewardText: '+25% Global Output', check: s => s.stats.legendaryPlusFound >= 1 },
  { id: 'ach_upgrade_snip', name: 'Code Refactoring', desc: 'Upgrade any snippet to Level 2 or higher.', rewardText: '+15% Snippet Level Power', check: s => Object.values(s.storage).some(item => item.level >= 2) },
  { id: 'ach_overload', name: 'System Overload', desc: 'Reach 1,000,000 Lifetime Output.', rewardText: '+30% Global Output', check: s => s.lifetimeOutput >= 1e6 },
  { id: 'ach_recompile', name: 'Kernel Recompiled', desc: 'Perform your first Recompile prestige.', rewardText: '+25% Core Shard Gain', check: s => s.stats.recompiles >= 1 }
];

/* ============================================================================
   2. GAME STATE & INITIALIZATION
   ============================================================================ */
function createDefaultState() {
  return {
    version: SAVE_VERSION,
    code: 10,
    lifetimeOutput: 0,
    coreShards: 0,
    unlockedFamilies: ['BINARY', 'PRINT'],
    incoming: [
      { uid: 'init_bin_1', snippetId: 'bin_1', isNew: true }
    ],
    storage: {
      'bin_0': { snippetId: 'bin_0', count: 1, level: 1, fav: false },
      'print_hw': { snippetId: 'print_hw', count: 1, level: 1, fav: true }
    },
    discovered: {
      'bin_0': true,
      'bin_1': true,
      'print_hw': true
    },
    program: {
      running: false,
      slots: [
        // Each slot: null OR { snippetId, children: [] }
        null, null, null
      ],
      dataBus: [
        // Up to 3 VARIABLE or ARRAY snippetIds
        null, null, null
      ],
      execProgress: 0,
      cycleCount: 0,
      varRuntime: {} // slotIdx -> current numeric value
    },
    upgrades: {},
    prestigeUpgrades: {},
    achievements: [],
    pity: {
      sinceRare: 0,
      sinceEpic: 0
    },
    buffs: {
      speedUntil: 0,
      outputUntil: 0,
      permBinaryMult: 1
    },
    timers: {
      scanElapsed: 0,
      manualScanCd: 0,
      autoTickAcc: 0
    },
    tutorial: {
      step: 0,
      completed: false
    },
    stats: {
      totalExecutions: 0,
      bestCps: 0,
      rarePlusFound: 0,
      legendaryPlusFound: 0,
      recompiles: 0,
      lastSavedAt: Date.now()
    }
  };
}

let state = createDefaultState();
let currentView = 'incoming';
let upgradeTab = 'PROCESSOR';
let storageFilter = { search: '', family: 'ALL', rarity: 'ALL', sort: 'RARITY' };
let terminalLogs = [];
let termAutoScroll = true;
let termPaused = false;
let draggedData = null; // { source: 'palette'|'slot', snippetId, fromSlotIdx }

/* ============================================================================
   3. FORMATTING & MATH UTILITIES
   ============================================================================ */
const SUFFIXES = ['', 'K', 'M', 'B', 'T', 'Qa', 'Qi', 'Sx', 'Sp', 'Oc', 'No', 'Dc'];

function fmt(num) {
  if (!isFinite(num) || isNaN(num)) return '0';
  if (num < 0) return '-' + fmt(-num);
  if (num < 1000) {
    return num % 1 === 0 ? num.toString() : num.toFixed(num < 10 ? 2 : 1);
  }
  const tier = Math.floor(Math.log10(num) / 3);
  if (tier < SUFFIXES.length) {
    const scaled = num / Math.pow(1000, tier);
    return scaled.toFixed(scaled < 10 ? 2 : scaled < 100 ? 1 : 0) + SUFFIXES[tier];
  }
  return num.toExponential(2).replace('+', '');
}

function escapeHtml(str) {
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2, r = Math.sqrt(n); i <= r; i++) {
    if (n % i === 0) return false;
  }
  return true;
}

function getUpgLevel(id) {
  return state.upgrades[id] || 0;
}

function getPrestigeLevel(id) {
  return state.prestigeUpgrades[id] || 0;
}

function hasAchievement(id) {
  return state.achievements.includes(id);
}

function getUpgradeCost(upg) {
  const lvl = getUpgLevel(upg.id);
  return Math.floor(upg.baseCost * Math.pow(upg.costMult, lvl));
}

function getPrestigeCost(upg) {
  const lvl = getPrestigeLevel(upg.id);
  return Math.floor(upg.baseCost * Math.pow(upg.costMult, lvl));
}

function getMaxMainSlots() {
  return CONFIG.baseMainSlots + getUpgLevel('proc_slots');
}

function getMaxQueueSize() {
  return CONFIG.baseQueueSize + getUpgLevel('disc_queue');
}

function getScanInterval() {
  const discMult = Math.pow(0.92, getUpgLevel('disc_freq'));
  const pSpeed = 1 + 0.12 * getPrestigeLevel('p_speed');
  const achBonus = hasAchievement('ach_collector_10') ? 1.10 : 1.0;
  return Math.max(0.7, (CONFIG.baseScanIntervalSec * discMult) / (pSpeed * achBonus));
}

function getSnippetLevelMult(snippetId) {
  const entry = state.storage[snippetId];
  const lvl = entry ? entry.level : 1;
  const achBonus = hasAchievement('ach_upgrade_snip') ? 1.15 : 1.0;
  return 1 + (lvl - 1) * 0.45 * achBonus;
}

function getDuplicateUpgradeReq(snippetId) {
  const entry = state.storage[snippetId];
  const lvl = entry ? entry.level : 1;
  const rarIdx = RARITY_ORDER.indexOf(SNIPPET_MAP[snippetId].rarity);
  return {
    copies: CONFIG.duplicateUpgradeBaseCopies + Math.floor((lvl - 1) * 1.5),
    code: Math.floor(CONFIG.duplicateUpgradeBaseCode * Math.pow(2.1, lvl - 1) * (1 + rarIdx * 0.6))
  };
}

function getEquippedCount(snippetId) {
  let count = 0;
  for (const slot of state.program.slots) {
    if (!slot) continue;
    if (slot.snippetId === snippetId) count++;
    if (slot.children) {
      for (const cid of slot.children) {
        if (cid === snippetId) count++;
      }
    }
  }
  for (const busId of state.program.dataBus) {
    if (busId === snippetId) count++;
  }
  return count;
}

function getAvailableCopies(snippetId) {
  const owned = state.storage[snippetId] ? state.storage[snippetId].count : 0;
  return Math.max(0, owned - getEquippedCount(snippetId));
}

/* ============================================================================
   4. DETERMINISTIC PROGRAM ANALYZER & EXECUTION ENGINE
   ============================================================================ */
function analyzeProgram(simulateCycleNum = null) {
  const cycleNum = simulateCycleNum !== null ? simulateCycleNum : (state.program.cycleCount + 1);
  const slots = state.program.slots;
  const dataBus = state.program.dataBus;

  let activeSnippetIds = [];
  let activeFamilies = new Set();
  let uniquePrints = new Set();
  let totalLevels = 0;
  let hasActiveLoop = false;
  let hasActiveArray = false;
  let activeFunctionCount = 0;
  let errors = [];

  // Inspect Data Bus
  let varMultiplier = 1.0;
  let arrayPrintMult = 1.0;
  let arrayLoopMult = 1.0;
  let arraySpeedMult = 1.0;
  let varCapBoost = 1.0;
  let maxActiveVar = 0;
  let dataBusOverhead = 0;

  dataBus.forEach((id) => {
    if (!id) return;
    const snip = SNIPPET_MAP[id];
    if (!snip) return;
    activeSnippetIds.push(id);
    activeFamilies.add(snip.family);
    totalLevels += (state.storage[id]?.level || 1);
    dataBusOverhead += snip.execTime || 0;
    if (snip.family === 'ARRAY') {
      hasActiveArray = true;
      if (snip.id === 'arr_tensor') varCapBoost *= 1.3;
    }
  });

  dataBus.forEach((id, idx) => {
    if (!id) return;
    const snip = SNIPPET_MAP[id];
    const lvlMult = getSnippetLevelMult(id);
    if (snip.family === 'VARIABLE') {
      let cur = state.program.varRuntime[idx];
      if (cur === undefined) cur = snip.startVal;
      const effectiveMax = snip.maxVal * varCapBoost;
      cur = Math.min(cur, effectiveMax);
      maxActiveVar = Math.max(maxActiveVar, cur);
      const scaledVar = 1 + (cur - 1) * (1 + (lvlMult - 1) * 0.5);
      varMultiplier *= scaledVar;
      if (snip.id === 'var_flux' && cur >= effectiveMax - 0.01) {
        arraySpeedMult *= 0.85;
      }
    } else if (snip.family === 'ARRAY') {
      const pBonus = 1 + (snip.printBonus - 1) * lvlMult;
      const lBonus = 1 + (snip.loopBonus - 1) * lvlMult;
      arrayPrintMult *= pBonus;
      arrayLoopMult *= lBonus;
      if (snip.id === 'arr_akashic') arraySpeedMult *= 0.85;
    }
  });

  // Inspect Main Slots
  slots.forEach((slot, sIdx) => {
    if (!slot) return;
    const snip = SNIPPET_MAP[slot.snippetId];
    if (!snip) return;
    activeSnippetIds.push(snip.id);
    activeFamilies.add(snip.family);
    totalLevels += (state.storage[snip.id]?.level || 1);

    if (snip.family === 'PRINT') uniquePrints.add(snip.id);
    if (snip.family === 'LOOP') {
      hasActiveLoop = true;
      if (!slot.children || slot.children.length === 0) {
        errors.push(`Slot #${sIdx + 1} (${snip.name}): Loop requires a target snippet inside.`);
      }
    }
    if (snip.family === 'CONDITION') {
      if (!slot.children || slot.children.length === 0) {
        errors.push(`Slot #${sIdx + 1} (${snip.name}): Condition requires an attached operation.`);
      }
    }
    if (snip.family === 'FUNCTION') {
      activeFunctionCount++;
      if (!slot.children || slot.children.length === 0) {
        errors.push(`Slot #${sIdx + 1} (${snip.name}): Function body is empty.`);
      }
    }

    if (slot.children) {
      slot.children.forEach(cid => {
        const cSnip = SNIPPET_MAP[cid];
        if (!cSnip) return;
        activeSnippetIds.push(cid);
        activeFamilies.add(cSnip.family);
        totalLevels += (state.storage[cid]?.level || 1);
        if (cSnip.family === 'PRINT') uniquePrints.add(cid);
        if (cSnip.family === 'LOOP') hasActiveLoop = true;
      });
    }
  });

  if (activeSnippetIds.length === 0) {
    errors.push('Program Pipeline is empty. Equip at least one Print snippet.');
  }

  // Global Multipliers
  const now = Date.now();
  const upgGlobal = Math.pow(1.20, getUpgLevel('prod_global'));
  const upgPrint = Math.pow(1.25, getUpgLevel('prod_print'));
  const upgSynergy = 1 + (getUpgLevel('prod_synergy') * 0.12 * activeFamilies.size);
  const prestigeMult = Math.pow(1.50, getPrestigeLevel('p_output'));
  const buffOutput = now < state.buffs.outputUntil ? 1.30 : 1.0;

  let achGlobal = 1.0;
  if (hasAchievement('ach_first_exec')) achGlobal *= 1.10;
  if (hasAchievement('ach_cps_1k')) achGlobal *= 1.20;
  if (hasAchievement('ach_legendary')) achGlobal *= 1.25;
  if (hasAchievement('ach_overload')) achGlobal *= 1.30;

  const achPrint = hasAchievement('ach_100_code') ? 1.15 : 1.0;
  const achLoop = hasAchievement('ach_unlock_loop') ? 1.10 : 1.0;
  const achFunc = hasAchievement('ach_unlock_func') ? 1.15 : 1.0;

  // Evaluate Print output helper
  function evalPrint(pSnip, slotIndex, extraMult = 1.0) {
    const lvlMult = getSnippetLevelMult(pSnip.id);
    let out = pSnip.baseOutput * lvlMult * upgPrint * achPrint;

    // Snippet-specific passive bonuses
    if (pSnip.id === 'print_hw' && slotIndex === 0) out *= 1.20;
    if (pSnip.id === 'print_code') out *= (1 + 0.12 * uniquePrints.size);
    if (pSnip.id === 'print_online' && activeFamilies.size >= 2) out *= 1.30;
    if (pSnip.id === 'print_trace' && cycleNum % 4 === 0) out *= 2.50;
    if (pSnip.id === 'print_stream') {
      const busCount = dataBus.filter(Boolean).length;
      out *= (1 + 0.25 * busCount);
    }
    if (pSnip.id === 'print_root') {
      out *= 1.60 * (1 + 0.15 * activeFunctionCount);
    }
    if (pSnip.id === 'print_omega') {
      out *= (1 + 0.15 * totalLevels);
    }

    // Apply Data Bus Variables & Arrays
    out *= varMultiplier * arrayPrintMult;
    return out * extraMult;
  }

  // Evaluate Condition helper
  function evalCondition(cSnip) {
    const lvlMult = getSnippetLevelMult(cSnip.id);
    const omegaBoost = dataBus.includes('var_omega') ? 1.25 : 1.0;
    const activeMult = (1 + (cSnip.mult - 1) * lvlMult) * omegaBoost;
    let triggered = false;

    if (cSnip.condType === 'MOD5') triggered = (cycleNum % 5 === 0);
    else if (cSnip.condType === 'FAM3') triggered = (activeFamilies.size >= 3);
    else if (cSnip.condType === 'VAR2') triggered = (maxActiveVar >= 2.0);
    else if (cSnip.condType === 'HAS_ARRAY') triggered = hasActiveArray;
    else if (cSnip.condType === 'PRIME') triggered = isPrime(cycleNum);

    return { triggered, mult: triggered ? activeMult : 1.0 };
  }

  // Simulate Execution of Pipeline
  const overheadReduction = Math.pow(0.92, getUpgLevel('proc_efficiency'));
  const clockReduction = Math.pow(0.94, getUpgLevel('proc_clock'));
  const pSpeedMult = 1 + 0.12 * getPrestigeLevel('p_speed');
  const buffSpeed = now < state.buffs.speedUntil ? 1.15 : 1.0;

  let cycleOutput = 0;
  let rawTime = dataBusOverhead * overheadReduction;
  let traceEvents = [];

  slots.forEach((slot, sIdx) => {
    if (!slot) return;
    const snip = SNIPPET_MAP[slot.snippetId];
    if (!snip) return;

    if (snip.family === 'PRINT') {
      const val = evalPrint(snip, sIdx);
      cycleOutput += val;
      rawTime += snip.execTime;
      traceEvents.push({ type: 'PRINT', text: `${snip.code} -> +${fmt(val)} raw` });
    }
    else if (snip.family === 'LOOP') {
      const childId = slot.children?.[0];
      rawTime += snip.execTime * overheadReduction;
      if (childId) {
        const cSnip = SNIPPET_MAP[childId];
        const loopLvl = getSnippetLevelMult(snip.id);
        const reps = snip.repeat;
        const loopEff = snip.bonusMult * (1 + (loopLvl - 1) * 0.35) * arrayLoopMult * achLoop;

        if (cSnip.family === 'PRINT') {
          const single = evalPrint(cSnip, sIdx, loopEff);
          const total = single * reps;
          cycleOutput += total;
          rawTime += cSnip.execTime * (1 + (reps - 1) * 0.22);
          traceEvents.push({ type: 'LOOP', text: `${snip.code} repeated ${cSnip.name} x${reps} -> +${fmt(total)} raw` });
        } else if (cSnip.family === 'FUNCTION') {
          const fRes = evalFunctionBlock(cSnip, [], sIdx, loopEff * reps);
          cycleOutput += fRes.out;
          rawTime += fRes.time * (1 + (reps - 1) * 0.25);
          traceEvents.push({ type: 'LOOP', text: `${snip.code} called ${cSnip.name} x${reps} -> +${fmt(fRes.out)} raw` });
        }
      }
    }
    else if (snip.family === 'FUNCTION') {
      const fRes = evalFunctionBlock(snip, slot.children || [], sIdx, 1.0);
      cycleOutput += fRes.out;
      rawTime += fRes.time;
      traceEvents.push({ type: 'FUNC', text: `${snip.name} executed (${(slot.children || []).length} ops) -> +${fmt(fRes.out)} raw` });
    }
    else if (snip.family === 'CONDITION') {
      const cEval = evalCondition(snip);
      rawTime += snip.execTime * overheadReduction;
      const childId = slot.children?.[0];
      if (childId) {
        const cSnip = SNIPPET_MAP[childId];
        if (cSnip.family === 'PRINT') {
          const val = evalPrint(cSnip, sIdx, cEval.mult);
          cycleOutput += val;
          rawTime += cSnip.execTime;
          traceEvents.push({
            type: 'COND',
            text: `${snip.code} [${cEval.triggered ? 'TRUE ' + fmt(cEval.mult) + 'x' : 'FALSE'}] -> +${fmt(val)} raw`
          });
        } else if (cSnip.family === 'LOOP') {
          // Condition wrapping a Loop with a default boost
          const loopLvl = getSnippetLevelMult(cSnip.id);
          const total = 4 * cSnip.repeat * loopLvl * cEval.mult;
          cycleOutput += total;
          rawTime += cSnip.execTime * overheadReduction;
          traceEvents.push({
            type: 'COND',
            text: `${snip.code} [${cEval.triggered ? 'TRUE' : 'FALSE'}] -> Loop pulse +${fmt(total)} raw`
          });
        }
      }
    }
  });

  function evalFunctionBlock(fSnip, childIds, slotIndex, extraMult) {
    const fLvl = getSnippetLevelMult(fSnip.id);
    const fFamSet = new Set(childIds.map(id => SNIPPET_MAP[id]?.family).filter(Boolean));
    let fMult = (1 + (fSnip.mult - 1) * fLvl) * achFunc * extraMult;
    if (fSnip.id === 'func_async') fMult *= (1 + 0.15 * fFamSet.size);
    if (fSnip.id === 'func_overdrive') fMult *= (1 + 0.25 * fFamSet.size);

    let fOut = 0;
    let fTime = fSnip.execTime * overheadReduction;
    childIds.forEach(cid => {
      const sub = SNIPPET_MAP[cid];
      if (!sub) return;
      if (sub.family === 'PRINT') {
        fOut += evalPrint(sub, slotIndex, fMult);
        fTime += sub.execTime * fSnip.speedMult;
      } else if (sub.family === 'LOOP') {
        fOut += 5 * sub.repeat * getSnippetLevelMult(sub.id) * fMult;
        fTime += sub.execTime * fSnip.speedMult;
      }
    });
    return { out: fOut, time: fTime };
  }

  const totalGlobalMult = upgGlobal * upgSynergy * prestigeMult * buffOutput * achGlobal;
  const finalOutput = cycleOutput * totalGlobalMult;
  const cycleTime = Math.max(0.2, (rawTime * clockReduction * arraySpeedMult) / (pSpeedMult * buffSpeed));
  const cps = errors.length === 0 ? (finalOutput / cycleTime) : 0;

  return {
    valid: errors.length === 0 && finalOutput > 0,
    errors,
    cycleOutput: finalOutput,
    cycleTime,
    cps,
    totalGlobalMult,
    varMultiplier,
    arrayPrintMult,
    activeFamilies: Array.from(activeFamilies),
    traceEvents
  };
}

/* ============================================================================
   5. DISCOVERY & DUAL-RARITY DROP ENGINE
   ============================================================================ */
function rollWeighted(items) {
  const total = items.reduce((acc, it) => acc + it.weight, 0);
  let r = Math.random() * total;
  for (const it of items) {
    if (r < it.weight) return it;
    r -= it.weight;
  }
  return items[items.length - 1];
}

function generateSnippetDrop() {
  // 1. Roll Family from unlocked families only
  const unlockedPool = state.unlockedFamilies.map(fid => FAMILIES[fid]);
  const chosenFamily = rollWeighted(unlockedPool);

  // 2. Roll Snippet Rarity with luck & pity system
  const luckLvl = getUpgLevel('disc_luck');
  const pLuckLvl = getPrestigeLevel('p_luck');
  const achLuck = (hasAchievement('ach_collector_22') ? 1.15 : 1.0) * (hasAchievement('ach_rare_find') ? 1.10 : 1.0);
  const luckMult = (1 + luckLvl * 0.14) * (1 + pLuckLvl * 0.15) * achLuck;

  const rarePity = Math.max(4, CONFIG.pityRareThreshold - Math.floor(luckLvl / 3));
  const epicPity = Math.max(10, CONFIG.pityEpicThreshold - Math.floor(luckLvl / 2));

  let minRarityIndex = 0;
  if (state.pity.sinceEpic >= epicPity) minRarityIndex = 3; // Guaranteed Epic+
  else if (state.pity.sinceRare >= rarePity) minRarityIndex = 2; // Guaranteed Rare+

  const familySnippets = SNIPPET_CATALOG.filter(s => s.family === chosenFamily.id);
  const availableRarities = [...new Set(familySnippets.map(s => s.rarity))];

  let weightedRarities = availableRarities.map(rName => {
    const rIdx = RARITY_ORDER.indexOf(rName);
    let w = RARITIES[rName].weight;
    if (rIdx >= 1) w *= luckMult;
    if (rIdx < minRarityIndex) w = 0;
    return { rName, rIdx, weight: w };
  });

  // Fallback if chosen family doesn't have Epic+ when epicPity triggers
  if (weightedRarities.every(x => x.weight === 0)) {
    const maxIdx = Math.max(...weightedRarities.map(x => x.rIdx));
    weightedRarities.forEach(x => { if (x.rIdx === maxIdx) x.weight = 1; });
  }

  const chosenRar = rollWeighted(weightedRarities);

  // Update pity counters
  if (chosenRar.rIdx >= 2) state.pity.sinceRare = 0;
  else state.pity.sinceRare++;

  if (chosenRar.rIdx >= 3) state.pity.sinceEpic = 0;
  else state.pity.sinceEpic++;

  if (chosenRar.rIdx >= 2) state.stats.rarePlusFound++;
  if (chosenRar.rIdx >= 4) state.stats.legendaryPlusFound++;

  // 3. Pick concrete snippet matching family & rarity
  const candidates = familySnippets.filter(s => s.rarity === chosenRar.rName);
  const snippet = candidates[Math.floor(Math.random() * candidates.length)];

  return {
    uid: 'drop_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
    snippetId: snippet.id,
    isNew: true
  };
}

function enqueueIncomingDrop(drop) {
  const maxQ = getMaxQueueSize();
  if (state.incoming.length >= maxQ) {
    // Check Auto-Ingest or Auto-Salvage
    if (getUpgLevel('auto_collect') > 0) {
      collectIncomingItem(state.incoming[0].uid, true);
    } else if (getUpgLevel('auto_salvage') > 0) {
      const commonIdx = state.incoming.findIndex(d => SNIPPET_MAP[d.snippetId].rarity === 'Common');
      if (commonIdx !== -1) {
        salvageIncomingItem(state.incoming[commonIdx].uid, true);
      } else {
        return false;
      }
    } else {
      return false;
    }
  }

  state.incoming.push(drop);
  const snip = SNIPPET_MAP[drop.snippetId];
  if (RARITY_ORDER.indexOf(snip.rarity) >= 2) {
    logTerminal('DROP', `[${snip.rarity.toUpperCase()}] Discovered ${snip.name} (${snip.code})!`);
  }
  return true;
}

/* ============================================================================
   6. PLAYER ACTIONS (COLLECT, DECODE, BUILD, UPGRADE, PRESTIGE)
   ============================================================================ */
function collectIncomingItem(uid, silent = false) {
  const idx = state.incoming.findIndex(d => d.uid === uid);
  if (idx === -1) return;
  const drop = state.incoming[idx];
  state.incoming.splice(idx, 1);

  const snip = SNIPPET_MAP[drop.snippetId];
  if (!state.storage[snip.id]) {
    state.storage[snip.id] = { snippetId: snip.id, count: 0, level: 1, fav: false };
  }
  state.storage[snip.id].count++;
  state.discovered[snip.id] = true;

  if (!silent) {
    logTerminal('SYSTEM', `Downloaded ${snip.name} [${snip.family} / ${snip.rarity}] to Storage.`);
    checkTutorialProgress();
    renderCurrentView();
  }
  updateTopAndSidebar();
}

function collectAllIncoming() {
  if (state.incoming.length === 0) return;
  const count = state.incoming.length;
  while (state.incoming.length > 0) {
    collectIncomingItem(state.incoming[0].uid, true);
  }
  logTerminal('SYSTEM', `Batch downloaded ${count} snippet(s) to Storage.`);
  checkTutorialProgress();
  renderCurrentView();
  updateTopAndSidebar();
}

function salvageIncomingItem(uid, silent = false) {
  const idx = state.incoming.findIndex(d => d.uid === uid);
  if (idx === -1) return;
  const drop = state.incoming[idx];
  state.incoming.splice(idx, 1);
  const snip = SNIPPET_MAP[drop.snippetId];
  const yieldCode = RARITIES[snip.rarity].salvage * (1 + getUpgLevel('prod_global') * 0.25);
  state.code += yieldCode;
  if (!silent) {
    logTerminal('SYSTEM', `Salvaged ${snip.name} -> +${fmt(yieldCode)} Code.`);
    renderCurrentView();
  }
  updateTopAndSidebar();
}

function manualScanIncoming() {
  if (state.timers.manualScanCd > 0) return;
  if (state.incoming.length >= getMaxQueueSize()) {
    logTerminal('WARN', 'Incoming Code queue is full. Download or salvage items first.');
    return;
  }
  state.timers.manualScanCd = CONFIG.manualScanCooldownSec;
  const drop = generateSnippetDrop();
  enqueueIncomingDrop(drop);
  checkTutorialProgress();
  renderCurrentView();
  updateTopAndSidebar();
}

function decodeBinarySnippet(snippetId, silent = false) {
  const entry = state.storage[snippetId];
  const snip = SNIPPET_MAP[snippetId];
  if (!entry || entry.count <= 0 || snip.family !== 'BINARY') return;

  entry.count--;
  if (entry.count === 0) delete state.storage[snippetId];

  const binMult = Math.pow(1.40, getUpgLevel('prod_binary')) * state.buffs.permBinaryMult;
  const gained = snip.decodeValue * binMult;
  state.code += gained;

  // Special Binary effects
  if (snip.id === 'bin_101') {
    state.buffs.speedUntil = Math.max(state.buffs.speedUntil, Date.now()) + 10000;
  } else if (snip.id === 'bin_10011') {
    state.buffs.outputUntil = Math.max(state.buffs.outputUntil, Date.now()) + 15000;
  } else if (snip.id === 'bin_qbit') {
    state.buffs.permBinaryMult += 0.02;
  }

  if (!silent) {
    logTerminal('OUTPUT', `Decoded Binary [${snip.code}] -> +${fmt(gained)} Code.`);
    checkTutorialProgress();
    renderCurrentView();
  }
  updateTopAndSidebar();
}

function decodeAllBinary() {
  let total = 0;
  for (const id of Object.keys(state.storage)) {
    const snip = SNIPPET_MAP[id];
    if (snip && snip.family === 'BINARY') {
      const cnt = state.storage[id].count;
      for (let i = 0; i < cnt; i++) {
        const binMult = Math.pow(1.40, getUpgLevel('prod_binary')) * state.buffs.permBinaryMult;
        total += snip.decodeValue * binMult;
        decodeBinarySnippet(id, true);
      }
    }
  }
  if (total > 0) {
    logTerminal('OUTPUT', `Batch decoded all Binary packets -> +${fmt(total)} Code.`);
    checkTutorialProgress();
    renderCurrentView();
    updateTopAndSidebar();
  }
}

function upgradeSnippet(snippetId) {
  const entry = state.storage[snippetId];
  if (!entry) return;
  const req = getDuplicateUpgradeReq(snippetId);
  const avail = getAvailableCopies(snippetId);
  if (avail < req.copies || state.code < req.code) return;

  state.code -= req.code;
  entry.count -= req.copies;
  entry.level++;

  const snip = SNIPPET_MAP[snippetId];
  logTerminal('SYSTEM', `Upgraded ${snip.name} to Level ${entry.level}!`);
  checkAchievements();
  renderCurrentView();
  updateTopAndSidebar();
}

function toggleFavorite(snippetId) {
  if (!state.storage[snippetId]) return;
  state.storage[snippetId].fav = !state.storage[snippetId].fav;
  renderCurrentView();
}

/* Program Builder Equip / Nest / Remove */
function equipToMainSlot(slotIdx, snippetId) {
  const snip = SNIPPET_MAP[snippetId];
  if (!snip || snip.family === 'BINARY') return;
  if (snip.family === 'VARIABLE' || snip.family === 'ARRAY') {
    // Route directly to first open Data Bus slot
    const openBus = state.program.dataBus.findIndex(x => x === null);
    if (openBus !== -1) {
      equipToDataBus(openBus, snippetId);
    } else {
      logTerminal('WARN', 'Data Bus is full (max 3 Variables/Arrays). Remove one first.');
    }
    return;
  }
  if (getAvailableCopies(snippetId) <= 0) {
    logTerminal('WARN', `No unequipped copies of ${snip.name} available.`);
    return;
  }
  state.program.slots[slotIdx] = { snippetId, children: [] };
  logTerminal('SYSTEM', `Equipped ${snip.name} into Main Slot #${slotIdx + 1}.`);
  checkTutorialProgress();
  renderCurrentView();
  updateTopAndSidebar();
}

function equipToFirstOpenSlot(snippetId) {
  const snip = SNIPPET_MAP[snippetId];
  if (!snip) return;
  if (snip.family === 'VARIABLE' || snip.family === 'ARRAY') {
    const openBus = state.program.dataBus.findIndex(x => x === null);
    if (openBus !== -1) equipToDataBus(openBus, snippetId);
    else logTerminal('WARN', 'Data Bus is full (3/3).');
    return;
  }
  const openSlot = state.program.slots.findIndex(s => s === null);
  if (openSlot !== -1) {
    equipToMainSlot(openSlot, snippetId);
  } else {
    logTerminal('WARN', 'All Main Program Slots are occupied.');
  }
}

function removeMainSlot(slotIdx) {
  state.program.slots[slotIdx] = null;
  renderCurrentView();
  updateTopAndSidebar();
}

function moveMainSlot(slotIdx, dir) {
  const target = slotIdx + dir;
  if (target < 0 || target >= state.program.slots.length) return;
  const temp = state.program.slots[slotIdx];
  state.program.slots[slotIdx] = state.program.slots[target];
  state.program.slots[target] = temp;
  renderCurrentView();
}

function equipToDataBus(busIdx, snippetId) {
  const snip = SNIPPET_MAP[snippetId];
  if (!snip || (snip.family !== 'VARIABLE' && snip.family !== 'ARRAY')) return;
  if (getAvailableCopies(snippetId) <= 0) return;
  state.program.dataBus[busIdx] = snippetId;
  if (snip.family === 'VARIABLE') {
    state.program.varRuntime[busIdx] = snip.startVal;
  }
  logTerminal('SYSTEM', `Mounted ${snip.name} on Data Bus #${busIdx + 1}.`);
  renderCurrentView();
  updateTopAndSidebar();
}

function removeDataBus(busIdx) {
  state.program.dataBus[busIdx] = null;
  delete state.program.varRuntime[busIdx];
  renderCurrentView();
  updateTopAndSidebar();
}

function nestSnippetInSlot(slotIdx, childSnippetId) {
  const slot = state.program.slots[slotIdx];
  if (!slot) return;
  const parentSnip = SNIPPET_MAP[slot.snippetId];
  const childSnip = SNIPPET_MAP[childSnippetId];
  if (!childSnip || getAvailableCopies(childSnippetId) <= 0) return;

  // Validate compatibility rules (prevent infinite loops or invalid types)
  if (parentSnip.family === 'LOOP') {
    if (childSnip.family !== 'PRINT' && childSnip.family !== 'FUNCTION') {
      logTerminal('ERROR', 'Loops can only wrap Print or Function snippets.');
      return;
    }
    slot.children = [childSnippetId];
  } else if (parentSnip.family === 'CONDITION') {
    if (childSnip.family !== 'PRINT' && childSnip.family !== 'LOOP') {
      logTerminal('ERROR', 'Conditions can only attach to Print or Loop snippets.');
      return;
    }
    slot.children = [childSnippetId];
  } else if (parentSnip.family === 'FUNCTION') {
    if (childSnip.family !== 'PRINT' && childSnip.family !== 'LOOP') {
      logTerminal('ERROR', 'Functions can contain Print or Loop snippets.');
      return;
    }
    if (slot.children.length >= parentSnip.slots) {
      logTerminal('WARN', `${parentSnip.name} reached max capacity (${parentSnip.slots} slots).`);
      return;
    }
    slot.children.push(childSnippetId);
  }
  logTerminal('SYSTEM', `Nested ${childSnip.name} inside ${parentSnip.name}.`);
  renderCurrentView();
  updateTopAndSidebar();
}

function removeNestedChild(slotIdx, childIdx) {
  const slot = state.program.slots[slotIdx];
  if (!slot || !slot.children) return;
  slot.children.splice(childIdx, 1);
  renderCurrentView();
  updateTopAndSidebar();
}

function toggleProgramRun() {
  const analysis = analyzeProgram();
  if (!state.program.running) {
    if (!analysis.valid) {
      logTerminal('ERROR', `Cannot start program: ${analysis.errors[0]}`);
      return;
    }
    state.program.running = true;
    logTerminal('SYSTEM', 'Program execution initialized.');
    checkTutorialProgress();
  } else {
    state.program.running = false;
    logTerminal('SYSTEM', 'Program execution paused.');
  }
  renderCurrentView();
  updateTopAndSidebar();
}

function unlockFamily(familyId) {
  const fam = FAMILIES[familyId];
  if (!fam || state.unlockedFamilies.includes(familyId)) return;
  if (state.code < fam.unlockCost) return;

  state.code -= fam.unlockCost;
  state.unlockedFamilies.push(familyId);

  // Grant one starter Common snippet of that family so player can test immediately!
  const starter = SNIPPET_CATALOG.find(s => s.family === familyId && s.rarity === 'Common');
  if (starter) {
    if (!state.storage[starter.id]) {
      state.storage[starter.id] = { snippetId: starter.id, count: 0, level: 1, fav: false };
    }
    state.storage[starter.id].count++;
    state.discovered[starter.id] = true;
  }

  logTerminal('SYSTEM', `Unlocked ${fam.name} Family! Granted starter: ${starter ? starter.name : 'Module'}.`);
  checkAchievements();
  checkTutorialProgress();
  renderCurrentView();
  updateTopAndSidebar();
}

function buyUpgrade(upgId) {
  const upg = UPGRADES.find(u => u.id === upgId);
  if (!upg) return;
  const lvl = getUpgLevel(upgId);
  if (lvl >= upg.max) return;
  const cost = getUpgradeCost(upg);
  if (state.code < cost) return;

  state.code -= cost;
  state.upgrades[upgId] = lvl + 1;

  if (upgId === 'proc_slots') {
    state.program.slots.push(null);
  }

  logTerminal('SYSTEM', `Upgraded ${upg.name} to Lv.${lvl + 1}.`);
  checkTutorialProgress();
  renderCurrentView();
  updateTopAndSidebar();
}

/* Recompile Prestige */
function getPendingCoreShards() {
  if (state.lifetimeOutput < CONFIG.prestigeUnlockOutput) return 0;
  const achMult = hasAchievement('ach_recompile') ? 1.25 : 1.0;
  return Math.floor(Math.sqrt(state.lifetimeOutput / CONFIG.prestigeUnlockOutput) * achMult);
}

function executeRecompile() {
  const shards = getPendingCoreShards();
  if (shards <= 0) return;

  const preservedStorage = state.storage;
  const preservedDiscovered = state.discovered;
  const preservedAchievements = state.achievements;
  const preservedPrestigeUpgs = state.prestigeUpgrades;
  const preservedTotalShards = state.coreShards + shards;
  const preservedRecompiles = state.stats.recompiles + 1;
  const preservedRareFound = state.stats.rarePlusFound;
  const preservedLegFound = state.stats.legendaryPlusFound;
  const preservedTutorial = state.tutorial;

  state = createDefaultState();
  state.storage = preservedStorage;
  state.discovered = preservedDiscovered;
  state.achievements = preservedAchievements;
  state.prestigeUpgrades = preservedPrestigeUpgs;
  state.coreShards = preservedTotalShards;
  state.stats.recompiles = preservedRecompiles;
  state.stats.rarePlusFound = preservedRareFound;
  state.stats.legendaryPlusFound = preservedLegFound;
  state.tutorial = preservedTutorial;

  // Apply Warm Boot Protocol prestige bonus
  const warmBoot = getPrestigeLevel('p_starter');
  if (warmBoot > 0) {
    state.code = 500 * Math.pow(3, warmBoot - 1);
    if (!state.unlockedFamilies.includes('LOOP')) state.unlockedFamilies.push('LOOP');
    if (warmBoot >= 2 && !state.unlockedFamilies.includes('CONDITION')) state.unlockedFamilies.push('CONDITION');
  }

  logTerminal('SYSTEM', `=== SYSTEM RECOMPILED! Gained +${fmt(shards)} Core Shards ===`);
  checkAchievements();
  saveGame(false);
  renderCurrentView();
  updateTopAndSidebar();
}

function buyPrestigeUpgrade(pId) {
  const upg = PRESTIGE_UPGRADES.find(u => u.id === pId);
  if (!upg) return;
  const lvl = getPrestigeLevel(pId);
  if (lvl >= upg.max) return;
  const cost = getPrestigeCost(upg);
  if (state.coreShards < cost) return;

  state.coreShards -= cost;
  state.prestigeUpgrades[pId] = lvl + 1;
  logTerminal('SYSTEM', `Installed Kernel Upgrade: ${upg.name} (Lv.${lvl + 1}).`);
  renderCurrentView();
  updateTopAndSidebar();
}

/* ============================================================================
   7. TUTORIAL & ACHIEVEMENTS
   ============================================================================ */
const TUTORIAL_STEPS = [
  { tag: 'GUIDE 1/7', text: 'Incoming Code detects packets automatically. Click DOWNLOAD on the incoming Binary snippet.' },
  { tag: 'GUIDE 2/7', text: 'Open STORAGE and click DECODE on your Binary snippet to convert raw bits into spendable Code.' },
  { tag: 'GUIDE 3/7', text: 'Open PROGRAM BUILDER and equip your print("Hello World") snippet into Slot #1.' },
  { tag: 'GUIDE 4/7', text: 'Click ▶ RUN in the top bar (or builder) to begin automated Code execution!' },
  { tag: 'GUIDE 5/7', text: 'Open UPGRADES and purchase Overclock CPU or Compiler Optimization to boost output.' },
  { tag: 'GUIDE 6/7', text: 'Save up 60 Code in UPGRADES -> FAMILIES to unlock the LOOP family.' },
  { tag: 'GUIDE 7/7', text: 'Equip a Loop in Program Builder and nest a Print inside it for multiplied execution!' }
];

function checkTutorialProgress() {
  if (state.tutorial.completed) return;
  const s = state.tutorial.step;
  if (s === 0 && (state.storage['bin_1'] || state.incoming.length === 0)) state.tutorial.step = 1;
  if (state.tutorial.step === 1 && state.code >= 14) state.tutorial.step = 2;
  if (state.tutorial.step === 2 && state.program.slots.some(x => x !== null)) state.tutorial.step = 3;
  if (state.tutorial.step === 3 && state.program.running) state.tutorial.step = 4;
  if (state.tutorial.step === 4 && Object.keys(state.upgrades).length > 0) state.tutorial.step = 5;
  if (state.tutorial.step === 5 && state.unlockedFamilies.includes('LOOP')) state.tutorial.step = 6;
  if (state.tutorial.step === 6 && state.program.slots.some(x => x && SNIPPET_MAP[x.snippetId].family === 'LOOP' && x.children.length > 0)) {
    state.tutorial.completed = true;
    logTerminal('SYSTEM', 'Tutorial complete! Explore rare snippets, Functions, Variables, Arrays & Recompile.');
  }
  renderTutorialBanner();
}

function skipTutorial() {
  state.tutorial.completed = true;
  renderTutorialBanner();
}

function renderTutorialBanner() {
  const bar = document.getElementById('tutorial-bar');
  if (state.tutorial.completed) {
    bar.classList.add('hidden');
    return;
  }
  bar.classList.remove('hidden');
  const cur = TUTORIAL_STEPS[state.tutorial.step] || TUTORIAL_STEPS[0];
  document.getElementById('tut-tag').textContent = cur.tag;
  document.getElementById('tut-msg').textContent = cur.text;
}

function checkAchievements() {
  let unlockedAny = false;
  for (const ach of ACHIEVEMENTS) {
    if (!state.achievements.includes(ach.id) && ach.check(state)) {
      state.achievements.push(ach.id);
      unlockedAny = true;
      logTerminal('SYSTEM', `[ACHIEVEMENT UNLOCKED] ${ach.name} (${ach.rewardText})`);
    }
  }
  if (unlockedAny && currentView === 'codex') {
    renderCurrentView();
  }
}

/* ============================================================================
   8. GAME LOOP & EXECUTION TICK
   ============================================================================ */
let lastFrameTime = performance.now();

function gameTick() {
  const now = performance.now();
  const dt = Math.min(1.0, (now - lastFrameTime) / 1000);
  lastFrameTime = now;

  // 1. Cooldowns & Incoming Scan Timer
  if (state.timers.manualScanCd > 0) {
    state.timers.manualScanCd = Math.max(0, state.timers.manualScanCd - dt);
  }

  const scanInterval = getScanInterval();
  state.timers.scanElapsed += dt;
  if (state.timers.scanElapsed >= scanInterval) {
    state.timers.scanElapsed -= scanInterval;
    const drop = generateSnippetDrop();
    const added = enqueueIncomingDrop(drop);
    if (added && currentView === 'incoming') {
      renderCurrentView();
    }
  }

  // 2. Automation Daemon (1s interval)
  state.timers.autoTickAcc += dt;
  if (state.timers.autoTickAcc >= 1.0) {
    state.timers.autoTickAcc -= 1.0;

    if (getUpgLevel('auto_collect') > 0 && state.incoming.length > 0) {
      collectIncomingItem(state.incoming[0].uid, true);
      if (currentView === 'incoming' || currentView === 'storage') renderCurrentView();
    }

    if (getUpgLevel('auto_binary') > 0) {
      let autoDecoded = 0;
      for (const id of Object.keys(state.storage)) {
        const snip = SNIPPET_MAP[id];
        if (snip && snip.family === 'BINARY' && state.storage[id].count > 0) {
          const binMult = Math.pow(1.40, getUpgLevel('prod_binary')) * state.buffs.permBinaryMult;
          autoDecoded += snip.decodeValue * binMult;
          decodeBinarySnippet(id, true);
        }
      }
      if (autoDecoded > 0 && currentView === 'storage') renderCurrentView();
    }
  }

  // 3. Program Execution
  const analysis = analyzeProgram();
  if (state.program.running) {
    if (!analysis.valid) {
      state.program.running = false;
      state.program.execProgress = 0;
      logTerminal('ERROR', `Program halted: ${analysis.errors[0]}`);
      if (currentView === 'builder') renderCurrentView();
    } else {
      state.program.execProgress += dt;
      if (state.program.execProgress >= analysis.cycleTime) {
        state.program.execProgress -= analysis.cycleTime;
        completeProgramCycle(analysis);
      }
    }
  }

  // 4. Update HUD & Progress Bars
  updateTopAndSidebar(analysis);
}

function completeProgramCycle(analysis) {
  state.program.cycleCount++;
  state.stats.totalExecutions++;

  const earned = analysis.cycleOutput;
  state.code += earned;
  state.lifetimeOutput += earned;
  if (analysis.cps > state.stats.bestCps) {
    state.stats.bestCps = analysis.cps;
  }

  // Update Data Bus Variable runtime states
  const hasTensor = state.program.dataBus.includes('arr_tensor');
  const capMult = hasTensor ? 1.3 : 1.0;

  state.program.dataBus.forEach((id, idx) => {
    if (!id) return;
    const snip = SNIPPET_MAP[id];
    if (snip && snip.family === 'VARIABLE') {
      let cur = state.program.varRuntime[idx] ?? snip.startVal;
      const maxCap = snip.maxVal * capMult;
      if (snip.varMode === 'GROW') {
        cur = Math.min(maxCap, cur + snip.step);
      } else if (snip.varMode === 'COMPOUND') {
        cur = Math.min(maxCap, cur * snip.step);
      }
      state.program.varRuntime[idx] = cur;
    }
  });

  // Log execution concisely to Terminal
  if (analysis.traceEvents.length > 0) {
    const first = analysis.traceEvents[0];
    logTerminal(first.type, first.text);
  }
  logTerminal('OUTPUT', `Cycle #${state.program.cycleCount} -> +${fmt(earned)} Code (${fmt(analysis.cps)}/s)`);

  checkAchievements();
  checkTutorialProgress();
}

/* ============================================================================
   9. TERMINAL LOGGING SYSTEM
   ============================================================================ */
function logTerminal(type, message) {
  if (termPaused) return;
  const now = new Date();
  const stamp = now.toTimeString().slice(0, 8);
  terminalLogs.push({ stamp, type, message });
  if (terminalLogs.length > CONFIG.maxTerminalLogs) {
    terminalLogs.shift();
  }
  renderTerminal();
}

function clearTerminal() {
  terminalLogs = [];
  renderTerminal();
}

function toggleTermAutoScroll() {
  termAutoScroll = !termAutoScroll;
  document.getElementById('btn-term-scroll').textContent = `AUTO-SCROLL: ${termAutoScroll ? 'ON' : 'OFF'}`;
}

function toggleTermPause() {
  termPaused = !termPaused;
  document.getElementById('btn-term-pause').textContent = `LOG: ${termPaused ? 'PAUSED' : 'LIVE'}`;
}

function renderTerminal() {
  const container = document.getElementById('terminal-output');
  const filter = document.getElementById('term-filter').value;

  const visible = terminalLogs.filter(l => {
    if (filter === 'ALL') return true;
    if (filter === 'ERROR') return l.type === 'ERROR' || l.type === 'WARN';
    return l.type === filter;
  });

  container.innerHTML = visible.map(l =>
    `<div class="term-line"><span class="t-time">[${l.stamp}]</span><span class="t-${l.type}">[${l.type}] ${escapeHtml(l.message)}</span></div>`
  ).join('');

  if (termAutoScroll) {
    container.scrollTop = container.scrollHeight;
  }
}

/* ============================================================================
   10. UI RENDERING (TOP BAR, SIDEBAR & VIEWS)
   ============================================================================ */
function updateTopAndSidebar(cachedAnalysis = null) {
  const analysis = cachedAnalysis || analyzeProgram();

  document.getElementById('top-code').textContent = fmt(state.code);
  document.getElementById('top-output').textContent = fmt(state.lifetimeOutput);
  document.getElementById('top-cps').textContent = fmt(analysis.cps) + '/s';

  const statusEl = document.getElementById('top-status');
  const runBtn = document.getElementById('btn-run-toggle');

  if (!analysis.valid && state.program.slots.some(s => s !== null)) {
    statusEl.innerHTML = `<span class="status-pill status-error"><span class="status-dot"></span>ERROR</span>`;
    runBtn.textContent = '▶ RUN';
  } else if (state.program.running) {
    statusEl.innerHTML = `<span class="status-pill status-running"><span class="status-dot"></span>RUNNING</span>`;
    runBtn.textContent = '❚❚ PAUSE';
  } else if (state.program.slots.some(s => s !== null)) {
    statusEl.innerHTML = `<span class="status-pill status-paused"><span class="status-dot"></span>PAUSED</span>`;
    runBtn.textContent = '▶ RUN';
  } else {
    statusEl.innerHTML = `<span class="status-pill status-inactive"><span class="status-dot"></span>INACTIVE</span>`;
    runBtn.textContent = '▶ RUN';
  }

  const shardsCell = document.getElementById('top-shards-cell');
  if (state.coreShards > 0 || state.stats.recompiles > 0 || state.lifetimeOutput >= CONFIG.prestigeUnlockOutput) {
    shardsCell.style.display = 'flex';
    document.getElementById('top-shards').textContent = fmt(state.coreShards);
  }

  // Sidebar badges
  document.getElementById('badge-incoming').textContent = `${state.incoming.length}/${getMaxQueueSize()}`;
  const totalStored = Object.values(state.storage).reduce((a, b) => a + b.count, 0);
  document.getElementById('badge-storage').textContent = totalStored;
  const usedSlots = state.program.slots.filter(Boolean).length;
  document.getElementById('badge-builder').textContent = `${usedSlots}/${state.program.slots.length}`;

  const pendingShards = getPendingCoreShards();
  document.getElementById('badge-recompile').textContent =
    state.lifetimeOutput >= CONFIG.prestigeUnlockOutput ? `+${fmt(pendingShards)}` : 'LOCKED';

  const discPct = Math.floor((Object.keys(state.discovered).length / SNIPPET_CATALOG.length) * 100);
  document.getElementById('badge-codex').textContent = `${discPct}%`;

  // Sidebar progress bars
  const scanInt = getScanInterval();
  const scanRem = Math.max(0, scanInt - state.timers.scanElapsed);
  document.getElementById('side-scan-txt').textContent = scanRem.toFixed(1) + 's';
  document.getElementById('side-scan-bar').style.width = `${Math.min(100, (state.timers.scanElapsed / scanInt) * 100)}%`;

  if (state.program.running && analysis.valid) {
    const pct = Math.min(100, (state.program.execProgress / analysis.cycleTime) * 100);
    document.getElementById('side-exec-txt').textContent = `${analysis.cycleTime.toFixed(2)}s`;
    document.getElementById('side-exec-bar').style.width = `${pct}%`;
  } else {
    document.getElementById('side-exec-txt').textContent = 'IDLE';
    document.getElementById('side-exec-bar').style.width = '0%';
  }
}

function switchView(viewName) {
  currentView = viewName;
  document.querySelectorAll('.nav-btn').forEach(btn => {
    btn.classList.toggle('active', btn.dataset.view === viewName);
  });
  // Close mobile drawer if open
  document.getElementById('terminal-panel').classList.remove('open');
  renderCurrentView();
}

function toggleMobileTerminal() {
  document.getElementById('terminal-panel').classList.toggle('open');
}

function renderCurrentView() {
  const container = document.getElementById('view-container');
  if (currentView === 'incoming') container.innerHTML = renderIncomingView();
  else if (currentView === 'storage') container.innerHTML = renderStorageView();
  else if (currentView === 'builder') container.innerHTML = renderBuilderView();
  else if (currentView === 'upgrades') container.innerHTML = renderUpgradesView();
  else if (currentView === 'recompile') container.innerHTML = renderRecompileView();
  else if (currentView === 'codex') container.innerHTML = renderCodexView();
}

/* VIEW 1: INCOMING CODE */
function renderIncomingView() {
  const maxQ = getMaxQueueSize();
  const rarePity = Math.max(4, CONFIG.pityRareThreshold - Math.floor(getUpgLevel('disc_luck') / 3));
  const epicPity = Math.max(10, CONFIG.pityEpicThreshold - Math.floor(getUpgLevel('disc_luck') / 2));

  const cardsHtml = state.incoming.length === 0
    ? `<div style="padding:28px;border:1px dashed var(--border-dim);color:var(--text-secondary);text-align:center;">
         Incoming buffer empty. Wait for automated packet arrival or trigger a Manual Scan.
       </div>`
    : `<div class="cards-grid">
        ${state.incoming.map(drop => {
          const s = SNIPPET_MAP[drop.snippetId];
          const fam = FAMILIES[s.family];
          const isNewDiscovery = !state.discovered[s.id];
          return `
            <div class="snippet-card rar-${s.rarity} ${RARITY_ORDER.indexOf(s.rarity) >= 2 ? 'new-rare-drop' : ''}">
              <div>
                <div class="card-top">
                  <span class="badge">${fam.name} (${fam.familyRarity})</span>
                  <span class="badge tag-rar-${s.rarity}">${s.rarity}</span>
                  ${isNewDiscovery ? '<span class="badge" style="color:var(--text-neon);border-color:var(--border-neon);">NEW</span>' : ''}
                </div>
                <div style="font-weight:700;margin:6px 0 4px;font-size:13px;">${escapeHtml(s.name)}</div>
                <div class="card-code-box">${escapeHtml(s.code)}</div>
              </div>
              <div class="card-desc">${escapeHtml(s.desc)}</div>
              <div class="card-stats">${escapeHtml(s.special)}</div>
              <div class="card-actions">
                <button class="btn btn-primary btn-sm" onclick="collectIncomingItem('${drop.uid}')">DOWNLOAD</button>
                <button class="btn btn-sm" onclick="inspectSnippet('${s.id}')">INSPECT</button>
                <button class="btn btn-danger btn-sm" onclick="salvageIncomingItem('${drop.uid}')">SALVAGE (+${fmt(RARITIES[s.rarity].salvage)})</button>
              </div>
            </div>
          `;
        }).join('')}
      </div>`;

  return `
    <div class="view-header">
      <div>
        <div class="view-title">Incoming Code // Packet Scanner</div>
        <div class="view-desc">Queue: ${state.incoming.length}/${maxQ} | Rare+ Pity: ${state.pity.sinceRare}/${rarePity} | Epic+ Pity: ${state.pity.sinceEpic}/${epicPity}</div>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap;">
        <button class="btn btn-primary" onclick="manualScanIncoming()">SCAN PACKET</button>
        <button class="btn" onclick="collectAllIncoming()" ${state.incoming.length === 0 ? 'disabled' : ''}>DOWNLOAD ALL (${state.incoming.length})</button>
      </div>
    </div>
    ${cardsHtml}
  `;
}

/* VIEW 2: STORAGE */
function renderStorageView() {
  const entries = Object.values(state.storage).filter(e => e.count > 0);
  const binMult = Math.pow(1.40, getUpgLevel('prod_binary')) * state.buffs.permBinaryMult;

  const filtered = entries.filter(e => {
    const s = SNIPPET_MAP[e.snippetId];
    if (storageFilter.family !== 'ALL' && s.family !== storageFilter.family) return false;
    if (storageFilter.rarity !== 'ALL' && s.rarity !== storageFilter.rarity) return false;
    if (storageFilter.search) {
      const q = storageFilter.search.toLowerCase();
      if (!s.name.toLowerCase().includes(q) && !s.code.toLowerCase().includes(q)) return false;
    }
    return true;
  }).sort((a, b) => {
    if (a.fav !== b.fav) return a.fav ? -1 : 1;
    const sa = SNIPPET_MAP[a.snippetId];
    const sb = SNIPPET_MAP[b.snippetId];
    if (storageFilter.sort === 'RARITY') {
      return RARITY_ORDER.indexOf(sb.rarity) - RARITY_ORDER.indexOf(sa.rarity);
    }
    if (storageFilter.sort === 'LEVEL') return b.level - a.level;
    if (storageFilter.sort === 'FAMILY') return sa.family.localeCompare(sb.family);
    return (sb.baseOutput || sb.decodeValue || 0) - (sa.baseOutput || sa.decodeValue || 0);
  });

  const hasAnyBinary = entries.some(e => SNIPPET_MAP[e.snippetId].family === 'BINARY');

  return `
    <div class="view-header">
      <div>
        <div class="view-title">Storage // Snippet Repository</div>
        <div class="view-desc">Stack duplicate snippets to upgrade their Level &amp; potency.</div>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap;">
        ${hasAnyBinary ? `<button class="btn btn-amber" onclick="decodeAllBinary()">DECODE ALL BINARY</button>` : ''}
      </div>
    </div>

    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px;">
      <input type="text" placeholder="Search snippet..." value="${escapeHtml(storageFilter.search)}"
        oninput="storageFilter.search=this.value; renderCurrentView();" />
      <select onchange="storageFilter.family=this.value; renderCurrentView();">
        <option value="ALL">ALL FAMILIES</option>
        ${FAMILY_ORDER.map(f => `<option value="${f}" ${storageFilter.family === f ? 'selected' : ''}>${FAMILIES[f].name}</option>`).join('')}
      </select>
      <select onchange="storageFilter.rarity=this.value; renderCurrentView();">
        <option value="ALL">ALL RARITIES</option>
        ${RARITY_ORDER.map(r => `<option value="${r}" ${storageFilter.rarity === r ? 'selected' : ''}>${r}</option>`).join('')}
      </select>
      <select onchange="storageFilter.sort=this.value; renderCurrentView();">
        <option value="RARITY" ${storageFilter.sort === 'RARITY' ? 'selected' : ''}>SORT: RARITY</option>
        <option value="LEVEL" ${storageFilter.sort === 'LEVEL' ? 'selected' : ''}>SORT: LEVEL</option>
        <option value="VALUE" ${storageFilter.sort === 'VALUE' ? 'selected' : ''}>SORT: POWER</option>
        <option value="FAMILY" ${storageFilter.sort === 'FAMILY' ? 'selected' : ''}>SORT: FAMILY</option>
      </select>
    </div>

    <div class="cards-grid">
      ${filtered.map(e => {
        const s = SNIPPET_MAP[e.snippetId];
        const equipped = getEquippedCount(s.id);
        const avail = getAvailableCopies(s.id);
        const req = getDuplicateUpgradeReq(s.id);
        const canUpgrade = s.family !== 'BINARY' && avail >= req.copies && state.code >= req.code;
        const lvlMult = getSnippetLevelMult(s.id);

        return `
          <div class="snippet-card rar-${s.rarity}">
            <div>
              <div class="card-top">
                <span class="badge">${FAMILIES[s.family].name}</span>
                <span class="badge tag-rar-${s.rarity}">${s.rarity}</span>
                <span class="badge" style="color:var(--text-cyan);">LV.${e.level}</span>
                <span class="badge">x${e.count}</span>
                <button class="btn btn-sm" style="padding:1px 6px;" onclick="toggleFavorite('${s.id}')">${e.fav ? '★' : '☆'}</button>
              </div>
              <div style="display:flex;justify-content:space-between;align-items:center;margin:6px 0 4px;">
                <span style="font-weight:700;">${escapeHtml(s.name)}</span>
                ${equipped > 0 ? `<span class="badge" style="color:var(--text-neon);border-color:var(--border-neon);">EQUIPPED x${equipped}</span>` : ''}
              </div>
              <div class="card-code-box">${escapeHtml(s.code)}</div>
            </div>
            <div class="card-stats">
              ${s.family === 'BINARY'
                ? `Decode Yield: <strong>${fmt(s.decodeValue * binMult)} Code</strong>`
                : `Level Potency: <strong>${lvlMult.toFixed(2)}x</strong> | ${escapeHtml(s.special)}`}
            </div>
            <div class="card-actions">
              ${s.family === 'BINARY'
                ? `<button class="btn btn-amber btn-sm" onclick="decodeBinarySnippet('${s.id}')">DECODE (+${fmt(s.decodeValue * binMult)})</button>`
                : `<button class="btn btn-primary btn-sm" onclick="equipToFirstOpenSlot('${s.id}'); switchView('builder');" ${avail <= 0 ? 'disabled' : ''}>EQUIP</button>
                   <button class="btn btn-sm" onclick="upgradeSnippet('${s.id}')" ${!canUpgrade ? 'disabled' : ''}>
                     UPGRADE (${req.copies} dup + ${fmt(req.code)})
                   </button>`
              }
              <button class="btn btn-sm" onclick="inspectSnippet('${s.id}')">INFO</button>
            </div>
          </div>
        `;
      }).join('')}
    </div>
  `;
}

/* VIEW 3: PROGRAM BUILDER */
function renderBuilderView() {
  const analysis = analyzeProgram();
  const equippable = Object.values(state.storage).filter(e => {
    const s = SNIPPET_MAP[e.snippetId];
    return s && s.family !== 'BINARY' && e.count > 0;
  });

  return `
    <div class="view-header">
      <div>
        <div class="view-title">Program Builder // Execution Pipeline</div>
        <div class="view-desc">Drag snippets or click [+ ASSIGN] to construct deterministic automated programs.</div>
      </div>
      <div style="display:flex;gap:8px;">
        <button class="btn btn-primary" onclick="toggleProgramRun()">
          ${state.program.running ? '❚❚ PAUSE PROGRAM' : '▶ RUN PROGRAM'}
        </button>
        <button class="btn btn-danger btn-sm" onclick="clearProgramSlots()">CLEAR ALL</button>
      </div>
    </div>

    <div class="builder-layout">
      <!-- LEFT PALETTE -->
      <div class="builder-palette">
        <div class="section-hdr">Available Snippets</div>
        ${equippable.length === 0
          ? `<div style="font-size:11px;color:var(--text-secondary);">No executable snippets in Storage yet. Collect Print, Loop, Condition, Function, Variable, or Array snippets.</div>`
          : equippable.map(e => {
              const s = SNIPPET_MAP[e.snippetId];
              const avail = getAvailableCopies(s.id);
              return `
                <div class="palette-item rar-${s.rarity}" draggable="${avail > 0}"
                  ondragstart="handleDragStart(event, '${s.id}')">
                  <div style="display:flex;justify-content:space-between;font-size:10px;margin-bottom:3px;">
                    <span style="color:var(--rar-${s.rarity});font-weight:700;">${FAMILIES[s.family].name}</span>
                    <span>Avail: <strong>${avail}/${e.count}</strong> (Lv.${e.level})</span>
                  </div>
                  <div style="font-weight:700;font-size:12px;">${escapeHtml(s.name)}</div>
                  <div style="font-size:11px;color:var(--text-neon);margin:2px 0;">${escapeHtml(s.code)}</div>
                  <div style="margin-top:5px;">
                    <button class="btn btn-sm" style="width:100%;justify-content:center;"
                      onclick="equipToFirstOpenSlot('${s.id}')" ${avail <= 0 ? 'disabled' : ''}>
                      + EQUIP TO PIPELINE
                    </button>
                  </div>
                </div>
              `;
            }).join('')}
      </div>

      <!-- RIGHT PIPELINE CANVAS -->
      <div class="builder-canvas">
        <!-- ANALYZER METRICS -->
        <div class="analyzer-box">
          <div class="analyzer-metric">
            <span class="stat-label">Est. Code / Exec</span>
            <div class="stat-val neon">${fmt(analysis.cycleOutput)}</div>
          </div>
          <div class="analyzer-metric">
            <span class="stat-label">Cycle Time</span>
            <div class="stat-val">${analysis.cycleTime.toFixed(2)}s</div>
          </div>
          <div class="analyzer-metric">
            <span class="stat-label">Est. Code / Sec</span>
            <div class="stat-val cyan">${fmt(analysis.cps)}/s</div>
          </div>
          <div class="analyzer-metric">
            <span class="stat-label">Global Multiplier</span>
            <div class="stat-val amber">${fmt(analysis.totalGlobalMult)}x</div>
          </div>
        </div>

        ${analysis.errors.length > 0
          ? `<div class="error-banner"><strong>DIAGNOSTIC WARNING:</strong> ${escapeHtml(analysis.errors[0])}</div>`
          : ''}

        <!-- DATA BUS (VARIABLES & ARRAYS) -->
        <div class="bus-section">
          <div class="section-hdr">
            <span>Data &amp; Memory Bus (Variables &amp; Arrays)</span>
            <span style="font-size:10px;color:var(--text-secondary);">Active Bus Mult: ${fmt(analysis.varMultiplier * analysis.arrayPrintMult)}x</span>
          </div>
          <div class="bus-grid">
            ${state.program.dataBus.map((id, bIdx) => {
              if (!id) {
                return `
                  <div class="program-slot" ondragover="event.preventDefault();this.classList.add('drag-over')"
                    ondragleave="this.classList.remove('drag-over')"
                    ondrop="handleDropDataBus(event, ${bIdx})">
                    <div style="font-size:11px;color:var(--text-muted);margin-bottom:6px;">DATA SLOT #${bIdx + 1} (Var / Array)</div>
                    <button class="btn btn-sm" onclick="openSlotPickerModal('bus', ${bIdx})">+ MOUNT VAR/ARRAY</button>
                  </div>
                `;
              }
              const s = SNIPPET_MAP[id];
              const runtimeVal = s.family === 'VARIABLE' ? (state.program.varRuntime[bIdx] ?? s.startVal) : null;
              return `
                <div class="program-slot filled rar-${s.rarity}">
                  <div style="display:flex;justify-content:space-between;align-items:center;">
                    <span class="badge">${FAMILIES[s.family].name}</span>
                    <button class="btn btn-danger btn-sm" onclick="removeDataBus(${bIdx})">X</button>
                  </div>
                  <div style="font-weight:700;margin-top:4px;">${escapeHtml(s.name)}</div>
                  <div style="font-size:11px;color:var(--text-neon);">${escapeHtml(s.code)}</div>
                  ${runtimeVal !== null ? `<div style="font-size:11px;color:var(--text-amber);margin-top:3px;">Current Register: <strong>${runtimeVal.toFixed(2)}x</strong></div>` : ''}
                </div>
              `;
            }).join('')}
          </div>
        </div>

        <!-- MAIN EXECUTION PIPELINE -->
        <div class="pipeline-section">
          <div class="section-hdr">
            <span>Execution Sequence (${state.program.slots.length} Slots)</span>
            <span style="font-size:10px;color:var(--text-secondary);">Runs top-to-bottom each cycle</span>
          </div>
          <div class="pipeline-list">
            ${state.program.slots.map((slot, sIdx) => {
              if (!slot) {
                return `
                  <div class="program-slot" ondragover="event.preventDefault();this.classList.add('drag-over')"
                    ondragleave="this.classList.remove('drag-over')"
                    ondrop="handleDropMainSlot(event, ${sIdx})">
                    <div style="display:flex;justify-content:space-between;align-items:center;">
                      <span style="color:var(--text-muted);">MAIN SLOT #${sIdx + 1} // EMPTY</span>
                      <button class="btn btn-primary btn-sm" onclick="openSlotPickerModal('main', ${sIdx})">+ ASSIGN SNIPPET</button>
                    </div>
                  </div>
                `;
              }

              const s = SNIPPET_MAP[slot.snippetId];
              const canNest = (s.family === 'LOOP' || s.family === 'CONDITION' || s.family === 'FUNCTION');
              const maxChildren = s.family === 'FUNCTION' ? s.slots : 1;

              return `
                <div class="program-slot filled rar-${s.rarity}"
                  ondragover="if(${canNest}){event.preventDefault();this.classList.add('drag-over')}"
                  ondragleave="this.classList.remove('drag-over')"
                  ondrop="handleDropNestedSlot(event, ${sIdx})">
                  <div style="display:flex;justify-content:space-between;align-items:center;gap:6px;flex-wrap:wrap;">
                    <div>
                      <span class="badge">#${sIdx + 1}</span>
                      <span class="badge tag-rar-${s.rarity}">${FAMILIES[s.family].name} • ${s.rarity}</span>
                      <strong style="margin-left:6px;">${escapeHtml(s.name)}</strong>
                      <span style="color:var(--text-neon);margin-left:6px;">${escapeHtml(s.code)}</span>
                    </div>
                    <div style="display:flex;gap:4px;">
                      <button class="btn btn-sm" onclick="moveMainSlot(${sIdx}, -1)" ${sIdx === 0 ? 'disabled' : ''}>↑</button>
                      <button class="btn btn-sm" onclick="moveMainSlot(${sIdx}, 1)" ${sIdx === state.program.slots.length - 1 ? 'disabled' : ''}>↓</button>
                      <button class="btn btn-danger btn-sm" onclick="removeMainSlot(${sIdx})">REMOVE</button>
                    </div>
                  </div>
                  <div style="font-size:11px;color:var(--text-secondary);margin-top:4px;">${escapeHtml(s.special)}</div>

                  ${canNest ? `
                    <div class="nested-zone">
                      <div style="font-size:10px;color:var(--text-neon);">
                        ${s.family === 'FUNCTION' ? `FUNCTION BODY (${slot.children.length}/${maxChildren} SLOTS)` : `ATTACHED TARGET OPERATION (${slot.children.length}/1)`}
                      </div>
                      ${slot.children.map((cid, cIdx) => {
                        const cs = SNIPPET_MAP[cid];
                        return `
                          <div class="nested-slot filled rar-${cs.rarity}" style="display:flex;justify-content:space-between;align-items:center;">
                            <div>
                              <span class="badge">${FAMILIES[cs.family].name}</span>
                              <strong style="margin-left:5px;">${escapeHtml(cs.name)}</strong>
                              <span style="color:var(--text-neon);margin-left:5px;">${escapeHtml(cs.code)}</span>
                            </div>
                            <button class="btn btn-danger btn-sm" onclick="removeNestedChild(${sIdx}, ${cIdx})">X</button>
                          </div>
                        `;
                      }).join('')}
                      ${slot.children.length < maxChildren ? `
                        <div class="nested-slot">
                          <button class="btn btn-sm" onclick="openSlotPickerModal('nested', ${sIdx})">+ NEST COMPATIBLE SNIPPET</button>
                        </div>
                      ` : ''}
                    </div>
                  ` : ''}
                </div>
              `;
            }).join('')}
          </div>
        </div>
      </div>
    </div>
  `;
}

function clearProgramSlots() {
  state.program.running = false;
  state.program.slots = state.program.slots.map(() => null);
  state.program.dataBus = state.program.dataBus.map(() => null);
  state.program.varRuntime = {};
  logTerminal('SYSTEM', 'Cleared all Program Builder slots.');
  renderCurrentView();
  updateTopAndSidebar();
}

/* Drag & Drop Handlers */
function handleDragStart(ev, snippetId) {
  draggedData = { snippetId };
  ev.dataTransfer.setData('text/plain', snippetId);
}

function handleDropMainSlot(ev, slotIdx) {
  ev.preventDefault();
  ev.currentTarget.classList.remove('drag-over');
  const id = draggedData?.snippetId || ev.dataTransfer.getData('text/plain');
  if (id) equipToMainSlot(slotIdx, id);
}

function handleDropDataBus(ev, busIdx) {
  ev.preventDefault();
  ev.currentTarget.classList.remove('drag-over');
  const id = draggedData?.snippetId || ev.dataTransfer.getData('text/plain');
  if (id) equipToDataBus(busIdx, id);
}

function handleDropNestedSlot(ev, slotIdx) {
  ev.preventDefault();
  ev.currentTarget.classList.remove('drag-over');
  const id = draggedData?.snippetId || ev.dataTransfer.getData('text/plain');
  if (id) nestSnippetInSlot(slotIdx, id);
}

/* Slot Picker Modal for Click-to-Assign */
function openSlotPickerModal(mode, targetIdx) {
  const entries = Object.values(state.storage).filter(e => {
    const s = SNIPPET_MAP[e.snippetId];
    if (!s || getAvailableCopies(s.id) <= 0) return false;
    if (mode === 'bus') return s.family === 'VARIABLE' || s.family === 'ARRAY';
    if (mode === 'main') return s.family !== 'BINARY' && s.family !== 'VARIABLE' && s.family !== 'ARRAY';
    if (mode === 'nested') {
      const parent = SNIPPET_MAP[state.program.slots[targetIdx]?.snippetId];
      if (!parent) return false;
      if (parent.family === 'LOOP') return s.family === 'PRINT' || s.family === 'FUNCTION';
      if (parent.family === 'CONDITION') return s.family === 'PRINT' || s.family === 'LOOP';
      if (parent.family === 'FUNCTION') return s.family === 'PRINT' || s.family === 'LOOP';
    }
    return false;
  });

  const bodyHtml = entries.length === 0
    ? `<div style="color:var(--text-secondary);">No compatible unequipped snippets available in Storage.</div>`
    : entries.map(e => {
        const s = SNIPPET_MAP[e.snippetId];
        const avail = getAvailableCopies(s.id);
        const action = mode === 'bus'
          ? `equipToDataBus(${targetIdx}, '${s.id}'); closeModal();`
          : mode === 'main'
            ? `equipToMainSlot(${targetIdx}, '${s.id}'); closeModal();`
            : `nestSnippetInSlot(${targetIdx}, '${s.id}'); closeModal();`;
        return `
          <div style="display:flex;justify-content:space-between;align-items:center;padding:8px;background:var(--bg-inset);border:1px solid var(--border-dim);">
            <div>
              <span class="badge tag-rar-${s.rarity}">${FAMILIES[s.family].name} • ${s.rarity}</span>
              <strong style="margin-left:6px;">${escapeHtml(s.name)}</strong>
              <div style="font-size:11px;color:var(--text-neon);">${escapeHtml(s.code)}</div>
            </div>
            <button class="btn btn-primary btn-sm" onclick="${action}">SELECT (${avail})</button>
          </div>
        `;
      }).join('');

  openModal('SELECT COMPATIBLE SNIPPET', bodyHtml, `<button class="btn" onclick="closeModal()">CANCEL</button>`);
}

/* VIEW 4: UPGRADES & FAMILY UNLOCKS */
function renderUpgradesView() {
  const cats = ['PROCESSOR', 'DISCOVERY', 'PRODUCTION', 'AUTOMATION', 'FAMILIES'];

  const tabsHtml = `
    <div class="upg-tabs">
      ${cats.map(c => `
        <button class="btn ${upgradeTab === c ? 'btn-primary' : ''}" onclick="upgradeTab='${c}'; renderCurrentView();">
          ${c}
        </button>
      `).join('')}
    </div>
  `;

  if (upgradeTab === 'FAMILIES') {
    return `
      <div class="view-header">
        <div>
          <div class="view-title">System Upgrades // Code Families</div>
          <div class="view-desc">Unlock new programming concepts to expand your Incoming Code pool and receive a starter snippet.</div>
        </div>
      </div>
      ${tabsHtml}
      <div class="cards-grid">
        ${FAMILY_ORDER.map(fid => {
          const fam = FAMILIES[fid];
          const unlocked = state.unlockedFamilies.includes(fid);
          const canBuy = !unlocked && state.code >= fam.unlockCost;
          return `
            <div class="upg-card ${unlocked ? 'maxed' : ''}">
              <div>
                <div class="card-top">
                  <span class="badge tag-rar-${fam.familyRarity}">${fam.familyRarity} FAMILY</span>
                  <span class="badge">${unlocked ? 'UNLOCKED' : 'LOCKED'}</span>
                </div>
                <div style="font-size:15px;font-weight:800;margin:6px 0;color:var(--text-neon);">${fam.name.toUpperCase()}</div>
                <div class="card-desc">${escapeHtml(fam.desc)}</div>
              </div>
              <div>
                ${unlocked
                  ? `<button class="btn btn-sm" disabled style="width:100%;justify-content:center;">ACTIVE IN SCANNER</button>`
                  : `<button class="btn btn-primary btn-sm" style="width:100%;justify-content:center;"
                       onclick="unlockFamily('${fid}')" ${!canBuy ? 'disabled' : ''}>
                       UNLOCK (${fmt(fam.unlockCost)} Code)
                     </button>`}
              </div>
            </div>
          `;
        }).join('')}
      </div>
    `;
  }

  const list = UPGRADES.filter(u => u.cat === upgradeTab);
  return `
    <div class="view-header">
      <div>
        <div class="view-title">System Upgrades // ${upgradeTab}</div>
        <div class="view-desc">Invest Code into permanent workstation hardware and compiler enhancements.</div>
      </div>
    </div>
    ${tabsHtml}
    <div class="cards-grid">
      ${list.map(u => {
        const lvl = getUpgLevel(u.id);
        const maxed = lvl >= u.max;
        const cost = getUpgradeCost(u);
        const canBuy = !maxed && state.code >= cost;
        return `
          <div class="upg-card ${maxed ? 'maxed' : ''}">
            <div>
              <div class="card-top">
                <span class="badge">${u.cat}</span>
                <span class="badge" style="color:var(--text-cyan);">LV. ${lvl} / ${u.max}</span>
              </div>
              <div style="font-size:14px;font-weight:700;margin:6px 0;">${escapeHtml(u.name)}</div>
              <div class="card-desc">${escapeHtml(u.desc)}</div>
            </div>
            <div>
              <button class="btn btn-primary btn-sm" style="width:100%;justify-content:center;"
                onclick="buyUpgrade('${u.id}')" ${!canBuy ? 'disabled' : ''}>
                ${maxed ? 'MAX LEVEL' : `UPGRADE (${fmt(cost)} Code)`}
              </button>
            </div>
          </div>
        `;
      }).join('')}
    </div>
  `;
}

/* VIEW 5: RECOMPILE (PRESTIGE) */
function renderRecompileView() {
  const unlocked = state.lifetimeOutput >= CONFIG.prestigeUnlockOutput || state.stats.recompiles > 0;
  const pending = getPendingCoreShards();

  return `
    <div class="view-header">
      <div>
        <div class="view-title">Recompile // Kernel Prestige</div>
        <div class="view-desc">Reset transient execution state to synthesize permanent Core Shards.</div>
      </div>
    </div>

    <div class="prestige-box">
      <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;">
        <div>
          <div style="font-size:15px;font-weight:800;color:var(--text-amber);">
            AVAILABLE CORE SHARDS: ${fmt(state.coreShards)} | PENDING ON RECOMPILE: +${fmt(pending)}
          </div>
          <div style="font-size:12px;color:var(--text-secondary);margin-top:4px;">
            ${unlocked
              ? 'Recompiling resets spendable Code, Output, and temporary Upgrades while keeping your entire Snippet Collection.'
              : `Reach ${fmt(CONFIG.prestigeUnlockOutput)} Lifetime Output to unlock Recompile (Current: ${fmt(state.lifetimeOutput)}).`}
          </div>
        </div>
        <button class="btn btn-amber" onclick="confirmRecompileModal()" ${pending <= 0 ? 'disabled' : ''}>
          RECOMPILE SYSTEM (+${fmt(pending)} SHARDS)
        </button>
      </div>

      <table class="compare-table">
        <tr>
          <th>RESET ON RECOMPILE</th>
          <th>PRESERVED PERMANENTLY</th>
        </tr>
        <tr>
          <td>Spendable Code &amp; Lifetime Output</td>
          <td>All Collected Snippets, Duplicates &amp; Snippet Levels</td>
        </tr>
        <tr>
          <td>Standard Hardware Upgrades &amp; Family Unlocks</td>
          <td>Discovery Codex, Achievements &amp; Core Shards</td>
        </tr>
        <tr>
          <td>Active Program Builder Layout</td>
          <td>Permanent Kernel Shard Upgrades</td>
        </tr>
      </table>
    </div>

    <div class="section-hdr">Permanent Kernel Upgrades (Core Shards)</div>
    <div class="cards-grid">
      ${PRESTIGE_UPGRADES.map(u => {
        const lvl = getPrestigeLevel(u.id);
        const maxed = lvl >= u.max;
        const cost = getPrestigeCost(u);
        const canBuy = !maxed && state.coreShards >= cost;
        return `
          <div class="upg-card ${maxed ? 'maxed' : ''}">
            <div>
              <div class="card-top">
                <span class="badge" style="color:var(--text-amber);border-color:var(--text-amber);">KERNEL</span>
                <span class="badge">LV. ${lvl} / ${u.max}</span>
              </div>
              <div style="font-size:14px;font-weight:700;margin:6px 0;">${escapeHtml(u.name)}</div>
              <div class="card-desc">${escapeHtml(u.desc)}</div>
            </div>
            <button class="btn btn-amber btn-sm" style="width:100%;justify-content:center;"
              onclick="buyPrestigeUpgrade('${u.id}')" ${!canBuy ? 'disabled' : ''}>
              ${maxed ? 'MAXED' : `INSTALL (${fmt(cost)} Shards)`}
            </button>
          </div>
        `;
      }).join('')}
    </div>
  `;
}

function confirmRecompileModal() {
  const pending = getPendingCoreShards();
  if (pending <= 0) return;
  openModal(
    'CONFIRM SYSTEM RECOMPILE',
    `<div>Are you sure you want to Recompile your system for <strong>+${fmt(pending)} Core Shards</strong>?</div>
     <div style="font-size:12px;color:var(--text-secondary);">Your collected snippets, snippet levels, achievements, and discovery progress will remain intact.</div>`,
    `<button class="btn" onclick="closeModal()">CANCEL</button>
     <button class="btn btn-amber" onclick="closeModal(); executeRecompile();">CONFIRM RECOMPILE</button>`
  );
}

/* VIEW 6: DISCOVERY INDEX, ACHIEVEMENTS & SAVE MANAGEMENT */
function renderCodexView() {
  const discCount = Object.keys(state.discovered).length;
  const totalCount = SNIPPET_CATALOG.length;

  return `
    <div class="view-header">
      <div>
        <div class="view-title">Discovery Index &amp; Achievements</div>
        <div class="view-desc">Discovered ${discCount}/${totalCount} Snippets | Unlocked ${state.achievements.length}/${ACHIEVEMENTS.length} Achievements</div>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap;">
        <button class="btn btn-sm" onclick="openSaveModal()">EXPORT / IMPORT SAVE</button>
        <button class="btn btn-danger btn-sm" onclick="confirmHardReset()">HARD RESET</button>
      </div>
    </div>

    <div class="section-hdr">Achievements (Permanent Passive Bonuses)</div>
    <div class="cards-grid" style="margin-bottom:18px;">
      ${ACHIEVEMENTS.map(a => {
        const done = hasAchievement(a.id);
        return `
          <div class="upg-card ${done ? 'maxed' : ''}" style="${done ? 'border-color:var(--border-neon);' : ''}">
            <div>
              <div class="card-top">
                <span class="badge" style="color:${done ? 'var(--text-neon)' : 'var(--text-muted)'};">
                  ${done ? 'UNLOCKED' : 'IN PROGRESS'}
                </span>
              </div>
              <div style="font-weight:700;margin:5px 0;">${escapeHtml(a.name)}</div>
              <div class="card-desc">${escapeHtml(a.desc)}</div>
            </div>
            <div style="font-size:11px;color:var(--text-amber);">Reward: ${escapeHtml(a.rewardText)}</div>
          </div>
        `;
      }).join('')}
    </div>

    <div class="section-hdr">Snippet Discovery Codex</div>
    <div class="cards-grid">
      ${SNIPPET_CATALOG.map(s => {
        const found = !!state.discovered[s.id];
        return `
          <div class="snippet-card ${found ? 'rar-' + s.rarity : ''}" style="${found ? '' : 'opacity:0.45;'}">
            <div class="card-top">
              <span class="badge">${FAMILIES[s.family].name}</span>
              <span class="badge ${found ? 'tag-rar-' + s.rarity : ''}">${found ? s.rarity : '???'}</span>
            </div>
            <div style="font-weight:700;margin-top:4px;">${found ? escapeHtml(s.name) : 'UNDISCOVERED SNIPPET'}</div>
            <div class="card-code-box">${found ? escapeHtml(s.code) : '0x????????'}</div>
            <div class="card-desc">${found ? escapeHtml(s.special) : 'Unlock this family and scan Incoming Code to discover.'}</div>
          </div>
        `;
      }).join('')}
    </div>
  `;
}

/* ============================================================================
   11. MODALS, INSPECT & SAVE / LOAD / OFFLINE PROGRESS
   ============================================================================ */
function openModal(title, bodyHtml, footerHtml) {
  document.getElementById('modal-title').textContent = title;
  document.getElementById('modal-body').innerHTML = bodyHtml;
  document.getElementById('modal-ftr').innerHTML = footerHtml;
  document.getElementById('modal-backdrop').classList.remove('hidden');
}

function closeModal() {
  document.getElementById('modal-backdrop').classList.add('hidden');
}

function inspectSnippet(snippetId) {
  const s = SNIPPET_MAP[snippetId];
  if (!s) return;
  const fam = FAMILIES[s.family];
  const owned = state.storage[s.id]?.count || 0;
  const lvl = state.storage[s.id]?.level || 1;
  openModal(
    `INSPECT // ${s.name.toUpperCase()}`,
    `<div style="display:flex;gap:8px;flex-wrap:wrap;">
       <span class="badge">Family: ${fam.name} (${fam.familyRarity})</span>
       <span class="badge tag-rar-${s.rarity}">Snippet Rarity: ${s.rarity}</span>
       <span class="badge">Owned: ${owned} (Lv.${lvl})</span>
     </div>
     <div class="card-code-box">${escapeHtml(s.code)}</div>
     <div><strong>Description:</strong> ${escapeHtml(s.desc)}</div>
     <div class="card-stats"><strong>Mechanics &amp; Bonus:</strong> ${escapeHtml(s.special)}</div>`,
    `<button class="btn btn-primary" onclick="closeModal()">CLOSE</button>`
  );
}

function saveGame(manual = false) {
  try {
    state.stats.lastSavedAt = Date.now();
    localStorage.setItem(SAVE_KEY, JSON.stringify(state));
    const el = document.getElementById('save-status');
    if (el) el.textContent = manual ? 'SAVED!' : 'AUTO-SAVED';
    if (manual) logTerminal('SYSTEM', 'Game progress saved to local storage.');
  } catch (e) {
    console.error('Save failed:', e);
  }
}

function loadGame() {
  try {
    const raw = localStorage.getItem(SAVE_KEY);
    if (!raw) return;
    const parsed = JSON.parse(raw);
    if (!parsed || typeof parsed !== 'object' || parsed.version !== SAVE_VERSION) return;

    const base = createDefaultState();
    state = {
      ...base,
      ...parsed,
      program: { ...base.program, ...(parsed.program || {}) },
      pity: { ...base.pity, ...(parsed.pity || {}) },
      buffs: { ...base.buffs, ...(parsed.buffs || {}) },
      timers: { ...base.timers, ...(parsed.timers || {}) },
      tutorial: { ...base.tutorial, ...(parsed.tutorial || {}) },
      stats: { ...base.stats, ...(parsed.stats || {}) }
    };

    // Ensure slot array matches current upgrade level
    const targetSlots = getMaxMainSlots();
    while (state.program.slots.length < targetSlots) state.program.slots.push(null);

    // Offline Progress Calculation (up to 8 hours)
    const elapsedSec = Math.max(0, (Date.now() - (state.stats.lastSavedAt || Date.now())) / 1000);
    if (elapsedSec >= 30 && state.program.running) {
      const cappedSec = Math.min(CONFIG.maxOfflineHours * 3600, elapsedSec);
      const analysis = analyzeProgram();
      if (analysis.valid && analysis.cps > 0) {
        const eff = Math.min(1.0, CONFIG.baseOfflineEfficiency + getPrestigeLevel('p_offline') * 0.05);
        const offlineCode = analysis.cps * cappedSec * eff;
        state.code += offlineCode;
        state.lifetimeOutput += offlineCode;

        const mins = Math.floor(cappedSec / 60);
        const hrs = Math.floor(mins / 60);
        const remMins = mins % 60;
        const timeStr = hrs > 0 ? `${hrs}h ${remMins}m` : `${remMins}m`;

        setTimeout(() => {
          openModal(
            'OFFLINE EXECUTION REPORT',
            `<div>Your automated program continued executing while you were away for <strong>${timeStr}</strong> (capped at ${CONFIG.maxOfflineHours}h).</div>
             <div class="card-stats">
               Offline Efficiency: <strong>${Math.round(eff * 100)}%</strong><br/>
               Base Rate: <strong>${fmt(analysis.cps)} Code/s</strong><br/>
               Total Offline Earnings: <strong style="color:var(--text-neon);">+${fmt(offlineCode)} Code</strong>
             </div>`,
            `<button class="btn btn-primary" onclick="closeModal()">RESUME SESSION</button>`
          );
        }, 250);
      }
    }
  } catch (e) {
    console.warn('Corrupted save ignored, starting fresh:', e);
  }
}

function openSaveModal() {
  const encoded = btoa(unescape(encodeURIComponent(JSON.stringify(state))));
  openModal(
    'SAVE BACKUP // EXPORT & IMPORT',
    `<div style="font-size:12px;color:var(--text-secondary);">Copy your backup string below or paste an exported save string to restore:</div>
     <textarea class="save-box" id="save-io-box">${encoded}</textarea>`,
    `<button class="btn" onclick="copySaveString()">COPY TO CLIPBOARD</button>
     <button class="btn btn-primary" onclick="importSaveString()">IMPORT SAVE</button>
     <button class="btn" onclick="closeModal()">CLOSE</button>`
  );
}

function copySaveString() {
  const box = document.getElementById('save-io-box');
  box.select();
  document.execCommand('copy');
  logTerminal('SYSTEM', 'Save string copied to clipboard.');
}

function importSaveString() {
  try {
    const raw = document.getElementById('save-io-box').value.trim();
    const json = decodeURIComponent(escape(atob(raw)));
    const parsed = JSON.parse(json);
    if (!parsed || parsed.version !== SAVE_VERSION) throw new Error('Invalid version');
    localStorage.setItem(SAVE_KEY, JSON.stringify(parsed));
    loadGame();
    closeModal();
    renderTutorialBanner();
    renderCurrentView();
    updateTopAndSidebar();
    logTerminal('SYSTEM', 'Save data imported successfully.');
  } catch (e) {
    alert('Invalid or corrupted save string.');
  }
}

function confirmHardReset() {
  openModal(
    'WARNING // HARD RESET',
    `<div style="color:var(--text-danger);">This will permanently wipe all Code, Snippets, Achievements, and Core Shards.</div>`,
    `<button class="btn" onclick="closeModal()">CANCEL</button>
     <button class="btn btn-danger" onclick="localStorage.removeItem('${SAVE_KEY}'); location.reload();">WIPE EVERYTHING</button>`
  );
}

/* ============================================================================
   12. BOOTSTRAP
   ============================================================================ */
loadGame();
logTerminal('SYSTEM', "CODE'CREMENTAL OS initialized. Ready for snippet compilation.");
renderTutorialBanner();
renderCurrentView();
updateTopAndSidebar();

setInterval(gameTick, CONFIG.tickMs);
setInterval(() => saveGame(false), CONFIG.autoSaveIntervalSec * 1000);
</script>
</body>
</html>
