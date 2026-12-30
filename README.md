<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>LiquidScan — Scanner de Produits Hors-Ligne</title>

  <!-- Métadonnées PWA & icônes (GitHub Pages / Mobile / Tablette) -->
  <meta name="theme-color" content="#070b14" />
  <meta name="application-name" content="LiquidScan" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="LiquidScan" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="mobile-web-app-capable" content="yes" />
  <link id="pwa-manifest-link" rel="manifest" href="data:application/manifest+json,{}" />
  <link id="favicon-svg" rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%2338bdf8'/%3E%3Cstop offset='100%25' stop-color='%238b5cf6'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='64' height='64' rx='16' fill='%23070b14'/%3E%3Crect x='4' y='4' width='56' height='56' rx='14' fill='url(%23g)' fill-opacity='0.22' stroke='rgba(255,255,255,0.45)' stroke-width='2'/%3E%3Cpath d='M16 23v-5a2 2 0 0 1 2-2h5M41 16h5a2 2 0 0 1 2 2v5M48 41v5a2 2 0 0 1-2 2h-5M23 48h-5a2 2 0 0 1-2-2v-5' fill='none' stroke='%23ffffff' stroke-width='3.5' stroke-linecap='round'/%3E%3Cline x1='14' y1='32' x2='50' y2='32' stroke='%2338bdf8' stroke-width='3.5' stroke-linecap='round'/%3E%3C/svg%3E" />
  <link id="apple-touch-icon" rel="apple-touch-icon" sizes="180x180" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%2338bdf8'/%3E%3Cstop offset='100%25' stop-color='%238b5cf6'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='180' height='180' rx='42' fill='%23070b14'/%3E%3Crect x='10' y='10' width='160' height='160' rx='36' fill='url(%23g)' fill-opacity='0.25' stroke='rgba(255,255,255,0.5)' stroke-width='4'/%3E%3Cpath d='M44 64V48a6 6 0 0 1 6-6h16M114 42h16a6 6 0 0 1 6 6v16M136 116v16a6 6 0 0 1-6 6h-16M66 138H50a6 6 0 0 1-6-6v-16' fill='none' stroke='%23ffffff' stroke-width='9' stroke-linecap='round'/%3E%3Cline x1='36' y1='90' x2='144' y2='90' stroke='%2338bdf8' stroke-width='9' stroke-linecap='round'/%3E%3C/svg%3E" />

  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/@zxing/browser@latest/umd/index.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --glass-bg: rgba(255, 255, 255, 0.14);
      --glass-bg-strong: rgba(255, 255, 255, 0.22);
      --glass-border: rgba(255, 255, 255, 0.34);
      --glass-shadow: 0 12px 40px 0 rgba(15, 23, 42, 0.35);
      --pill-ease: cubic-bezier(0.32, 0.72, 0, 1);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    html, body {
      margin: 0;
      padding: 0;
      height: 100%;
      width: 100%;
      overflow: hidden;
      background: #070b14;
      color: #f8fafc;
    }

    /* Animated liquid aurora background */
    .aurora-bg {
      position: fixed;
      inset: 0;
      z-index: 0;
      overflow: hidden;
      background: radial-gradient(circle at 20% 20%, #1e1b4b 0%, #090d1a 55%, #05070e 100%);
    }

    .orb {
      position: absolute;
      border-radius: 9999px;
      filter: blur(75px);
      opacity: 0.55;
      animation: floatOrb 16s ease-in-out infinite alternate;
      will-change: transform;
    }
    .orb-1 {
      width: 340px; height: 340px;
      background: linear-gradient(135deg, #38bdf8, #6366f1);
      top: -80px; left: -60px;
    }
    .orb-2 {
      width: 380px; height: 380px;
      background: linear-gradient(135deg, #ec4899, #8b5cf6);
      bottom: -90px; right: -80px;
      animation-delay: -5s;
    }
    .orb-3 {
      width: 260px; height: 260px;
      background: linear-gradient(135deg, #10b981, #06b6d4);
      top: 42%; left: 35%;
      animation-delay: -10s;
      opacity: 0.35;
    }

    @keyframes floatOrb {
      0%   { transform: translate(0, 0) scale(1); }
      50%  { transform: translate(35px, -25px) scale(1.1); }
      100% { transform: translate(-25px, 30px) scale(0.95); }
    }

    /* Centered Mobile/Tablet Frame */
    .app-shell {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      transition: max-width 0.35s var(--pill-ease), height 0.35s var(--pill-ease), border-radius 0.35s var(--pill-ease);
    }

    /* Mode Tablette (Portrait & Paysage) */
    @media (min-width: 700px) {
      body {
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 18px;
      }
      .app-shell {
        max-width: min(92vw, 760px);
        height: min(94vh, 980px);
        border-radius: 40px;
        border: 1.5px solid rgba(255, 255, 255, 0.28);
        box-shadow:
          0 30px 90px rgba(0, 0, 0, 0.65),
          inset 0 1px 0 rgba(255, 255, 255, 0.45);
        background: rgba(15, 23, 42, 0.26);
        backdrop-filter: blur(22px);
        -webkit-backdrop-filter: blur(22px);
      }
    }

    /* Mode Tablette Paysage : coque plus large et optimisée */
    @media (min-width: 900px) and (orientation: landscape) {
      .app-shell {
        max-width: min(95vw, 980px);
        height: min(92vh, 760px);
      }
    }

    /* Liquid Glass Surfaces */
    .liquid-glass {
      background: linear-gradient(135deg, rgba(255, 255, 255, 0.18), rgba(255, 255, 255, 0.07));
      backdrop-filter: blur(24px) saturate(160%);
      -webkit-backdrop-filter: blur(24px) saturate(160%);
      border: 1px solid rgba(255, 255, 255, 0.28);
      box-shadow:
        0 10px 32px rgba(2, 6, 23, 0.35),
        inset 0 1px 1px rgba(255, 255, 255, 0.42),
        inset 0 -1px 1px rgba(255, 255, 255, 0.08);
    }

    .liquid-glass-dark {
      background: linear-gradient(145deg, rgba(15, 23, 42, 0.62), rgba(15, 23, 42, 0.42));
      backdrop-filter: blur(26px) saturate(170%);
      -webkit-backdrop-filter: blur(26px) saturate(170%);
      border: 1px solid rgba(255, 255, 255, 0.22);
      box-shadow:
        0 16px 40px rgba(0, 0, 0, 0.45),
        inset 0 1px 0 rgba(255, 255, 255, 0.25);
    }

    /* Sliding Pill Button / Segmented Control */
    .pill-track {
      position: relative;
      display: flex;
      align-items: center;
      padding: 4px;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.12);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 255, 255, 0.24);
      box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.22);
      overflow: hidden;
    }

    .pill-thumb {
      position: absolute;
      top: 4px;
      bottom: 4px;
      left: 4px;
      border-radius: 9999px;
      background: linear-gradient(135deg, rgba(255, 255, 255, 0.92), rgba(226, 232, 240, 0.78));
      box-shadow:
        0 4px 16px rgba(0, 0, 0, 0.28),
        inset 0 1px 1px rgba(255, 255, 255, 1);
      transition: transform 0.38s var(--pill-ease), width 0.38s var(--pill-ease);
      z-index: 0;
    }

    .pill-btn {
      position: relative;
      z-index: 1;
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 10px 12px;
      border-radius: 9999px;
      font-size: 0.82rem;
      font-weight: 600;
      color: rgba(241, 245, 249, 0.82);
      background: transparent;
      border: none;
      cursor: pointer;
      transition: color 0.25s ease, transform 0.15s ease;
      white-space: nowrap;
    }

    .pill-btn:active {
      transform: scale(0.95);
    }

    .pill-btn.active {
      color: #0f172a;
    }

    /* Interactive Action Pill (with sliding liquid sheen) */
    .action-pill {
      position: relative;
      overflow: hidden;
      border-radius: 9999px;
      padding: 13px 22px;
      font-weight: 600;
      font-size: 0.92rem;
      color: #0f172a;
      background: linear-gradient(135deg, rgba(255, 255, 255, 0.94), rgba(203, 213, 225, 0.82));
      border: 1px solid rgba(255, 255, 255, 0.85);
      box-shadow:
        0 8px 26px rgba(56, 189, 248, 0.28),
        inset 0 1px 1px #ffffff;
      cursor: pointer;
      transition: transform 0.2s var(--pill-ease), box-shadow 0.25s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }

    .action-pill::after {
      content: '';
      position: absolute;
      top: 0; left: -120%;
      width: 60%; height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.7), transparent);
      transform: skewX(-22deg);
      transition: left 0.55s var(--pill-ease);
    }

    .action-pill:hover::after,
    .action-pill:active::after {
      left: 140%;
    }

    .action-pill:active {
      transform: scale(0.95);
    }

    .ghost-pill {
      border-radius: 9999px;
      padding: 10px 16px;
      font-weight: 500;
      font-size: 0.82rem;
      color: #f8fafc;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.26);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      cursor: pointer;
      transition: transform 0.18s ease, background 0.25s ease;
    }

    .ghost-pill:active {
      transform: scale(0.94);
      background: rgba(255, 255, 255, 0.26);
    }

    /* Slide-to-Scan Pill Slider */
    .slide-pill-container {
      position: relative;
      height: 58px;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.13);
      border: 1px solid rgba(255, 255, 255, 0.28);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.28);
      display: flex;
      align-items: center;
      justify-content: center;
      user-select: none;
      touch-action: none;
      overflow: hidden;
    }

    .slide-pill-label {
      font-size: 0.88rem;
      font-weight: 600;
      letter-spacing: 0.01em;
      color: rgba(255, 255, 255, 0.88);
      pointer-events: none;
      transition: opacity 0.2s ease;
    }

    .slide-pill-knob {
      position: absolute;
      left: 5px;
      top: 5px;
      width: 48px;
      height: 48px;
      border-radius: 9999px;
      background: linear-gradient(135deg, #ffffff, #e0f2fe);
      color: #0f172a;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35), inset 0 1px 1px #fff;
      cursor: grab;
      z-index: 2;
      transition: transform 0.35s var(--pill-ease);
    }

    .slide-pill-knob.dragging {
      transition: none;
      cursor: grabbing;
    }

    .slide-pill-fill {
      position: absolute;
      left: 0; top: 0; bottom: 0;
      width: 0;
      border-radius: 9999px;
      background: linear-gradient(90deg, rgba(56, 189, 248, 0.45), rgba(168, 85, 247, 0.45));
      pointer-events: none;
      z-index: 1;
    }

    /* Scanner Viewfinder Laser */
    .scanner-laser {
      position: absolute;
      left: 10%;
      right: 10%;
      height: 2.5px;
      border-radius: 9999px;
      background: linear-gradient(90deg, transparent, #38bdf8, #ffffff, #a855f7, transparent);
      box-shadow: 0 0 16px #38bdf8, 0 0 28px rgba(168, 85, 247, 0.7);
      animation: scanMove 2.4s ease-in-out infinite;
    }

    @keyframes scanMove {
      0%   { top: 14%; opacity: 0.4; }
      50%  { top: 82%; opacity: 1; }
      100% { top: 14%; opacity: 0.4; }
    }

    .scanner-laser.detected {
      background: linear-gradient(90deg, transparent, #34d399, #ffffff, #10b981, transparent);
      box-shadow: 0 0 22px #34d399, 0 0 38px rgba(16, 185, 129, 0.9);
    }

    .scanner-corner {
      position: absolute;
      width: 26px;
      height: 26px;
      border-color: rgba(255, 255, 255, 0.9);
      border-style: solid;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .scanner-corner.detected {
      border-color: #34d399;
      transform: scale(1.08);
    }

    /* Live camera video */
    #camera-video {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0;
      transition: opacity 0.35s ease;
    }
    #camera-video.active {
      opacity: 1;
    }

    /* Custom Scrollbar (subtle) */
    .scroll-area {
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: none;
    }
    .scroll-area::-webkit-scrollbar {
      display: none;
    }

    /* Modal Sheet Animation */
    .sheet-backdrop {
      position: absolute;
      inset: 0;
      background: rgba(2, 6, 23, 0.55);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      z-index: 40;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.28s ease;
    }
    .sheet-backdrop.open {
      opacity: 1;
      pointer-events: auto;
    }

    .product-sheet {
      position: absolute;
      left: 0; right: 0; bottom: 0;
      max-height: 88%;
      border-radius: 34px 34px 0 0;
      z-index: 50;
      transform: translateY(105%);
      transition: transform 0.42s var(--pill-ease);
      display: flex;
      flex-direction: column;
    }
    .product-sheet.open {
      transform: translateY(0);
    }

    /* Sur tablette : tiroirs centrés en carte Liquid Glass */
    @media (min-width: 700px) {
      .product-sheet {
        left: 50%;
        right: auto;
        bottom: 24px;
        width: min(90%, 560px);
        max-height: 82%;
        border-radius: 34px;
        transform: translate(-50%, 115%);
      }
      .product-sheet.open {
        transform: translate(-50%, 0);
      }
    }

    /* Toast pill */
    .toast-pill {
      position: absolute;
      top: 16px;
      left: 50%;
      transform: translate(-50%, -90px);
      z-index: 80;
      transition: transform 0.35s var(--pill-ease), opacity 0.3s ease;
      opacity: 0;
      pointer-events: none;
    }
    .toast-pill.show {
      transform: translate(-50%, 0);
      opacity: 1;
    }
  </style>
</head>
<body>
  <!-- Animated Liquid Background -->
  <div class="aurora-bg" aria-hidden="true">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>
  </div>

  <!-- Mobile / Tablet Framed Application Shell -->
  <div class="app-shell">
    <!-- Floating Toast Notification -->
    <div id="toast" class="toast-pill liquid-glass px-5 py-2.5 rounded-full text-xs font-semibold text-white flex items-center gap-2 whitespace-nowrap">
      <span id="toast-icon">✨</span>
      <span id="toast-text">Prêt hors-ligne</span>
    </div>

    <!-- Header -->
    <header class="px-5 pt-5 pb-3 flex items-center justify-between shrink-0">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-full liquid-glass flex items-center justify-center text-lg shadow-lg">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 7V5a2 2 0 0 1 2-2h2"/>
            <path d="M17 3h2a2 2 0 0 1 2 2v2"/>
            <path d="M21 17v2a2 2 0 0 1-2 2h-2"/>
            <path d="M7 21H5a2 2 0 0 1-2-2v-2"/>
            <line x1="7" y1="12" x2="17" y2="12"/>
          </svg>
        </div>
        <div>
          <h1 class="text-base font-bold tracking-tight leading-tight">LiquidScan</h1>
          <p class="text-[11px] text-sky-200/80 font-medium flex items-center gap-1.5">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 inline-block shadow-[0_0_8px_#34d399]"></span>
            Base locale • 100% hors-ligne
          </p>
        </div>
      </div>

      <button id="btn-db-count" class="ghost-pill text-[11px] px-3.5 py-2 flex items-center gap-1.5">
        <span id="db-count-text">0</span> produits
      </button>
    </header>

    <!-- Main Scrollable Viewport -->
    <main id="main-content" class="flex-1 scroll-area px-5 pb-28">

      <!-- VIEW 1: SCANNER -->
      <section id="view-scanner" class="space-y-4">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-start">
          <!-- Camera Simulation & Live Scanner Card -->
          <div class="liquid-glass rounded-[32px] p-4 relative overflow-hidden md:col-span-7">
            <div id="viewfinder-box" class="relative w-full h-64 sm:h-72 md:h-80 rounded-[24px] overflow-hidden bg-slate-950/75 border border-white/15 flex items-center justify-center">
              <!-- Real Camera Stream -->
              <video id="camera-video" playsinline muted autoplay></video>

              <!-- Subtle animated grid -->
              <div id="viewfinder-grid" class="absolute inset-0 opacity-20 pointer-events-none" style="background-image: linear-gradient(rgba(255,255,255,0.2) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.2) 1px, transparent 1px); background-size: 28px 28px;"></div>
            <!-- Viewfinder Corners -->
            <div class="scanner-corner top-4 left-4 border-t-[3px] border-l-[3px] rounded-tl-xl pointer-events-none"></div>
            <div class="scanner-corner top-4 right-4 border-t-[3px] border-r-[3px] rounded-tr-xl pointer-events-none"></div>
            <div class="scanner-corner bottom-4 left-4 border-b-[3px] border-l-[3px] rounded-bl-xl pointer-events-none"></div>
            <div class="scanner-corner bottom-4 right-4 border-b-[3px] border-r-[3px] rounded-br-xl pointer-events-none"></div>

            <!-- Laser Line -->
            <div id="scanner-laser" class="scanner-laser pointer-events-none"></div>

            <!-- Center Feedback -->
            <div id="scanner-status" class="relative z-10 text-center px-4 pointer-events-none">
              <div id="scanner-badge" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-black/50 border border-white/20 backdrop-blur-md text-[11px] font-medium text-white/95">
                <span id="scanner-dot" class="w-2 h-2 rounded-full bg-sky-400 animate-pulse"></span>
                <span id="scanner-badge-text">Caméra en pause — prêt à scanner</span>
              </div>
              <p id="scanner-barcode-preview" class="mt-3 text-xs font-mono tracking-[0.22em] text-white/75 drop-shadow">•••• •••• •••••</p>
            </div>
          </div>

            <!-- Camera Control Pills -->
            <div class="mt-3 flex flex-wrap items-center justify-between gap-2">
              <button id="btn-toggle-camera" type="button" class="action-pill py-2.5 px-4 text-xs flex-1 min-w-[170px]">
                <span id="camera-btn-icon">📷</span>
                <span id="camera-btn-text">Activer la caméra</span>
              </button>
              <div class="flex items-center gap-2">
                <button id="btn-switch-camera" type="button" class="ghost-pill hidden px-3 py-2.5 text-xs" title="Changer de caméra">🔄</button>
                <button id="btn-toggle-torch" type="button" class="ghost-pill hidden px-3 py-2.5 text-xs" title="Lampe torche">🔦</button>
                <button id="btn-toggle-sound" type="button" class="ghost-pill px-3 py-2.5 text-xs" title="Son de scan">🔊</button>
              </div>
            </div>

            <!-- Slide-to-Scan Liquid Pill -->
            <div id="slide-scan" class="slide-pill-container mt-3">
              <div id="slide-fill" class="slide-pill-fill"></div>
              <div id="slide-knob" class="slide-pill-knob" aria-label="Glisser pour scanner">→</div>
              <span id="slide-label" class="slide-pill-label">Glisser la pilule pour simuler un scan</span>
            </div>

            <p id="camera-error" class="hidden mt-2.5 text-xs text-amber-200 bg-amber-500/15 border border-amber-300/30 rounded-2xl px-3.5 py-2"></p>
          </div>

          <div class="space-y-4 md:col-span-5">
            <!-- Manual Barcode Input -->
            <div class="liquid-glass rounded-[28px] p-4 space-y-3">
              <div class="flex items-center justify-between">
                <h2 class="text-xs font-semibold uppercase tracking-wider text-white/75">Saisie directe code-barres</h2>
                <span class="text-[11px] text-sky-300/90 font-medium">EAN-13</span>
              </div>
              <div class="flex items-center gap-2">
                <input
                  id="barcode-input"
                  type="text"
                  inputmode="numeric"
                  placeholder="Ex: 3017620422003"
                  class="flex-1 min-w-0 bg-white/10 border border-white/25 rounded-full px-4 py-3 text-sm text-white placeholder-white/45 outline-none focus:border-sky-300/80 transition"
                />
                <button id="btn-search-barcode" class="action-pill px-5 py-3 text-sm shrink-0">
                  Chercher
                </button>
              </div>
            </div>

            <!-- Quick Scan Samples -->
            <div class="space-y-2.5">
              <div class="flex items-center justify-between px-1">
                <h2 class="text-xs font-semibold uppercase tracking-wider text-white/75">Scans rapides hors-ligne</h2>
                <button id="btn-random-scan" class="ghost-pill text-[11px] px-3 py-1.5">Aléatoire</button>
              </div>
              <div id="quick-samples" class="flex md:grid md:grid-cols-2 gap-2.5 overflow-x-auto scroll-area pb-1">
                <!-- Populated by JS -->
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- VIEW 2: CATALOGUE -->
      <section id="view-catalog" class="hidden space-y-4">
        <!-- Search bar -->
        <div class="liquid-glass rounded-full px-4 py-2.5 flex items-center gap-2.5">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="text-white/60 shrink-0">
            <circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/>
          </svg>
          <input
            id="catalog-search"
            type="text"
            placeholder="Rechercher un produit, marque, code..."
            class="w-full bg-transparent text-sm text-white placeholder-white/50 outline-none"
          />
          <button id="btn-clear-search" class="hidden text-xs text-white/70 hover:text-white px-2">✕</button>
        </div>

        <!-- Category Sliding Pill Filter -->
        <div class="overflow-x-auto scroll-area pb-1">
          <div id="category-track" class="pill-track inline-flex min-w-full">
            <div id="category-thumb" class="pill-thumb"></div>
            <button class="pill-btn active text-xs" data-cat="Tous">Tous</button>
            <button class="pill-btn text-xs" data-cat="Alimentaire">Alimentaire</button>
            <button class="pill-btn text-xs" data-cat="Boissons">Boissons</button>
            <button class="pill-btn text-xs" data-cat="Électronique">Tech</button>
            <button class="pill-btn text-xs" data-cat="Beauté">Beauté</button>
            <button class="pill-btn text-xs" data-cat="Maison">Maison</button>
          </div>
        </div>

        <!-- Catalog List -->
        <div id="catalog-list" class="grid grid-cols-1 md:grid-cols-2 gap-3">
          <!-- Populated by JS -->
        </div>
      </section>

      <!-- VIEW 3: HISTORIQUE -->
      <section id="view-history" class="hidden space-y-4">
        <div class="flex items-center justify-between px-1">
          <div>
            <h2 class="text-sm font-bold">Historique des scans</h2>
            <p class="text-[11px] text-white/60">Sauvegardé automatiquement sur cet appareil</p>
          </div>
          <button id="btn-clear-history" class="ghost-pill text-[11px] px-3.5 py-2 text-rose-200 border-rose-300/30">
            Effacer
          </button>
        </div>

        <div id="history-list" class="space-y-3">
          <!-- Populated by JS -->
        </div>
      </section>
    </main>

    <!-- Floating Bottom Navigation Pill -->
    <nav class="absolute bottom-5 left-5 right-5 md:left-1/2 md:right-auto md:-translate-x-1/2 md:w-[min(90%,520px)] z-30">
      <div id="nav-track" class="pill-track liquid-glass-dark p-1.5 shadow-2xl">
        <div id="nav-thumb" class="pill-thumb"></div>
        <button class="pill-btn active" data-view="scanner">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 7V5a2 2 0 0 1 2-2h2"/><path d="M17 3h2a2 2 0 0 1 2 2v2"/><path d="M21 17v2a2 2 0 0 1-2 2h-2"/><path d="M7 21H5a2 2 0 0 1-2-2v-2"/><line x1="7" y1="12" x2="17" y2="12"/>
          </svg>
          Scanner
        </button>
        <button class="pill-btn" data-view="catalog">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/>
          </svg>
          Catalogue
        </button>
        <button class="pill-btn" data-view="history">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M12 7v5l4 2"/>
          </svg>
          Historique
        </button>
      </div>
    </nav>

    <!-- Product Detail Liquid Glass Bottom Sheet -->
    <div id="sheet-backdrop" class="sheet-backdrop"></div>
    <aside id="product-sheet" class="product-sheet liquid-glass-dark p-5">
      <div class="w-11 h-1.5 rounded-full bg-white/30 mx-auto mb-4 shrink-0"></div>

      <div class="flex items-start justify-between gap-3 mb-4 shrink-0">
        <div class="flex items-center gap-3.5 min-w-0">
          <div id="detail-emoji" class="w-14 h-14 rounded-2xl liquid-glass flex items-center justify-center text-3xl shrink-0">📦</div>
          <div class="min-w-0">
            <span id="detail-brand" class="text-[11px] font-semibold uppercase tracking-wider text-sky-300">Marque</span>
            <h3 id="detail-name" class="text-lg font-bold leading-snug truncate">Nom du produit</h3>
            <p id="detail-barcode" class="text-[11px] font-mono text-white/55">0000000000000</p>
          </div>
        </div>
        <button id="btn-close-sheet" class="ghost-pill w-9 h-9 p-0 flex items-center justify-center shrink-0">✕</button>
      </div>

      <!-- Price & Score Strip -->
      <div class="grid grid-cols-2 gap-3 mb-4 shrink-0">
        <div class="liquid-glass rounded-2xl p-3">
          <span class="text-[10px] uppercase tracking-wider text-white/60 font-semibold">Prix moyen</span>
          <div id="detail-price" class="text-2xl font-extrabold text-white mt-0.5">0,00 €</div>
        </div>
        <div class="liquid-glass rounded-2xl p-3 flex flex-col justify-between">
          <span class="text-[10px] uppercase tracking-wider text-white/60 font-semibold">Indice / Score</span>
          <div id="detail-score" class="inline-flex self-start mt-1 px-3 py-1 rounded-full text-xs font-bold bg-emerald-400/25 text-emerald-200 border border-emerald-300/40">A • Excellent</div>
        </div>
      </div>

      <!-- Sliding Pill Tabs inside Sheet -->
      <div id="detail-tabs-track" class="pill-track mb-4 shrink-0">
        <div id="detail-tabs-thumb" class="pill-thumb"></div>
        <button class="pill-btn active text-xs" data-tab="details">Détails</button>
        <button class="pill-btn text-xs" data-tab="prices">Prix</button>
        <button class="pill-btn text-xs" data-tab="specs">Composition</button>
      </div>

      <!-- Tab Content -->
      <div id="detail-tab-content" class="flex-1 scroll-area space-y-3 pb-4 text-sm text-white/85">
        <!-- Populated dynamically -->
      </div>
    </aside>

    <!-- Unknown Product Add Sheet -->
    <aside id="unknown-sheet" class="product-sheet liquid-glass-dark p-5">
      <div class="w-11 h-1.5 rounded-full bg-white/30 mx-auto mb-4 shrink-0"></div>

      <div class="flex items-start justify-between gap-3 mb-4 shrink-0">
        <div class="flex items-center gap-3 min-w-0">
          <div class="w-12 h-12 rounded-2xl liquid-glass flex items-center justify-center text-2xl shrink-0">❓</div>
          <div class="min-w-0">
            <span class="text-[11px] font-semibold uppercase tracking-wider text-amber-300">Produit inconnu</span>
            <h3 class="text-base font-bold leading-snug">Ajouter à la base locale</h3>
            <p id="unknown-barcode-label" class="text-xs font-mono text-white/65">0000000000000</p>
          </div>
        </div>
        <button id="btn-close-unknown" class="ghost-pill w-9 h-9 p-0 flex items-center justify-center shrink-0">✕</button>
      </div>

      <form id="unknown-product-form" class="space-y-3 overflow-y-auto scroll-area pb-2">
        <input id="add-name" type="text" required placeholder="Nom du produit *" class="w-full bg-white/10 border border-white/25 rounded-full px-4 py-2.5 text-sm text-white placeholder-white/45 outline-none focus:border-sky-300/80" />
        <div class="grid grid-cols-2 gap-2.5">
          <input id="add-brand" type="text" required placeholder="Marque *" class="w-full bg-white/10 border border-white/25 rounded-full px-4 py-2.5 text-sm text-white placeholder-white/45 outline-none focus:border-sky-300/80" />
          <input id="add-price" type="number" step="0.01" min="0" required placeholder="Prix € *" class="w-full bg-white/10 border border-white/25 rounded-full px-4 py-2.5 text-sm text-white placeholder-white/45 outline-none focus:border-sky-300/80" />
        </div>
        <div class="grid grid-cols-2 gap-2.5">
          <select id="add-category" class="w-full bg-slate-900/90 border border-white/25 rounded-full px-4 py-2.5 text-sm text-white outline-none focus:border-sky-300/80">
            <option value="Alimentaire">Alimentaire</option>
            <option value="Boissons">Boissons</option>
            <option value="Électronique">Électronique</option>
            <option value="Beauté">Beauté</option>
            <option value="Maison">Maison</option>
          </select>
          <select id="add-score" class="w-full bg-slate-900/90 border border-white/25 rounded-full px-4 py-2.5 text-sm text-white outline-none focus:border-sky-300/80">
            <option value="A • Excellent|emerald">Score A</option>
            <option value="B • Très bon|emerald">Score B</option>
            <option value="C • Correct|amber">Score C</option>
            <option value="D • Moyen|amber">Score D</option>
            <option value="E • À limiter|rose">Score E</option>
          </select>
        </div>
        <input id="add-store" type="text" placeholder="Magasin principal (ex: Leclerc)" class="w-full bg-white/10 border border-white/25 rounded-full px-4 py-2.5 text-sm text-white placeholder-white/45 outline-none focus:border-sky-300/80" />
        <textarea id="add-description" rows="2" placeholder="Description ou notes..." class="w-full bg-white/10 border border-white/25 rounded-2xl px-4 py-2.5 text-sm text-white placeholder-white/45 outline-none focus:border-sky-300/80 resize-none"></textarea>
        <button type="submit" class="action-pill w-full py-3 text-sm">
          💾 Enregistrer hors-ligne
        </button>
      </form>
    </aside>
  </div>

  <script>
    /**
     * Base de données locale pré-intégrée (100% hors-ligne)
     */
    const PRODUCTS_DB = [
      {
        barcode: "3017620422003",
        name: "Nutella 400g",
        brand: "Ferrero",
        category: "Alimentaire",
        emoji: "🍫",
        price: 3.49,
        score: "E • À limiter",
        scoreColor: "rose",
        rating: 4.6,
        description: "Pâte à tartiner aux noisettes et au cacao, format pot en verre 400g.",
        ingredients: "Sucre, huile de palme, noisettes 13%, lait écrémé en poudre 8,7%, cacao maigre 7,4%, lécithines de soja, vanilline.",
        priceHistory: [
          { store: "Leclerc", price: 3.29 },
          { store: "Carrefour", price: 3.49 },
          { store: "Auchan", price: 3.55 },
          { store: "Monoprix", price: 3.89 }
        ]
      },
      {
        barcode: "5449000000996",
        name: "Coca-Cola Original 1.5L",
        brand: "The Coca-Cola Company",
        category: "Boissons",
        emoji: "🥤",
        price: 1.95,
        score: "E • Sucré",
        scoreColor: "rose",
        rating: 4.5,
        description: "Boisson gazeuse rafraîchissante aux extraits végétaux, bouteille recyclable.",
        ingredients: "Eau gazéifiée, sucre, colorant caramel E150d, acidifiant acide phosphorique, arômes naturels, caféine.",
        priceHistory: [
          { store: "Lidl", price: 1.79 },
          { store: "Leclerc", price: 1.85 },
          { store: "Carrefour", price: 1.95 },
          { store: "Franprix", price: 2.35 }
        ]
      },
      {
        barcode: "3274080005003",
        name: "Eau Minérale Cristaline 1.5L",
        brand: "Cristaline",
        category: "Boissons",
        emoji: "💧",
        price: 0.35,
        score: "A • Excellent",
        scoreColor: "emerald",
        rating: 4.8,
        description: "Eau de source naturelle faiblement minéralisée, idéale pour toute la famille.",
        ingredients: "100% eau de source naturelle. Calcium, Magnésium, Potassium en faibles teneurs.",
        priceHistory: [
          { store: "Leclerc", price: 0.28 },
          { store: "Lidl", price: 0.30 },
          { store: "Carrefour", price: 0.35 },
          { store: "Monoprix", price: 0.52 }
        ]
      },
      {
        barcode: "3033490004743",
        name: "Yaourt Nature Danone x4",
        brand: "Danone",
        category: "Alimentaire",
        emoji: "🥛",
        price: 1.69,
        score: "A • Excellent",
        scoreColor: "emerald",
        rating: 4.5,
        description: "Yaourts brassés nature au lait entier collecté en France.",
        ingredients: "Lait entier, lait écrémé en poudre, ferments lactiques.",
        priceHistory: [
          { store: "Leclerc", price: 1.52 },
          { store: "Intermarché", price: 1.65 },
          { store: "Carrefour", price: 1.69 },
          { store: "Auchan", price: 1.74 }
        ]
      },
      {
        barcode: "3168930010883",
        name: "Muesli Crunchy Chocolat 500g",
        brand: "Quaker Cruesli",
        category: "Alimentaire",
        emoji: "🥣",
        price: 3.85,
        score: "C • Correct",
        scoreColor: "amber",
        rating: 4.4,
        description: "Céréales complètes grillées et pépites de chocolat noir pour le petit-déjeuner.",
        ingredients: "Flocons d'avoine complète, sucre, huile de tournesol, chocolat noir 12%, blé complet.",
        priceHistory: [
          { store: "Leclerc", price: 3.59 },
          { store: "Carrefour", price: 3.85 },
          { store: "Auchan", price: 3.92 },
          { store: "Monoprix", price: 4.25 }
        ]
      },
      {
        barcode: "3017620402678",
        name: "Pâtes Penne Rigate 500g",
        brand: "Barilla",
        category: "Alimentaire",
        emoji: "🍝",
        price: 1.49,
        score: "A • Excellent",
        scoreColor: "emerald",
        rating: 4.7,
        description: "Pâtes alimentaires italiennes de qualité supérieure à la semoule de blé dur.",
        ingredients: "Semoule de blé dur, eau. Temps de cuisson : 11 min.",
        priceHistory: [
          { store: "Lidl", price: 1.35 },
          { store: "Leclerc", price: 1.42 },
          { store: "Carrefour", price: 1.49 },
          { store: "Monoprix", price: 1.85 }
        ]
      },
      {
        barcode: "0194253397168",
        name: "AirPods Pro (2e gén.)",
        brand: "Apple",
        category: "Électronique",
        emoji: "🎧",
        price: 249.00,
        score: "A • Référence",
        scoreColor: "emerald",
        rating: 4.9,
        description: "Écouteurs sans fil avec réduction active du bruit, audio spatial et boîtier USB-C.",
        ingredients: "Puce H2, Bluetooth 5.3, résistance IP54, autonomie jusqu'à 30h avec boîtier.",
        priceHistory: [
          { store: "Amazon", price: 239.00 },
          { store: "Fnac", price: 249.00 },
          { store: "Darty", price: 249.00 },
          { store: "Boulanger", price: 259.00 }
        ]
      },
      {
        barcode: "8806094711221",
        name: "Chargeur Rapide USB-C 45W",
        brand: "Samsung",
        category: "Électronique",
        emoji: "🔌",
        price: 39.99,
        score: "B • Très bon",
        scoreColor: "emerald",
        rating: 4.6,
        description: "Adaptateur secteur Super Fast Charging 2.0 compatible smartphones et tablettes.",
        ingredients: "Puissance max 45W, USB-C PD 3.0, protection surtension, câble 1.8m inclus.",
        priceHistory: [
          { store: "Amazon", price: 34.99 },
          { store: "Darty", price: 39.99 },
          { store: "Fnac", price: 39.99 },
          { store: "Boulanger", price: 42.90 }
        ]
      },
      {
        barcode: "3337875546430",
        name: "Gel Moussant Purifiant 400ml",
        brand: "La Roche-Posay",
        category: "Beauté",
        emoji: "🧴",
        price: 13.90,
        score: "A • Excellent",
        scoreColor: "emerald",
        rating: 4.7,
        description: "Soin nettoyant visage Effaclar pour peaux grasses et sensibles.",
        ingredients: "Eau thermale, zinc PCA, sans savon, sans alcool, pH physiologique.",
        priceHistory: [
          { store: "Pharmacie", price: 12.90 },
          { store: "Parapharmacie", price: 13.40 },
          { store: "Leclerc", price: 13.90 },
          { store: "Sephora", price: 15.50 }
        ]
      },
      {
        barcode: "3600523956789",
        name: "Crème Hydratante Soft 200ml",
        brand: "Nivea",
        category: "Beauté",
        emoji: "✨",
        price: 4.95,
        score: "B • Très bon",
        scoreColor: "emerald",
        rating: 4.6,
        description: "Crème légère pour visage, corps et mains à l'huile de jojoba et vitamine E.",
        ingredients: "Aqua, Glycerin, Myristyl Alcohol, Simmondsia Chinensis Oil, Tocopheryl Acetate.",
        priceHistory: [
          { store: "Action", price: 3.99 },
          { store: "Leclerc", price: 4.49 },
          { store: "Carrefour", price: 4.95 },
          { store: "Monoprix", price: 5.80 }
        ]
      },
      {
        barcode: "3041091234567",
        name: "Lessive Liquide Fraîcheur 40L",
        brand: "Ariel",
        category: "Maison",
        emoji: "🧼",
        price: 11.90,
        score: "B • Efficace",
        scoreColor: "emerald",
        rating: 4.5,
        description: "Lessive concentrée pour un lavage impeccable dès 30°C.",
        ingredients: "Agents de surface anioniques et non ioniques, enzymes, azurants optiques.",
        priceHistory: [
          { store: "Lidl", price: 10.99 },
          { store: "Leclerc", price: 11.50 },
          { store: "Carrefour", price: 11.90 },
          { store: "Auchan", price: 12.30 }
        ]
      },
      {
        barcode: "4005900123456",
        name: "Cafetière Expresso Compacte",
        brand: "Philips",
        category: "Maison",
        emoji: "☕",
        price: 129.00,
        score: "A • Durable",
        scoreColor: "emerald",
        rating: 4.7,
        description: "Machine à café compacte 15 bars avec buse vapeur pour cappuccino.",
        ingredients: "Puissance 1450W, réservoir 1.2L, arrêt automatique, pièces lavables au lave-vaisselle.",
        priceHistory: [
          { store: "Amazon", price: 119.00 },
          { store: "Boulanger", price: 129.00 },
          { store: "Darty", price: 129.00 },
          { store: "Fnac", price: 139.00 }
        ]
      }
    ];

    // State
    let scanHistory = [];
    let currentView = "scanner";
    let currentCategory = "Tous";
    let activeProduct = null;
    let activeDetailTab = "details";
    let customProducts = [];
    let pendingUnknownBarcode = null;

    // Camera Scanner State
    let mediaStream = null;
    let isCameraActive = false;
    let currentFacingMode = "environment";
    let isTorchOn = false;
    let isSoundEnabled = true;
    let detectLoopTimer = null;
    let zxingControls = null;
    let scanCooldown = false;

    try {
      const saved = localStorage.getItem("liquidscan_history");
      if (saved) scanHistory = JSON.parse(saved);
      const savedCustom = localStorage.getItem("liquidscan_custom_products");
      if (savedCustom) {
        customProducts = JSON.parse(savedCustom);
        customProducts.forEach(cp => {
          if (!PRODUCTS_DB.some(p => p.barcode === cp.barcode)) {
            PRODUCTS_DB.unshift(cp);
          }
        });
      }
    } catch (e) {
      scanHistory = [];
      customProducts = [];
    }

    // Elements
    const toastEl = document.getElementById("toast");
    const toastText = document.getElementById("toast-text");
    const toastIcon = document.getElementById("toast-icon");
    const dbCountText = document.getElementById("db-count-text");
    const quickSamplesEl = document.getElementById("quick-samples");
    const catalogListEl = document.getElementById("catalog-list");
    const historyListEl = document.getElementById("history-list");
    const barcodeInput = document.getElementById("barcode-input");
    const catalogSearch = document.getElementById("catalog-search");
    const clearSearchBtn = document.getElementById("btn-clear-search");
    const sheetBackdrop = document.getElementById("sheet-backdrop");
    const productSheet = document.getElementById("product-sheet");
    const unknownSheet = document.getElementById("unknown-sheet");
    const detailTabContent = document.getElementById("detail-tab-content");

    const cameraVideo = document.getElementById("camera-video");
    const btnToggleCamera = document.getElementById("btn-toggle-camera");
    const cameraBtnIcon = document.getElementById("camera-btn-icon");
    const cameraBtnText = document.getElementById("camera-btn-text");
    const btnSwitchCamera = document.getElementById("btn-switch-camera");
    const btnToggleTorch = document.getElementById("btn-toggle-torch");
    const btnToggleSound = document.getElementById("btn-toggle-sound");
    const cameraErrorEl = document.getElementById("camera-error");
    const scannerLaser = document.getElementById("scanner-laser");
    const scannerCorners = document.querySelectorAll(".scanner-corner");
    const scannerBadgeText = document.getElementById("scanner-badge-text");
    const scannerDot = document.getElementById("scanner-dot");

    dbCountText.textContent = PRODUCTS_DB.length;

    // Helpers
    function formatPrice(value) {
      return value.toFixed(2).replace(".", ",") + " €";
    }

    let toastTimer = null;
    function showToast(message, icon = "✨") {
      toastText.textContent = message;
      toastIcon.textContent = icon;
      toastEl.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toastEl.classList.remove("show"), 2300);
    }

    function updateSlidingThumb(trackEl, thumbEl, activeBtn) {
      if (!trackEl || !thumbEl || !activeBtn) return;
      const trackRect = trackEl.getBoundingClientRect();
      const btnRect = activeBtn.getBoundingClientRect();
      const offsetX = btnRect.left - trackRect.left - 4;
      thumbEl.style.width = btnRect.width + "px";
      thumbEl.style.transform = `translateX(${offsetX}px)`;
    }

    function saveHistory() {
      try {
        localStorage.setItem("liquidscan_history", JSON.stringify(scanHistory));
      } catch (e) {}
    }

    function addToHistory(product) {
      scanHistory = [
        { barcode: product.barcode, timestamp: new Date().toISOString() },
        ...scanHistory.filter(item => item.barcode !== product.barcode)
      ].slice(0, 30);
      saveHistory();
      renderHistory();
    }

    // Navigation Views
    function switchView(viewName) {
      if (viewName !== "scanner" && isCameraActive) {
        stopCamera();
      }
      currentView = viewName;
      document.getElementById("view-scanner").classList.toggle("hidden", viewName !== "scanner");
      document.getElementById("view-catalog").classList.toggle("hidden", viewName !== "catalog");
      document.getElementById("view-history").classList.toggle("hidden", viewName !== "history");

      const navTrack = document.getElementById("nav-track");
      const navThumb = document.getElementById("nav-thumb");
      const buttons = navTrack.querySelectorAll(".pill-btn");
      buttons.forEach(btn => {
        const isActive = btn.dataset.view === viewName;
        btn.classList.toggle("active", isActive);
        if (isActive) updateSlidingThumb(navTrack, navThumb, btn);
      });

      if (viewName === "catalog") {
        setTimeout(() => {
          const catTrack = document.getElementById("category-track");
          const catThumb = document.getElementById("category-thumb");
          const activeCatBtn = catTrack.querySelector(".pill-btn.active");
          updateSlidingThumb(catTrack, catThumb, activeCatBtn);
        }, 30);
      }
      if (viewName === "history") renderHistory();
    }

    document.getElementById("nav-track").addEventListener("click", (e) => {
      const btn = e.target.closest(".pill-btn");
      if (btn) switchView(btn.dataset.view);
    });

    // Category Pills
    document.getElementById("category-track").addEventListener("click", (e) => {
      const btn = e.target.closest(".pill-btn");
      if (!btn) return;
      currentCategory = btn.dataset.cat;
      const track = document.getElementById("category-track");
      const thumb = document.getElementById("category-thumb");
      track.querySelectorAll(".pill-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      updateSlidingThumb(track, thumb, btn);
      renderCatalog();
    });

    // Render Quick Samples
    function renderQuickSamples() {
      quickSamplesEl.innerHTML = PRODUCTS_DB.slice(0, 6).map(p => `
        <button data-barcode="${p.barcode}" class="quick-sample-btn liquid-glass rounded-2xl p-3 min-w-[138px] text-left shrink-0 active:scale-95 transition">
          <div class="text-2xl mb-1.5">${p.emoji}</div>
          <div class="text-xs font-semibold truncate">${p.name}</div>
          <div class="text-[11px] text-sky-300 font-bold mt-0.5">${formatPrice(p.price)}</div>
        </button>
      `).join("");

      quickSamplesEl.querySelectorAll(".quick-sample-btn").forEach(btn => {
        btn.addEventListener("click", () => triggerScan(btn.dataset.barcode));
      });
    }

    // Render Catalog
    function renderCatalog() {
      const query = catalogSearch.value.trim().toLowerCase();
      clearSearchBtn.classList.toggle("hidden", query.length === 0);

      const filtered = PRODUCTS_DB.filter(p => {
        const matchCat = currentCategory === "Tous" || p.category === currentCategory;
        const matchQuery = !query ||
          p.name.toLowerCase().includes(query) ||
          p.brand.toLowerCase().includes(query) ||
          p.barcode.includes(query);
        return matchCat && matchQuery;
      });

      if (filtered.length === 0) {
        catalogListEl.innerHTML = `
          <div class="liquid-glass rounded-3xl p-8 text-center text-white/70 text-sm">
            Aucun produit trouvé hors-ligne pour cette recherche.
          </div>`;
        return;
      }

      catalogListEl.innerHTML = filtered.map(p => `
        <button data-barcode="${p.barcode}" class="product-row liquid-glass rounded-3xl p-3.5 flex items-center gap-3.5 text-left w-full active:scale-[0.98] transition">
          <div class="w-12 h-12 rounded-2xl bg-white/10 flex items-center justify-center text-2xl shrink-0">${p.emoji}</div>
          <div class="flex-1 min-w-0">
            <div class="text-[10px] font-semibold uppercase tracking-wider text-sky-300">${p.brand}</div>
            <div class="text-sm font-bold truncate">${p.name}</div>
            <div class="text-[11px] text-white/55 font-mono">${p.barcode}</div>
          </div>
          <div class="text-right shrink-0">
            <div class="text-sm font-extrabold">${formatPrice(p.price)}</div>
            <div class="text-[10px] text-white/60">${p.category}</div>
          </div>
        </button>
      `).join("");

      catalogListEl.querySelectorAll(".product-row").forEach(btn => {
        btn.addEventListener("click", () => openProductDetail(btn.dataset.barcode));
      });
    }

    // Render History
    function renderHistory() {
      if (scanHistory.length === 0) {
        historyListEl.innerHTML = `
          <div class="liquid-glass rounded-3xl p-8 text-center space-y-2">
            <div class="text-3xl">📭</div>
            <div class="text-sm font-semibold">Aucun scan récent</div>
            <div class="text-xs text-white/60">Utilisez le mode Scanner pour enregistrer vos produits.</div>
          </div>`;
        return;
      }

      historyListEl.innerHTML = scanHistory.map(entry => {
        const p = PRODUCTS_DB.find(item => item.barcode === entry.barcode);
        if (!p) return "";
        const date = new Date(entry.timestamp);
        const timeStr = date.toLocaleTimeString("fr-FR", { hour: "2-digit", minute: "2-digit" });
        return `
          <button data-barcode="${p.barcode}" class="history-row liquid-glass rounded-3xl p-3.5 flex items-center gap-3.5 text-left w-full active:scale-[0.98] transition">
            <div class="w-11 h-11 rounded-2xl bg-white/10 flex items-center justify-center text-2xl shrink-0">${p.emoji}</div>
            <div class="flex-1 min-w-0">
              <div class="text-sm font-bold truncate">${p.name}</div>
              <div class="text-[11px] text-white/60">${p.brand} • Scanné à ${timeStr}</div>
            </div>
            <div class="text-sm font-extrabold shrink-0">${formatPrice(p.price)}</div>
          </button>`;
      }).join("");

      historyListEl.querySelectorAll(".history-row").forEach(btn => {
        btn.addEventListener("click", () => openProductDetail(btn.dataset.barcode));
      });
    }

    // Product Detail Sheet
    function openProductDetail(barcode) {
      const product = PRODUCTS_DB.find(p => p.barcode === barcode);
      if (!product) {
        openUnknownSheet(barcode);
        return;
      }
      activeProduct = product;
      addToHistory(product);

      document.getElementById("detail-emoji").textContent = product.emoji;
      document.getElementById("detail-brand").textContent = product.brand;
      document.getElementById("detail-name").textContent = product.name;
      document.getElementById("detail-barcode").textContent = product.barcode;
      document.getElementById("detail-price").textContent = formatPrice(product.price);

      const scoreEl = document.getElementById("detail-score");
      scoreEl.textContent = product.score;
      const colorMap = {
        emerald: "bg-emerald-400/25 text-emerald-200 border-emerald-300/40",
        amber: "bg-amber-400/25 text-amber-200 border-amber-300/40",
        rose: "bg-rose-400/25 text-rose-200 border-rose-300/40"
      };
      scoreEl.className = `inline-flex self-start mt-1 px-3 py-1 rounded-full text-xs font-bold border ${colorMap[product.scoreColor] || colorMap.emerald}`;

      sheetBackdrop.classList.add("open");
      productSheet.classList.add("open");

      setDetailTab("details");
    }

    function closeProductDetail() {
      sheetBackdrop.classList.remove("open");
      productSheet.classList.remove("open");
      unknownSheet.classList.remove("open");
    }

    // Detail Sheet Tabs (Détails, Prix, Composition)
    function setDetailTab(tabName) {
      if (!activeProduct) return;
      activeDetailTab = tabName;

      const track = document.getElementById("detail-tabs-track");
      const thumb = document.getElementById("detail-tabs-thumb");
      const buttons = track.querySelectorAll(".pill-btn");
      buttons.forEach(btn => {
        const isActive = btn.dataset.tab === tabName;
        btn.classList.toggle("active", isActive);
        if (isActive) {
          setTimeout(() => updateSlidingThumb(track, thumb, btn), 20);
        }
      });

      if (tabName === "details") {
        detailTabContent.innerHTML = `
          <div class="liquid-glass rounded-2xl p-3.5 space-y-2">
            <div class="flex items-center justify-between text-xs">
              <span class="text-white/60">Catégorie</span>
              <span class="font-semibold text-sky-200">${activeProduct.category}</span>
            </div>
            <div class="flex items-center justify-between text-xs">
              <span class="text-white/60">Note moyenne</span>
              <span class="font-semibold text-amber-300">★ ${activeProduct.rating} / 5</span>
            </div>
          </div>
          <div class="liquid-glass rounded-2xl p-3.5">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white/60 mb-1.5">Description</h4>
            <p class="text-xs leading-relaxed text-white/85">${activeProduct.description}</p>
          </div>
        `;
      } else if (tabName === "prices") {
        const rows = (activeProduct.priceHistory || []).map(item => `
          <div class="flex items-center justify-between py-2 border-b border-white/10 last:border-0">
            <span class="text-xs font-medium text-white/85">${item.store}</span>
            <span class="text-xs font-bold text-emerald-300">${formatPrice(item.price)}</span>
          </div>
        `).join("");
        detailTabContent.innerHTML = `
          <div class="liquid-glass rounded-2xl p-3.5">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white/60 mb-2">Comparatif des prix</h4>
            <div>${rows || '<p class="text-xs text-white/60">Aucun prix enregistré.</p>'}</div>
          </div>
        `;
      } else if (tabName === "specs") {
        detailTabContent.innerHTML = `
          <div class="liquid-glass rounded-2xl p-3.5">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white/60 mb-1.5">Composition / Caractéristiques</h4>
            <p class="text-xs leading-relaxed text-white/85">${activeProduct.ingredients}</p>
          </div>
        `;
      }
    }

    document.getElementById("detail-tabs-track").addEventListener("click", (e) => {
      const btn = e.target.closest(".pill-btn");
      if (btn) setDetailTab(btn.dataset.tab);
    });

    document.getElementById("btn-close-sheet").addEventListener("click", closeProductDetail);
    sheetBackdrop.addEventListener("click", closeProductDetail);

    function openUnknownSheet(barcode) {
      pendingUnknownBarcode = barcode;
      document.getElementById("unknown-barcode-label").textContent = barcode;
      document.getElementById("unknown-product-form").reset();
      productSheet.classList.remove("open");
      sheetBackdrop.classList.add("open");
      unknownSheet.classList.add("open");
    }

    document.getElementById("btn-close-unknown").addEventListener("click", closeProductDetail);
    document.getElementById("unknown-product-form").addEventListener("submit", (e) => {
      e.preventDefault();
      if (!pendingUnknownBarcode) return;
      const name = document.getElementById("add-name").value.trim();
      const brand = document.getElementById("add-brand").value.trim();
      const price = parseFloat(document.getElementById("add-price").value) || 0;
      const category = document.getElementById("add-category").value;
      const [score, scoreColor] = document.getElementById("add-score").value.split("|");
      const store = document.getElementById("add-store").value.trim() || "Magasin local";
      const description = document.getElementById("add-description").value.trim() || "Produit ajouté manuellement hors-ligne.";

      const emojiMap = {
        Alimentaire: "🛒",
        Boissons: "🥤",
        Électronique: "📱",
        Beauté: "🧴",
        Maison: "🏠"
      };

      const newProduct = {
        barcode: pendingUnknownBarcode,
        name,
        brand,
        category,
        emoji: emojiMap[category] || "📦",
        price,
        score,
        scoreColor,
        rating: 4.5,
        description,
        ingredients: "Informations ajoutées localement par l'utilisateur.",
        priceHistory: [{ store, price }]
      };

      PRODUCTS_DB.unshift(newProduct);
      customProducts.unshift(newProduct);
      try {
        localStorage.setItem("liquidscan_custom_products", JSON.stringify(customProducts));
      } catch (err) {}

      dbCountText.textContent = PRODUCTS_DB.length;
      renderQuickSamples();
      renderCatalog();
      showToast("Produit enregistré hors-ligne !", "💾");
      openProductDetail(newProduct.barcode);
    });
    // Feedback helpers (Sound + Vibration + Visual Flash)
    function playScanBeep() {
      if (!isSoundEnabled) return;
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        const ctx = new AudioCtx();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(1040, ctx.currentTime);
        gain.gain.setValueAtTime(0.12, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.14);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.15);
      } catch (e) {}
    }

    function onRealBarcodeDetected(rawCode) {
      if (!rawCode || scanCooldown) return;
      scanCooldown = true;

      if (navigator.vibrate) {
        try { navigator.vibrate(100); } catch (e) {}
      }
      playScanBeep();

      scannerLaser.classList.add("detected");
      scannerCorners.forEach(c => c.classList.add("detected"));
      document.getElementById("scanner-barcode-preview").textContent = rawCode;
      showToast(`Code détecté : ${rawCode}`, "✅");

      stopCamera();
      setTimeout(() => {
        scannerLaser.classList.remove("detected");
        scannerCorners.forEach(c => c.classList.remove("detected"));
        openProductDetail(rawCode);
        scanCooldown = false;
      }, 280);
    }

    // Real Camera Scanner (BarcodeDetector + @zxing/browser fallback)
    async function startCamera() {
      cameraErrorEl.classList.add("hidden");
      cameraErrorEl.textContent = "";

      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        cameraErrorEl.textContent = "Votre navigateur ne supporte pas l'accès direct à la caméra. Utilisez la saisie manuelle ou le test rapide ci-dessous.";
        cameraErrorEl.classList.remove("hidden");
        return;
      }

      try {
        mediaStream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: { ideal: currentFacingMode }, width: { ideal: 1280 }, height: { ideal: 720 } },
          audio: false
        });
        cameraVideo.srcObject = mediaStream;
        await cameraVideo.play();
        cameraVideo.classList.add("active");
        document.getElementById("viewfinder-grid").classList.add("hidden");

        isCameraActive = true;
        cameraBtnIcon.textContent = "⏹";
        cameraBtnText.textContent = "Arrêter la caméra";
        btnSwitchCamera.classList.remove("hidden");
        scannerBadgeText.textContent = "Visez un code-barres...";
        scannerDot.className = "w-2 h-2 rounded-full bg-emerald-400 animate-pulse";

        // Check torch capability
        const track = mediaStream.getVideoTracks()[0];
        const caps = track && track.getCapabilities ? track.getCapabilities() : {};
        if (caps.torch) {
          btnToggleTorch.classList.remove("hidden");
        } else {
          btnToggleTorch.classList.add("hidden");
        }

        // Start detection
        if ("BarcodeDetector" in window) {
          startNativeBarcodeDetection();
        } else if (window.ZXingBrowser && window.ZXingBrowser.BrowserMultiFormatReader) {
          startZxingDetection();
        } else {
          showToast("Caméra active (détection non supportée)", "ℹ️");
        }
      } catch (err) {
        cameraErrorEl.textContent = "Impossible d'accéder à la caméra (permission refusée ou appareil indisponible). Utilisez la saisie manuelle ou le test rapide.";
        cameraErrorEl.classList.remove("hidden");
        stopCamera();
      }
    }

    function stopCamera() {
      isCameraActive = false;
      isTorchOn = false;
      if (detectLoopTimer) {
        cancelAnimationFrame(detectLoopTimer);
        detectLoopTimer = null;
      }
      if (zxingControls && typeof zxingControls.stop === "function") {
        try { zxingControls.stop(); } catch (e) {}
        zxingControls = null;
      }
      if (mediaStream) {
        mediaStream.getTracks().forEach(t => t.stop());
        mediaStream = null;
      }
      cameraVideo.srcObject = null;
      cameraVideo.classList.remove("active");
      document.getElementById("viewfinder-grid").classList.remove("hidden");

      cameraBtnIcon.textContent = "📷";
      cameraBtnText.textContent = "Activer la caméra";
      btnSwitchCamera.classList.add("hidden");
      btnToggleTorch.classList.add("hidden");
      scannerBadgeText.textContent = "Caméra en pause — prêt à scanner";
      scannerDot.className = "w-2 h-2 rounded-full bg-sky-400 animate-pulse";
    }

    async function startNativeBarcodeDetection() {
      try {
        const detector = new BarcodeDetector({
          formats: ["ean_13", "ean_8", "upc_a", "code_128", "qr_code"]
        });
        const scanFrame = async () => {
          if (!isCameraActive || cameraVideo.readyState < 2) {
            if (isCameraActive) detectLoopTimer = requestAnimationFrame(scanFrame);
            return;
          }
          try {
            const barcodes = await detector.detect(cameraVideo);
            if (barcodes.length > 0 && barcodes[0].rawValue) {
              onRealBarcodeDetected(barcodes[0].rawValue);
              return;
            }
          } catch (e) {}
          if (isCameraActive) detectLoopTimer = requestAnimationFrame(scanFrame);
        };
        detectLoopTimer = requestAnimationFrame(scanFrame);
      } catch (e) {
        if (window.ZXingBrowser) startZxingDetection();
      }
    }

    function startZxingDetection() {
      try {
        const codeReader = new window.ZXingBrowser.BrowserMultiFormatReader();
        codeReader.decodeFromVideoElement(cameraVideo, (result, err, controls) => {
          zxingControls = controls;
          if (result && result.getText) {
            onRealBarcodeDetected(result.getText());
          }
        });
      } catch (e) {}
    }

    btnToggleCamera.addEventListener("click", () => {
      if (isCameraActive) stopCamera();
      else startCamera();
    });

    if (btnSwitchCamera) {
      btnSwitchCamera.addEventListener("click", async () => {
        currentFacingMode = currentFacingMode === "environment" ? "user" : "environment";
        stopCamera();
        await startCamera();
      });
    }

    if (btnToggleTorch) {
      btnToggleTorch.addEventListener("click", async () => {
        if (!mediaStream) return;
        const track = mediaStream.getVideoTracks()[0];
        if (!track) return;
        isTorchOn = !isTorchOn;
        try {
          await track.applyConstraints({ advanced: [{ torch: isTorchOn }] });
          btnToggleTorch.textContent = isTorchOn ? "💡" : "🔦";
          showToast(isTorchOn ? "Torche activée" : "Torche coupée", "🔦");
        } catch (e) {
          showToast("Torche non disponible", "⚠️");
        }
      });
    }

    if (btnToggleSound) {
      btnToggleSound.addEventListener("click", () => {
        isSoundEnabled = !isSoundEnabled;
        btnToggleSound.textContent = isSoundEnabled ? "🔊" : "🔇";
        showToast(isSoundEnabled ? "Son de scan activé" : "Son de scan coupé", btnToggleSound.textContent);
      });
    }

    // Simulated Scan Animation (Test rapide)
    function triggerScan(targetBarcode = null) {
      const chosen = targetBarcode
        ? PRODUCTS_DB.find(p => p.barcode === targetBarcode)
        : PRODUCTS_DB[Math.floor(Math.random() * PRODUCTS_DB.length)];

      const previewEl = document.getElementById("scanner-barcode-preview");
      previewEl.textContent = "ANALYSE EN COURS...";
      showToast("Scan optique en cours...", "🔍");

      setTimeout(() => {
        if (chosen) {
          previewEl.textContent = chosen.barcode;
          openProductDetail(chosen.barcode);
          showToast("Produit identifié !", "✅");
        } else {
          previewEl.textContent = targetBarcode || "INCONNU";
          showToast("Code-barres non référencé", "⚠️");
        }
      }, 650);
    }

    // Slide-to-Scan Pill Gesture
    (function setupSlideToScan() {
      const container = document.getElementById("slide-scan");
      const knob = document.getElementById("slide-knob");
      const fill = document.getElementById("slide-fill");
      const label = document.getElementById("slide-label");
      if (!container || !knob || !fill || !label) return;

      let dragging = false;
      let startX = 0;
      let currentX = 0;
      let maxSlide = 0;

      function onStart(clientX) {
        dragging = true;
        startX = clientX;
        maxSlide = container.clientWidth - knob.offsetWidth - 10;
        knob.classList.add("dragging");
      }

      function onMove(clientX) {
        if (!dragging) return;
        currentX = Math.max(0, Math.min(maxSlide, clientX - startX));
        knob.style.transform = `translateX(${currentX}px)`;
        fill.style.width = (currentX + knob.offsetWidth + 5) + "px";
        label.style.opacity = String(Math.max(0, 1 - currentX / (maxSlide * 0.7)));
      }

      function onEnd() {
        if (!dragging) return;
        dragging = false;
        knob.classList.remove("dragging");

        if (currentX >= maxSlide * 0.78) {
          triggerScan();
        }
        knob.style.transform = "translateX(0px)";
        fill.style.width = "0px";
        label.style.opacity = "1";
        currentX = 0;
      }

      knob.addEventListener("mousedown", (e) => onStart(e.clientX));
      window.addEventListener("mousemove", (e) => onMove(e.clientX));
      window.addEventListener("mouseup", onEnd);

      knob.addEventListener("touchstart", (e) => onStart(e.touches[0].clientX), { passive: true });
      window.addEventListener("touchmove", (e) => onMove(e.touches[0].clientX), { passive: true });
      window.addEventListener("touchend", onEnd);
    })();

    // Events
    document.getElementById("btn-search-barcode").addEventListener("click", () => {
      const code = barcodeInput.value.trim();
      if (!code) {
        showToast("Saisissez un code-barres", "⌨️");
        return;
      }
      triggerScan(code);
    });

    barcodeInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter") document.getElementById("btn-search-barcode").click();
    });

    document.getElementById("btn-random-scan").addEventListener("click", () => triggerScan());
    document.getElementById("btn-db-count").addEventListener("click", () => switchView("catalog"));

    catalogSearch.addEventListener("input", renderCatalog);
    clearSearchBtn.addEventListener("click", () => {
      catalogSearch.value = "";
      renderCatalog();
    });

    document.getElementById("btn-clear-history").addEventListener("click", () => {
      scanHistory = [];
      saveHistory();
      renderHistory();
      showToast("Historique effacé", "🗑️");
    });

    // Resize sync for sliding thumbs
    function syncAllSlidingThumbs() {
      const navTrack = document.getElementById("nav-track");
      updateSlidingThumb(navTrack, document.getElementById("nav-thumb"), navTrack.querySelector(".pill-btn.active"));
      const catTrack = document.getElementById("category-track");
      updateSlidingThumb(catTrack, document.getElementById("category-thumb"), catTrack.querySelector(".pill-btn.active"));
      const detTrack = document.getElementById("detail-tabs-track");
      updateSlidingThumb(detTrack, document.getElementById("detail-tabs-thumb"), detTrack.querySelector(".pill-btn.active"));
    }

    window.addEventListener("resize", () => {
      syncAllSlidingThumbs();
    });

    window.addEventListener("orientationchange", () => {
      setTimeout(syncAllSlidingThumbs, 180);
    });

    // Initial Render
    window.addEventListener("load", () => {
      // Génère un manifeste PWA + icône PNG en mémoire pour GitHub Pages et l'écran d'accueil
      try {
        const svgMarkup = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#38bdf8"/><stop offset="100%" stop-color="#8b5cf6"/></linearGradient></defs><rect width="512" height="512" rx="120" fill="#070b14"/><rect x="28" y="28" width="456" height="456" rx="104" fill="url(#g)" fill-opacity="0.24" stroke="rgba(255,255,255,0.48)" stroke-width="10"/><path d="M124 182v-44a16 16 0 0 1 16-16h44M328 122h44a16 16 0 0 1 16 16v44M388 330v44a16 16 0 0 1-16 16h-44M184 390h-44a16 16 0 0 1-16-16v-44" fill="none" stroke="#ffffff" stroke-width="24" stroke-linecap="round"/><line x1="96" y1="256" x2="416" y2="256" stroke="#38bdf8" stroke-width="24" stroke-linecap="round"/></svg>`;
        const canvas = document.createElement("canvas");
        canvas.width = 512;
        canvas.height = 512;
        const ctx = canvas.getContext("2d");
        const img = new Image();
        img.onload = () => {
          ctx.drawImage(img, 0, 0, 512, 512);
          const pngUrl = canvas.toDataURL("image/png");

          const appleIcon = document.getElementById("apple-touch-icon");
          if (appleIcon) appleIcon.href = pngUrl;

          const manifest = {
            name: "LiquidScan",
            short_name: "LiquidScan",
            start_url: "./",
            scope: "./",
            display: "standalone",
            background_color: "#070b14",
            theme_color: "#070b14",
            icons: [
              { src: pngUrl, sizes: "512x512", type: "image/png", purpose: "any maskable" }
            ]
          };
          const blob = new Blob([JSON.stringify(manifest)], { type: "application/manifest+json" });
          const manifestUrl = URL.createObjectURL(blob);
          const manifestLink = document.getElementById("pwa-manifest-link");
          if (manifestLink) manifestLink.href = manifestUrl;
        };
        img.src = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svgMarkup);
      } catch (e) {}

      renderQuickSamples();
      renderCatalog();
      renderHistory();
      switchView("scanner");
      setTimeout(syncAllSlidingThumbs, 80);
    });
  </script>
</body>
</html>
