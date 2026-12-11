<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CODE'CREMENTAL // SYS.OS</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    /* ==========================================================================
       1. DESIGN TOKENS & FUTURISTIC INDUSTRIAL WORKSTATION THEME
       ========================================================================== */
    :root {
      --bg-void: #040c0d;
      --bg-deep: #061112;
      --bg-base: #09181a;
      --bg-panel: #102126;
      --bg-panel-elevated: #152b31;
      --bg-panel-hover: #1b363e;
      --bg-inset: #050f11;

      --neon-green: #22e57b;
      --neon-green-bright: #4fffa0;
      --neon-green-dim: rgba(34, 229, 123, 0.16);
      --neon-green-border: rgba(34, 229, 123, 0.36);
      --neon-green-glow: 0 0 14px rgba(34, 229, 123, 0.25);

      --text-primary: #e0f5ef;
      --text-secondary: #92b6ae;
      --text-muted: #587c75;

      --status-running: #22e57b;
      --status-paused: #fbbf24;
      --status-inactive: #8fa8a3;
      --status-error: #fb7185;

      /* Rarity Palette */
      --rarity-common: #8fa8a3;
      --rarity-uncommon: #22e57b;
      --rarity-rare: #38bdf8;
      --rarity-epic: #c084fc;
      --rarity-legendary: #fbbf24;
      --rarity-mythic: #fb7185;

      --font-display: 'Rajdhani', sans-serif;
      --font-mono: 'JetBrains Mono', monospace;

      --radius-sm: 3px;
      --radius-md: 5px;
      --radius-lg: 8px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
      width: 100%;
      background-color: var(--bg-deep);
      color: var(--text-primary);
      font-family: var(--font-mono);
      font-size: 13px;
      line-height: 1.45;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    /* Subtle CRT Scanline & Engineering Grid Overlay */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 9998;
      background:
        linear-gradient(rgba(34, 229, 123, 0.025) 1px, transparent 1px),
        linear-gradient(90deg, rgba(34, 229, 123, 0.025) 1px, transparent 1px);
      background-size: 28px 28px;
    }

    body::after {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 9999;
      background: repeating-linear-gradient(
        0deg,
        rgba(0, 0, 0, 0.14) 0px,
        rgba(0, 0, 0, 0.14) 1px,
        transparent 1px,
        transparent 3px
      );
      opacity: 0.45;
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
      background: #1f3e46;
      border-radius: 3px;
      border: 1px solid rgba(34, 229, 123, 0.25);
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #2b5560;
    }

    /* ==========================================================================
       2. LAYOUT ARCHITECTURE (TOP BAR + NAV RAIL + WORKSPACE + TERMINAL)
       ========================================================================== */
    #app-shell {
      display: flex;
      flex-direction: column;
      height: 100vh;
      width: 100vw;
      overflow: hidden;
    }

    /* TOP STATUS BAR */
    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      min-height: 58px;
      padding: 6px 14px;
      background: linear-gradient(180deg, #13282e 0%, #0b191d 100%);
      border-bottom: 1px solid var(--neon-green);
      box-shadow: 0 2px 18px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(34, 229, 123, 0.2);
      z-index: 50;
      flex-shrink: 0;
    }

    .brand-block {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-shrink: 0;
    }

    .brand-led {
      width: 10px;
      height: 10px;
      border-radius: 2px;
      background: var(--neon-green);
      box-shadow: 0 0 10px var(--neon-green);
      animation: pulseLed 2.4s infinite ease-in-out;
    }

    @keyframes pulseLed {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.55; transform: scale(0.9); }
    }

    .brand-title {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 20px;
      letter-spacing: 1.5px;
      color: var(--neon-green-bright);
      text-shadow: 0 0 10px rgba(34, 229, 123, 0.35);
      line-height: 1;
    }

    .brand-sub {
      font-size: 10px;
      color: var(--text-muted);
      letter-spacing: 1px;
    }

    .telemetry-strip {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .stat-readout {
      background: var(--bg-inset);
      border: 1px solid var(--neon-green-border);
      border-radius: var(--radius-sm);
      padding: 4px 11px;
      min-width: 128px;
      position: relative;
      box-shadow: inset 0 1px 4px rgba(0, 0, 0, 0.7);
    }

    .stat-readout::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 3px;
      height: 100%;
      background: var(--neon-green);
    }

    .stat-readout.shards::before {
      background: var(--rarity-epic);
    }

    .stat-label {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.9px;
      color: var(--text-secondary);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
    }

    .stat-value {
      font-family: var(--font-display);
      font-size: 19px;
      font-weight: 700;
      color: var(--text-primary);
      letter-spacing: 0.5px;
      line-height: 1.15;
    }

    .stat-rate {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--neon-green);
      font-weight: 600;
    }

    /* Program Status & Execution Controls */
    .exec-cluster {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-shrink: 0;
    }

    .status-pill {
      display: flex;
      align-items: center;
      gap: 7px;
      padding: 5px 10px;
      background: var(--bg-inset);
      border: 1px solid var(--neon-green-border);
      border-radius: var(--radius-sm);
      cursor: pointer;
      position: relative;
      user-select: none;
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
    }

    .status-RUNNING .status-dot { background: var(--status-running); box-shadow: 0 0 8px var(--status-running); }
    .status-RUNNING .status-text { color: var(--status-running); }
    .status-PAUSED .status-dot { background: var(--status-paused); box-shadow: 0 0 8px var(--status-paused); }
    .status-PAUSED .status-text { color: var(--status-paused); }
    .status-INACTIVE .status-dot { background: var(--status-inactive); }
    .status-INACTIVE .status-text { color: var(--status-inactive); }
    .status-ERROR { border-color: var(--status-error); background: rgba(251, 113, 133, 0.1); }
    .status-ERROR .status-dot { background: var(--status-error); box-shadow: 0 0 8px var(--status-error); }
    .status-ERROR .status-text { color: var(--status-error); }

    .status-text {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 14px;
      letter-spacing: 1px;
    }

    .status-tooltip {
      display: none;
      position: absolute;
      top: calc(100% + 6px);
      right: 0;
      width: 280px;
      background: #0d1d22;
      border: 1px solid var(--neon-green);
      padding: 10px;
      border-radius: var(--radius-md);
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.85);
      z-index: 200;
      font-size: 11px;
      color: var(--text-primary);
    }
    .status-pill:hover .status-tooltip,
    .status-pill.show-tip .status-tooltip {
      display: block;
    }

    /* WORKSTATION BODY */
    .workstation-body {
      display: flex;
      flex: 1;
      min-height: 0;
      overflow: hidden;
      position: relative;
    }

    /* LEFT VERTICAL NAVIGATION RAIL */
    .nav-rail {
      width: 210px;
      background: linear-gradient(180deg, #0d1d22 0%, #081316 100%);
      border-right: 1px solid var(--neon-green-border);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 10px 8px;
      flex-shrink: 0;
      z-index: 30;
    }

    .nav-list {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .nav-btn {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      width: 100%;
      padding: 10px 10px;
      background: rgba(16, 33, 38, 0.65);
      border: 1px solid rgba(34, 229, 123, 0.16);
      border-radius: var(--radius-sm);
      color: var(--text-secondary);
      font-family: var(--font-display);
      font-size: 15px;
      font-weight: 600;
      letter-spacing: 0.6px;
      text-align: left;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .nav-btn:hover {
      background: var(--bg-panel-hover);
      border-color: rgba(34, 229, 123, 0.45);
      color: var(--text-primary);
    }

    .nav-btn.active {
      background: linear-gradient(90deg, rgba(34, 229, 123, 0.2) 0%, rgba(16, 33, 38, 0.95) 100%);
      border-color: var(--neon-green);
      color: var(--neon-green-bright);
      box-shadow: inset 3px 0 0 var(--neon-green), 0 0 12px rgba(34, 229, 123, 0.15);
    }

    .nav-btn-left {
      display: flex;
      align-items: center;
      gap: 9px;
      min-width: 0;
    }

    .nav-icon {
      width: 17px;
      height: 17px;
      flex-shrink: 0;
      stroke: currentColor;
    }

    .nav-badge {
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 700;
      padding: 1px 6px;
      border-radius: 2px;
      background: var(--bg-inset);
      border: 1px solid var(--neon-green-border);
      color: var(--neon-green);
      flex-shrink: 0;
    }

    .nav-badge.alert {
      background: rgba(34, 229, 123, 0.22);
      border-color: var(--neon-green);
      color: #fff;
    }

    .nav-footer-box {
      background: var(--bg-inset);
      border: 1px solid rgba(34, 229, 123, 0.2);
      border-radius: var(--radius-sm);
      padding: 8px;
      font-size: 11px;
      color: var(--text-secondary);
    }

    /* CENTER MAIN WORKSPACE */
    .main-workspace {
      flex: 1;
      min-width: 0;
      overflow-y: auto;
      padding: 14px 16px 28px 16px;
      background: radial-gradient(circle at 50% 0%, #0d2124 0%, #071315 75%);
    }

    .view-section {
      display: none;
      animation: viewFade 0.18s ease-out;
    }
    .view-section.active {
      display: block;
    }

    @keyframes viewFade {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* RIGHT TERMINAL PANEL */
    .terminal-panel {
      width: 340px;
      background: #060f11;
      border-left: 1px solid var(--neon-green-border);
      display: flex;
      flex-direction: column;
      flex-shrink: 0;
      z-index: 25;
    }

    .terminal-header {
      padding: 8px 10px;
      background: linear-gradient(180deg, #12262c 0%, #0b181b 100%);
      border-bottom: 1px solid var(--neon-green-border);
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .terminal-title-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
    }

    .terminal-title {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 14px;
      letter-spacing: 1px;
      color: var(--neon-green);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .terminal-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      align-items: center;
    }

    .term-filter-bar {
      display: flex;
      gap: 4px;
      align-items: center;
    }

    .terminal-feed {
      flex: 1;
      overflow-y: auto;
      padding: 8px 10px;
      font-family: var(--font-mono);
      font-size: 11.5px;
      line-height: 1.45;
      background: var(--bg-void);
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .term-line {
      word-break: break-word;
      padding: 2px 4px;
      border-radius: 2px;
      border-left: 2px solid transparent;
    }
    .term-line.anim {
      animation: termSlide 0.14s ease-out;
    }
    @keyframes termSlide {
      from { opacity: 0.4; transform: translateX(-4px); }
      to { opacity: 1; transform: translateX(0); }
    }

    .term-ts { color: #466963; font-size: 10px; margin-right: 4px; }
    .term-tag { font-weight: 700; margin-right: 5px; }
    .term-SYSTEM { color: #8fa8a3; }
    .term-PRINT { color: #4fffa0; }
    .term-LOOP { color: #38bdf8; }
    .term-FUNC { color: #c084fc; }
    .term-COND { color: #fbbf24; }
    .term-VAR { color: #2dd4bf; }
    .term-ARRAY { color: #818cf8; }
    .term-OUTPUT { color: #22e57b; background: rgba(34, 229, 123, 0.07); border-left-color: #22e57b; }
    .term-DROP { color: #fbbf24; background: rgba(251, 191, 36, 0.07); border-left-color: #fbbf24; }
    .term-WARN { color: #fb923c; }
    .term-ERROR { color: #fb7185; background: rgba(251, 113, 133, 0.1); border-left-color: #fb7185; }

    /* ==========================================================================
       3. INDUSTRIAL UI COMPONENTS (PANELS, BUTTONS, INPUTS, BADGES)
       ========================================================================== */
    .panel {
      background: var(--bg-panel);
      border: 1px solid var(--neon-green-border);
      border-radius: var(--radius-md);
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.04);
      margin-bottom: 14px;
      overflow: hidden;
    }

    .panel-header {
      background: linear-gradient(90deg, #173037 0%, #102227 100%);
      border-bottom: 1px solid rgba(34, 229, 123, 0.28);
      padding: 9px 13px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }

    .panel-title {
      font-family: var(--font-display);
      font-size: 16px;
      font-weight: 700;
      letter-spacing: 0.9px;
      text-transform: uppercase;
      color: var(--neon-green-bright);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .panel-body {
      padding: 12px 13px;
    }

    .btn {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 13px;
      letter-spacing: 0.7px;
      text-transform: uppercase;
      padding: 6px 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--neon-green-border);
      background: linear-gradient(180deg, #19343c 0%, #11242a 100%);
      color: var(--text-primary);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: all 0.13s ease;
      user-select: none;
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.06);
    }

    .btn:hover:not(:disabled) {
      border-color: var(--neon-green);
      background: linear-gradient(180deg, #20424c 0%, #162e35 100%);
      color: var(--neon-green-bright);
      box-shadow: 0 0 10px rgba(34, 229, 123, 0.22);
    }

    .btn:active:not(:disabled) {
      transform: translateY(1px);
    }

    .btn:disabled {
      opacity: 0.42;
      cursor: not-allowed;
    }

    .btn-primary {
      background: linear-gradient(180deg, #1d7a4a 0%, #135232 100%);
      border-color: var(--neon-green);
      color: #ffffff;
      text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
    }
    .btn-primary:hover:not(:disabled) {
      background: linear-gradient(180deg, #24965b 0%, #18663e 100%);
      box-shadow: 0 0 14px rgba(34, 229, 123, 0.4);
      color: #ffffff;
    }

    .btn-danger {
      background: linear-gradient(180deg, #5e1d2b 0%, #3d121c 100%);
      border-color: rgba(251, 113, 133, 0.55);
      color: #ffd6de;
    }
    .btn-danger:hover:not(:disabled) {
      border-color: #fb7185;
      background: linear-gradient(180deg, #782436 0%, #4d1623 100%);
      color: #ffffff;
    }

    .btn-amber {
      background: linear-gradient(180deg, #6b4c14 0%, #47320c 100%);
      border-color: rgba(251, 191, 36, 0.6);
      color: #fef3c7;
    }
    .btn-amber:hover:not(:disabled) {
      border-color: #fbbf24;
      color: #fff;
    }

    .btn-sm {
      font-size: 11.5px;
      padding: 4px 8px;
    }

    .btn-xs {
      font-size: 10.5px;
      padding: 2px 6px;
    }

    .input-ctrl, .select-ctrl {
      background: var(--bg-inset);
      border: 1px solid var(--neon-green-border);
      border-radius: var(--radius-sm);
      color: var(--text-primary);
      font-family: var(--font-mono);
      font-size: 12px;
      padding: 5px 9px;
      outline: none;
    }
    .input-ctrl:focus, .select-ctrl:focus {
      border-color: var(--neon-green);
      box-shadow: 0 0 8px rgba(34, 229, 123, 0.2);
    }

    /* Progress Bars */
    .progress-track {
      width: 100%;
      height: 8px;
      background: var(--bg-inset);
      border: 1px solid rgba(34, 229, 123, 0.28);
      border-radius: 2px;
      overflow: hidden;
      position: relative;
    }

    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #169c55, #22e57b);
      box-shadow: 0 0 8px rgba(34, 229, 123, 0.5);
      transition: width 0.12s linear;
    }

    /* Rarity Styling System */
    .rarity-Common { --r-color: var(--rarity-common); }
    .rarity-Uncommon { --r-color: var(--rarity-uncommon); }
    .rarity-Rare { --r-color: var(--rarity-rare); }
    .rarity-Epic { --r-color: var(--rarity-epic); }
    .rarity-Legendary { --r-color: var(--rarity-legendary); }
    .rarity-Mythic { --r-color: var(--rarity-mythic); }

    .rarity-badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.7px;
      text-transform: uppercase;
      padding: 1px 6px;
      border-radius: 2px;
      border: 1px solid var(--r-color);
      color: var(--r-color);
      background: rgba(0, 0, 0, 0.45);
    }

    .family-badge {
      display: inline-flex;
      align-items: center;
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.7px;
      text-transform: uppercase;
      padding: 1px 6px;
      border-radius: 2px;
      background: #0c1c21;
      border: 1px solid rgba(146, 182, 174, 0.35);
      color: #bfe3db;
    }

    /* ==========================================================================
       4. SNIPPET CARDS & VIEW-SPECIFIC STYLES
       ========================================================================== */
    .grid-cards {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(265px, 1fr));
      gap: 10px;
    }

    .snippet-card {
      background: linear-gradient(180deg, #13282e 0%, #0b181c 100%);
      border: 1px solid var(--r-color, var(--neon-green-border));
      border-left-width: 3px;
      border-radius: var(--radius-md);
      padding: 10px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 8px;
      position: relative;
      transition: transform 0.14s ease, box-shadow 0.14s ease;
    }

    .snippet-card:hover {
      transform: translateY(-1px);
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.55), 0 0 10px color-mix(in srgb, var(--r-color) 28%, transparent);
    }

    .snippet-card.rare-pop {
      animation: rareDropFlash 0.65s ease-out;
    }

    @keyframes rareDropFlash {
      0% { transform: scale(0.95); box-shadow: 0 0 26px var(--r-color); }
      60% { transform: scale(1.02); }
      100% { transform: scale(1); }
    }

    .code-box {
      background: var(--bg-void);
      border: 1px solid rgba(34, 229, 123, 0.22);
      border-radius: 3px;
      padding: 6px 8px;
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 600;
      color: var(--neon-green-bright);
      overflow-x: auto;
      white-space: nowrap;
    }

    /* Binary Decoder Deck */
    .binary-deck-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 8px;
    }

    .binary-chip {
      background: var(--bg-inset);
      border: 1px solid var(--r-color, var(--neon-green-border));
      border-radius: var(--radius-sm);
      padding: 8px 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    /* Program Builder Layout */
    .builder-layout {
      display: grid;
      grid-template-columns: 280px 1fr;
      gap: 12px;
      align-items: start;
    }

    .palette-list {
      display: flex;
      flex-direction: column;
      gap: 6px;
      max-height: 62vh;
      overflow-y: auto;
      padding-right: 2px;
    }

    .palette-item {
      background: var(--bg-inset);
      border: 1px solid var(--r-color, var(--neon-green-border));
      border-left-width: 3px;
      border-radius: var(--radius-sm);
      padding: 7px 9px;
      cursor: grab;
      transition: all 0.12s ease;
    }

    .palette-item:hover {
      background: #0d2226;
      border-color: var(--neon-green);
    }

    .palette-item.selected {
      outline: 2px solid var(--neon-green);
      background: rgba(34, 229, 123, 0.12);
    }

    .telemetry-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(135px, 1fr));
      gap: 8px;
      margin-bottom: 12px;
    }

    .tele-card {
      background: var(--bg-inset);
      border: 1px solid rgba(34, 229, 123, 0.25);
      border-radius: var(--radius-sm);
      padding: 7px 10px;
    }

    .tele-label {
      font-size: 10px;
      color: var(--text-secondary);
      text-transform: uppercase;
    }

    .tele-val {
      font-family: var(--font-display);
      font-size: 18px;
      font-weight: 700;
      color: var(--neon-green-bright);
    }

    /* Execution Slots */
    .exec-slots-container {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .prog-slot {
      background: linear-gradient(180deg, #12272d 0%, #0b191d 100%);
      border: 1px solid rgba(34, 229, 123, 0.35);
      border-radius: var(--radius-md);
      padding: 10px;
      position: relative;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .prog-slot.drag-over {
      border-color: var(--neon-green-bright);
      box-shadow: 0 0 14px rgba(34, 229, 123, 0.35);
    }

    .prog-slot.empty-slot {
      border-style: dashed;
      border-color: rgba(34, 229, 123, 0.3);
      background: rgba(5, 15, 17, 0.65);
      min-height: 68px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 6px;
      cursor: pointer;
    }

    .prog-slot.empty-slot:hover {
      border-color: var(--neon-green);
      background: rgba(34, 229, 123, 0.06);
    }

    .slot-modifiers {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 8px;
      padding-top: 8px;
      border-top: 1px dashed rgba(34, 229, 123, 0.22);
    }

    .mod-socket {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      font-size: 11px;
      padding: 3px 8px;
      border-radius: 3px;
      background: var(--bg-void);
      border: 1px dashed rgba(146, 182, 174, 0.38);
      color: var(--text-secondary);
      cursor: pointer;
    }

    .mod-socket.filled {
      border-style: solid;
      border-color: var(--r-color, var(--neon-green));
      color: var(--text-primary);
      background: rgba(16, 33, 38, 0.9);
    }

    .mod-socket.compatible-highlight {
      border-color: var(--neon-green-bright);
      background: rgba(34, 229, 123, 0.15);
      color: var(--neon-green-bright);
      animation: socketPulse 1.2s infinite;
    }

    @keyframes socketPulse {
      0%, 100% { box-shadow: 0 0 0 rgba(34, 229, 123, 0); }
      50% { box-shadow: 0 0 8px rgba(34, 229, 123, 0.45); }
    }

    .func-children-box {
      margin-top: 9px;
      margin-left: 14px;
      padding-left: 10px;
      border-left: 2px solid var(--rarity-rare);
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .child-slot-row {
      background: var(--bg-void);
      border: 1px solid rgba(56, 189, 248, 0.3);
      border-radius: 3px;
      padding: 6px 8px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    /* Modals & Tutorial Banner */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(2, 8, 9, 0.82);
      backdrop-filter: blur(3px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 500;
    }
    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: var(--bg-panel);
      border: 1px solid var(--neon-green);
      border-radius: var(--radius-md);
      max-width: 560px;
      width: 100%;
      max-height: 88vh;
      overflow-y: auto;
      box-shadow: 0 12px 40px rgba(0, 0, 0, 0.85), 0 0 24px rgba(34, 229, 123, 0.22);
    }

    .tutorial-banner {
      background: linear-gradient(90deg, rgba(34, 229, 123, 0.16) 0%, rgba(16, 33, 38, 0.96) 100%);
      border: 1px solid var(--neon-green);
      border-radius: var(--radius-md);
      padding: 10px 14px;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      box-shadow: 0 0 16px rgba(34, 229, 123, 0.15);
    }

    /* Toast Notifications */
    .toast-stack {
      position: fixed;
      bottom: 14px;
      right: 356px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      z-index: 400;
      pointer-events: none;
    }

    .toast-item {
      background: #0d2025;
      border: 1px solid var(--neon-green);
      border-left-width: 4px;
      color: var(--text-primary);
      padding: 8px 12px;
      border-radius: var(--radius-sm);
      font-size: 12px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.75);
      animation: toastIn 0.2s ease-out;
    }

    @keyframes toastIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Mobile Terminal Drawer Toggle */
    .mobile-term-toggle {
      display: none;
    }

    /* ==========================================================================
       5. RESPONSIVE ADAPTATION (TABLET & MOBILE)
       ========================================================================== */
    @media (max-width: 1120px) {
      .builder-layout {
        grid-template-columns: 1fr;
      }
      .terminal-panel {
        position: fixed;
        top: 58px;
        right: 0;
        bottom: 0;
        width: min(360px, 92vw);
        transform: translateX(100%);
        transition: transform 0.22s ease;
        box-shadow: -8px 0 30px rgba(0, 0, 0, 0.85);
      }
      .terminal-panel.mobile-open {
        transform: translateX(0);
      }
      .mobile-term-toggle {
        display: inline-flex;
      }
      .toast-stack {
        right: 14px;
      }
    }

    @media (max-width: 760px) {
      .top-bar {
        flex-wrap: wrap;
        padding: 6px 10px;
      }
      .telemetry-strip {
        order: 3;
        width: 100%;
        justify-content: space-between;
      }
      .stat-readout {
        flex: 1;
        min-width: 96px;
        padding: 4px 7px;
      }
      .stat-value {
        font-size: 15px;
      }
      .workstation-body {
        flex-direction: column;
      }
      .nav-rail {
        width: 100%;
        flex-direction: row;
        overflow-x: auto;
        border-right: none;
        border-bottom: 1px solid var(--neon-green-border);
        padding: 6px 8px;
        gap: 6px;
      }
      .nav-list {
        flex-direction: row;
        gap: 6px;
      }
      .nav-btn {
        white-space: nowrap;
        padding: 7px 10px;
        font-size: 13px;
      }
      .nav-footer-box {
        display: none;
      }
      .terminal-panel {
        top: 104px;
      }
    }
  </style>
</head>
<body>
  <div id="app-shell">
    <!-- ======================================================================
         TOP PERMANENT STATUS BAR
         ====================================================================== -->
    <header class="top-bar">
      <div class="brand-block">
        <div class="brand-led"></div>
        <div>
          <div class="brand-title">CODE'CREMENTAL</div>
          <div class="brand-sub">SYS.OS // KERNEL v2.6.4</div>
        </div>
      </div>

      <div class="telemetry-strip">
        <div class="stat-readout">
          <div class="stat-label">
            <span>CODE</span>
            <span class="stat-rate" id="top-cps">+0/s</span>
          </div>
          <div class="stat-value" id="top-code">0</div>
        </div>

        <div class="stat-readout">
          <div class="stat-label">
            <span>TOTAL OUTPUT</span>
            <span style="color:var(--text-muted);font-size:10px;" id="top-exec-count">0 EXEC</span>
          </div>
          <div class="stat-value" id="top-output">0</div>
        </div>

        <div class="stat-readout shards" id="top-shards-box" style="display:none;">
          <div class="stat-label">
            <span style="color:var(--rarity-epic);">CORE SHARDS</span>
            <span style="color:var(--rarity-epic);font-size:10px;" id="top-shard-bonus">+0%</span>
          </div>
          <div class="stat-value" style="color:var(--rarity-epic);" id="top-shards">0</div>
        </div>
      </div>

      <div class="exec-cluster">
        <div class="status-pill status-INACTIVE" id="program-status-pill" onclick="this.classList.toggle('show-tip')">
          <span class="status-dot"></span>
          <span class="status-text" id="program-status-text">INACTIVE</span>
          <div class="status-tooltip" id="program-status-tooltip">
            Program is currently inactive. Slot a Print snippet in Program Builder and press RUN.
          </div>
        </div>

        <button class="btn btn-primary btn-sm" id="btn-run-toggle" onclick="Game.toggleRun()">▶ RUN</button>
        <button class="btn btn-sm" id="btn-step-once" onclick="Game.stepProgram()" title="Execute one manual cycle">STEP</button>
        <button class="btn btn-sm mobile-term-toggle" onclick="UI.toggleMobileTerminal()">TERM</button>
      </div>
    </header>

    <!-- ======================================================================
         MAIN WORKSTATION BODY
         ====================================================================== -->
    <div class="workstation-body">
      <!-- LEFT VERTICAL NAVIGATION RAIL -->
      <aside class="nav-rail">
        <nav class="nav-list" id="main-nav">
          <button class="nav-btn active" data-view="incoming" onclick="UI.switchView('incoming')">
            <span class="nav-btn-left">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
              <span>Incoming Code</span>
            </span>
            <span class="nav-badge" id="badge-incoming">0/4</span>
          </button>

          <button class="nav-btn" data-view="storage" onclick="UI.switchView('storage')">
            <span class="nav-btn-left">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke-width="2"><ellipse cx="12" cy="5" rx="9" ry="3"/><path d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"/><path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"/></svg>
              <span>Storage</span>
            </span>
            <span class="nav-badge" id="badge-storage">1</span>
          </button>

          <button class="nav-btn" data-view="builder" onclick="UI.switchView('builder')">
            <span class="nav-btn-left">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke-width="2"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
              <span>Program Builder</span>
            </span>
            <span class="nav-badge" id="badge-builder">0/2</span>
          </button>

          <button class="nav-btn" data-view="upgrades" onclick="UI.switchView('upgrades')">
            <span class="nav-btn-left">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke-width="2"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
              <span>Upgrades</span>
            </span>
            <span class="nav-badge" id="badge-upgrades">0</span>
          </button>

          <button class="nav-btn" data-view="recompile" onclick="UI.switchView('recompile')">
            <span class="nav-btn-left">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke-width="2"><polyline points="23 4 23 10 17 10"/><polyline points="1 20 1 14 7 14"/><path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"/></svg>
              <span>Recompile</span>
            </span>
            <span class="nav-badge" id="badge-recompile">LOCK</span>
          </button>

          <button class="nav-btn" data-view="codex" onclick="UI.switchView('codex')">
            <span class="nav-btn-left">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke-width="2"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>
              <span>Codex & Feats</span>
            </span>
            <span class="nav-badge" id="badge-codex">0%</span>
          </button>

          <button class="nav-btn" data-view="system" onclick="UI.switchView('system')">
            <span class="nav-btn-left">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
              <span>System</span>
            </span>
          </button>
        </nav>

        <div class="nav-footer-box">
          <div style="display:flex;justify-content:space-between;margin-bottom:4px;">
            <span>UNLOCKED FAMILIES</span>
            <strong style="color:var(--neon-green);" id="nav-family-count">2 / 7</strong>
          </div>
          <div style="display:flex;justify-content:space-between;">
            <span>CYCLE PROGRESS</span>
            <strong style="color:var(--neon-green);" id="nav-cycle-pct">0%</strong>
          </div>
          <div class="progress-track" style="margin-top:4px;height:5px;">
            <div class="progress-fill" id="nav-cycle-bar" style="width:0%;"></div>
          </div>
        </div>
      </aside>

      <!-- CENTER MAIN WORKSPACE -->
      <main class="main-workspace" id="main-workspace">
        <!-- INTERACTIVE TUTORIAL BANNER -->
        <div class="tutorial-banner" id="tutorial-banner" style="display:none;">
          <div style="flex:1;min-width:220px;">
            <div style="font-family:var(--font-display);font-weight:700;color:var(--neon-green-bright);font-size:14px;letter-spacing:0.6px;" id="tut-step-title">
              TUTORIAL [1/8] // INITIALIZING
            </div>
            <div style="font-size:12px;color:var(--text-primary);margin-top:2px;" id="tut-step-desc">
              Collect incoming Binary packets to begin generating Code.
            </div>
          </div>
          <div style="display:flex;gap:6px;align-items:center;">
            <button class="btn btn-sm btn-primary" id="tut-action-btn" onclick="Tutorial.goToTarget()" style="display:none;">GO TO VIEW</button>
            <button class="btn btn-xs" onclick="Tutorial.skip()">SKIP TUTORIAL</button>
          </div>
        </div>

        <!-- VIEW 1: INCOMING CODE & BINARY DECODER -->
        <section class="view-section active" id="view-incoming"></section>

        <!-- VIEW 2: STORAGE -->
        <section class="view-section" id="view-storage"></section>

        <!-- VIEW 3: PROGRAM BUILDER -->
        <section class="view-section" id="view-builder"></section>

        <!-- VIEW 4: UPGRADES & FAMILY UNLOCKS -->
        <section class="view-section" id="view-upgrades"></section>

        <!-- VIEW 5: RECOMPILE (PRESTIGE) -->
        <section class="view-section" id="view-recompile"></section>

        <!-- VIEW 6: CODEX & ACHIEVEMENTS -->
        <section class="view-section" id="view-codex"></section>

        <!-- VIEW 7: SYSTEM & SAVE MANAGEMENT -->
        <section class="view-section" id="view-system"></section>
      </main>

      <!-- RIGHT DEDICATED TERMINAL PANEL -->
      <aside class="terminal-panel" id="terminal-panel">
        <div class="terminal-header">
          <div class="terminal-title-row">
            <div class="terminal-title">
              <span style="color:var(--neon-green);">●</span> SYS_TERMINAL.OUT
            </div>
            <div class="terminal-controls">
              <button class="btn btn-xs" id="btn-term-scroll" onclick="Terminal.toggleAutoScroll()" title="Toggle auto-scroll">AUTO: ON</button>
              <button class="btn btn-xs" id="btn-term-anim" onclick="Terminal.toggleAnim()" title="Toggle log animations">ANIM: ON</button>
              <button class="btn btn-xs" onclick="Terminal.clear()">CLEAR</button>
              <button class="btn btn-xs mobile-term-toggle" onclick="UI.toggleMobileTerminal()">✕</button>
            </div>
          </div>
          <div class="term-filter-bar">
            <select class="select-ctrl" id="term-filter-select" onchange="Terminal.setFilter(this.value)" style="padding:3px 6px;font-size:11px;">
              <option value="ALL">ALL LOGS</option>
              <option value="OUTPUT">OUTPUT ONLY</option>
              <option value="EXEC">EXECUTION</option>
              <option value="EVENTS">DROPS & SYS</option>
              <option value="ERROR">ERRORS</option>
            </select>
            <input type="text" class="input-ctrl" id="term-search-input" oninput="Terminal.setSearch(this.value)" placeholder="Filter logs..." style="flex:1;padding:3px 7px;font-size:11px;" />
          </div>
        </div>
        <div class="terminal-feed" id="terminal-feed"></div>
      </aside>
    </div>
  </div>

  <!-- TOAST NOTIFICATION STACK -->
  <div class="toast-stack" id="toast-stack"></div>

  <!-- UNIVERSAL MODAL -->
  <div class="modal-backdrop" id="universal-modal" onclick="if(event.target===this) UI.closeModal()">
    <div class="modal-box">
      <div class="panel-header">
        <div class="panel-title" id="modal-title">SYSTEM NOTICE</div>
        <button class="btn btn-xs" onclick="UI.closeModal()">✕</button>
      </div>
      <div class="panel-body" id="modal-body"></div>
    </div>
  </div>

  <script>
    /* ==========================================================================
       MODULE 1: CENTRALIZED GAME BALANCE & DATA CONFIGURATION (GAME_CONFIG)
       ========================================================================== */
    const GAME_CONFIG = {
      SAVE_KEY: "codecremental_save_v1",
      SAVE_VERSION: 1,
      TICK_RATE_MS: 100,
      AUTO_SAVE_INTERVAL_SEC: 15,
      OFFLINE_MAX_SECONDS: 8 * 3600, // 8 hours cap
      OFFLINE_BASE_EFFICIENCY: 0.70, // 70% offline efficiency
      TERMINAL_MAX_LINES: 150,

      // Base Program Execution & Discovery Parameters
      BASE_CYCLE_TIME: 2.0,          // Seconds per execution cycle
      MIN_CYCLE_TIME: 0.25,          // Minimum cycle cap
      BASE_CPU_CAPACITY: 10,         // Base CPU load limit
      BASE_PROGRAM_SLOTS: 2,         // Base top-level slots
      BASE_SPAWN_INTERVAL: 5.5,      // Seconds per incoming snippet
      BASE_QUEUE_MAX: 4,             // Max incoming buffer size

      // Pity System Thresholds (guaranteed drop if counter reaches max)
      PITY_RARE_THRESHOLD: 12,
      PITY_EPIC_THRESHOLD: 35,

      // Recompile (Prestige) Milestone & Formula
      RECOMPILE_UNLOCK_OUTPUT: 25000,
      SHARD_BONUS_PER_SHARD: 0.15,   // +15% global output per Core Shard

      // Rarity Metadata & Drop Weights
      RARITIES: {
        Common:    { order: 1, weight: 52.0, mult: 1.0,  salvage: 3,   color: "#8fa8a3" },
        Uncommon:  { order: 2, weight: 27.0, mult: 1.35, salvage: 8,   color: "#22e57b" },
        Rare:      { order: 3, weight: 13.0, mult: 1.85, salvage: 22,  color: "#38bdf8" },
        Epic:      { order: 4, weight: 5.5,  mult: 2.6,  salvage: 65,  color: "#c084fc" },
        Legendary: { order: 5, weight: 2.0,  mult: 3.8,  salvage: 200, color: "#fbbf24" },
        Mythic:    { order: 6, weight: 0.5,  mult: 5.5,  salvage: 650, color: "#fb7185" }
      },

      // Family Metadata, Spawn Weights & Progressive Unlock Costs
      FAMILIES: {
        BINARY: {
          name: "BINARY",
          rarity: "Common",
          spawnWeight: 38,
          unlockCost: 0,
          unlockedAtStart: true,
          tagline: "Raw binary packets decoded manually or automatically into spendable Code."
        },
        PRINT: {
          name: "PRINT",
          rarity: "Common",
          spawnWeight: 34,
          unlockCost: 0,
          unlockedAtStart: true,
          tagline: "Core production statements that emit Code every execution cycle."
        },
        LOOP: {
          name: "LOOP",
          rarity: "Uncommon",
          spawnWeight: 18,
          unlockCost: 60,
          unlockedAtStart: false,
          tagline: "Repeats an attached Print, Function, or Array operation multiple times per cycle."
        },
        FUNCTION: {
          name: "FUNCTION",
          rarity: "Rare",
          spawnWeight: 13,
          unlockCost: 350,
          unlockedAtStart: false,
          tagline: "Encapsulates multiple internal snippets into a single boosted subroutine."
        },
        CONDITION: {
          name: "CONDITION",
          rarity: "Rare",
          spawnWeight: 11,
          unlockCost: 1400,
          unlockedAtStart: false,
          tagline: "Evaluates runtime state and triggers conditional bursts when requirements are met."
        },
        VARIABLE: {
          name: "VARIABLE",
          rarity: "Epic",
          spawnWeight: 8,
          unlockCost: 5500,
          unlockedAtStart: false,
          tagline: "Stores dynamic numeric multipliers that scale across execution cycles."
        },
        ARRAY: {
          name: "ARRAY",
          rarity: "Epic",
          spawnWeight: 7,
          unlockCost: 18000,
          unlockedAtStart: false,
          tagline: "Ordered collections iterated by Prints and Loops for multi-element synergy."
        }
      },

      // Snippet Upgrade Cost Formula (Duplicates + Code)
      getSnippetUpgradeCost(snippetDef, currentLevel) {
        const dupReq = Math.max(1, Math.floor(1 + currentLevel * 0.85));
        const rarityMult = this.RARITIES[snippetDef.rarity].mult;
        const codeReq = Math.floor(15 * Math.pow(1.65, currentLevel - 1) * rarityMult);
        return { duplicates: dupReq, code: codeReq };
      },

      // Snippet Level Scaling Multiplier
      getSnippetLevelMultiplier(level) {
        return 1 + (level - 1) * 0.25;
      }
    };

    /* ==========================================================================
       MODULE 2: COMPLETE SNIPPET CATALOG (7 FAMILIES, 38 UNIQUE SNIPPETS)
       ========================================================================== */
    const SNIPPET_CATALOG = [
      // ---------------- BINARY FAMILY (7 Variants) ----------------
      {
        id: "bin_0", family: "BINARY", rarity: "Common",
        name: "Bit Zero", code: "0b0",
        baseValue: 3, cpuCost: 0,
        desc: "Minimal signal bit. Decode in Incoming Code to extract initial Code.",
        passive: "Quick-decode packet (+3 base Code)."
      },
      {
        id: "bin_1", family: "BINARY", rarity: "Common",
        name: "Bit One", code: "0b1",
        baseValue: 6, cpuCost: 0,
        desc: "Active high-state bit containing clean compiled energy.",
        passive: "Standard binary payload (+6 base Code)."
      },
      {
        id: "bin_10", family: "BINARY", rarity: "Uncommon",
        name: "Dual Nibble", code: "0b10",
        baseValue: 16, cpuCost: 0,
        desc: "Two-bit register packet with improved Code density.",
        passive: "Yields +16 base Code when decoded."
      },
      {
        id: "bin_101", family: "BINARY", rarity: "Rare",
        name: "Parity Frame", code: "0b101",
        baseValue: 45, cpuCost: 0,
        desc: "Alternating bit frame packed with compressed instructions.",
        passive: "Also grants +5% spawn progress when decoded."
      },
      {
        id: "bin_10011", family: "BINARY", rarity: "Epic",
        name: "Prime Byte", code: "0b10011",
        baseValue: 140, cpuCost: 0,
        desc: "High-entropy prime sequence yielding substantial Code.",
        passive: "Yields +140 base Code and advances pity counters by +1."
      },
      {
        id: "bin_11010110", family: "BINARY", rarity: "Legendary",
        name: "Octet Core", code: "0b11010110",
        baseValue: 500, cpuCost: 0,
        desc: "Full 8-bit sovereign packet forged deep in the bus.",
        passive: "Yields +500 base Code on decode."
      },
      {
        id: "bin_mythic", family: "BINARY", rarity: "Mythic",
        name: "Quantum Word", code: "0b101101110010",
        baseValue: 2000, cpuCost: 0,
        desc: "Superpositioned 12-bit word radiating pure computational yield.",
        passive: "Yields +2,000 base Code and triggers an instant bonus spawn."
      },

      // ---------------- PRINT FAMILY (7 Variants) ----------------
      {
        id: "prt_hello", family: "PRINT", rarity: "Common",
        name: "Hello World", code: 'print("Hello World")',
        baseOutput: 2, cpuCost: 2,
        passiveType: "none",
        desc: "The foundational output instruction. Reliable and lightweight.",
        passive: "Generates base Code every execution cycle."
      },
      {
        id: "prt_code", family: "PRINT", rarity: "Common",
        name: "Emit Code", code: 'print("Code")',
        baseOutput: 3.5, cpuCost: 2,
        passiveType: "unique_print_bonus",
        desc: "Direct stream output optimized for multi-print programs.",
        passive: "+15% output per unique PRINT snippet in your program."
      },
      {
        id: "prt_online", family: "PRINT", rarity: "Uncommon",
        name: "System Online", code: 'print("System Online")',
        baseOutput: 7, cpuCost: 3,
        passiveType: "burst_4",
        desc: "Periodic telemetry pulse that surges every 4th execution.",
        passive: "Every 4th cycle emits 2.5x output."
      },
      {
        id: "prt_hex", family: "PRINT", rarity: "Rare",
        name: "Hex Init", code: 'print("0xFF_INIT")',
        baseOutput: 16, cpuCost: 4,
        passiveType: "func_synergy",
        desc: "Low-level register dump built for modular subroutines.",
        passive: "+55% output when executed inside a FUNCTION."
      },
      {
        id: "prt_echo", family: "PRINT", rarity: "Epic",
        name: "Echo Pulse", code: 'print("Echo::Pulse")',
        baseOutput: 38, cpuCost: 5,
        passiveType: "var_synergy",
        desc: "Resonates strongly with stored Variable registers.",
        passive: "+50% bonus effectiveness from attached VARIABLEs."
      },
      {
        id: "prt_kernel", family: "PRINT", rarity: "Legendary",
        name: "Kernel Sync", code: 'print("Kernel_Sync")',
        baseOutput: 95, cpuCost: 6,
        passiveType: "family_diversity",
        desc: "Synchronizes across all active programming paradigms.",
        passive: "+25% output for every distinct family in the program."
      },
      {
        id: "prt_singularity", family: "PRINT", rarity: "Mythic",
        name: "Singularity Stream", code: 'print("SINGULARITY")',
        baseOutput: 260, cpuCost: 8,
        passiveType: "omni_burst",
        desc: "Collapsed infinite-density instruction stream.",
        passive: "+35% output per distinct family AND 2x output every 3rd cycle."
      },

      // ---------------- LOOP FAMILY (6 Variants) ----------------
      {
        id: "loop_2", family: "LOOP", rarity: "Common",
        name: "Loop x2", code: "for (i=0; i<2; i++)",
        repeatCount: 2, cpuCost: 2, cycleTimeAdd: 0.15,
        desc: "Repeats the attached slot operation twice per cycle.",
        passive: "2x repetitions (+0.15s cycle overhead)."
      },
      {
        id: "loop_3", family: "LOOP", rarity: "Uncommon",
        name: "Loop x3", code: "for (i=0; i<3; i++)",
        repeatCount: 3, cpuCost: 3, cycleTimeAdd: 0.25,
        desc: "Triples execution passes on a single program slot.",
        passive: "3x repetitions (+0.25s cycle overhead)."
      },
      {
        id: "loop_5", family: "LOOP", rarity: "Rare",
        name: "Loop x5", code: "for (i=0; i<5; i++)",
        repeatCount: 5, cpuCost: 5, cycleTimeAdd: 0.45,
        desc: "High-throughput 5-pass iterator block.",
        passive: "5x repetitions (+10% bonus when paired with an ARRAY)."
      },
      {
        id: "loop_8", family: "LOOP", rarity: "Epic",
        name: "Loop x8", code: "for (i=0; i<8; i++)",
        repeatCount: 8, cpuCost: 7, cycleTimeAdd: 0.70,
        desc: "Unrolled 8-cycle vector loop for heavy production.",
        passive: "8x repetitions (+20% bonus when paired with an ARRAY)."
      },
      {
        id: "loop_12", family: "LOOP", rarity: "Legendary",
        name: "Loop x12", code: "while (cycles < 12)",
        repeatCount: 12, cpuCost: 10, cycleTimeAdd: 0.95,
        desc: "Industrial twelve-pass execution turbine.",
        passive: "12x repetitions (+30% bonus when paired with an ARRAY)."
      },
      {
        id: "loop_25", family: "LOOP", rarity: "Mythic",
        name: "Hyper Loop x25", code: "unroll<25>::exec()",
        repeatCount: 25, cpuCost: 15, cycleTimeAdd: 1.40,
        desc: "Massively parallelized 25-iteration execution matrix.",
        passive: "25x repetitions (+50% bonus when paired with an ARRAY)."
      },

      // ---------------- FUNCTION FAMILY (5 Variants) ----------------
      {
        id: "fn_main", family: "FUNCTION", rarity: "Common",
        name: "Main Routine", code: "fn main() { ... }",
        internalSlots: 2, outputMult: 1.20, speedBonus: 0.0, diversityBonus: 0, cpuCost: 2,
        desc: "Groups 2 snippets into a clean reusable execution block.",
        passive: "2 internal slots, +20% output to contained snippets."
      },
      {
        id: "fn_batch", family: "FUNCTION", rarity: "Uncommon",
        name: "Batch Exec", code: "fn batch_exec() { ... }",
        internalSlots: 3, outputMult: 1.30, speedBonus: 0.10, diversityBonus: 0, cpuCost: 3,
        desc: "Bundles 3 snippets with streamlined call overhead.",
        passive: "3 internal slots, +30% output, -10% cycle time."
      },
      {
        id: "fn_modular", family: "FUNCTION", rarity: "Rare",
        name: "Modular Core", code: "fn modular_core() { ... }",
        internalSlots: 3, outputMult: 1.35, speedBonus: 0.10, diversityBonus: 0.20, cpuCost: 4,
        desc: "Rewards combining diverse snippet families inside one module.",
        passive: "3 slots, +35% output, +20% per distinct family inside."
      },
      {
        id: "fn_hyper", family: "FUNCTION", rarity: "Epic",
        name: "Hyper Routine", code: "fn hyper_routine() { ... }",
        internalSlots: 4, outputMult: 1.55, speedBonus: 0.15, diversityBonus: 0.15, cpuCost: 5,
        desc: "4-slot high-efficiency subroutine with inline caching.",
        passive: "4 slots, +55% output, -15% cycle time."
      },
      {
        id: "fn_omni", family: "FUNCTION", rarity: "Legendary",
        name: "Omni Kernel", code: "fn omni_kernel() { ... }",
        internalSlots: 5, outputMult: 1.90, speedBonus: 0.22, diversityBonus: 0.25, cpuCost: 6,
        desc: "5-slot architectural powerhouse for endgame architectures.",
        passive: "5 slots, +90% output, -22% cycle time, +25%/family."
      },

      // ---------------- CONDITION FAMILY (5 Variants) ----------------
      {
        id: "cond_mod5", family: "CONDITION", rarity: "Common",
        name: "Fifth Pulse", code: "if (exec % 5 == 0)",
        condType: "every_5", bonusMult: 3.5, cpuCost: 1,
        desc: "Triggers a high-voltage burst on every 5th execution.",
        passive: "On every 5th cycle: 3.5x slot output."
      },
      {
        id: "cond_fam3", family: "CONDITION", rarity: "Uncommon",
        name: "Tri-Paradigm", code: "if (families >= 3)",
        condType: "families_3", bonusMult: 1.65, cpuCost: 2,
        desc: "Activates when at least 3 distinct families exist in the program.",
        passive: "When 3+ families active: +65% slot output."
      },
      {
        id: "cond_cpu", family: "CONDITION", rarity: "Rare",
        name: "Thermal Headroom", code: "if (cpu_load <= 75%)",
        condType: "cpu_headroom", bonusMult: 1.75, cpuCost: 1,
        desc: "Overclocks the slot whenever CPU usage stays at or below 75%.",
        passive: "When CPU load <= 75%: +75% slot output."
      },
      {
        id: "cond_var", family: "CONDITION", rarity: "Epic",
        name: "Threshold Gate", code: "if (var >= 2.5)",
        condType: "var_threshold", bonusMult: 2.25, cpuCost: 2,
        desc: "Checks if an attached Variable has reached 2.5 or higher.",
        passive: "When attached Variable >= 2.5: 2.25x slot output."
      },
      {
        id: "cond_array", family: "CONDITION", rarity: "Legendary",
        name: "Vector Lock", code: "if (array.len >= 3)",
        condType: "has_array", bonusMult: 2.60, cpuCost: 2,
        desc: "Unleashes massive amplification when an Array of 3+ items is attached.",
        passive: "When Array (3+ items) attached: 2.6x slot output."
      },

      // ---------------- VARIABLE FAMILY (4 Variants) ----------------
      {
        id: "var_mult", family: "VARIABLE", rarity: "Common",
        name: "Static Multiplier", code: "let mult = 2.0",
        varMode: "static", baseVal: 2.0, growth: 0, maxVal: 2.0, cpuCost: 2,
        desc: "Provides a steady 2.0x multiplier to its connected slot.",
        passive: "Constant 2.0x multiplier (scales with snippet level)."
      },
      {
        id: "var_ramp", family: "VARIABLE", rarity: "Rare",
        name: "Accumulator Ramp", code: "let ramp += 0.15",
        varMode: "ramp", baseVal: 1.2, growth: 0.15, maxVal: 4.5, cpuCost: 3,
        desc: "Increments by +0.15 after every execution up to a cap.",
        passive: "Grows +0.15/exec up to 4.5x (+25% bonus at max cap)."
      },
      {
        id: "var_uptime", family: "VARIABLE", rarity: "Epic",
        name: "Uptime Capacitor", code: "let charge = f(t)",
        varMode: "uptime", baseVal: 1.5, growth: 0.05, maxVal: 6.0, cpuCost: 3,
        desc: "Charges continuously while the program stays running.",
        passive: "Scales from 1.5x up to 6.0x with continuous runtime."
      },
      {
        id: "var_resonance", family: "VARIABLE", rarity: "Legendary",
        name: "Level Resonance", code: "let res = sum(lv)",
        varMode: "levels", baseVal: 1.8, growth: 0.12, maxVal: 10.0, cpuCost: 4,
        desc: "Derives multiplier power from total snippet levels in your program.",
        passive: "+0.12x per total snippet level active in Program Builder."
      },

      // ---------------- ARRAY FAMILY (4 Variants) ----------------
      {
        id: "arr_hello", family: "ARRAY", rarity: "Uncommon",
        name: "Greeting Vector", code: '["Hello", "World", "!"]',
        items: ["Hello", "World", "!"], itemBonus: 0.30, cpuCost: 2,
        desc: "3-element string array that cycles entries on each execution.",
        passive: "+30% per element (+90% total); extra +25% on final element."
      },
      {
        id: "arr_pow2", family: "ARRAY", rarity: "Rare",
        name: "Binary Powers", code: "[1, 2, 4, 8]",
        items: ["1", "2", "4", "8"], itemBonus: 0.35, cpuCost: 3,
        desc: "4-element geometric array amplifying Loops and Prints.",
        passive: "+35% per element (+140% total) & boosts Loop synergy."
      },
      {
        id: "arr_sys", family: "ARRAY", rarity: "Epic",
        name: "Subsystem Bus", code: '["SYS","MEM","CPU","NET","IO"]',
        items: ["SYS", "MEM", "CPU", "NET", "IO"], itemBonus: 0.40, cpuCost: 4,
        desc: "5-channel hardware bus array with high throughput scaling.",
        passive: "+40% per element (+200% total) & reduces slot CPU by 1."
      },
      {
        id: "arr_omega", family: "ARRAY", rarity: "Mythic",
        name: "Alpha-Omega Tensor", code: '["ALPHA", "OMEGA"]',
        items: ["ALPHA", "OMEGA"], itemBonus: 0.85, cpuCost: 4,
        desc: "Dual-state singularity tensor alternating massive output surges.",
        passive: "+170% base array boost; OMEGA step deals 2.5x output."
      }
    ];

    const SNIPPET_MAP = Object.fromEntries(SNIPPET_CATALOG.map(s => [s.id, s]));

    /* ==========================================================================
       MODULE 3: UPGRADES, CORE SHARD UPGRADES & ACHIEVEMENTS DEFINITIONS
       ========================================================================== */
    const UPGRADE_CATALOG = [
      // PROCESSOR
      {
        id: "cpu_clock", category: "Processor", name: "Clock Frequency",
        desc: "Reduces base execution cycle time by 8% per level.",
        maxLevel: 25, baseCost: 15, costScale: 1.55,
        effectText: (lv) => `-${Math.round((1 - Math.pow(0.92, lv)) * 100)}% cycle time`
      },
      {
        id: "cpu_cap", category: "Processor", name: "CPU Bus Capacity",
        desc: "Increases maximum program CPU load capacity by +4 per level.",
        maxLevel: 20, baseCost: 25, costScale: 1.65,
        effectText: (lv) => `+${lv * 4} Max CPU`
      },
      {
        id: "prog_slots", category: "Processor", name: "Execution Threads",
        desc: "Unlocks an additional top-level Program Builder slot.",
        maxLevel: 6, baseCost: 80, costScale: 3.2,
        effectText: (lv) => `${GAME_CONFIG.BASE_PROGRAM_SLOTS + lv} Top-Level Slots`
      },
      {
        id: "exec_eff", category: "Processor", name: "Pipeline Efficiency",
        desc: "Boosts overall program execution output by +18% per level.",
        maxLevel: 30, baseCost: 40, costScale: 1.6,
        effectText: (lv) => `+${lv * 18}% Execution Output`
      },

      // DISCOVERY
      {
        id: "disc_rate", category: "Discovery", name: "Packet Receiver",
        desc: "Increases Incoming Code discovery frequency by 10% per level.",
        maxLevel: 20, baseCost: 20, costScale: 1.55,
        effectText: (lv) => `${(GAME_CONFIG.BASE_SPAWN_INTERVAL * Math.pow(0.90, lv)).toFixed(2)}s spawn interval`
      },
      {
        id: "disc_queue", category: "Discovery", name: "Buffer Memory",
        desc: "Expands Incoming Code queue capacity by +1 slot per level.",
        maxLevel: 8, baseCost: 35, costScale: 1.9,
        effectText: (lv) => `${GAME_CONFIG.BASE_QUEUE_MAX + lv} Max Queue`
      },
      {
        id: "disc_luck", category: "Discovery", name: "Heuristic Filter",
        desc: "Improves Rare, Epic, Legendary & Mythic snippet drop weights.",
        maxLevel: 15, baseCost: 90, costScale: 1.85,
        effectText: (lv) => `+${lv * 15}% Rare+ Drop Weight`
      },
      {
        id: "disc_pity", category: "Discovery", name: "Pity Calibrator",
        desc: "Reduces Rare and Epic pity guarantee thresholds by 1 per level.",
        maxLevel: 6, baseCost: 180, costScale: 2.2,
        effectText: (lv) => `-${lv} Pity Threshold`
      },

      // PRODUCTION
      {
        id: "prod_global", category: "Production", name: "Compiler Optimization",
        desc: "Multiplies all Code generated from every source by +22% per level.",
        maxLevel: 35, baseCost: 30, costScale: 1.62,
        effectText: (lv) => `x${(1 + lv * 0.22).toFixed(2)} Global Code`
      },
      {
        id: "prod_print", category: "Production", name: "Stdout Amplifier",
        desc: "Increases base output of all PRINT snippets by +25% per level.",
        maxLevel: 25, baseCost: 45, costScale: 1.68,
        effectText: (lv) => `+${lv * 25}% PRINT Power`
      },
      {
        id: "prod_binary", category: "Production", name: "Bit Extractor",
        desc: "Increases Code earned from decoding BINARY snippets by +35% per level.",
        maxLevel: 20, baseCost: 18, costScale: 1.5,
        effectText: (lv) => `+${lv * 35}% Binary Yield`
      },
      {
        id: "prod_synergy", category: "Production", name: "Cross-Family Bus",
        desc: "Grants +8% program output per distinct family active in Program Builder.",
        maxLevel: 15, baseCost: 150, costScale: 2.0,
        effectText: (lv) => `+${lv * 8}% per Active Family`
      },

      // AUTOMATION
      {
        id: "auto_decode", category: "Automation", name: "Auto-Decoder Daemon",
        desc: "Automatically decodes collected BINARY packets into Code every second.",
        maxLevel: 1, baseCost: 120, costScale: 1,
        effectText: (lv) => lv > 0 ? "ACTIVE (100% Auto-Decode)" : "Offline"
      },
      {
        id: "auto_collect", category: "Automation", name: "Auto-Downloader Daemon",
        desc: "Automatically downloads Incoming Code snippets when queue is >= 50% full.",
        maxLevel: 1, baseCost: 300, costScale: 1,
        effectText: (lv) => lv > 0 ? "ACTIVE (Auto-Download)" : "Offline"
      },
      {
        id: "auto_salvage", category: "Automation", name: "Smart Garbage Collector",
        desc: "Automatically salvages excess Common duplicates (above 15 copies) for Code.",
        maxLevel: 1, baseCost: 950, costScale: 1,
        effectText: (lv) => lv > 0 ? "ACTIVE (Auto-Salvage >15)" : "Offline"
      },
      {
        id: "auto_buy", category: "Automation", name: "Auto-Tuner Script",
        desc: "Automatically purchases affordable Processor & Production upgrades when toggle is enabled.",
        maxLevel: 1, baseCost: 3200, costScale: 1,
        effectText: (lv) => lv > 0 ? "ACTIVE (Toggleable Auto-Buy)" : "Offline"
      }
    ];

    const PRESTIGE_UPGRADES = [
      {
        id: "core_mult", name: "Quantum Kernel",
        desc: "Permanent +35% global Code multiplier per level.",
        maxLevel: 20, baseCost: 1, costScale: 1.8,
        effectText: (lv) => `+${lv * 35}% Permanent Output`
      },
      {
        id: "core_luck", name: "Deep Packet Scanner",
        desc: "Permanent +25% Rare+ drop chance and +10% Mythic weight per level.",
        maxLevel: 15, baseCost: 2, costScale: 2.0,
        effectText: (lv) => `+${lv * 25}% Permanent Rarity Luck`
      },
      {
        id: "core_speed", name: "Overclocked Silicon",
        desc: "Permanent +10% execution speed and +12% discovery speed per level.",
        maxLevel: 12, baseCost: 2, costScale: 2.1,
        effectText: (lv) => `+${lv * 10}% Exec / +${lv * 12}% Spawn`
      },
      {
        id: "core_start", name: "Bootstrap Cache",
        desc: "Start every Recompile with 150 * level starting Code and +2 Max CPU.",
        maxLevel: 10, baseCost: 3, costScale: 2.2,
        effectText: (lv) => `Start w/ ${lv * 150} Code & +${lv * 2} CPU`
      },
      {
        id: "core_offline", name: "Hibernate Daemon",
        desc: "Increases offline production efficiency by +5% per level (up to 95%).",
        maxLevel: 5, baseCost: 3, costScale: 2.4,
        effectText: (lv) => `${Math.round((GAME_CONFIG.OFFLINE_BASE_EFFICIENCY + lv * 0.05) * 100)}% Offline Efficiency`
      }
    ];

    const ACHIEVEMENTS = [
      { id: "ach_first_exec", name: "First Execution", desc: "Execute your first program cycle.", rewardText: "+5% Global Output", check: (s) => s.stats.totalExecutions >= 1 },
      { id: "ach_code_100", name: "Hello World", desc: "Accumulate 100 Total Output.", rewardText: "+10% Print Power", check: (s) => s.stats.totalOutput >= 100 },
      { id: "ach_code_10k", name: "Kilobyte Stream", desc: "Accumulate 10,000 Total Output.", rewardText: "+15% Global Output", check: (s) => s.stats.totalOutput >= 10000 },
      { id: "ach_code_1m", name: "Megabyte Architecture", desc: "Accumulate 1,000,000 Total Output.", rewardText: "+25% Global Output", check: (s) => s.stats.totalOutput >= 1e6 },
      { id: "ach_collect_10", name: "Snippet Gatherer", desc: "Discover 10 unique snippets in Codex.", rewardText: "+10% Discovery Speed", check: (s) => Object.keys(s.discovered).length >= 10 },
      { id: "ach_collect_25", name: "Code Archivist", desc: "Discover 25 unique snippets in Codex.", rewardText: "+20% Rare+ Luck", check: (s) => Object.keys(s.discovered).length >= 25 },
      { id: "ach_loop", name: "Iterator", desc: "Unlock the LOOP family.", rewardText: "+10% Loop Efficiency", check: (s) => s.unlockedFamilies.LOOP },
      { id: "ach_func", name: "Modular Programmer", desc: "Unlock the FUNCTION family.", rewardText: "+15% Function Output", check: (s) => s.unlockedFamilies.FUNCTION },
      { id: "ach_cond", name: "Logic Gatekeeper", desc: "Unlock the CONDITION family.", rewardText: "+15% Global Output", check: (s) => s.unlockedFamilies.CONDITION },
      { id: "ach_var", name: "State Engineer", desc: "Unlock the VARIABLE family.", rewardText: "+15% Global Output", check: (s) => s.unlockedFamilies.VARIABLE },
      { id: "ach_array", name: "Vector Architect", desc: "Unlock the ARRAY family.", rewardText: "+20% Global Output", check: (s) => s.unlockedFamilies.ARRAY },
      { id: "ach_rare", name: "Blue Signal", desc: "Discover a Rare or higher snippet.", rewardText: "+10% Global Output", check: (s) => s.stats.highestRarityOrder >= 3 },
      { id: "ach_legendary", name: "Golden Kernel", desc: "Discover a Legendary or Mythic snippet.", rewardText: "+25% Global Output", check: (s) => s.stats.highestRarityOrder >= 5 },
      { id: "ach_lvl5", name: "Refactored", desc: "Upgrade any snippet to Level 5.", rewardText: "+15% Snippet Level Power", check: (s) => Object.values(s.storage).some(item => item.level >= 5) },
      { id: "ach_recompile", name: "System Recompiled", desc: "Perform your first Recompile prestige.", rewardText: "+30% Global Output", check: (s) => s.stats.recompiles >= 1 }
    ];

    /* ==========================================================================
       MODULE 4: NUMBER FORMATTER & UTILITY HELPERS
       ========================================================================== */
    const SUFFIXES = ["", "K", "M", "B", "T", "Qa", "Qi", "Sx", "Sp", "Oc", "No", "Dc"];

    function formatNum(num, decimals = 2) {
      if (num === null || num === undefined || isNaN(num)) return "0";
      if (!isFinite(num)) return "∞";
      const abs = Math.abs(num);
      if (abs < 1000) {
        if (abs === 0) return "0";
        if (abs < 10) return Number(num.toFixed(decimals)).toString();
        if (abs < 100) return Number(num.toFixed(1)).toString();
        return Math.floor(num).toString();
      }
      const tier = Math.floor(Math.log10(abs) / 3);
      if (tier < SUFFIXES.length) {
        const scaled = num / Math.pow(10, tier * 3);
        return scaled.toFixed(decimals) + SUFFIXES[tier];
      }
      return num.toExponential(2).replace("+", "");
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    /* ==========================================================================
       MODULE 5: GAME STATE MANAGEMENT
       ========================================================================== */
    function createInitialState() {
      return {
        version: GAME_CONFIG.SAVE_VERSION,
        lastSaved: Date.now(),
        code: 0,
        coreShards: 0,
        isRunning: false,
        cycleProgress: 0, // 0 to 1
        spawnTimer: 0,
        autoDecodeTimer: 0,
        autoBuyEnabled: true,

        // Pity counters
        pityRare: 0,
        pityEpic: 0,

        // Unlocked families
        unlockedFamilies: {
          BINARY: true,
          PRINT: true,
          LOOP: false,
          FUNCTION: false,
          CONDITION: false,
          VARIABLE: false,
          ARRAY: false
        },

        // Incoming Code Queue: array of { uid, snippetId, isNew }
        incomingQueue: [
          { uid: "init_1", snippetId: "bin_0", isNew: true },
          { uid: "init_2", snippetId: "bin_1", isNew: true }
        ],

        // Storage: { [snippetId]: { count, level, favorite } }
        storage: {
          prt_hello: { count: 1, level: 1, favorite: false }
        },

        // Discovered Codex: { [snippetId]: true }
        discovered: {
          prt_hello: true
        },

        // Program Builder Configuration: array of top-level slot objects
        // Slot shape: { snippetId: string|null, loopId: string|null, condId: string|null, varId: string|null, arrayId: string|null, children: [ { snippetId } ] }
        programSlots: [
          { snippetId: null, loopId: null, condId: null, varId: null, arrayId: null, children: [] },
          { snippetId: null, loopId: null, condId: null, varId: null, arrayId: null, children: [] }
        ],

        // Runtime states for stateful snippets (Variables & Arrays)
        runtimeVars: {},      // { [snippetId]: currentValue }
        runtimeArrayIdx: {},  // { [snippetId]: currentIndex }

        // Upgrades & Prestige Upgrades
        upgrades: {},
        prestigeUpgrades: {},

        // Achievements unlocked: { [achId]: true }
        achievements: {},

        // Tutorial progress
        tutorial: {
          active: true,
          step: 0,
          completed: false
        },

        // Lifetime & Run Statistics
        stats: {
          totalOutput: 0,
          runOutput: 0,
          totalExecutions: 0,
          runExecutions: 0,
          binariesDecoded: 0,
          snippetsCollected: 0,
          highestRarityOrder: 1,
          recompiles: 0,
          uptimeSeconds: 0
        }
      };
    }

    let State = createInitialState();

    /* ==========================================================================
       MODULE 6: TERMINAL LOGGING ENGINE (BATCHED & FILTERABLE)
       ========================================================================== */
    const Terminal = {
      logs: [],
      autoScroll: true,
      animations: true,
      filter: "ALL",
      search: "",
      dirty: false,

      log(tag, message) {
        const now = new Date();
        const ts = now.toTimeString().slice(0, 8);
        this.logs.push({ tag, message, ts, id: Math.random() });
        if (this.logs.length > GAME_CONFIG.TERMINAL_MAX_LINES) {
          this.logs.shift();
        }
        this.dirty = true;
      },

      clear() {
        this.logs = [];
        this.dirty = true;
        this.render();
      },

      toggleAutoScroll() {
        this.autoScroll = !this.autoScroll;
        const btn = document.getElementById("btn-term-scroll");
        if (btn) btn.textContent = `AUTO: ${this.autoScroll ? "ON" : "OFF"}`;
      },

      toggleAnim() {
        this.animations = !this.animations;
        const btn = document.getElementById("btn-term-anim");
        if (btn) btn.textContent = `ANIM: ${this.animations ? "ON" : "OFF"}`;
      },

      setFilter(val) {
        this.filter = val;
        this.dirty = true;
        this.render();
      },

      setSearch(val) {
        this.search = val.trim().toLowerCase();
        this.dirty = true;
        this.render();
      },

      render() {
        if (!this.dirty) return;
        this.dirty = false;
        const feed = document.getElementById("terminal-feed");
        if (!feed) return;

        const filtered = this.logs.filter(item => {
          if (this.filter === "OUTPUT" && item.tag !== "OUTPUT") return false;
          if (this.filter === "EXEC" && !["PRINT", "LOOP", "FUNC", "COND", "VAR", "ARRAY", "OUTPUT"].includes(item.tag)) return false;
          if (this.filter === "EVENTS" && !["SYSTEM", "DROP", "WARN"].includes(item.tag)) return false;
          if (this.filter === "ERROR" && item.tag !== "ERROR") return false;
          if (this.search && !item.message.toLowerCase().includes(this.search) && !item.tag.toLowerCase().includes(this.search)) {
            return false;
          }
          return true;
        });

        const html = filtered.map((item, idx) => {
          const isLast = idx === filtered.length - 1;
          const animCls = (this.animations && isLast) ? "anim" : "";
          return `<div class="term-line term-${item.tag} ${animCls}"><span class="term-ts">${item.ts}</span><span class="term-tag">[${item.tag}]</span><span>${escapeHtml(item.message)}</span></div>`;
        }).join("");

        feed.innerHTML = html;
        if (this.autoScroll) {
          feed.scrollTop = feed.scrollHeight;
        }
      }
    };

    /* ==========================================================================
       MODULE 7: DETERMINISTIC PROGRAM INTERPRETER & TELEMETRY CALCULATOR
       ========================================================================== */
    const Interpreter = {
      getUpgradeLevel(id) {
        return State.upgrades[id] || 0;
      },

      getPrestigeLevel(id) {
        return State.prestigeUpgrades[id] || 0;
      },

      getMaxCpu() {
        return GAME_CONFIG.BASE_CPU_CAPACITY
          + this.getUpgradeLevel("cpu_cap") * 4
          + this.getPrestigeLevel("core_start") * 2;
      },

      getMaxSlots() {
        return GAME_CONFIG.BASE_PROGRAM_SLOTS + this.getUpgradeLevel("prog_slots");
      },

      getAchievementBonus(type) {
        let bonus = 0;
        if (type === "global") {
          if (State.achievements["ach_first_exec"]) bonus += 0.05;
          if (State.achievements["ach_code_10k"]) bonus += 0.15;
          if (State.achievements["ach_code_1m"]) bonus += 0.25;
          if (State.achievements["ach_cond"]) bonus += 0.15;
          if (State.achievements["ach_var"]) bonus += 0.15;
          if (State.achievements["ach_array"]) bonus += 0.20;
          if (State.achievements["ach_rare"]) bonus += 0.10;
          if (State.achievements["ach_legendary"]) bonus += 0.25;
          if (State.achievements["ach_recompile"]) bonus += 0.30;
        } else if (type === "print") {
          if (State.achievements["ach_code_100"]) bonus += 0.10;
        } else if (type === "loop") {
          if (State.achievements["ach_loop"]) bonus += 0.10;
        } else if (type === "func") {
          if (State.achievements["ach_func"]) bonus += 0.15;
        } else if (type === "spawn") {
          if (State.achievements["ach_collect_10"]) bonus += 0.10;
        } else if (type === "luck") {
          if (State.achievements["ach_collect_25"]) bonus += 0.20;
        } else if (type === "snipLevel") {
          if (State.achievements["ach_lvl5"]) bonus += 0.15;
        }
        return bonus;
      },

      getGlobalMultiplier() {
        const upgMult = 1 + this.getUpgradeLevel("prod_global") * 0.22;
        const shardMult = 1 + State.coreShards * GAME_CONFIG.SHARD_BONUS_PER_SHARD;
        const coreUpgMult = 1 + this.getPrestigeLevel("core_mult") * 0.35;
        const achMult = 1 + this.getAchievementBonus("global");
        return upgMult * shardMult * coreUpgMult * achMult;
      },

      getSnippetEffectiveLevelMult(snippetId) {
        const item = State.storage[snippetId];
        const lv = item ? item.level : 1;
        const baseScale = 0.25 * (1 + this.getAchievementBonus("snipLevel"));
        return 1 + (lv - 1) * baseScale;
      },

      // Evaluates the entire program structure: validates rules, computes CPU, cycle time, and expected output
      evaluateProgram(simulateExecution = false) {
        const maxCpu = this.getMaxCpu();
        let usedCpu = 0;
        let cycleTime = GAME_CONFIG.BASE_CYCLE_TIME
          * Math.pow(0.92, this.getUpgradeLevel("cpu_clock"))
          * Math.pow(0.90, this.getPrestigeLevel("core_speed"));

        let errors = [];
        let activeFamilies = new Set();
        let uniquePrints = new Set();
        let totalActiveLevels = 0;
        let hasAnyExecutable = false;

        // Pass 1: Collect structural metadata, CPU load, and validation errors
        State.programSlots.forEach((slot, idx) => {
          const slotNum = idx + 1;
          const mainDef = slot.snippetId ? SNIPPET_MAP[slot.snippetId] : null;
          const loopDef = slot.loopId ? SNIPPET_MAP[slot.loopId] : null;
          const condDef = slot.condId ? SNIPPET_MAP[slot.condId] : null;
          const varDef = slot.varId ? SNIPPET_MAP[slot.varId] : null;
          const arrDef = slot.arrayId ? SNIPPET_MAP[slot.arrayId] : null;

          // Check orphaned modifiers on an empty primary slot
          if (!mainDef && (loopDef || condDef || varDef || arrDef)) {
            errors.push(`Slot #${slotNum} has attached modifiers without a primary PRINT or FUNCTION.`);
          }

          if (mainDef) {
            activeFamilies.add(mainDef.family);
            usedCpu += mainDef.cpuCost || 0;
            totalActiveLevels += (State.storage[mainDef.id]?.level || 1);

            if (mainDef.family === "PRINT") {
              hasAnyExecutable = true;
              uniquePrints.add(mainDef.id);
            } else if (mainDef.family === "FUNCTION") {
              const validChildren = (slot.children || []).filter(c => c && c.snippetId);
              if (validChildren.length === 0) {
                errors.push(`Slot #${slotNum} (${mainDef.code}) is empty. Add at least 1 PRINT inside.`);
              } else {
                hasAnyExecutable = true;
              }
              cycleTime *= (1 - (mainDef.speedBonus || 0));

              validChildren.forEach(c => {
                const cDef = SNIPPET_MAP[c.snippetId];
                if (cDef) {
                  activeFamilies.add(cDef.family);
                  usedCpu += cDef.cpuCost || 0;
                  totalActiveLevels += (State.storage[cDef.id]?.level || 1);
                  if (cDef.family === "PRINT") uniquePrints.add(cDef.id);
                }
              });
            }
          }

          if (loopDef) {
            activeFamilies.add("LOOP");
            usedCpu += loopDef.cpuCost || 0;
            cycleTime += loopDef.cycleTimeAdd || 0;
            totalActiveLevels += (State.storage[loopDef.id]?.level || 1);
          }

          if (condDef) {
            activeFamilies.add("CONDITION");
            usedCpu += condDef.cpuCost || 0;
            totalActiveLevels += (State.storage[condDef.id]?.level || 1);
          }

          if (varDef) {
            activeFamilies.add("VARIABLE");
            usedCpu += varDef.cpuCost || 0;
            totalActiveLevels += (State.storage[varDef.id]?.level || 1);
          }

          if (arrDef) {
            activeFamilies.add("ARRAY");
            const cpuDiscount = arrDef.id === "arr_sys" ? 1 : 0;
            usedCpu = Math.max(0, usedCpu + (arrDef.cpuCost || 0) - cpuDiscount);
            totalActiveLevels += (State.storage[arrDef.id]?.level || 1);
          }
        });

        if (usedCpu > maxCpu) {
          errors.push(`CPU Overload (${usedCpu}/${maxCpu} CPU). Upgrade CPU Bus Capacity or remove heavy snippets.`);
        }

        cycleTime = Math.max(GAME_CONFIG.MIN_CYCLE_TIME, cycleTime);

        if (!hasAnyExecutable && errors.length === 0) {
          return {
            valid: false,
            inactive: true,
            errors: [],
            usedCpu,
            maxCpu,
            cycleTime,
            codePerExec: 0,
            codePerSec: 0,
            activeFamilies: Array.from(activeFamilies),
            totalMultiplier: 1,
            logs: []
          };
        }

        if (errors.length > 0) {
          return {
            valid: false,
            inactive: false,
            errors,
            usedCpu,
            maxCpu,
            cycleTime,
            codePerExec: 0,
            codePerSec: 0,
            activeFamilies: Array.from(activeFamilies),
            totalMultiplier: 1,
            logs: []
          };
        }

        // Pass 2: Deterministic Execution / Estimation
        const nextExecNum = State.stats.totalExecutions + 1;
        const execEffMult = 1 + this.getUpgradeLevel("exec_eff") * 0.18;
        const printUpgMult = (1 + this.getUpgradeLevel("prod_print") * 0.25) * (1 + this.getAchievementBonus("print"));
        const familySynergyMult = 1 + (activeFamilies.size * this.getUpgradeLevel("prod_synergy") * 0.08);
        const globalMult = this.getGlobalMultiplier();

        let totalCycleOutput = 0;
        let execLogs = [];

        const computePrintOutput = (pDef, insideFunction, varMult, arrMult) => {
          const lvMult = this.getSnippetEffectiveLevelMult(pDef.id);
          let val = pDef.baseOutput * lvMult * printUpgMult;

          // Print-specific passives
          if (pDef.passiveType === "unique_print_bonus") {
            val *= (1 + uniquePrints.size * 0.15);
          } else if (pDef.passiveType === "burst_4") {
            if (simulateExecution) {
              if (nextExecNum % 4 === 0) val *= 2.5;
            } else {
              val *= 1.375; // Expected average of 2.5x every 4th
            }
          } else if (pDef.passiveType === "func_synergy" && insideFunction) {
            val *= 1.55;
          } else if (pDef.passiveType === "var_synergy" && varMult > 1) {
            val *= (1 + (varMult - 1) * 0.5);
          } else if (pDef.passiveType === "family_diversity") {
            val *= (1 + activeFamilies.size * 0.25);
          } else if (pDef.passiveType === "omni_burst") {
            val *= (1 + activeFamilies.size * 0.35);
            val *= simulateExecution ? (nextExecNum % 3 === 0 ? 2.0 : 1.0) : 1.333;
          }

          return val * varMult * arrMult;
        };

        State.programSlots.forEach((slot, idx) => {
          const mainDef = slot.snippetId ? SNIPPET_MAP[slot.snippetId] : null;
          if (!mainDef) return;

          const loopDef = slot.loopId ? SNIPPET_MAP[slot.loopId] : null;
          const condDef = slot.condId ? SNIPPET_MAP[slot.condId] : null;
          const varDef = slot.varId ? SNIPPET_MAP[slot.varId] : null;
          const arrDef = slot.arrayId ? SNIPPET_MAP[slot.arrayId] : null;

          // Resolve Variable Multiplier
          let varMult = 1.0;
          if (varDef) {
            const vLvMult = this.getSnippetEffectiveLevelMult(varDef.id);
            let curVal = State.runtimeVars[varDef.id] ?? varDef.baseVal;
            if (varDef.varMode === "levels") {
              curVal = varDef.baseVal + totalActiveLevels * varDef.growth;
            } else if (varDef.varMode === "uptime") {
              curVal = Math.min(varDef.maxVal, varDef.baseVal + (State.stats.uptimeSeconds / 60) * 0.35);
            }
            curVal = Math.min(varDef.maxVal * vLvMult, curVal * vLvMult);
            if (varDef.varMode === "ramp" && curVal >= varDef.maxVal * vLvMult * 0.99) {
              curVal *= 1.25;
            }
            varMult = curVal;

            if (simulateExecution) {
              if (varDef.varMode === "ramp") {
                const nextV = Math.min(varDef.maxVal, (State.runtimeVars[varDef.id] ?? varDef.baseVal) + varDef.growth);
                State.runtimeVars[varDef.id] = nextV;
              } else {
                State.runtimeVars[varDef.id] = curVal;
              }
              execLogs.push({ tag: "VAR", msg: `${varDef.code} => x${varMult.toFixed(2)}` });
            }
          }

          // Resolve Array Multiplier & Element Cycling
          let arrMult = 1.0;
          let activeArrItem = null;
          if (arrDef) {
            const aLvMult = this.getSnippetEffectiveLevelMult(arrDef.id);
            const curIdx = State.runtimeArrayIdx[arrDef.id] || 0;
            activeArrItem = arrDef.items[curIdx % arrDef.items.length];
            arrMult = 1 + (arrDef.items.length * arrDef.itemBonus * aLvMult);

            if (arrDef.id === "arr_hello" && curIdx === arrDef.items.length - 1) arrMult *= 1.25;
            if (arrDef.id === "arr_omega" && activeArrItem === "OMEGA") arrMult *= 2.5;

            if (simulateExecution) {
              State.runtimeArrayIdx[arrDef.id] = (curIdx + 1) % arrDef.items.length;
              execLogs.push({ tag: "ARRAY", msg: `Iterated ${arrDef.code}[${curIdx}] = "${activeArrItem}" (x${arrMult.toFixed(2)})` });
            }
          }

          // Resolve Condition Multiplier
          let condMult = 1.0;
          let condPassed = false;
          if (condDef) {
            const cLvMult = this.getSnippetEffectiveLevelMult(condDef.id);
            if (condDef.condType === "every_5") {
              condPassed = (nextExecNum % 5 === 0);
            } else if (condDef.condType === "families_3") {
              condPassed = (activeFamilies.size >= 3);
            } else if (condDef.condType === "cpu_headroom") {
              condPassed = (usedCpu <= maxCpu * 0.75);
            } else if (condDef.condType === "var_threshold") {
              condPassed = (varDef && varMult >= 2.5);
            } else if (condDef.condType === "has_array") {
              condPassed = (arrDef && arrDef.items.length >= 3);
            }

            if (simulateExecution) {
              if (condPassed) {
                condMult = condDef.bonusMult * (1 + (cLvMult - 1) * 0.4);
                execLogs.push({ tag: "COND", msg: `${condDef.code} => TRUE (x${condMult.toFixed(2)})` });
              }
            } else {
              if (condDef.condType === "every_5") {
                const effBonus = condDef.bonusMult * (1 + (cLvMult - 1) * 0.4);
                condMult = 1 + (effBonus - 1) * 0.2; // 1 in 5 cycles
              } else if (condPassed) {
                condMult = condDef.bonusMult * (1 + (cLvMult - 1) * 0.4);
              }
            }
          }

          // Resolve Loop Repetitions
          let reps = 1;
          let loopArraySynergy = 1.0;
          if (loopDef) {
            const lLvMult = this.getSnippetEffectiveLevelMult(loopDef.id);
            reps = loopDef.repeatCount;
            loopArraySynergy = (1 + (lLvMult - 1) * 0.5) * (1 + this.getAchievementBonus("loop"));
            if (arrDef) {
              if (loopDef.id === "loop_5") loopArraySynergy *= 1.10;
              if (loopDef.id === "loop_8") loopArraySynergy *= 1.20;
              if (loopDef.id === "loop_12") loopArraySynergy *= 1.30;
              if (loopDef.id === "loop_25") loopArraySynergy *= 1.50;
            }
          }

          // Compute Base Slot Output (PRINT or FUNCTION)
          let slotBaseOut = 0;
          if (mainDef.family === "PRINT") {
            slotBaseOut = computePrintOutput(mainDef, false, varMult, arrMult);
            if (simulateExecution) {
              const suffix = activeArrItem ? ` [${activeArrItem}]` : "";
              execLogs.push({ tag: "PRINT", msg: `${mainDef.code}${suffix}` });
            }
          } else if (mainDef.family === "FUNCTION") {
            const fLvMult = this.getSnippetEffectiveLevelMult(mainDef.id);
            const childDefs = (slot.children || []).map(c => SNIPPET_MAP[c.snippetId]).filter(Boolean);
            const childFamilies = new Set(childDefs.map(d => d.family));
            const fnMult = mainDef.outputMult
              * (1 + (fLvMult - 1) * 0.45)
              * (1 + (mainDef.diversityBonus || 0) * childFamilies.size)
              * (1 + this.getAchievementBonus("func"));

            let fnSum = 0;
            childDefs.forEach(cDef => {
              if (cDef.family === "PRINT") {
                fnSum += computePrintOutput(cDef, true, varMult, arrMult);
              }
            });
            slotBaseOut = fnSum * fnMult;

            if (simulateExecution) {
              execLogs.push({ tag: "FUNC", msg: `Executed ${mainDef.code} (${childDefs.length} ops, x${fnMult.toFixed(2)})` });
            }
          }

          const slotFinal = slotBaseOut * reps * loopArraySynergy * condMult;
          if (simulateExecution && loopDef) {
            execLogs.push({ tag: "LOOP", msg: `Repeated ${reps}x on Slot #${idx + 1}` });
          }
          totalCycleOutput += slotFinal;
        });

        const totalMult = execEffMult * familySynergyMult * globalMult;
        const codePerExec = totalCycleOutput * totalMult;
        const codePerSec = codePerExec / cycleTime;

        return {
          valid: true,
          inactive: false,
          errors: [],
          usedCpu,
          maxCpu,
          cycleTime,
          codePerExec,
          codePerSec,
          activeFamilies: Array.from(activeFamilies),
          totalMultiplier: totalMult,
          logs: execLogs
        };
      }
    };

    /* ==========================================================================
       MODULE 8: DISCOVERY, RARITY & PITY ENGINE
       ========================================================================== */
    const Discovery = {
      getSpawnInterval() {
        return Math.max(
          0.6,
          GAME_CONFIG.BASE_SPAWN_INTERVAL
            * Math.pow(0.90, Interpreter.getUpgradeLevel("disc_rate"))
            * Math.pow(0.88, Interpreter.getPrestigeLevel("core_speed"))
            * (1 - Interpreter.getAchievementBonus("spawn"))
        );
      },

      getQueueMax() {
        return GAME_CONFIG.BASE_QUEUE_MAX + Interpreter.getUpgradeLevel("disc_queue");
      },

      getRarePityMax() {
        return Math.max(4, GAME_CONFIG.PITY_RARE_THRESHOLD - Interpreter.getUpgradeLevel("disc_pity"));
      },

      getEpicPityMax() {
        return Math.max(12, GAME_CONFIG.PITY_EPIC_THRESHOLD - Interpreter.getUpgradeLevel("disc_pity") * 2);
      },

      // Independent Family Roll + Independent Snippet Rarity Roll + Pity System
      rollSnippet() {
        const unlockedFams = Object.keys(GAME_CONFIG.FAMILIES).filter(f => State.unlockedFamilies[f]);

        // 1. Roll Family weighted by family spawnWeight
        let totalFamWeight = unlockedFams.reduce((sum, f) => sum + GAME_CONFIG.FAMILIES[f].spawnWeight, 0);
        let rFam = Math.random() * totalFamWeight;
        let chosenFamily = unlockedFams[0];
        for (const f of unlockedFams) {
          rFam -= GAME_CONFIG.FAMILIES[f].spawnWeight;
          if (rFam <= 0) {
            chosenFamily = f;
            break;
          }
        }

        // 2. Roll Snippet Rarity (with Luck upgrades & Pity Guarantee)
        const luckMult = 1
          + Interpreter.getUpgradeLevel("disc_luck") * 0.15
          + Interpreter.getPrestigeLevel("core_luck") * 0.25
          + Interpreter.getAchievementBonus("luck");

        let minOrder = 1;
        if (State.pityEpic + 1 >= this.getEpicPityMax()) {
          minOrder = 4; // Guaranteed Epic+
        } else if (State.pityRare + 1 >= this.getRarePityMax()) {
          minOrder = 3; // Guaranteed Rare+
        }

        const familySnippets = SNIPPET_CATALOG.filter(s => s.family === chosenFamily);
        const availableRarities = [...new Set(familySnippets.map(s => s.rarity))];

        // Filter rarities meeting pity requirement (or highest available in that family)
        const maxFamilyOrder = Math.max(...availableRarities.map(r => GAME_CONFIG.RARITIES[r].order));
        const effectiveMinOrder = Math.min(minOrder, maxFamilyOrder);
        const eligibleRarities = availableRarities.filter(r => GAME_CONFIG.RARITIES[r].order >= effectiveMinOrder);

        let weightedRarities = eligibleRarities.map(r => {
          const info = GAME_CONFIG.RARITIES[r];
          const w = info.order >= 3 ? info.weight * luckMult : info.weight;
          return { rarity: r, weight: w };
        });

        const totalRWeight = weightedRarities.reduce((s, x) => s + x.weight, 0);
        let rRoll = Math.random() * totalRWeight;
        let chosenRarity = weightedRarities[0].rarity;
        for (const item of weightedRarities) {
          rRoll -= item.weight;
          if (rRoll <= 0) {
            chosenRarity = item.rarity;
            break;
          }
        }

        // 3. Pick specific snippet matching family + rarity
        const pool = familySnippets.filter(s => s.rarity === chosenRarity);
        const chosenSnippet = pool[Math.floor(Math.random() * pool.length)];

        // Update pity counters
        const order = GAME_CONFIG.RARITIES[chosenSnippet.rarity].order;
        if (order >= 3) State.pityRare = 0; else State.pityRare++;
        if (order >= 4) State.pityEpic = 0; else State.pityEpic++;

        return chosenSnippet;
      },

      spawnIncoming(silent = false) {
        if (State.incomingQueue.length >= this.getQueueMax()) return false;
        const snip = this.rollSnippet();
        const isFirstTime = !State.discovered[snip.id];
        State.incomingQueue.push({
          uid: "pkt_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
          snippetId: snip.id,
          isNew: isFirstTime
        });

        const order = GAME_CONFIG.RARITIES[snip.rarity].order;
        if (!silent && order >= 3) {
          Terminal.log("DROP", `Incoming ${snip.rarity.toUpperCase()} [${snip.family}]: ${snip.code}`);
        }
        return true;
      },

      collectPacket(uid) {
        const idx = State.incomingQueue.findIndex(p => p.uid === uid);
        if (idx === -1) return;
        const pkt = State.incomingQueue.splice(idx, 1)[0];
        const def = SNIPPET_MAP[pkt.snippetId];

        if (!State.storage[def.id]) {
          State.storage[def.id] = { count: 0, level: 1, favorite: false };
        }
        State.storage[def.id].count += 1;
        State.discovered[def.id] = true;
        State.stats.snippetsCollected += 1;

        const rOrder = GAME_CONFIG.RARITIES[def.rarity].order;
        if (rOrder > State.stats.highestRarityOrder) {
          State.stats.highestRarityOrder = rOrder;
        }

        if (rOrder >= 4) {
          UI.toast(`${def.rarity.toUpperCase()} SNIPPET ACQUIRED: ${def.code}`, def.rarity);
        }

        // Auto-salvage excess Common duplicates if unlocked
        if (Interpreter.getUpgradeLevel("auto_salvage") > 0 && def.rarity === "Common" && def.family !== "BINARY") {
          if (State.storage[def.id].count > 15) {
            this.salvageStored(def.id, 1, true);
          }
        }

        Achievements.checkAll();
        Tutorial.evaluate();
        UI.refreshCurrentView();
      },

      collectAll() {
        while (State.incomingQueue.length > 0) {
          this.collectPacket(State.incomingQueue[0].uid);
        }
      },

      salvageIncoming(uid) {
        const idx = State.incomingQueue.findIndex(p => p.uid === uid);
        if (idx === -1) return;
        const pkt = State.incomingQueue.splice(idx, 1)[0];
        const def = SNIPPET_MAP[pkt.snippetId];
        const gain = GAME_CONFIG.RARITIES[def.rarity].salvage * Interpreter.getGlobalMultiplier();
        State.code += gain;
        Terminal.log("SYSTEM", `Salvaged ${def.code} for +${formatNum(gain)} Code.`);
        UI.refreshCurrentView();
      },

      salvageStored(snippetId, amount = 1, silent = false) {
        const entry = State.storage[snippetId];
        if (!entry || entry.count <= 1) return;
        const actual = Math.min(amount, entry.count - 1);
        const def = SNIPPET_MAP[snippetId];
        entry.count -= actual;
        const gain = GAME_CONFIG.RARITIES[def.rarity].salvage * actual * Interpreter.getGlobalMultiplier();
        State.code += gain;
        if (!silent) {
          Terminal.log("SYSTEM", `Salvaged ${actual}x ${def.code} for +${formatNum(gain)} Code.`);
          UI.refreshCurrentView();
        }
      },

      getBinaryDecodeValue(def, level = 1) {
        const binMult = 1 + Interpreter.getUpgradeLevel("prod_binary") * 0.35;
        const lvMult = Interpreter.getSnippetEffectiveLevelMult(def.id);
        return def.baseValue * lvMult * binMult * Interpreter.getGlobalMultiplier();
      },

      decodeBinary(snippetId, count = 1, silent = false) {
        const entry = State.storage[snippetId];
        if (!entry || entry.count <= 0) return 0;
        const def = SNIPPET_MAP[snippetId];
        if (!def || def.family !== "BINARY") return 0;

        const actual = Math.min(count, entry.count);
        entry.count -= actual;
        const totalGain = this.getBinaryDecodeValue(def, entry.level) * actual;
        State.code += totalGain;
        State.stats.binariesDecoded += actual;

        // Special passives on high-tier Binary packets
        if (def.id === "bin_101") {
          State.spawnTimer += this.getSpawnInterval() * 0.05 * actual;
        } else if (def.id === "bin_10011") {
          State.pityRare += actual;
          State.pityEpic += actual;
        } else if (def.id === "bin_mythic") {
          this.spawnIncoming(true);
        }

        if (!silent) {
          Terminal.log("SYSTEM", `Decoded ${actual}x ${def.code} => +${formatNum(totalGain)} Code.`);
          Tutorial.evaluate();
          UI.refreshCurrentView();
        }
        return totalGain;
      },

      decodeAllBinaries(silent = false) {
        let total = 0;
        SNIPPET_CATALOG.filter(s => s.family === "BINARY").forEach(b => {
          const entry = State.storage[b.id];
          if (entry && entry.count > 0) {
            total += this.decodeBinary(b.id, entry.count, true);
          }
        });
        if (total > 0 && !silent) {
          Terminal.log("SYSTEM", `Batch decoded all Binary packets => +${formatNum(total)} Code.`);
          Tutorial.evaluate();
          UI.refreshCurrentView();
        }
      }
    };

    /* ==========================================================================
       MODULE 9: PROGRAM BUILDER ACTIONS & VALIDATION
       ========================================================================== */
    const Builder = {
      selectedPaletteId: null,

      selectPaletteSnippet(snippetId) {
        this.selectedPaletteId = (this.selectedPaletteId === snippetId) ? null : snippetId;
        UI.renderBuilder();
      },

      // Count how many copies of snippetId are currently slotted in Program Builder
      getSlottedCount(snippetId) {
        let count = 0;
        State.programSlots.forEach(slot => {
          if (slot.snippetId === snippetId) count++;
          if (slot.loopId === snippetId) count++;
          if (slot.condId === snippetId) count++;
          if (slot.varId === snippetId) count++;
          if (slot.arrayId === snippetId) count++;
          (slot.children || []).forEach(c => {
            if (c.snippetId === snippetId) count++;
          });
        });
        return count;
      },

      getAvailableCopies(snippetId) {
        const owned = State.storage[snippetId]?.count || 0;
        return Math.max(0, owned - this.getSlottedCount(snippetId));
      },

      assignToTopSlot(slotIndex, snippetId) {
        const def = SNIPPET_MAP[snippetId];
        const slot = State.programSlots[slotIndex];
        if (!def || !slot) return;

        if (this.getAvailableCopies(snippetId) <= 0) {
          UI.toast("No unslotted copies available in Storage.", "Rare");
          return;
        }

        if (def.family === "BINARY") {
          UI.toast("Binary packets cannot be executed in a Program. Decode them in Incoming Code!", "Rare");
          return;
        }

        if (def.family === "PRINT" || def.family === "FUNCTION") {
          slot.snippetId = snippetId;
          if (def.family === "FUNCTION") {
            slot.children = (slot.children || []).slice(0, def.internalSlots);
          } else {
            slot.children = [];
          }
          Terminal.log("SYSTEM", `Assigned ${def.code} to Slot #${slotIndex + 1}.`);
        } else if (def.family === "LOOP") {
          if (!slot.snippetId) {
            UI.toast("Place a PRINT or FUNCTION in the slot before attaching a LOOP.", "Rare");
            return;
          }
          slot.loopId = snippetId;
          Terminal.log("SYSTEM", `Attached ${def.code} to Slot #${slotIndex + 1}.`);
        } else if (def.family === "CONDITION") {
          if (!slot.snippetId) {
            UI.toast("Place a PRINT or FUNCTION in the slot before attaching a CONDITION.", "Rare");
            return;
          }
          slot.condId = snippetId;
          Terminal.log("SYSTEM", `Attached ${def.code} to Slot #${slotIndex + 1}.`);
        } else if (def.family === "VARIABLE") {
          if (!slot.snippetId) {
            UI.toast("Place a PRINT or FUNCTION in the slot before attaching a VARIABLE.", "Rare");
            return;
          }
          slot.varId = snippetId;
          Terminal.log("SYSTEM", `Connected ${def.code} to Slot #${slotIndex + 1}.`);
        } else if (def.family === "ARRAY") {
          if (!slot.snippetId) {
            UI.toast("Place a PRINT or FUNCTION in the slot before attaching an ARRAY.", "Rare");
            return;
          }
          slot.arrayId = snippetId;
          Terminal.log("SYSTEM", `Connected ${def.code} to Slot #${slotIndex + 1}.`);
        }

        this.selectedPaletteId = null;
        Tutorial.evaluate();
        UI.refreshAll();
      },

      assignToFunctionChild(slotIndex, snippetId) {
        const def = SNIPPET_MAP[snippetId];
        const slot = State.programSlots[slotIndex];
        if (!def || !slot || !slot.snippetId) return;
        const fnDef = SNIPPET_MAP[slot.snippetId];
        if (fnDef.family !== "FUNCTION") return;

        if (def.family !== "PRINT") {
          UI.toast("Only PRINT snippets can be nested inside a FUNCTION body.", "Rare");
          return;
        }
        if (this.getAvailableCopies(snippetId) <= 0) {
          UI.toast("No unslotted copies available in Storage.", "Rare");
          return;
        }
        if (slot.children.length >= fnDef.internalSlots) {
          UI.toast(`${fnDef.code} has reached its ${fnDef.internalSlots}-slot capacity.`, "Rare");
          return;
        }

        slot.children.push({ snippetId });
        this.selectedPaletteId = null;
        Terminal.log("FUNC", `Added ${def.code} inside ${fnDef.code} (Slot #${slotIndex + 1}).`);
        UI.refreshAll();
      },

      clearTopSlot(slotIndex) {
        State.programSlots[slotIndex] = {
          snippetId: null, loopId: null, condId: null, varId: null, arrayId: null, children: []
        };
        UI.refreshAll();
      },

      removeModifier(slotIndex, modKey) {
        if (State.programSlots[slotIndex]) {
          State.programSlots[slotIndex][modKey] = null;
          UI.refreshAll();
        }
      },

      removeFunctionChild(slotIndex, childIndex) {
        const slot = State.programSlots[slotIndex];
        if (slot && slot.children) {
          slot.children.splice(childIndex, 1);
          UI.refreshAll();
        }
      },

      moveSlot(slotIndex, dir) {
        const target = slotIndex + dir;
        if (target < 0 || target >= State.programSlots.length) return;
        const temp = State.programSlots[slotIndex];
        State.programSlots[slotIndex] = State.programSlots[target];
        State.programSlots[target] = temp;
        UI.renderBuilder();
      }
    };

    /* ==========================================================================
       MODULE 10: UPGRADES, RECOMPILE (PRESTIGE) & ACHIEVEMENTS
       ========================================================================== */
    const Upgrades = {
      getCost(upg) {
        const lv = State.upgrades[upg.id] || 0;
        return Math.floor(upg.baseCost * Math.pow(upg.costScale, lv));
      },

      buy(id) {
        const upg = UPGRADE_CATALOG.find(u => u.id === id);
        if (!upg) return false;
        const lv = State.upgrades[id] || 0;
        if (lv >= upg.maxLevel) return false;
        const cost = this.getCost(upg);
        if (State.code < cost) return false;

        State.code -= cost;
        State.upgrades[id] = lv + 1;

        // Sync program slot count if Execution Threads upgraded
        if (id === "prog_slots") {
          const targetSlots = Interpreter.getMaxSlots();
          while (State.programSlots.length < targetSlots) {
            State.programSlots.push({
              snippetId: null, loopId: null, condId: null, varId: null, arrayId: null, children: []
            });
          }
        }

        Terminal.log("SYSTEM", `Upgraded [${upg.name}] to Lv.${lv + 1}.`);
        Tutorial.evaluate();
        UI.refreshAll();
        return true;
      },

      unlockFamily(familyKey) {
        const fam = GAME_CONFIG.FAMILIES[familyKey];
        if (!fam || State.unlockedFamilies[familyKey]) return;
        if (State.code < fam.unlockCost) return;

        State.code -= fam.unlockCost;
        State.unlockedFamilies[familyKey] = true;

        // Grant 1 starter Common snippet of the newly unlocked family so the player can test it right away!
        const starter = SNIPPET_CATALOG.find(s => s.family === familyKey);
        if (starter) {
          if (!State.storage[starter.id]) State.storage[starter.id] = { count: 0, level: 1, favorite: false };
          State.storage[starter.id].count += 1;
          State.discovered[starter.id] = true;
        }

        Terminal.log("SYSTEM", `NEW FAMILY UNLOCKED: ${fam.name}! Starter snippet [${starter ? starter.code : ""}] added to Storage.`);
        UI.showModal(`FAMILY UNLOCKED // ${fam.name}`, `
          <div style="display:flex;flex-direction:column;gap:10px;">
            <div style="color:var(--neon-green-bright);font-weight:700;font-size:15px;">${fam.name} PARADIGM ONLINE</div>
            <p>${fam.tagline}</p>
            ${starter ? `<div class="code-box">Starter Granted: ${escapeHtml(starter.code)} — ${escapeHtml(starter.passive)}</div>` : ""}
            <p style="color:var(--text-secondary);font-size:12px;">${fam.name} snippets will now appear in Incoming Code and can be equipped in Program Builder.</p>
            <button class="btn btn-primary" onclick="UI.closeModal()">ACKNOWLEDGE</button>
          </div>
        `);

        Achievements.checkAll();
        UI.refreshAll();
      },

      upgradeSnippet(snippetId) {
        const def = SNIPPET_MAP[snippetId];
        const entry = State.storage[snippetId];
        if (!def || !entry) return;

        const cost = GAME_CONFIG.getSnippetUpgradeCost(def, entry.level);
        // Must keep at least 1 base copy
        if (entry.count - 1 < cost.duplicates || State.code < cost.code) return;

        entry.count -= cost.duplicates;
        State.code -= cost.code;
        entry.level += 1;

        Terminal.log("SYSTEM", `Refactored ${def.code} to Lv.${entry.level}!`);
        Achievements.checkAll();
        UI.refreshAll();
      }
    };

    const Prestige = {
      isUnlocked() {
        return State.stats.totalOutput >= GAME_CONFIG.RECOMPILE_UNLOCK_OUTPUT || State.stats.recompiles > 0;
      },

      calculateShardGain() {
        if (State.stats.runOutput < GAME_CONFIG.RECOMPILE_UNLOCK_OUTPUT) return 0;
        return Math.floor(Math.pow(State.stats.runOutput / GAME_CONFIG.RECOMPILE_UNLOCK_OUTPUT, 0.52) * 2);
      },

      getCoreUpgradeCost(upg) {
        const lv = State.prestigeUpgrades[upg.id] || 0;
        return Math.floor(upg.baseCost * Math.pow(upg.costScale, lv));
      },

      buyCoreUpgrade(id) {
        const upg = PRESTIGE_UPGRADES.find(u => u.id === id);
        if (!upg) return;
        const lv = State.prestigeUpgrades[id] || 0;
        if (lv >= upg.maxLevel) return;
        const cost = this.getCoreUpgradeCost(upg);
        if (State.coreShards < cost) return;

        State.coreShards -= cost;
        State.prestigeUpgrades[id] = lv + 1;
        Terminal.log("SYSTEM", `Core Upgrade [${upg.name}] upgraded to Lv.${lv + 1}.`);
        UI.refreshAll();
      },

      executeRecompile() {
        const gain = this.calculateShardGain();
        if (gain <= 0) return;

        State.coreShards += gain;
        State.stats.recompiles += 1;

        // Reset temporary run state while preserving Codex, Unlocked Families, Core Shards, Core Upgrades, and Achievements
        const startCode = Interpreter.getPrestigeLevel("core_start") * 150;
        State.code = startCode;
        State.isRunning = false;
        State.cycleProgress = 0;
        State.spawnTimer = 0;
        State.pityRare = 0;
        State.pityEpic = 0;
        State.upgrades = {};
        State.runtimeVars = {};
        State.runtimeArrayIdx = {};
        State.stats.runOutput = 0;
        State.stats.runExecutions = 0;
        State.stats.uptimeSeconds = 0;

        // Reset storage counts/levels back to starter Hello World + 1 copy of each unlocked family's base snippet
        State.storage = {
          prt_hello: { count: 1, level: 1, favorite: State.storage["prt_hello"]?.favorite || false }
        };
        Object.keys(State.unlockedFamilies).forEach(fam => {
          if (State.unlockedFamilies[fam] && fam !== "BINARY" && fam !== "PRINT") {
            const base = SNIPPET_CATALOG.find(s => s.family === fam);
            if (base) {
              State.storage[base.id] = { count: 1, level: 1, favorite: false };
            }
          }
        });

        State.incomingQueue = [
          { uid: "rec_1", snippetId: "bin_0", isNew: false },
          { uid: "rec_2", snippetId: "bin_1", isNew: false }
        ];

        State.programSlots = [
          { snippetId: null, loopId: null, condId: null, varId: null, arrayId: null, children: [] },
          { snippetId: null, loopId: null, condId: null, varId: null, arrayId: null, children: [] }
        ];

        Achievements.checkAll();
        UI.closeModal();
        Terminal.clear();
        Terminal.log("SYSTEM", `=== SYSTEM RECOMPILED (+${gain} Core Shards) ===`);
        UI.toast(`RECOMPILE COMPLETE! +${gain} Core Shards`, "Epic");
        UI.switchView("builder");
        UI.refreshAll();
      }
    };

    const Achievements = {
      checkAll() {
        let newlyUnlocked = false;
        ACHIEVEMENTS.forEach(ach => {
          if (!State.achievements[ach.id] && ach.check(State)) {
            State.achievements[ach.id] = true;
            newlyUnlocked = true;
            Terminal.log("SYSTEM", `ACHIEVEMENT UNLOCKED: ${ach.name} (${ach.rewardText})`);
            UI.toast(`FEAT UNLOCKED: ${ach.name}`, "Legendary");
          }
        });
        if (newlyUnlocked) {
          UI.updateBadges();
        }
      }
    };

    /* ==========================================================================
       MODULE 11: INTERACTIVE FIRST-TIME TUTORIAL
       ========================================================================== */
    const Tutorial = {
      steps: [
        {
          title: "TUTORIAL [1/8] // COLLECT BINARY PACKETS",
          desc: "Incoming binary packets have arrived in the buffer. Click DOWNLOAD on a Binary packet in Incoming Code.",
          targetView: "incoming",
          isDone: () => Object.keys(State.storage).some(id => SNIPPET_MAP[id]?.family === "BINARY" && State.storage[id].count > 0) || State.stats.binariesDecoded > 0
        },
        {
          title: "TUTORIAL [2/8] // DECODE BINARY INTO CODE",
          desc: "Binary packets hold raw energy. Click DECODE in the Binary Decoder deck to convert them into spendable Code.",
          targetView: "incoming",
          isDone: () => State.stats.binariesDecoded >= 1
        },
        {
          title: "TUTORIAL [3/8] // OPEN PROGRAM BUILDER",
          desc: "You already own starter print(\"Hello World\") in Storage! Switch to Program Builder to assemble your first program.",
          targetView: "builder",
          isDone: () => UI.currentView === "builder" || State.programSlots.some(s => s.snippetId !== null)
        },
        {
          title: "TUTORIAL [4/8] // SLOT YOUR FIRST PRINT SNIPPET",
          desc: "Click print(\"Hello World\") in the Snippet Palette (or drag it) and assign it into Execution Slot #1.",
          targetView: "builder",
          isDone: () => State.programSlots.some(s => s.snippetId !== null)
        },
        {
          title: "TUTORIAL [5/8] // EXECUTE YOUR PROGRAM",
          desc: "Press the green ▶ RUN button in the top status bar to start automatic Code generation.",
          targetView: "builder",
          isDone: () => State.isRunning && State.stats.totalExecutions >= 1
        },
        {
          title: "TUTORIAL [6/8] // PURCHASE AN UPGRADE",
          desc: "Visit the Upgrades view and purchase any upgrade (such as Clock Frequency or Bit Extractor) using your Code.",
          targetView: "upgrades",
          isDone: () => Object.values(State.upgrades).some(v => v >= 1)
        },
        {
          title: "TUTORIAL [7/8] // EXPAND YOUR COLLECTION",
          desc: "Return to Incoming Code and download newly discovered snippets to grow your Storage library.",
          targetView: "incoming",
          isDone: () => State.stats.snippetsCollected >= 3
        },
        {
          title: "TUTORIAL [8/8] // SYSTEM READY",
          desc: "You now master the core loop! Unlock LOOP (60 Code) and advanced families in Upgrades to build complex architectures.",
          targetView: "upgrades",
          isDone: () => State.unlockedFamilies.LOOP || State.code >= 60
        }
      ],

      evaluate() {
        if (!State.tutorial.active || State.tutorial.completed) {
          const banner = document.getElementById("tutorial-banner");
          if (banner) banner.style.display = "none";
          return;
        }

        while (State.tutorial.step < this.steps.length && this.steps[State.tutorial.step].isDone()) {
          State.tutorial.step += 1;
        }

        if (State.tutorial.step >= this.steps.length) {
          State.tutorial.completed = true;
          State.tutorial.active = false;
          const banner = document.getElementById("tutorial-banner");
          if (banner) banner.style.display = "none";
          Terminal.log("SYSTEM", "Onboarding tutorial completed. Full workstation control granted.");
          return;
        }

        const cur = this.steps[State.tutorial.step];
        const banner = document.getElementById("tutorial-banner");
        if (banner) {
          banner.style.display = "flex";
          document.getElementById("tut-step-title").textContent = cur.title;
          document.getElementById("tut-step-desc").textContent = cur.desc;
          const actBtn = document.getElementById("tut-action-btn");
          if (cur.targetView && UI.currentView !== cur.targetView) {
            actBtn.style.display = "inline-flex";
            actBtn.textContent = `OPEN ${cur.targetView.toUpperCase()}`;
          } else {
            actBtn.style.display = "none";
          }
        }
      },

      goToTarget() {
        const cur = this.steps[State.tutorial.step];
        if (cur && cur.targetView) {
          UI.switchView(cur.targetView);
        }
      },

      skip() {
        State.tutorial.active = false;
        State.tutorial.completed = true;
        const banner = document.getElementById("tutorial-banner");
        if (banner) banner.style.display = "none";
      },

      restart() {
        State.tutorial.active = true;
        State.tutorial.completed = false;
        State.tutorial.step = 0;
        this.evaluate();
      }
    };

    /* ==========================================================================
       MODULE 12: CORE GAME ENGINE, LOOP & SAVE/OFFLINE PERSISTENCE
       ========================================================================== */
    const Game = {
      lastFrameTime: 0,
      autoSaveTimer: 0,
      uiRefreshTimer: 0,
      loopHandle: null,

      init() {
        const offlineReport = this.loadGame();
        Terminal.log("SYSTEM", "CODE'CREMENTAL Kernel v2.6.4 booted.");
        if (offlineReport) {
          this.showOfflineModal(offlineReport);
        }
        UI.init();
        Tutorial.evaluate();
        this.lastFrameTime = performance.now();
        if (this.loopHandle) cancelAnimationFrame(this.loopHandle);
        const tick = (now) => {
          const dt = Math.min(0.5, (now - this.lastFrameTime) / 1000);
          this.lastFrameTime = now;
          this.update(dt);
          this.loopHandle = requestAnimationFrame(tick);
        };
        this.loopHandle = requestAnimationFrame(tick);
      },

      toggleRun() {
        const evalRes = Interpreter.evaluateProgram(false);
        if (!State.isRunning) {
          if (evalRes.inactive) {
            UI.toast("Add a PRINT or FUNCTION snippet in Program Builder first!", "Rare");
            UI.switchView("builder");
            return;
          }
          if (!evalRes.valid) {
            UI.toast("Program Error: " + evalRes.errors[0], "Mythic");
            Terminal.log("ERROR", evalRes.errors[0]);
            return;
          }
          State.isRunning = true;
          Terminal.log("SYSTEM", "Program execution started.");
        } else {
          State.isRunning = false;
          Terminal.log("SYSTEM", "Program execution paused.");
        }
        Tutorial.evaluate();
        UI.updateTopBar();
      },

      stepProgram() {
        const evalRes = Interpreter.evaluateProgram(true);
        if (evalRes.inactive) {
          UI.toast("Slot a PRINT snippet in Program Builder to step.", "Rare");
          return;
        }
        if (!evalRes.valid) {
          Terminal.log("ERROR", evalRes.errors[0]);
          UI.toast(evalRes.errors[0], "Mythic");
          return;
        }
        this.commitExecution(evalRes);
        UI.updateTopBar();
      },

      commitExecution(evalRes) {
        State.code += evalRes.codePerExec;
        State.stats.totalOutput += evalRes.codePerExec;
        State.stats.runOutput += evalRes.codePerExec;
        State.stats.totalExecutions += 1;
        State.stats.runExecutions += 1;

        evalRes.logs.forEach(l => Terminal.log(l.tag, l.msg));
        Terminal.log("OUTPUT", `+${formatNum(evalRes.codePerExec)} Code`);

        Achievements.checkAll();
        Tutorial.evaluate();
      },

      update(dt) {
        // 1. Incoming Code Spawner
        const spawnInterval = Discovery.getSpawnInterval();
        if (State.incomingQueue.length < Discovery.getQueueMax()) {
          State.spawnTimer += dt;
          if (State.spawnTimer >= spawnInterval) {
            State.spawnTimer -= spawnInterval;
            const spawned = Discovery.spawnIncoming(false);
            if (spawned && UI.currentView === "incoming") {
              UI.renderIncoming();
            }
          }
        } else {
          State.spawnTimer = spawnInterval;
        }

        // 2. Automation Daemons
        if (Interpreter.getUpgradeLevel("auto_collect") > 0) {
          if (State.incomingQueue.length >= Math.ceil(Discovery.getQueueMax() * 0.5)) {
            Discovery.collectAll();
          }
        }

        if (Interpreter.getUpgradeLevel("auto_decode") > 0) {
          State.autoDecodeTimer += dt;
          if (State.autoDecodeTimer >= 1.0) {
            State.autoDecodeTimer = 0;
            Discovery.decodeAllBinaries(true);
          }
        }

        if (Interpreter.getUpgradeLevel("auto_buy") > 0 && State.autoBuyEnabled) {
          UPGRADE_CATALOG.filter(u => u.category === "Processor" || u.category === "Production").forEach(u => {
            if ((State.upgrades[u.id] || 0) < u.maxLevel && State.code >= Upgrades.getCost(u)) {
              Upgrades.buy(u.id);
            }
          });
        }

        // 3. Program Execution Cycle
        const evalRes = Interpreter.evaluateProgram(false);
        if (State.isRunning) {
          if (!evalRes.valid) {
            State.isRunning = false;
            if (evalRes.errors.length > 0) {
              Terminal.log("ERROR", `Execution halted: ${evalRes.errors[0]}`);
            }
          } else {
            State.stats.uptimeSeconds += dt;
            State.cycleProgress += dt / evalRes.cycleTime;
            if (State.cycleProgress >= 1.0) {
              const cycles = Math.min(5, Math.floor(State.cycleProgress));
              State.cycleProgress -= Math.floor(State.cycleProgress);
              for (let i = 0; i < cycles; i++) {
                const execResult = Interpreter.evaluateProgram(true);
                if (execResult.valid) this.commitExecution(execResult);
              }
            }
          }
        }

        // 4. Periodic UI & Auto-Save Updates
        this.uiRefreshTimer += dt;
        if (this.uiRefreshTimer >= 0.2) {
          this.uiRefreshTimer = 0;
          UI.updateTopBar();
          UI.updateBadges();
          if (UI.currentView === "incoming") {
            const bar = document.getElementById("incoming-spawn-bar");
            const txt = document.getElementById("incoming-spawn-txt");
            if (bar && txt) {
              const pct = Math.min(100, (State.spawnTimer / spawnInterval) * 100);
              bar.style.width = pct + "%";
              txt.textContent = State.incomingQueue.length >= Discovery.getQueueMax()
                ? "BUFFER FULL"
                : `${Math.max(0, spawnInterval - State.spawnTimer).toFixed(1)}s`;
            }
          }
          Terminal.render();
        }

        this.autoSaveTimer += dt;
        if (this.autoSaveTimer >= GAME_CONFIG.AUTO_SAVE_INTERVAL_SEC) {
          this.autoSaveTimer = 0;
          this.saveGame(true);
        }
      },

      saveGame(silent = false) {
        try {
          State.lastSaved = Date.now();
          localStorage.setItem(GAME_CONFIG.SAVE_KEY, JSON.stringify(State));
          if (!silent) {
            Terminal.log("SYSTEM", "Game state saved to local storage.");
            UI.toast("SAVE COMPLETE", "Uncommon");
          }
        } catch (err) {
          Terminal.log("ERROR", "Failed to write save data: " + err.message);
        }
      },

      loadGame() {
        try {
          const raw = localStorage.getItem(GAME_CONFIG.SAVE_KEY);
          if (!raw) return null;
          const parsed = JSON.parse(raw);
          if (!parsed || typeof parsed !== "object") return null;

          const base = createInitialState();
          State = {
            ...base,
            ...parsed,
            unlockedFamilies: { ...base.unlockedFamilies, ...(parsed.unlockedFamilies || {}) },
            storage: parsed.storage || base.storage,
            discovered: parsed.discovered || base.discovered,
            upgrades: parsed.upgrades || {},
            prestigeUpgrades: parsed.prestigeUpgrades || {},
            achievements: parsed.achievements || {},
            tutorial: { ...base.tutorial, ...(parsed.tutorial || {}) },
            stats: { ...base.stats, ...(parsed.stats || {}) }
          };

          // Ensure programSlots length matches unlocked slots
          const expectedSlots = Interpreter.getMaxSlots();
          if (!Array.isArray(State.programSlots)) State.programSlots = base.programSlots;
          while (State.programSlots.length < expectedSlots) {
            State.programSlots.push({ snippetId: null, loopId: null, condId: null, varId: null, arrayId: null, children: [] });
          }

          // Calculate Offline Progression (Max 8 hours at 70%+ efficiency)
          const elapsedSec = Math.max(0, (Date.now() - (parsed.lastSaved || Date.now())) / 1000);
          if (elapsedSec >= 30 && State.isRunning) {
            const cappedSec = Math.min(GAME_CONFIG.OFFLINE_MAX_SECONDS, elapsedSec);
            const evalRes = Interpreter.evaluateProgram(false);
            if (evalRes.valid && evalRes.codePerSec > 0) {
              const eff = Math.min(0.95, GAME_CONFIG.OFFLINE_BASE_EFFICIENCY + Interpreter.getPrestigeLevel("core_offline") * 0.05);
              const earned = evalRes.codePerSec * cappedSec * eff;
              State.code += earned;
              State.stats.totalOutput += earned;
              State.stats.runOutput += earned;
              return { elapsedSec: cappedSec, earned, efficiency: eff };
            }
          }
          return null;
        } catch (err) {
          Terminal.log("ERROR", "Corrupted save detected; booted fresh kernel.");
          State = createInitialState();
          return null;
        }
      },

      showOfflineModal(report) {
        const hrs = Math.floor(report.elapsedSec / 3600);
        const mins = Math.floor((report.elapsedSec % 3600) / 60);
        const secs = Math.floor(report.elapsedSec % 60);
        const timeStr = hrs > 0 ? `${hrs}h ${mins}m` : `${mins}m ${secs}s`;
        UI.showModal("OFFLINE TELEMETRY REPORT", `
          <div style="display:flex;flex-direction:column;gap:10px;">
            <p>Your automated program continued executing while the workstation was offline.</p>
            <div class="tele-card">
              <div class="tele-label">OFFLINE DURATION (MAX 8H)</div>
              <div class="tele-val">${timeStr}</div>
            </div>
            <div class="tele-card">
              <div class="tele-label">OFFLINE EFFICIENCY</div>
              <div class="tele-val">${Math.round(report.efficiency * 100)}%</div>
            </div>
            <div class="tele-card">
              <div class="tele-label">CODE GENERATED</div>
              <div class="tele-val" style="color:var(--neon-green-bright);">+${formatNum(report.earned)} CODE</div>
            </div>
            <button class="btn btn-primary" onclick="UI.closeModal()">COLLECT & RESUME</button>
          </div>
        `);
      },

      exportSaveString() {
        this.saveGame(true);
        return btoa(unescape(encodeURIComponent(JSON.stringify(State))));
      },

      importSaveString(str) {
        try {
          const json = decodeURIComponent(escape(atob(str.trim())));
          const parsed = JSON.parse(json);
          if (!parsed || typeof parsed.code !== "number") throw new Error("Invalid save payload");
          localStorage.setItem(GAME_CONFIG.SAVE_KEY, JSON.stringify(parsed));
          this.loadGame();
          UI.refreshAll();
          UI.toast("SAVE IMPORTED SUCCESSFULLY", "Uncommon");
          Terminal.log("SYSTEM", "Save backup imported successfully.");
        } catch (err) {
          UI.toast("INVALID SAVE STRING", "Mythic");
        }
      },

      hardReset() {
        localStorage.removeItem(GAME_CONFIG.SAVE_KEY);
        State = createInitialState();
        Terminal.clear();
        Terminal.log("SYSTEM", "Factory reset complete. Kernel reinitialized.");
        UI.closeModal();
        Tutorial.evaluate();
        UI.switchView("incoming");
        UI.refreshAll();
      }
    };

    /* ==========================================================================
       MODULE 13: UI RENDERING ENGINE & INTERACTIVE VIEWS
       ========================================================================== */
    const UI = {
      currentView: "incoming",
      storageFilterFamily: "ALL",
      storageFilterRarity: "ALL",
      storageSort: "rarity",
      storageSearch: "",

      init() {
        this.refreshAll();
      },

      switchView(viewName) {
        this.currentView = viewName;
        document.querySelectorAll(".nav-btn").forEach(btn => {
          btn.classList.toggle("active", btn.dataset.view === viewName);
        });
        document.querySelectorAll(".view-section").forEach(sec => {
          sec.classList.toggle("active", sec.id === `view-${viewName}`);
        });
        this.refreshCurrentView();
        Tutorial.evaluate();
      },

      toggleMobileTerminal() {
        const panel = document.getElementById("terminal-panel");
        if (panel) panel.classList.toggle("mobile-open");
      },

      toast(msg, rarity = "Uncommon") {
        const stack = document.getElementById("toast-stack");
        if (!stack) return;
        const el = document.createElement("div");
        el.className = `toast-item rarity-${rarity}`;
        el.style.borderColor = `var(--rarity-${rarity.toLowerCase()})`;
        el.textContent = msg;
        stack.appendChild(el);
        setTimeout(() => {
          el.style.opacity = "0";
          el.style.transition = "opacity 0.25s ease";
          setTimeout(() => el.remove(), 260);
        }, 3000);
      },

      showModal(title, htmlBody) {
        document.getElementById("modal-title").textContent = title;
        document.getElementById("modal-body").innerHTML = htmlBody;
        document.getElementById("universal-modal").classList.add("open");
      },

      closeModal() {
        document.getElementById("universal-modal").classList.remove("open");
      },

      refreshAll() {
        this.updateTopBar();
        this.updateBadges();
        this.refreshCurrentView();
      },

      refreshCurrentView() {
        if (this.currentView === "incoming") this.renderIncoming();
        else if (this.currentView === "storage") this.renderStorage();
        else if (this.currentView === "builder") this.renderBuilder();
        else if (this.currentView === "upgrades") this.renderUpgrades();
        else if (this.currentView === "recompile") this.renderRecompile();
        else if (this.currentView === "codex") this.renderCodex();
        else if (this.currentView === "system") this.renderSystem();
      },

      updateTopBar() {
        const evalRes = Interpreter.evaluateProgram(false);
        document.getElementById("top-code").textContent = formatNum(State.code);
        document.getElementById("top-cps").textContent = `+${formatNum(State.isRunning && evalRes.valid ? evalRes.codePerSec : 0)}/s`;
        document.getElementById("top-output").textContent = formatNum(State.stats.totalOutput);
        document.getElementById("top-exec-count").textContent = `${formatNum(State.stats.totalExecutions, 0)} EXEC`;

        // Core Shards display
        const shardsBox = document.getElementById("top-shards-box");
        if (State.coreShards > 0 || Prestige.isUnlocked()) {
          shardsBox.style.display = "block";
          document.getElementById("top-shards").textContent = formatNum(State.coreShards, 0);
          document.getElementById("top-shard-bonus").textContent = `+${Math.round(State.coreShards * GAME_CONFIG.SHARD_BONUS_PER_SHARD * 100)}%`;
        }

        // Program Status Pill
        const pill = document.getElementById("program-status-pill");
        const statusText = document.getElementById("program-status-text");
        const tooltip = document.getElementById("program-status-tooltip");
        const runBtn = document.getElementById("btn-run-toggle");

        let status = "INACTIVE";
        let tipMsg = "No executable PRINT or FUNCTION snippet is slotted in Program Builder.";
        if (!evalRes.inactive && !evalRes.valid) {
          status = "ERROR";
          tipMsg = "DIAGNOSTIC ERROR: " + evalRes.errors.join(" | ");
        } else if (State.isRunning && evalRes.valid) {
          status = "RUNNING";
          tipMsg = `Program executing normally (${formatNum(evalRes.codePerExec)} Code every ${evalRes.cycleTime.toFixed(2)}s).`;
        } else if (!State.isRunning && evalRes.valid) {
          status = "PAUSED";
          tipMsg = "Program is valid and ready. Press ▶ RUN to start automatic execution.";
        }

        pill.className = `status-pill status-${status}`;
        statusText.textContent = status;
        tooltip.textContent = tipMsg;

        runBtn.textContent = State.isRunning ? "❚❚ PAUSE" : "▶ RUN";
        runBtn.className = State.isRunning ? "btn btn-amber btn-sm" : "btn btn-primary btn-sm";

        // Nav footer stats
        const unlockedCount = Object.values(State.unlockedFamilies).filter(Boolean).length;
        document.getElementById("nav-family-count").textContent = `${unlockedCount} / 7`;
        const cyclePct = State.isRunning && evalRes.valid ? Math.min(100, Math.round(State.cycleProgress * 100)) : 0;
        document.getElementById("nav-cycle-pct").textContent = `${cyclePct}%`;
        document.getElementById("nav-cycle-bar").style.width = `${cyclePct}%`;
      },

      updateBadges() {
        const qMax = Discovery.getQueueMax();
        const incBadge = document.getElementById("badge-incoming");
        incBadge.textContent = `${State.incomingQueue.length}/${qMax}`;
        incBadge.classList.toggle("alert", State.incomingQueue.length > 0);

        const totalStored = Object.values(State.storage).reduce((s, e) => s + e.count, 0);
        document.getElementById("badge-storage").textContent = formatNum(totalStored, 0);

        const activeSlots = State.programSlots.filter(s => s.snippetId !== null).length;
        document.getElementById("badge-builder").textContent = `${activeSlots}/${State.programSlots.length}`;

        const affordableUpgs = UPGRADE_CATALOG.filter(u => (State.upgrades[u.id] || 0) < u.maxLevel && State.code >= Upgrades.getCost(u)).length;
        const upgBadge = document.getElementById("badge-upgrades");
        upgBadge.textContent = affordableUpgs;
        upgBadge.classList.toggle("alert", affordableUpgs > 0);

        const recBadge = document.getElementById("badge-recompile");
        if (!Prestige.isUnlocked()) {
          recBadge.textContent = "LOCK";
        } else {
          const gain = Prestige.calculateShardGain();
          recBadge.textContent = gain > 0 ? `+${gain}` : "RDY";
          recBadge.classList.toggle("alert", gain > 0);
        }

        const codexPct = Math.round((Object.keys(State.discovered).length / SNIPPET_CATALOG.length) * 100);
        document.getElementById("badge-codex").textContent = `${codexPct}%`;
      },

      /* ----------------------------------------------------------------------
         VIEW 1: INCOMING CODE & BINARY DECODER
         ---------------------------------------------------------------------- */
      renderIncoming() {
        const container = document.getElementById("view-incoming");
        const qMax = Discovery.getQueueMax();
        const spawnInt = Discovery.getSpawnInterval();
        const pct = Math.min(100, (State.spawnTimer / spawnInt) * 100);
        const rareMax = Discovery.getRarePityMax();
        const epicMax = Discovery.getEpicPityMax();

        // Collect all Binary snippets currently in Storage for the Binary Decoder deck
        const storedBinaries = SNIPPET_CATALOG
          .filter(s => s.family === "BINARY" && (State.storage[s.id]?.count || 0) > 0)
          .map(def => ({ def, entry: State.storage[def.id] }));

        const totalBinaryCount = storedBinaries.reduce((s, b) => s + b.entry.count, 0);

        container.innerHTML = `
          <!-- BINARY DECODER DECK -->
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">BINARY PACKET DECODER <span style="font-size:12px;color:var(--text-secondary);">(${totalBinaryCount} STORED)</span></div>
              <div style="display:flex;gap:6px;align-items:center;">
                ${Interpreter.getUpgradeLevel("auto_decode") > 0 ? `<span class="rarity-badge rarity-Uncommon">AUTO-DECODER ACTIVE</span>` : ""}
                <button class="btn btn-primary btn-sm" onclick="Discovery.decodeAllBinaries()" ${totalBinaryCount === 0 ? "disabled" : ""}>DECODE ALL BINARY</button>
              </div>
            </div>
            <div class="panel-body">
              ${storedBinaries.length === 0 ? `
                <div style="color:var(--text-secondary);font-size:12px;">
                  No Binary packets in Storage. Download incoming Binary packets below to decode them into spendable Code.
                </div>
              ` : `
                <div class="binary-deck-grid">
                  ${storedBinaries.map(({ def, entry }) => {
                    const val = Discovery.getBinaryDecodeValue(def, entry.level);
                    return `
                      <div class="binary-chip rarity-${def.rarity}">
                        <div>
                          <div style="display:flex;align-items:center;gap:5px;">
                            <strong style="color:var(--neon-green-bright);font-size:13px;">${escapeHtml(def.code)}</strong>
                            <span style="font-size:11px;color:var(--text-secondary);">x${entry.count}</span>
                          </div>
                          <div style="font-size:11px;color:var(--neon-green);">+${formatNum(val)} Code each</div>
                        </div>
                        <button class="btn btn-primary btn-xs" onclick="Discovery.decodeBinary('${def.id}', 1)">DECODE</button>
                      </div>
                    `;
                  }).join("")}
                </div>
              `}
            </div>
          </div>

          <!-- INCOMING STREAM RECEIVER -->
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">INCOMING CODE STREAM [${State.incomingQueue.length} / ${qMax}]</div>
              <div style="display:flex;gap:6px;align-items:center;">
                <button class="btn btn-primary btn-sm" onclick="Discovery.collectAll()" ${State.incomingQueue.length === 0 ? "disabled" : ""}>DOWNLOAD ALL (${State.incomingQueue.length})</button>
              </div>
            </div>
            <div class="panel-body">
              <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px;margin-bottom:12px;">
                <div class="tele-card">
                  <div style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:4px;">
                    <span style="color:var(--text-secondary);">NEXT PACKET SCAN</span>
                    <strong style="color:var(--neon-green);" id="incoming-spawn-txt">${State.incomingQueue.length >= qMax ? "BUFFER FULL" : Math.max(0, spawnInt - State.spawnTimer).toFixed(1) + "s"}</strong>
                  </div>
                  <div class="progress-track">
                    <div class="progress-fill" id="incoming-spawn-bar" style="width:${pct}%;"></div>
                  </div>
                </div>

                <div class="tele-card">
                  <div style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:4px;">
                    <span style="color:var(--rarity-rare);">RARE+ PITY GUARANTEE</span>
                    <strong>${State.pityRare} / ${rareMax}</strong>
                  </div>
                  <div class="progress-track">
                    <div class="progress-fill" style="width:${Math.min(100, (State.pityRare / rareMax) * 100)}%;background:var(--rarity-rare);"></div>
                  </div>
                </div>

                <div class="tele-card">
                  <div style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:4px;">
                    <span style="color:var(--rarity-epic);">EPIC+ PITY GUARANTEE</span>
                    <strong>${State.pityEpic} / ${epicMax}</strong>
                  </div>
                  <div class="progress-track">
                    <div class="progress-fill" style="width:${Math.min(100, (State.pityEpic / epicMax) * 100)}%;background:var(--rarity-epic);"></div>
                  </div>
                </div>
              </div>

              ${State.incomingQueue.length === 0 ? `
                <div style="padding:24px;text-align:center;color:var(--text-secondary);border:1px dashed rgba(34,229,123,0.25);border-radius:4px;">
                  Scanning data bus for incoming code snippets...
                </div>
              ` : `
                <div class="grid-cards">
                  ${State.incomingQueue.map(pkt => {
                    const def = SNIPPET_MAP[pkt.snippetId];
                    const rOrder = GAME_CONFIG.RARITIES[def.rarity].order;
                    const salvageVal = GAME_CONFIG.RARITIES[def.rarity].salvage * Interpreter.getGlobalMultiplier();
                    return `
                      <div class="snippet-card rarity-${def.rarity} ${rOrder >= 3 ? "rare-pop" : ""}">
                        <div>
                          <div style="display:flex;justify-content:space-between;align-items:center;gap:4px;margin-bottom:6px;">
                            <span class="family-badge">${def.family}</span>
                            <div style="display:flex;gap:4px;align-items:center;">
                              ${pkt.isNew ? `<span class="rarity-badge rarity-Legendary">NEW</span>` : ""}
                              <span class="rarity-badge rarity-${def.rarity}">${def.rarity}</span>
                            </div>
                          </div>
                          <div style="font-weight:700;font-size:14px;margin-bottom:4px;">${escapeHtml(def.name)}</div>
                          <div class="code-box">${escapeHtml(def.code)}</div>
                          <div style="font-size:11.5px;color:var(--text-secondary);margin-top:6px;">${escapeHtml(def.desc)}</div>
                          <div style="font-size:11px;color:var(--neon-green);margin-top:4px;">⚡ ${escapeHtml(def.passive)}</div>
                        </div>
                        <div style="display:flex;gap:6px;margin-top:6px;">
                          <button class="btn btn-primary btn-sm" style="flex:1;" onclick="Discovery.collectPacket('${pkt.uid}')">DOWNLOAD</button>
                          <button class="btn btn-sm" onclick="Discovery.salvageIncoming('${pkt.uid}')" title="Convert directly into Code">+${formatNum(salvageVal)} CODE</button>
                        </div>
                      </div>
                    `;
                  }).join("")}
                </div>
              `}
            </div>
          </div>
        `;
      },

      /* ----------------------------------------------------------------------
         VIEW 2: STORAGE (COLLECTION MANAGEMENT & DUPLICATE UPGRADING)
         ---------------------------------------------------------------------- */
      renderStorage() {
        const container = document.getElementById("view-storage");
        const ownedItems = SNIPPET_CATALOG
          .filter(def => (State.storage[def.id]?.count || 0) > 0)
          .map(def => ({ def, entry: State.storage[def.id] }));

        const filtered = ownedItems.filter(({ def }) => {
          if (this.storageFilterFamily !== "ALL" && def.family !== this.storageFilterFamily) return false;
          if (this.storageFilterRarity !== "ALL" && def.rarity !== this.storageFilterRarity) return false;
          if (this.storageSearch) {
            const q = this.storageSearch.toLowerCase();
            if (!def.name.toLowerCase().includes(q) && !def.code.toLowerCase().includes(q) && !def.family.toLowerCase().includes(q)) {
              return false;
            }
          }
          return true;
        });

        filtered.sort((a, b) => {
          if (a.entry.favorite !== b.entry.favorite) return a.entry.favorite ? -1 : 1;
          if (this.storageSort === "rarity") {
            return GAME_CONFIG.RARITIES[b.def.rarity].order - GAME_CONFIG.RARITIES[a.def.rarity].order;
          } else if (this.storageSort === "level") {
            return b.entry.level - a.entry.level;
          } else if (this.storageSort === "copies") {
            return b.entry.count - a.entry.count;
          } else if (this.storageSort === "family") {
            return a.def.family.localeCompare(b.def.family);
          }
          return (b.def.baseOutput || b.def.baseValue || 0) - (a.def.baseOutput || a.def.baseValue || 0);
        });

        const families = ["ALL", ...Object.keys(GAME_CONFIG.FAMILIES)];
        const rarities = ["ALL", ...Object.keys(GAME_CONFIG.RARITIES)];

        container.innerHTML = `
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">SNIPPET STORAGE REPOSITORY (${ownedItems.length} UNIQUE)</div>
              <div style="display:flex;gap:6px;flex-wrap:wrap;">
                <input type="text" class="input-ctrl" placeholder="Search code or name..." value="${escapeHtml(this.storageSearch)}" oninput="UI.storageSearch=this.value;UI.renderStorage();" />
                <select class="select-ctrl" onchange="UI.storageFilterRarity=this.value;UI.renderStorage();">
                  ${rarities.map(r => `<option value="${r}" ${this.storageFilterRarity === r ? "selected" : ""}>${r === "ALL" ? "ALL RARITIES" : r.toUpperCase()}</option>`).join("")}
                </select>
                <select class="select-ctrl" onchange="UI.storageSort=this.value;UI.renderStorage();">
                  <option value="rarity" ${this.storageSort === "rarity" ? "selected" : ""}>SORT: RARITY</option>
                  <option value="value" ${this.storageSort === "value" ? "selected" : ""}>SORT: POWER</option>
                  <option value="level" ${this.storageSort === "level" ? "selected" : ""}>SORT: LEVEL</option>
                  <option value="copies" ${this.storageSort === "copies" ? "selected" : ""}>SORT: COPIES</option>
                  <option value="family" ${this.storageSort === "family" ? "selected" : ""}>SORT: FAMILY</option>
                </select>
              </div>
            </div>
            <div class="panel-body">
              <div style="display:flex;gap:5px;flex-wrap:wrap;margin-bottom:12px;">
                ${families.map(f => `
                  <button class="btn btn-xs ${this.storageFilterFamily === f ? "btn-primary" : ""}" onclick="UI.storageFilterFamily='${f}';UI.renderStorage();">${f}</button>
                `).join("")}
              </div>

              ${filtered.length === 0 ? `
                <div style="padding:20px;text-align:center;color:var(--text-secondary);">No snippets match your current filter.</div>
              ` : `
                <div class="grid-cards">
                  ${filtered.map(({ def, entry }) => {
                    const slotted = Builder.getSlottedCount(def.id);
                    const upgCost = GAME_CONFIG.getSnippetUpgradeCost(def, entry.level);
                    const canUpgrade = (entry.count - 1 >= upgCost.duplicates) && (State.code >= upgCost.code);
                    const lvMult = Interpreter.getSnippetEffectiveLevelMult(def.id);
                    const salvageVal = GAME_CONFIG.RARITIES[def.rarity].salvage * Interpreter.getGlobalMultiplier();

                    return `
                      <div class="snippet-card rarity-${def.rarity}">
                        <div>
                          <div style="display:flex;justify-content:space-between;align-items:center;gap:4px;margin-bottom:5px;">
                            <div style="display:flex;gap:4px;align-items:center;">
                              <span class="family-badge">${def.family}</span>
                              <span class="rarity-badge rarity-${def.rarity}">${def.rarity}</span>
                            </div>
                            <button class="btn btn-xs" onclick="State.storage['${def.id}'].favorite=!State.storage['${def.id}'].favorite;UI.renderStorage();" title="Toggle favorite" style="color:${entry.favorite ? "#fbbf24" : "var(--text-muted)"};">★</button>
                          </div>

                          <div style="display:flex;justify-content:space-between;align-items:baseline;margin-bottom:4px;">
                            <strong style="font-size:14px;">${escapeHtml(def.name)}</strong>
                            <span style="font-size:12px;color:var(--neon-green-bright);">Lv.${entry.level} (x${lvMult.toFixed(2)})</span>
                          </div>

                          <div class="code-box">${escapeHtml(def.code)}</div>

                          <div style="display:flex;justify-content:space-between;font-size:11px;margin-top:6px;color:var(--text-secondary);">
                            <span>Owned: <strong style="color:var(--text-primary);">x${entry.count}</strong></span>
                            <span>${slotted > 0 ? `<strong style="color:var(--neon-green);">IN PROGRAM (${slotted})</strong>` : `CPU: ${def.cpuCost}`}</span>
                          </div>

                          <div style="font-size:11px;color:var(--neon-green);margin-top:4px;">⚡ ${escapeHtml(def.passive)}</div>
                        </div>

                        <div style="display:flex;flex-direction:column;gap:5px;margin-top:6px;">
                          <button class="btn btn-sm ${canUpgrade ? "btn-primary" : ""}" onclick="Upgrades.upgradeSnippet('${def.id}')" ${canUpgrade ? "" : "disabled"}>
                            UPGRADE (${upgCost.duplicates} DUP + ${formatNum(upgCost.code)} CODE)
                          </button>
                          <div style="display:flex;gap:5px;">
                            ${def.family === "BINARY" ? `
                              <button class="btn btn-primary btn-xs" style="flex:1;" onclick="Discovery.decodeBinary('${def.id}', 1)">DECODE 1</button>
                            ` : `
                              <button class="btn btn-xs" style="flex:1;" onclick="Builder.selectedPaletteId='${def.id}';UI.switchView('builder');" ${Builder.getAvailableCopies(def.id) <= 0 ? "disabled" : ""}>EQUIP IN BUILDER</button>
                            `}
                            <button class="btn btn-xs" onclick="Discovery.salvageStored('${def.id}', 1)" ${entry.count <= 1 ? "disabled" : ""} title="Salvage 1 duplicate copy">SALVAGE (+${formatNum(salvageVal)})</button>
                          </div>
                        </div>
                      </div>
                    `;
                  }).join("")}
                </div>
              `}
            </div>
          </div>
        `;
      },

      /* ----------------------------------------------------------------------
         VIEW 3: PROGRAM BUILDER (VISUAL WORKSPACE + LIVE TELEMETRY)
         ---------------------------------------------------------------------- */
      renderBuilder() {
        const container = document.getElementById("view-builder");
        const evalRes = Interpreter.evaluateProgram(false);

        // Available executable/modifier snippets in storage
        const paletteSnippets = SNIPPET_CATALOG
          .filter(def => def.family !== "BINARY" && (State.storage[def.id]?.count || 0) > 0)
          .sort((a, b) => GAME_CONFIG.FAMILIES[a.family].unlockCost - GAME_CONFIG.FAMILIES[b.family].unlockCost || GAME_CONFIG.RARITIES[b.rarity].order - GAME_CONFIG.RARITIES[a.rarity].order);

        const selDef = Builder.selectedPaletteId ? SNIPPET_MAP[Builder.selectedPaletteId] : null;

        container.innerHTML = `
          <!-- LIVE TELEMETRY BAR -->
          <div class="telemetry-grid">
            <div class="tele-card">
              <div class="tele-label">EST. CODE / EXEC</div>
              <div class="tele-val">${formatNum(evalRes.codePerExec)}</div>
            </div>
            <div class="tele-card">
              <div class="tele-label">EST. CODE / SEC</div>
              <div class="tele-val">${formatNum(evalRes.codePerSec)}/s</div>
            </div>
            <div class="tele-card">
              <div class="tele-label">CYCLE TIME</div>
              <div class="tele-val">${evalRes.cycleTime.toFixed(2)}s</div>
            </div>
            <div class="tele-card">
              <div class="tele-label">GLOBAL MULT</div>
              <div class="tele-val">x${formatNum(evalRes.totalMultiplier)}</div>
            </div>
            <div class="tele-card" style="${evalRes.usedCpu > evalRes.maxCpu ? "border-color:var(--status-error);" : ""}">
              <div class="tele-label">CPU LOAD</div>
              <div class="tele-val" style="${evalRes.usedCpu > evalRes.maxCpu ? "color:var(--status-error);" : ""}">${evalRes.usedCpu} / ${evalRes.maxCpu}</div>
            </div>
          </div>

          ${evalRes.errors.length > 0 ? `
            <div style="background:rgba(251,113,133,0.12);border:1px solid var(--status-error);border-radius:4px;padding:9px 12px;margin-bottom:12px;color:#ffd6de;">
              <strong>[PROGRAM ERROR]</strong> ${escapeHtml(evalRes.errors.join(" • "))}
            </div>
          ` : ""}

          <div class="builder-layout">
            <!-- LEFT SNIPPET PALETTE -->
            <div class="panel" style="margin-bottom:0;">
              <div class="panel-header">
                <div class="panel-title">SNIPPET PALETTE</div>
              </div>
              <div class="panel-body">
                <div style="font-size:11px;color:var(--text-secondary);margin-bottom:8px;">
                  ${selDef
                    ? `<strong style="color:var(--neon-green-bright);">SELECTED: ${escapeHtml(selDef.code)}</strong> — Click any highlighted target slot on the right.`
                    : "Click or drag a snippet to assign it to a Program Slot."}
                </div>
                <div class="palette-list">
                  ${paletteSnippets.map(def => {
                    const entry = State.storage[def.id];
                    const avail = Builder.getAvailableCopies(def.id);
                    const isSelected = Builder.selectedPaletteId === def.id;
                    return `
                      <div class="palette-item rarity-${def.rarity} ${isSelected ? "selected" : ""}"
                           draggable="${avail > 0}"
                           ondragstart="event.dataTransfer.setData('text/plain', '${def.id}')"
                           onclick="Builder.selectPaletteSnippet('${def.id}')">
                        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:3px;">
                          <span class="family-badge">${def.family}</span>
                          <span style="font-size:11px;color:${avail > 0 ? "var(--neon-green)" : "var(--text-muted)"};">Avail: ${avail}/${entry.count}</span>
                        </div>
                        <div style="font-weight:700;font-size:12px;color:var(--text-primary);">${escapeHtml(def.code)}</div>
                        <div style="font-size:10.5px;color:var(--text-secondary);margin-top:2px;">Lv.${entry.level} • ${def.cpuCost} CPU • ${escapeHtml(def.passive)}</div>
                      </div>
                    `;
                  }).join("")}
                </div>
              </div>
            </div>

            <!-- RIGHT EXECUTION PIPELINE SLOTS -->
            <div class="panel" style="margin-bottom:0;">
              <div class="panel-header">
                <div class="panel-title">EXECUTION PIPELINE (${State.programSlots.length} THREADS)</div>
                <div style="display:flex;gap:6px;">
                  <button class="btn btn-xs" onclick="State.programSlots.forEach((_,i)=>Builder.clearTopSlot(i))">CLEAR ALL</button>
                </div>
              </div>
              <div class="panel-body">
                <div class="exec-slots-container">
                  ${State.programSlots.map((slot, idx) => {
                    const mainDef = slot.snippetId ? SNIPPET_MAP[slot.snippetId] : null;
                    const canAcceptPrimary = selDef && (selDef.family === "PRINT" || selDef.family === "FUNCTION");

                    if (!mainDef) {
                      return `
                        <div class="prog-slot empty-slot ${canAcceptPrimary ? "compatible-highlight" : ""}"
                             ondragover="event.preventDefault();this.classList.add('drag-over');"
                             ondragleave="this.classList.remove('drag-over');"
                             ondrop="event.preventDefault();this.classList.remove('drag-over');Builder.assignToTopSlot(${idx}, event.dataTransfer.getData('text/plain'));"
                             onclick="if(Builder.selectedPaletteId) Builder.assignToTopSlot(${idx}, Builder.selectedPaletteId);">
                          <div style="font-family:var(--font-display);font-weight:700;color:var(--text-secondary);">THREAD #${idx + 1} // EMPTY</div>
                          <div style="font-size:11px;color:var(--text-muted);">
                            ${canAcceptPrimary ? `Click to insert ${escapeHtml(selDef.code)}` : "Drop or click a PRINT or FUNCTION snippet to assign"}
                          </div>
                        </div>
                      `;
                    }

                    const loopDef = slot.loopId ? SNIPPET_MAP[slot.loopId] : null;
                    const condDef = slot.condId ? SNIPPET_MAP[slot.condId] : null;
                    const varDef = slot.varId ? SNIPPET_MAP[slot.varId] : null;
                    const arrDef = slot.arrayId ? SNIPPET_MAP[slot.arrayId] : null;

                    const renderModSocket = (famKey, modKey, curDef, label) => {
                      const isCompat = selDef && selDef.family === famKey;
                      const rCls = curDef ? `filled rarity-${curDef.rarity}` : "";
                      const hCls = isCompat ? "compatible-highlight" : "";
                      return `
                        <div class="mod-socket ${rCls} ${hCls}"
                             onclick="event.stopPropagation(); if(Builder.selectedPaletteId && SNIPPET_MAP[Builder.selectedPaletteId].family==='${famKey}') { Builder.assignToTopSlot(${idx}, Builder.selectedPaletteId); } else if (${Boolean(curDef)}) { Builder.removeModifier(${idx}, '${modKey}'); }"
                             title="${curDef ? "Click to detach " + curDef.code : "Attach a " + famKey + " snippet"}">
                          <span>${label}:</span>
                          <strong>${curDef ? escapeHtml(curDef.code) + " ✕" : "None"}</strong>
                        </div>
                      `;
                    };

                    return `
                      <div class="prog-slot rarity-${mainDef.rarity}"
                           style="border-left:4px solid var(--rarity-${mainDef.rarity.toLowerCase()});"
                           ondragover="event.preventDefault();this.classList.add('drag-over');"
                           ondragleave="this.classList.remove('drag-over');"
                           ondrop="event.preventDefault();this.classList.remove('drag-over');Builder.assignToTopSlot(${idx}, event.dataTransfer.getData('text/plain'));"
                           onclick="if(Builder.selectedPaletteId) Builder.assignToTopSlot(${idx}, Builder.selectedPaletteId);">

                        <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;">
                          <div style="display:flex;align-items:center;gap:6px;">
                            <span style="font-family:var(--font-display);font-weight:700;color:var(--text-secondary);">#${idx + 1}</span>
                            <span class="family-badge">${mainDef.family}</span>
                            <span class="rarity-badge rarity-${mainDef.rarity}">${mainDef.rarity}</span>
                            <strong style="color:var(--neon-green-bright);font-size:13.5px;">${escapeHtml(mainDef.code)}</strong>
                          </div>
                          <div style="display:flex;gap:4px;">
                            <button class="btn btn-xs" onclick="event.stopPropagation();Builder.moveSlot(${idx}, -1)" ${idx === 0 ? "disabled" : ""}>▲</button>
                            <button class="btn btn-xs" onclick="event.stopPropagation();Builder.moveSlot(${idx}, 1)" ${idx === State.programSlots.length - 1 ? "disabled" : ""}>▼</button>
                            <button class="btn btn-danger btn-xs" onclick="event.stopPropagation();Builder.clearTopSlot(${idx})">REMOVE</button>
                          </div>
                        </div>

                        <div style="font-size:11px;color:var(--text-secondary);margin-top:4px;">
                          Lv.${State.storage[mainDef.id]?.level || 1} • ${mainDef.cpuCost} CPU • ${escapeHtml(mainDef.passive)}
                        </div>

                        <!-- FUNCTION NESTED BODY -->
                        ${mainDef.family === "FUNCTION" ? `
                          <div class="func-children-box" onclick="event.stopPropagation();">
                            <div style="font-size:11px;color:var(--rarity-rare);font-weight:700;">
                              FUNCTION BODY (${slot.children.length} / ${mainDef.internalSlots} SLOTS)
                            </div>
                            ${slot.children.map((c, cIdx) => {
                              const cDef = SNIPPET_MAP[c.snippetId];
                              return `
                                <div class="child-slot-row">
                                  <div>
                                    <span class="rarity-badge rarity-${cDef.rarity}">${cDef.rarity}</span>
                                    <strong style="margin-left:6px;color:var(--neon-green-bright);">${escapeHtml(cDef.code)}</strong>
                                  </div>
                                  <button class="btn btn-danger btn-xs" onclick="Builder.removeFunctionChild(${idx}, ${cIdx})">✕</button>
                                </div>
                              `;
                            }).join("")}
                            ${slot.children.length < mainDef.internalSlots ? `
                              <div class="mod-socket ${selDef && selDef.family === "PRINT" ? "compatible-highlight" : ""}"
                                   style="justify-content:center;padding:6px;"
                                   ondragover="event.preventDefault();"
                                   ondrop="event.preventDefault();event.stopPropagation();Builder.assignToFunctionChild(${idx}, event.dataTransfer.getData('text/plain'));"
                                   onclick="if(Builder.selectedPaletteId) Builder.assignToFunctionChild(${idx}, Builder.selectedPaletteId);">
                                + ${selDef && selDef.family === "PRINT" ? `Click to insert ${escapeHtml(selDef.code)}` : "Select or drag a PRINT snippet here"}
                              </div>
                            ` : ""}
                          </div>
                        ` : ""}

                        <!-- ATTACHMENT SOCKETS (LOOP, CONDITION, VARIABLE, ARRAY) -->
                        <div class="slot-modifiers">
                          ${State.unlockedFamilies.LOOP ? renderModSocket("LOOP", "loopId", loopDef, "LOOP") : ""}
                          ${State.unlockedFamilies.CONDITION ? renderModSocket("CONDITION", "condId", condDef, "COND") : ""}
                          ${State.unlockedFamilies.VARIABLE ? renderModSocket("VARIABLE", "varId", varDef, "VAR") : ""}
                          ${State.unlockedFamilies.ARRAY ? renderModSocket("ARRAY", "arrayId", arrDef, "ARRAY") : ""}
                        </div>
                      </div>
                    `;
                  }).join("")}
                </div>
              </div>
            </div>
          </div>
        `;
      },

      /* ----------------------------------------------------------------------
         VIEW 4: UPGRADES & PROGRESSIVE FAMILY UNLOCKS
         ---------------------------------------------------------------------- */
      renderUpgrades() {
        const container = document.getElementById("view-upgrades");
        const categories = ["Processor", "Discovery", "Production", "Automation"];
        const lockableFamilies = Object.values(GAME_CONFIG.FAMILIES).filter(f => !f.unlockedAtStart);

        container.innerHTML = `
          <!-- PROGRESSIVE FAMILY UNLOCKS -->
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">PROGRAMMING PARADIGM UNLOCKS (FAMILIES)</div>
            </div>
            <div class="panel-body">
              <div class="grid-cards">
                ${lockableFamilies.map(fam => {
                  const unlocked = State.unlockedFamilies[fam.name];
                  const canAfford = !unlocked && State.code >= fam.unlockCost;
                  return `
                    <div class="snippet-card rarity-${fam.rarity}">
                      <div>
                        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:5px;">
                          <strong style="font-family:var(--font-display);font-size:16px;color:var(--neon-green-bright);">${fam.name}</strong>
                          <span class="rarity-badge rarity-${fam.rarity}">${fam.rarity} FAMILY</span>
                        </div>
                        <div style="font-size:11.5px;color:var(--text-secondary);">${escapeHtml(fam.tagline)}</div>
                      </div>
                      <div style="margin-top:8px;">
                        ${unlocked ? `
                          <button class="btn btn-sm" style="width:100%;border-color:var(--neon-green);color:var(--neon-green);" disabled>✓ UNLOCKED & ACTIVE</button>
                        ` : `
                          <button class="btn btn-sm ${canAfford ? "btn-primary" : ""}" style="width:100%;" onclick="Upgrades.unlockFamily('${fam.name}')" ${canAfford ? "" : "disabled"}>
                            UNLOCK ${fam.name} (${formatNum(fam.unlockCost)} CODE)
                          </button>
                        `}
                      </div>
                    </div>
                  `;
                }).join("")}
              </div>
            </div>
          </div>

          <!-- SYSTEM UPGRADE CATEGORIES -->
          ${categories.map(cat => {
            const list = UPGRADE_CATALOG.filter(u => u.category === cat);
            return `
              <div class="panel">
                <div class="panel-header">
                  <div class="panel-title">${cat.toUpperCase()} UPGRADES</div>
                  ${cat === "Automation" && Interpreter.getUpgradeLevel("auto_buy") > 0 ? `
                    <button class="btn btn-xs ${State.autoBuyEnabled ? "btn-primary" : ""}" onclick="State.autoBuyEnabled=!State.autoBuyEnabled;UI.renderUpgrades();">
                      AUTO-TUNER: ${State.autoBuyEnabled ? "ON" : "OFF"}
                    </button>
                  ` : ""}
                </div>
                <div class="panel-body">
                  <div class="grid-cards">
                    ${list.map(u => {
                      const lv = State.upgrades[u.id] || 0;
                      const maxed = lv >= u.maxLevel;
                      const cost = Upgrades.getCost(u);
                      const canAfford = !maxed && State.code >= cost;
                      return `
                        <div class="snippet-card rarity-${canAfford ? "Uncommon" : "Common"}">
                          <div>
                            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;">
                              <strong style="font-size:13.5px;">${escapeHtml(u.name)}</strong>
                              <span style="font-size:11px;color:var(--neon-green);">Lv.${lv} / ${u.maxLevel}</span>
                            </div>
                            <div style="font-size:11.5px;color:var(--text-secondary);">${escapeHtml(u.desc)}</div>
                            <div style="font-size:11px;color:var(--neon-green-bright);margin-top:5px;">Current: ${u.effectText(lv)}</div>
                          </div>
                          <div style="margin-top:8px;">
                            <button class="btn btn-sm ${canAfford ? "btn-primary" : ""}" style="width:100%;" onclick="Upgrades.buy('${u.id}')" ${canAfford ? "" : "disabled"}>
                              ${maxed ? "MAXED OUT" : `UPGRADE (${formatNum(cost)} CODE)`}
                            </button>
                          </div>
                        </div>
                      `;
                    }).join("")}
                  </div>
                </div>
              </div>
            `;
          }).join("")}
        `;
      },

      /* ----------------------------------------------------------------------
         VIEW 5: RECOMPILE (PRESTIGE SYSTEM)
         ---------------------------------------------------------------------- */
      renderRecompile() {
        const container = document.getElementById("view-recompile");
        const unlocked = Prestige.isUnlocked();
        const shardGain = Prestige.calculateShardGain();

        container.innerHTML = `
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">SYSTEM RECOMPILE // PRESTIGE ARCHITECTURE</div>
              <span class="rarity-badge rarity-Epic">CORE SHARDS: ${formatNum(State.coreShards, 0)} (+${Math.round(State.coreShards * GAME_CONFIG.SHARD_BONUS_PER_SHARD * 100)}% OUTPUT)</span>
            </div>
            <div class="panel-body">
              ${!unlocked ? `
                <div style="padding:18px;border:1px dashed var(--rarity-epic);border-radius:4px;text-align:center;">
                  <div style="font-family:var(--font-display);font-size:18px;font-weight:700;color:var(--rarity-epic);margin-bottom:6px;">
                    RECOMPILE LOCKED
                  </div>
                  <p style="color:var(--text-secondary);margin-bottom:10px;">
                    Reach <strong>${formatNum(GAME_CONFIG.RECOMPILE_UNLOCK_OUTPUT)} Total Output</strong> to unlock system recompilation and Core Shards.
                  </p>
                  <div class="progress-track" style="max-width:400px;margin:0 auto;">
                    <div class="progress-fill" style="width:${Math.min(100, (State.stats.totalOutput / GAME_CONFIG.RECOMPILE_UNLOCK_OUTPUT) * 100)}%;background:var(--rarity-epic);"></div>
                  </div>
                  <div style="font-size:11px;margin-top:5px;">${formatNum(State.stats.totalOutput)} / ${formatNum(GAME_CONFIG.RECOMPILE_UNLOCK_OUTPUT)} Output</div>
                </div>
              ` : `
                <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:10px;margin-bottom:12px;">
                  <div class="tele-card" style="border-color:var(--status-error);">
                    <div class="tele-label" style="color:var(--status-error);">WHAT RESETS ON RECOMPILE</div>
                    <ul style="font-size:11.5px;color:var(--text-secondary);margin-left:16px;margin-top:4px;">
                      <li>Current spendable Code & Run Output</li>
                      <li>Temporary Processor/Discovery/Prod/Auto Upgrades</li>
                      <li>Duplicate snippet stacks & temporary levels</li>
                      <li>Current Program Builder slot layout</li>
                    </ul>
                  </div>
                  <div class="tele-card" style="border-color:var(--neon-green);">
                    <div class="tele-label" style="color:var(--neon-green);">WHAT PERSISTS PERMANENTLY</div>
                    <ul style="font-size:11.5px;color:var(--text-secondary);margin-left:16px;margin-top:4px;">
                      <li>All Core Shards & Core Shard Upgrades</li>
                      <li>All Unlocked Snippet Families</li>
                      <li>Discovered Snippet Codex & Achievements</li>
                      <li>Starter copy of each unlocked family</li>
                    </ul>
                  </div>
                </div>

                <div style="display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:10px;background:var(--bg-inset);padding:12px;border:1px solid var(--rarity-epic);border-radius:4px;">
                  <div>
                    <div style="font-size:12px;color:var(--text-secondary);">ESTIMATED RECOMPILE YIELD (BASED ON CURRENT RUN OUTPUT: ${formatNum(State.stats.runOutput)})</div>
                    <div style="font-family:var(--font-display);font-size:22px;font-weight:700;color:var(--rarity-epic);">+${formatNum(shardGain, 0)} CORE SHARDS</div>
                  </div>
                  <button class="btn btn-primary" style="background:linear-gradient(180deg,#6b21a8,#4c1d95);border-color:var(--rarity-epic);" onclick="Prestige.executeRecompile()" ${shardGain <= 0 ? "disabled" : ""}>
                    EXECUTE RECOMPILE (+${formatNum(shardGain, 0)} SHARDS)
                  </button>
                </div>
              `}
            </div>
          </div>

          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">CORE SHARD PERMANENT MATRIX</div>
            </div>
            <div class="panel-body">
              <div class="grid-cards">
                ${PRESTIGE_UPGRADES.map(u => {
                  const lv = State.prestigeUpgrades[u.id] || 0;
                  const maxed = lv >= u.maxLevel;
                  const cost = Prestige.getCoreUpgradeCost(u);
                  const canAfford = !maxed && State.coreShards >= cost;
                  return `
                    <div class="snippet-card rarity-Epic">
                      <div>
                        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;">
                          <strong style="font-size:13.5px;">${escapeHtml(u.name)}</strong>
                          <span style="font-size:11px;color:var(--rarity-epic);">Lv.${lv} / ${u.maxLevel}</span>
                        </div>
                        <div style="font-size:11.5px;color:var(--text-secondary);">${escapeHtml(u.desc)}</div>
                        <div style="font-size:11px;color:var(--neon-green-bright);margin-top:5px;">Effect: ${u.effectText(lv)}</div>
                      </div>
                      <div style="margin-top:8px;">
                        <button class="btn btn-sm ${canAfford ? "btn-primary" : ""}" style="width:100%;" onclick="Prestige.buyCoreUpgrade('${u.id}')" ${canAfford ? "" : "disabled"}>
                          ${maxed ? "MAXED" : `INFUSE (${cost} SHARDS)`}
                        </button>
                      </div>
                    </div>
                  `;
                }).join("")}
              </div>
            </div>
          </div>
        `;
      },

      /* ----------------------------------------------------------------------
         VIEW 6: CODEX & ACHIEVEMENTS
         ---------------------------------------------------------------------- */
      renderCodex() {
        const container = document.getElementById("view-codex");
        const discCount = Object.keys(State.discovered).length;
        const achCount = Object.keys(State.achievements).length;

        container.innerHTML = `
          <!-- ACHIEVEMENTS -->
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">SYSTEM ACHIEVEMENTS (${achCount} / ${ACHIEVEMENTS.length})</div>
            </div>
            <div class="panel-body">
              <div class="grid-cards">
                ${ACHIEVEMENTS.map(ach => {
                  const done = !!State.achievements[ach.id];
                  return `
                    <div class="snippet-card rarity-${done ? "Legendary" : "Common"}" style="opacity:${done ? 1 : 0.72};">
                      <div>
                        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;">
                          <strong style="font-size:13.5px;color:${done ? "var(--rarity-legendary)" : "var(--text-primary)"};">${escapeHtml(ach.name)}</strong>
                          <span class="rarity-badge rarity-${done ? "Legendary" : "Common"}">${done ? "UNLOCKED" : "LOCKED"}</span>
                        </div>
                        <div style="font-size:11.5px;color:var(--text-secondary);">${escapeHtml(ach.desc)}</div>
                      </div>
                      <div style="font-size:11px;color:var(--neon-green);margin-top:6px;">Reward: ${escapeHtml(ach.rewardText)}</div>
                    </div>
                  `;
                }).join("")}
              </div>
            </div>
          </div>

          <!-- DISCOVERY CODEX -->
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">SNIPPET DISCOVERY INDEX (${discCount} / ${SNIPPET_CATALOG.length})</div>
            </div>
            <div class="panel-body">
              ${Object.keys(GAME_CONFIG.FAMILIES).map(famKey => {
                const famSnips = SNIPPET_CATALOG.filter(s => s.family === famKey);
                const famUnlocked = State.unlockedFamilies[famKey];
                return `
                  <div style="margin-bottom:14px;">
                    <div style="font-family:var(--font-display);font-weight:700;font-size:14px;color:var(--neon-green);margin-bottom:6px;border-bottom:1px solid rgba(34,229,123,0.2);padding-bottom:3px;">
                      ${famKey} FAMILY ${famUnlocked ? "" : "(LOCKED PARADIGM)"}
                    </div>
                    <div class="grid-cards">
                      ${famSnips.map(def => {
                        const found = !!State.discovered[def.id];
                        return `
                          <div class="snippet-card rarity-${found ? def.rarity : "Common"}" style="opacity:${found ? 1 : 0.5};">
                            <div style="display:flex;justify-content:space-between;align-items:center;">
                              <strong>${found ? escapeHtml(def.name) : "??? UNDISCOVERED ???"}</strong>
                              <span class="rarity-badge rarity-${def.rarity}">${def.rarity}</span>
                            </div>
                            <div class="code-box">${found ? escapeHtml(def.code) : "0x????????"}</div>
                            <div style="font-size:11px;color:var(--text-secondary);">
                              ${found ? escapeHtml(def.passive) : (famUnlocked ? "Continue scanning Incoming Code to discover." : `Unlock ${famKey} in Upgrades first.`)}
                            </div>
                          </div>
                        `;
                      }).join("")}
                    </div>
                  </div>
                `;
              }).join("")}
            </div>
          </div>
        `;
      },

      /* ----------------------------------------------------------------------
         VIEW 7: SYSTEM, STATISTICS & SAVE DATA MANAGEMENT
         ---------------------------------------------------------------------- */
      renderSystem() {
        const container = document.getElementById("view-system");
        container.innerHTML = `
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">SYSTEM TELEMETRY & LIFETIME STATISTICS</div>
            </div>
            <div class="panel-body">
              <div class="telemetry-grid">
                <div class="tele-card"><div class="tele-label">LIFETIME OUTPUT</div><div class="tele-val">${formatNum(State.stats.totalOutput)}</div></div>
                <div class="tele-card"><div class="tele-label">TOTAL EXECUTIONS</div><div class="tele-val">${formatNum(State.stats.totalExecutions, 0)}</div></div>
                <div class="tele-card"><div class="tele-label">BINARIES DECODED</div><div class="tele-val">${formatNum(State.stats.binariesDecoded, 0)}</div></div>
                <div class="tele-card"><div class="tele-label">SNIPPETS COLLECTED</div><div class="tele-val">${formatNum(State.stats.snippetsCollected, 0)}</div></div>
                <div class="tele-card"><div class="tele-label">RECOMPILES</div><div class="tele-val">${State.stats.recompiles}</div></div>
              </div>
            </div>
          </div>

          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">SAVE BACKUP & WORKSTATION CONTROLS</div>
            </div>
            <div class="panel-body" style="display:flex;flex-direction:column;gap:10px;">
              <div style="display:flex;flex-wrap:wrap;gap:8px;">
                <button class="btn btn-primary" onclick="Game.saveGame(false)">MANUAL SAVE</button>
                <button class="btn" onclick="Tutorial.restart()">RESTART TUTORIAL</button>
                <button class="btn" onclick="document.getElementById('save-io-box').value = Game.exportSaveString();">EXPORT SAVE STRING</button>
                <button class="btn" onclick="Game.importSaveString(document.getElementById('save-io-box').value);">IMPORT SAVE STRING</button>
                <button class="btn btn-danger" onclick="UI.showModal('CONFIRM FACTORY RESET', '<p style=margin-bottom:12px;>This will permanently wipe all progress, Core Shards, and Codex discoveries.</p><button class=\\'btn btn-danger\\' onclick=\\'Game.hardReset()\\'>CONFIRM WIPE</button>');">HARD RESET</button>
              </div>
              <textarea id="save-io-box" class="input-ctrl" rows="4" placeholder="Exported Base64 save string appears here, or paste a save string and click IMPORT SAVE STRING..."></textarea>
            </div>
          </div>
        `;
      }
    };

    window.onload = function () {
      Game.init();
    };
  </script>
</body>
</html>
