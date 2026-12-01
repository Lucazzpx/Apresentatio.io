<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portal do Coroinha</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600;700&display=swap" rel="stylesheet" />
  <style>
    /* ==========================================================================
       DESIGN TOKENS & RESET (Paleta Litúrgica Vinho, Dourado e Branco Puro)
       ========================================================================== */
    :root {
      --bg-canvas: #ffffff;
      --bg-surface: #ffffff;
      --bg-subtle: #fafaf9;
      --bg-dark: #18181b;
      --text-primary: #18181b;
      --text-secondary: #52525b;
      --text-muted: #71717a;
      --wine-900: #450a0a;
      --wine-800: #7f1d1d;
      --wine-700: #991b1b;
      --wine-100: #fee2e2;
      --wine-50: #fef2f2;
      --gold-700: #b45309;
      --gold-600: #d97706;
      --gold-100: #fef3c7;
      --gold-50: #fffbeb;
      --border-hairline: #e7e5e4;
      --shadow-card: 0 1px 2px rgba(24, 24, 27, 0.04), 0 4px 16px rgba(24, 24, 27, 0.04);
      --shadow-elevated: 0 10px 28px rgba(24, 24, 27, 0.07), 0 0 0 1px rgba(24, 24, 27, 0.06);
      --ease-out-quint: cubic-bezier(0.22, 1, 0.36, 1);
      --font-display: 'Cinzel', Georgia, serif;
      --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      --font-mono: 'JetBrains Mono', monospace;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      background-color: var(--bg-canvas);
      color: var(--text-primary);
      font-family: var(--font-sans);
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    /* ==========================================================================
       SHELL DE APRESENTAÇÃO E LINHA GUIA CONTÍNUA VINHO
       ========================================================================== */
    .deck-shell {
      position: relative;
      width: 100vw;
      height: 100vh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      background: var(--bg-canvas);
    }

    .top-rail {
      position: relative;
      z-index: 20;
      width: 100%;
      padding: 16px 48px 10px;
      display: grid;
      grid-template-columns: 1fr minmax(0, 860px) 1fr;
      align-items: center;
      gap: 16px;
    }

    .wine-guide-wrapper {
      grid-column: 2;
      width: 100%;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .wine-guide-track {
      position: relative;
      width: 100%;
      height: 3px;
      background: rgba(127, 29, 29, 0.16);
      border-radius: 999px;
    }

    .wine-guide-fill {
      position: absolute;
      top: 0;
      left: 0;
      height: 100%;
      width: 9.09%;
      background: var(--wine-800);
      border-radius: 999px;
      transition: width 0.5s var(--ease-out-quint);
    }

    .wine-guide-steps {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .guide-step {
      background: none;
      border: none;
      font-family: var(--font-mono);
      font-size: 10.5px;
      font-weight: 600;
      color: var(--text-muted);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 3px;
      border-radius: 4px;
      transition: color 0.25s var(--ease-out-quint);
    }

    .guide-step:hover,
    .guide-step.active {
      color: var(--wine-800);
    }

    .guide-pip {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #d6d3d1;
      transition: background 0.3s var(--ease-out-quint), transform 0.3s var(--ease-out-quint);
    }

    .guide-step.passed .guide-pip,
    .guide-step.active .guide-pip {
      background: var(--wine-800);
      transform: scale(1.2);
    }

    .section-tag {
      grid-column: 3;
      justify-self: end;
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 600;
      color: var(--text-muted);
      white-space: nowrap;
    }

    /* ==========================================================================
       PALCO DOS SLIDES & FITA VINHO INFERIOR
       ========================================================================== */
    .slides-viewport {
      position: relative;
      flex: 1;
      width: 100%;
      overflow: hidden;
    }

    .slide {
      position: absolute;
      inset: 0;
      padding: 10px 56px 56px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      opacity: 0;
      visibility: hidden;
      transform: translateX(28px);
      transition:
        opacity 0.4s var(--ease-out-quint),
        transform 0.45s var(--ease-out-quint),
        visibility 0.4s;
    }

    .slide.prev {
      transform: translateX(-28px);
    }

    .slide.active {
      opacity: 1;
      visibility: visible;
      transform: translateX(0);
    }

    .slide-white {
      background: #ffffff;
    }

    /* ==========================================================================
       ONDAS ORGÂNICAS DE FUNDO (PALETA VINHO & DOURADO) E SLIDE TERRITÓRIO VINHO
       ========================================================================== */
    .slide-bg-waves {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .slide-bg-waves svg {
      width: 100%;
      height: 100%;
      display: block;
    }

    .slide-inner {
      position: relative;
      z-index: 1;
    }

    /* Estética Vinho para o Slide de Território (Preservando legibilidade dos cards) */
    .slide-wine-territory {
      background: linear-gradient(135deg, var(--wine-900) 0%, var(--wine-800) 58%, #5b1111 100%);
      color: #fafaf9;
    }

    .slide-wine-territory .kicker {
      color: #fbbf24;
    }

    .slide-wine-territory .kicker::before {
      background: #fbbf24;
    }

    .slide-wine-territory .slide-title {
      color: #ffffff;
    }

    .slide-wine-territory .map-card,
    .slide-wine-territory .stat-tile {
      background: rgba(255, 255, 255, 0.97);
      border-color: rgba(254, 226, 226, 0.35);
      box-shadow: 0 14px 32px rgba(24, 10, 10, 0.28);
    }

    .slide-wine-territory .slide-wine-line {
      background: linear-gradient(
        90deg,
        #fbbf24 0%,
        #fbbf24 var(--line-progress, 18.18%),
        rgba(255, 255, 255, 0.22) var(--line-progress, 18.18%),
        rgba(255, 255, 255, 0.22) 100%
      );
    }

    .slide-wine-line {
      position: absolute;
      left: 0;
      right: 0;
      bottom: 48px;
      height: 2px;
      z-index: 2;
      background: linear-gradient(
        90deg,
        var(--wine-800) 0%,
        var(--wine-800) var(--line-progress, 9.09%),
        rgba(127, 29, 29, 0.14) var(--line-progress, 9.09%),
        rgba(127, 29, 29, 0.14) 100%
      );
      pointer-events: none;
    }

    .slide-inner {
      width: 100%;
      max-width: 1180px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    /* ==========================================================================
       TIPOGRAFIA & COMPONENTES PADRÃO
       ========================================================================== */
    .kicker {
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--wine-800);
      display: inline-flex;
      align-items: center;
      gap: 10px;
    }

    .kicker::before {
      content: '';
      width: 22px;
      height: 2px;
      background: var(--wine-800);
      display: inline-block;
    }

    .slide-title {
      font-size: clamp(25px, 2.9vw, 36px);
      font-weight: 800;
      line-height: 1.14;
      letter-spacing: -0.025em;
      color: var(--text-primary);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 18px;
    }

    .btn-mini {
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 600;
      padding: 6px 11px;
      border-radius: 7px;
      border: 1px solid var(--border-hairline);
      background: var(--bg-surface);
      color: var(--text-primary);
      cursor: pointer;
      transition: all 0.2s var(--ease-out-quint);
    }

    .btn-mini:hover {
      border-color: var(--wine-800);
      color: var(--wine-800);
    }

    .btn-mini.primary {
      background: var(--wine-800);
      border-color: var(--wine-800);
      color: #ffffff;
    }

    .btn-mini.primary:hover {
      background: var(--wine-700);
      color: #ffffff;
    }

    /* ==========================================================================
       SLIDE 1: CAPA (FUNDO BRANCO + BRASÃO SÃO JUDAS TADEU)
       ========================================================================== */
    .hero-center {
      align-items: center;
      text-align: center;
      gap: 22px;
    }

    .crest-emblem {
      width: 158px;
      height: 158px;
      border-radius: 50%;
      padding: 7px;
      background: linear-gradient(145deg, #ffffff 0%, #fffbeb 100%);
      border: 2px solid var(--gold-600);
      box-shadow:
        0 0 0 6px rgba(127, 29, 29, 0.06),
        0 14px 32px rgba(24, 24, 27, 0.08);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .crest-emblem-inner {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      border: 1.5px solid rgba(127, 29, 29, 0.35);
      background: #ffffff;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .crest-emblem img {
      width: 88%;
      height: 88%;
      object-fit: contain;
      display: block;
    }

    .hero-divider {
      width: 84px;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--gold-600), var(--wine-800), var(--gold-600), transparent);
    }

    .hero-title {
      font-family: var(--font-display);
      font-size: clamp(42px, 5.2vw, 66px);
      font-weight: 800;
      letter-spacing: 0.01em;
      line-height: 1.06;
      color: var(--wine-900);
    }

    .hero-subtitle {
      font-size: clamp(19px, 2vw, 24px);
      font-weight: 500;
      color: var(--text-secondary);
      max-width: 720px;
      line-height: 1.35;
    }

    /* ==========================================================================
       SLIDE 2: CONTEXTO TERRITORIAL (TIMBÓ / MARACANAÚ)
       ========================================================================== */
    .map-layout {
      display: grid;
      grid-template-columns: 1.18fr 0.82fr;
      gap: 22px;
      align-items: stretch;
    }

    .map-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 16px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .map-svg {
      width: 100%;
      height: 290px;
      border-radius: 10px;
      background: #f4f2ee;
      border: 1px solid var(--border-hairline);
    }

    @keyframes pulseMarker {
      0% { r: 9; opacity: 0.85; }
      100% { r: 26; opacity: 0; }
    }

    .pulse-ring {
      animation: pulseMarker 2.4s var(--ease-out-quint) infinite;
    }

    .stat-stack {
      display: flex;
      flex-direction: column;
      gap: 14px;
      justify-content: space-between;
    }

    .stat-tile {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 12px;
      padding: 18px 20px;
      box-shadow: var(--shadow-card);
    }

    .stat-number {
      font-size: 30px;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--wine-800);
      line-height: 1.1;
    }

    .stat-label {
      font-size: 14px;
      color: var(--text-secondary);
      margin-top: 5px;
      line-height: 1.45;
    }

    /* ==========================================================================
       SLIDE 3: O PROBLEMA (4 CARDS COM SVGs CUSTOMIZADOS)
       ========================================================================== */
    .problem-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 12px;
      padding: 18px 20px;
      box-shadow: var(--shadow-card);
      display: grid;
      grid-template-columns: 96px 1fr;
      gap: 18px;
      align-items: center;
      transition: transform 0.25s var(--ease-out-quint), border-color 0.25s;
    }

    .problem-card:hover {
      transform: translateY(-2px);
      border-color: rgba(127, 29, 29, 0.35);
    }

    .problem-svg-box {
      width: 96px;
      height: 96px;
      border-radius: 10px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* ==========================================================================
       SLIDE 4: A IDEIA (PONTE ANIMADA EM LOOP + AÇÕES DO GESTOR)
       ========================================================================== */
    .idea-layout {
      display: grid;
      grid-template-columns: 1.08fr 0.92fr;
      gap: 20px;
      align-items: stretch;
    }

    .bridge-diagram {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 18px 20px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
    }

    .bridge-svg {
      width: 100%;
      height: 230px;
      display: block;
    }

    @keyframes dashForward {
      to { stroke-dashoffset: -24; }
    }

    @keyframes dashBackward {
      to { stroke-dashoffset: 24; }
    }

    @keyframes pulseCore {
      0%, 100% { opacity: 0.16; transform: scale(1); }
      50% { opacity: 0.32; transform: scale(1.03); }
    }

    @keyframes travelRight {
      0% { transform: translateX(0px); opacity: 0; }
      20% { opacity: 1; }
      80% { opacity: 1; }
      100% { transform: translateX(38px); opacity: 0; }
    }

    @keyframes travelLeft {
      0% { transform: translateX(0px); opacity: 0; }
      20% { opacity: 1; }
      80% { opacity: 1; }
      100% { transform: translateX(-38px); opacity: 0; }
    }

    .flow-line-fwd {
      stroke-dasharray: 6 6;
      animation: dashForward 1.1s linear infinite;
    }

    .flow-line-bwd {
      stroke-dasharray: 6 6;
      animation: dashBackward 1.1s linear infinite;
    }

    .core-halo {
      transform-origin: 270px 115px;
      animation: pulseCore 2.8s var(--ease-out-quint) infinite;
    }

    .signal-dot-r1 { animation: travelRight 2.2s linear infinite; }
    .signal-dot-r2 { animation: travelRight 2.2s linear 0.55s infinite; }
    .signal-dot-l1 { animation: travelLeft 2.2s linear 1.1s infinite; }
    .signal-dot-l2 { animation: travelLeft 2.2s linear 1.65s infinite; }

    .gestor-panel {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 18px 20px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
    }

    .gestor-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    .gestor-list-item {
      display: grid;
      grid-template-columns: 28px 1fr;
      gap: 10px;
      align-items: start;
      padding: 8px 10px;
      border-radius: 9px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
    }

    .gestor-num {
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
      color: var(--wine-800);
      background: var(--wine-50);
      border: 1px solid rgba(127, 29, 29, 0.22);
      border-radius: 6px;
      height: 24px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .gestor-item-title {
      font-size: 13.5px;
      font-weight: 700;
      color: var(--text-primary);
      line-height: 1.25;
    }

    .gestor-item-desc {
      font-size: 12px;
      color: var(--text-secondary);
      line-height: 1.35;
      margin-top: 2px;
    }

    /* ==========================================================================
       SLIDE 5: SEGREGAÇÃO DE RESPONSABILIDADES (HIERARQUIA SVG RBAC)
       ========================================================================== */
    .rbac-stage {
      display: grid;
      grid-template-columns: 1.18fr 0.82fr;
      gap: 20px;
      align-items: stretch;
    }

    .org-chart-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 16px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .org-svg {
      width: 100%;
      height: 315px;
    }

    .org-node {
      cursor: pointer;
      transition: transform 0.25s var(--ease-out-quint);
    }

    .org-node rect {
      transition: fill 0.25s, stroke 0.25s, stroke-width 0.25s;
    }

    .org-node:hover rect,
    .org-node.active rect {
      stroke: var(--wine-800);
      stroke-width: 2.2;
      fill: var(--wine-50);
    }

    .rbac-inspector {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 22px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
    }

    .rbac-modules-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    .rbac-modules-list li {
      font-size: 14px;
      color: var(--text-secondary);
      padding-left: 16px;
      position: relative;
      line-height: 1.4;
    }

    .rbac-modules-list li::before {
      content: '';
      position: absolute;
      left: 0;
      top: 7px;
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: var(--wine-800);
    }

    /* ==========================================================================
       SLIDE 6: ARQUITETURA EM 3 CAMADAS ANIMADAS + SVG CELULAR COM POP-UP
       ========================================================================== */
    .arch-layout {
      display: grid;
      grid-template-columns: 0.78fr 0.76fr 0.9fr;
      gap: 18px;
      align-items: center;
    }

    .phone-svg-wrap {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 100%;
    }

    .phone-illustration-svg {
      width: 100%;
      max-width: 262px;
      height: auto;
      display: block;
      filter: drop-shadow(0 14px 26px rgba(24, 24, 27, 0.14));
    }

    @keyframes popupFloat {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-4px); }
    }

    .phone-popup-group {
      animation: popupFloat 3.4s var(--ease-out-quint) infinite;
    }

    .sheets-canvas {
      position: relative;
      height: 320px;
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 14px;
    }

    .isometric-stack {
      position: relative;
      width: 230px;
      height: 215px;
      margin-top: 24px;
    }

    .layer-sheet {
      position: absolute;
      left: 50%;
      width: 185px;
      height: 105px;
      margin-left: -92.5px;
      border-radius: 12px;
      transform: rotateX(52deg) rotateZ(-36deg);
      transition:
        top 0.6s var(--ease-out-quint),
        transform 0.4s var(--ease-out-quint),
        box-shadow 0.3s var(--ease-out-quint);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 12px 14px;
    }

    .isometric-stack.collapsed .sheet-1 { top: 44px; }
    .isometric-stack.collapsed .sheet-2 { top: 60px; }
    .isometric-stack.collapsed .sheet-3 { top: 76px; }

    .isometric-stack.exploded .sheet-1 { top: 4px; }
    .isometric-stack.exploded .sheet-2 { top: 64px; }
    .isometric-stack.exploded .sheet-3 { top: 124px; }

    .sheet-1 {
      z-index: 3;
      background: linear-gradient(135deg, #7f1d1d 0%, #991b1b 100%);
      border: 2px solid #fca5a5;
      color: #fafaf9;
      box-shadow: -6px 10px 20px rgba(127, 29, 29, 0.25);
    }

    .sheet-2 {
      z-index: 2;
      background: linear-gradient(135deg, #ffffff 0%, #fffbeb 100%);
      border: 2px solid var(--gold-600);
      color: var(--text-primary);
      box-shadow: -6px 10px 20px rgba(180, 83, 9, 0.14);
    }

    .sheet-3 {
      z-index: 1;
      background: linear-gradient(135deg, #18181b 0%, #27272a 100%);
      border: 2px solid #71717a;
      color: #fafaf9;
      box-shadow: -6px 10px 20px rgba(24, 24, 27, 0.25);
    }

    .layer-sheet.selected {
      transform: rotateX(52deg) rotateZ(-36deg) scale(1.06);
      outline: 3px solid var(--gold-600);
      outline-offset: 2px;
    }

    .stack-details-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .stack-detail-item {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 11px;
      padding: 13px 16px;
      box-shadow: var(--shadow-card);
      cursor: pointer;
      transition: all 0.25s var(--ease-out-quint);
    }

    .stack-detail-item.active {
      border-color: var(--wine-800);
      background: var(--wine-50);
    }

    /* ==========================================================================
       SLIDE 7: PROCESSO DE CRIAÇÃO (ESCADA 3D ASCENDENTE ANIMADA)
       ========================================================================== */
    .staircase-wrapper {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 22px 24px 18px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .staircase-stage {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 14px;
      align-items: end;
      min-height: 295px;
      padding-top: 12px;
    }

    .stair-step {
      position: relative;
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-top: 4px solid var(--wine-800);
      border-radius: 10px;
      padding: 14px 14px 16px;
      box-shadow:
        6px 6px 0px #e7e5e4,
        12px 12px 24px rgba(24, 24, 27, 0.06);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      opacity: 0;
      transform: translateY(22px);
      transition:
        opacity 0.5s var(--ease-out-quint),
        transform 0.5s var(--ease-out-quint),
        border-color 0.25s;
    }

    .stair-step.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .stair-step:hover {
      transform: translateY(-4px);
      border-top-color: var(--gold-600);
    }

    .stair-step[data-step="1"] { min-height: 155px; }
    .stair-step[data-step="2"] { min-height: 188px; }
    .stair-step[data-step="3"] { min-height: 221px; }
    .stair-step[data-step="4"] { min-height: 254px; }
    .stair-step[data-step="5"] { min-height: 287px; border-top-color: var(--gold-600); }

    .stair-badge {
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
      color: var(--wine-800);
      margin-bottom: 6px;
    }

    .stair-title {
      font-size: 14.5px;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 6px;
      line-height: 1.25;
    }

    .stair-desc {
      font-size: 12.5px;
      color: var(--text-secondary);
      line-height: 1.4;
    }

    /* ==========================================================================
       SLIDE 8: MOTOR DE ESCALONAMENTO (AGENDA ANIMADA SIMPLES)
       ========================================================================== */
    .agenda-demo-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 16px 20px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .agenda-demo-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-hairline);
    }

    .agenda-legend {
      display: flex;
      align-items: center;
      gap: 14px;
      font-family: var(--font-mono);
      font-size: 10.5px;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .legend-dot {
      display: inline-block;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      margin-right: 5px;
    }

    .agenda-grid-4 {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 10px;
    }

    .agenda-col-title {
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
      text-align: center;
      padding: 6px;
      border-radius: 7px;
      background: var(--bg-dark);
      color: #fafaf9;
    }

    @keyframes fillAgendaSlot {
      0%, 14% {
        background: var(--bg-subtle);
        border-color: var(--border-hairline);
        transform: scale(1);
      }
      22%, 82% {
        background: var(--wine-50);
        border-color: rgba(127, 29, 29, 0.38);
        transform: scale(1.015);
      }
      92%, 100% {
        background: var(--bg-subtle);
        border-color: var(--border-hairline);
        transform: scale(1);
      }
    }

    @keyframes fillAgendaAlert {
      0%, 54% {
        background: var(--bg-subtle);
        border-color: var(--border-hairline);
        transform: scale(1);
      }
      62%, 84% {
        background: var(--gold-50);
        border-color: var(--gold-600);
        transform: scale(1.02);
      }
      92%, 100% {
        background: var(--bg-subtle);
        border-color: var(--border-hairline);
        transform: scale(1);
      }
    }

    @keyframes revealSlotText {
      0%, 16% { opacity: 0.25; }
      24%, 82% { opacity: 1; }
      92%, 100% { opacity: 0.25; }
    }

    @keyframes revealAlertText {
      0%, 56% { opacity: 0.25; }
      64%, 84% { opacity: 1; }
      92%, 100% { opacity: 0.25; }
    }

    .agenda-slot {
      border: 1px solid var(--border-hairline);
      border-radius: 10px;
      padding: 10px 12px;
      background: var(--bg-subtle);
      display: flex;
      flex-direction: column;
      gap: 5px;
      animation: fillAgendaSlot 7.5s var(--ease-out-quint) infinite;
    }

    .agenda-slot.is-alert {
      animation: fillAgendaAlert 7.5s var(--ease-out-quint) infinite;
    }

    .agenda-slot.d-1 { animation-delay: 0.0s; }
    .agenda-slot.d-2 { animation-delay: 0.4s; }
    .agenda-slot.d-3 { animation-delay: 0.8s; }
    .agenda-slot.d-4 { animation-delay: 1.2s; }
    .agenda-slot.d-5 { animation-delay: 1.6s; }
    .agenda-slot.d-6 { animation-delay: 2.0s; }
    .agenda-slot.d-7 { animation-delay: 2.4s; }
    .agenda-slot.d-8 { animation-delay: 0.3s; }

    .agenda-slot-date {
      display: flex;
      justify-content: space-between;
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
      color: var(--wine-800);
    }

    .agenda-slot.is-alert .agenda-slot-date {
      color: var(--gold-700);
    }

    .agenda-slot-team {
      font-size: 12px;
      font-weight: 700;
      color: var(--text-primary);
      animation: revealSlotText 7.5s var(--ease-out-quint) infinite;
      animation-delay: inherit;
    }

    .agenda-slot.is-alert .agenda-slot-team {
      color: var(--gold-700);
      animation: revealAlertText 7.5s var(--ease-out-quint) infinite;
      animation-delay: inherit;
    }

    .agenda-slot-rule {
      font-family: var(--font-mono);
      font-size: 10px;
      color: var(--text-secondary);
      animation: revealSlotText 7.5s var(--ease-out-quint) infinite;
      animation-delay: inherit;
    }

    .positions-pill-row {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      align-items: center;
      justify-content: space-between;
      padding-top: 8px;
      border-top: 1px solid var(--border-hairline);
    }

    .pos-pill {
      font-family: var(--font-mono);
      font-size: 10.5px;
      font-weight: 700;
      padding: 4px 8px;
      border-radius: 6px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      color: var(--text-primary);
    }

    .pos-pill.highlight {
      background: var(--wine-50);
      border-color: rgba(127, 29, 29, 0.35);
      color: var(--wine-800);
    }

    /* ==========================================================================
       SLIDE 9: IMPLEMENTAÇÃO E ENTREGAS (ROADMAP COM SVGs ANIMADOS)
       ========================================================================== */
    .roadmap-track-wrap {
      position: relative;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 16px;
      padding-top: 14px;
    }

    .roadmap-track-wrap::before {
      content: '';
      position: absolute;
      top: 26px;
      left: 6%;
      right: 6%;
      height: 3px;
      background: linear-gradient(90deg, var(--wine-800) 0%, var(--gold-600) 65%, #d6d3d1 100%);
      z-index: 0;
    }

    .roadmap-node-card {
      position: relative;
      z-index: 1;
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 12px;
      padding: 16px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .node-dot {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: var(--wine-800);
      color: #ffffff;
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      border: 3px solid var(--bg-canvas);
      box-shadow: 0 0 0 1px var(--wine-800);
    }

    .node-dot.current {
      background: var(--gold-600);
      box-shadow: 0 0 0 2px rgba(217, 119, 6, 0.35);
    }

    .node-dot.next {
      background: #f5f5f4;
      color: var(--text-muted);
      box-shadow: 0 0 0 1px #a8a29e;
    }

    .anim-svg-box {
      height: 68px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .draw-path {
      stroke-dasharray: 120;
      stroke-dashoffset: 120;
    }

    .slide.active .draw-path {
      animation: drawStroke 1.2s var(--ease-out-quint) forwards;
    }

    .slide.active .draw-delay-1 { animation-delay: 0.15s; }
    .slide.active .draw-delay-2 { animation-delay: 0.35s; }
    .slide.active .draw-delay-3 { animation-delay: 0.55s; }
    .slide.active .draw-delay-4 { animation-delay: 0.75s; }

    @keyframes drawStroke {
      to { stroke-dashoffset: 0; }
    }

    /* ==========================================================================
       SLIDE 10: DESAFIOS E APRENDIZADOS
       ========================================================================== */
    .reflection-col {
      background: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 20px 22px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .reflection-col.challenges {
      border-top: 4px solid var(--wine-800);
    }

    .reflection-col.learnings {
      border-top: 4px solid var(--gold-600);
    }

    .reflection-item {
      display: grid;
      grid-template-columns: 32px 1fr;
      gap: 12px;
      align-items: start;
      padding: 11px 12px;
      border-radius: 10px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
    }

    .reflection-icon {
      width: 32px;
      height: 32px;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #ffffff;
      border: 1px solid var(--border-hairline);
    }

    /* ==========================================================================
       SLIDE 11: ENCERRAMENTO (GITHUB + AGRADECIMENTOS)
       ========================================================================== */
    .closing-center {
      align-items: center;
      text-align: center;
      gap: 20px;
    }

    .github-card {
      display: inline-flex;
      align-items: center;
      gap: 14px;
      padding: 14px 22px;
      border-radius: 14px;
      background: var(--bg-dark);
      color: #fafaf9;
      text-decoration: none;
      border: 1px solid #27272a;
      box-shadow: 0 12px 28px rgba(24, 24, 27, 0.14);
      transition: transform 0.25s var(--ease-out-quint), border-color 0.25s, box-shadow 0.25s;
    }

    .github-card:hover {
      transform: translateY(-3px);
      border-color: var(--gold-600);
      box-shadow: 0 16px 34px rgba(127, 29, 29, 0.2);
    }

    .thanks-box {
      max-width: 720px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-hairline);
      border-radius: 14px;
      padding: 18px 24px;
    }

    /* ==========================================================================
       CONTROLES INFERIORES DISCRETOS
       ========================================================================== */
    .bottom-bar {
      position: fixed;
      bottom: 10px;
      left: 48px;
      right: 48px;
      z-index: 30;
      display: flex;
      align-items: center;
      justify-content: space-between;
      pointer-events: none;
    }

    .bottom-bar > * {
      pointer-events: auto;
    }

    .slide-counter {
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 600;
      color: var(--text-muted);
      background: rgba(255, 255, 255, 0.88);
      backdrop-filter: blur(6px);
      border: 1px solid var(--border-hairline);
      padding: 4px 11px;
      border-radius: 999px;
    }

    .nav-controls {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .nav-btn {
      width: 32px;
      height: 32px;
      border-radius: 8px;
      border: 1px solid var(--border-hairline);
      background: rgba(255, 255, 255, 0.9);
      backdrop-filter: blur(6px);
      color: var(--text-primary);
      font-family: var(--font-mono);
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      transition: all 0.2s var(--ease-out-quint);
    }

    .nav-btn:hover:not(:disabled) {
      border-color: var(--wine-800);
      color: var(--wine-800);
      transform: translateY(-1px);
    }

    .nav-btn:disabled {
      opacity: 0.35;
      cursor: not-allowed;
    }

    /* ==========================================================================
       RESPONSIVIDADE
       ========================================================================== */
    @media (max-width: 1024px) {
      .slide { padding: 12px 24px 56px; overflow-y: auto; }
      .top-rail { padding: 12px 20px 8px; grid-template-columns: 1fr; }
      .wine-guide-wrapper { grid-column: 1; }
      .section-tag { display: none; }
      .bottom-bar { left: 20px; right: 20px; }
      .map-layout, .idea-layout, .rbac-stage, .arch-layout, .grid-2 { grid-template-columns: 1fr; }
      .agenda-grid-4 { grid-template-columns: repeat(2, 1fr); }
      .staircase-stage { grid-template-columns: 1fr; min-height: auto; }
      .stair-step { min-height: auto !important; }
      .roadmap-track-wrap { grid-template-columns: repeat(2, 1fr); }
      .roadmap-track-wrap::before { display: none; }
    }
  </style>
</head>
<body>
  <div class="deck-shell" id="deckShell">
    <!-- BARRA SUPERIOR: LINHA GUIA CONTÍNUA VINHO -->
    <header class="top-rail">
      <div class="wine-guide-wrapper" aria-label="Linha guia de navegação entre os slides">
        <div class="wine-guide-track">
          <div class="wine-guide-fill" id="wineGuideFill"></div>
        </div>
        <div class="wine-guide-steps">
          <button class="guide-step active" data-target="0" type="button"><span class="guide-pip"></span>Início</button>
          <button class="guide-step" data-target="1" type="button"><span class="guide-pip"></span>Território</button>
          <button class="guide-step" data-target="2" type="button"><span class="guide-pip"></span>Problema</button>
          <button class="guide-step" data-target="3" type="button"><span class="guide-pip"></span>Ideia</button>
          <button class="guide-step" data-target="4" type="button"><span class="guide-pip"></span>Perfis</button>
          <button class="guide-step" data-target="5" type="button"><span class="guide-pip"></span>Stack</button>
          <button class="guide-step" data-target="6" type="button"><span class="guide-pip"></span>Criação</button>
          <button class="guide-step" data-target="7" type="button"><span class="guide-pip"></span>Escala</button>
          <button class="guide-step" data-target="8" type="button"><span class="guide-pip"></span>Implantação</button>
          <button class="guide-step" data-target="9" type="button"><span class="guide-pip"></span>Desafios</button>
          <button class="guide-step" data-target="10" type="button"><span class="guide-pip"></span>Fim</button>
        </div>
      </div>

      <div class="section-tag" id="sectionTag">CAPA</div>
    </header>

    <!-- PALCO DOS 11 SLIDES -->
    <main class="slides-viewport">

      <!-- ====================================================================
           SLIDE 1: CAPA (FUNDO BRANCO + CURVAS SUAVES VINHO + BRASÃO)
           ==================================================================== -->
      <section class="slide slide-white active" data-index="0" data-tag="CAPA">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <defs>
              <linearGradient id="wineWaveGrad1" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#7f1d1d" stop-opacity="0.09" />
                <stop offset="60%" stop-color="#991b1b" stop-opacity="0.04" />
                <stop offset="100%" stop-color="#d97706" stop-opacity="0.02" />
              </linearGradient>
              <linearGradient id="wineWaveGrad2" x1="100%" y1="0%" x2="0%" y2="100%">
                <stop offset="0%" stop-color="#450a0a" stop-opacity="0.08" />
                <stop offset="100%" stop-color="#7f1d1d" stop-opacity="0.02" />
              </linearGradient>
            </defs>
            <path d="M0,0 L1440,0 L1440,170 C1140,260 880,65 540,145 C290,205 130,130 0,185 Z" fill="url(#wineWaveGrad1)" />
            <path d="M0,800 L1440,800 L1440,595 C1180,520 940,695 620,635 C340,582 160,670 0,610 Z" fill="url(#wineWaveGrad2)" />
            <path d="M0,655 C240,715 510,590 820,660 C1090,720 1280,645 1440,675" fill="none" stroke="#7f1d1d" stroke-opacity="0.14" stroke-width="1.5" />
          </svg>
        </div>
        <div class="slide-inner hero-center">
          <div class="crest-emblem">
            <div class="crest-emblem-inner">
              <img src="sao-judas-melhorada-transparente.jpg" alt="Brasão São Judas Tadeu" onerror="this.style.display='none';this.nextElementSibling.style.display='block';" />
              <svg style="display:none;width:82%;height:82%;" viewBox="0 0 120 120" fill="none" aria-label="Brasão Litúrgico São Judas Tadeu">
                <circle cx="60" cy="60" r="52" stroke="#7f1d1d" stroke-width="2.5" fill="#fffbeb" />
                <circle cx="60" cy="60" r="45" stroke="#d97706" stroke-width="1.2" stroke-dasharray="3 2" />
                <path d="M60 22V98M38 46H82" stroke="#7f1d1d" stroke-width="5" stroke-linecap="round" />
                <path d="M60 22V98M38 46H82" stroke="#d97706" stroke-width="1.6" stroke-linecap="round" />
                <text x="60" y="109" text-anchor="middle" font-family="Cinzel, serif" font-size="7.5" font-weight="700" fill="#7f1d1d">SÃO JUDAS TADEU</text>
              </svg>
            </div>
          </div>
          <div class="hero-divider"></div>
          <h1 class="hero-title">Portal do Coroinha</h1>
          <p class="hero-subtitle">Comunidade São Judas Tadeu · Gestão Litúrgica Digital</p>
        </div>
        <div class="slide-wine-line" style="--line-progress: 9.09%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 2: CONTEXTO TERRITORIAL (GRADIENTE VINHO + CURVAS SUAVES)
           ==================================================================== -->
      <section class="slide slide-wine-territory" data-index="1" data-tag="01 · TERRITÓRIO">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,0 L1440,0 L1440,240 C1120,335 840,115 480,210 C240,275 110,190 0,245 Z" fill="#450a0a" fill-opacity="0.38" />
            <path d="M0,800 L1440,800 L1440,540 C1150,455 880,670 540,590 C280,530 130,635 0,575 Z" fill="#450a0a" fill-opacity="0.42" />
            <path d="M0,180 C340,265 680,95 1040,195 C1240,250 1360,215 1440,190" fill="none" stroke="#d97706" stroke-opacity="0.24" stroke-width="1.5" />
            <path d="M0,625 C310,565 650,705 1010,615 C1210,565 1340,605 1440,635" fill="none" stroke="#fca5a5" stroke-opacity="0.16" stroke-width="1.5" />
          </svg>
        </div>
        <div class="slide-inner">
          <span class="kicker">Contexto Territorial e Alcance Comunitário</span>
          <h2 class="slide-title">Comunidade São Judas Tadeu · Bairro Timbó</h2>

          <div class="map-layout">
            <div class="map-card">
              <svg class="map-svg" viewBox="0 0 560 290" role="img" aria-label="Mapa vetorial destacando o bairro Timbó em Maracanaú, Ceará">
                <rect width="560" height="290" fill="#f4f2ee" />
                <path d="M0,45 Q150,20 245,88 T560,72 L560,0 L0,0 Z" fill="#e7e5e4" opacity="0.6" />
                <path d="M35,290 Q185,215 345,240 T560,195 L560,290 Z" fill="#e7e5e4" opacity="0.5" />
                <path d="M-20,200 C120,180 230,148 580,122" stroke="#d6d3d1" stroke-width="10" fill="none" />
                <path d="M168,-10 C188,98 212,185 242,300" stroke="#d6d3d1" stroke-width="8" fill="none" />
                <path d="M358,-10 C342,108 332,195 316,300" stroke="#d6d3d1" stroke-width="7" fill="none" />
                <path d="M45,78 L495,232" stroke="#e7e5e4" stroke-width="5" fill="none" />

                <polygon
                  points="210,84 338,74 368,168 296,210 202,178"
                  fill="rgba(127, 29, 29, 0.11)"
                  stroke="#7f1d1d"
                  stroke-width="2"
                  stroke-dasharray="5 4"
                />

                <text x="32" y="34" font-family="JetBrains Mono, monospace" font-size="11" font-weight="700" fill="#71717a">
                  MARACANAÚ · REGIÃO METROPOLITANA DE FORTALEZA (CE)
                </text>
                <text x="238" y="102" font-family="JetBrains Mono, monospace" font-size="12" font-weight="700" fill="#7f1d1d">
                  BAIRRO TIMBÓ
                </text>

                <g transform="translate(285, 145)">
                  <circle class="pulse-ring" cx="0" cy="0" r="9" fill="none" stroke="#7f1d1d" stroke-width="2.5" />
                  <circle cx="0" cy="0" r="11" fill="#7f1d1d" stroke="#ffffff" stroke-width="2.5" />
                  <circle cx="0" cy="0" r="4" fill="#d97706" />
                </g>

                <g transform="translate(310, 130)">
                  <rect x="0" y="0" width="224" height="44" rx="8" fill="#18181b" />
                  <text x="12" y="18" font-family="Inter, sans-serif" font-size="11.5" font-weight="700" fill="#fafaf9">
                    Comunidade São Judas Tadeu
                  </text>
                  <text x="12" y="34" font-family="JetBrains Mono, monospace" font-size="10" fill="#fbbf24">
                    Pastoral dos Coroinhas · Timbó
                  </text>
                </g>
              </svg>
              <div style="display:flex;justify-content:space-between;align-items:center;margin-top:10px;font-family:var(--font-mono);font-size:11px;color:var(--text-muted);">
                <span>ATENDIMENTO DIRETO A ORGANIZAÇÃO SEM FINS LUCRATIVOS</span>
                <span style="color:var(--wine-800);font-weight:700;">MARACANAÚ / CE</span>
              </div>
            </div>

            <div class="stat-stack">
              <div class="stat-tile">
                <div class="stat-number">30 a 50</div>
                <div class="stat-label">
                  <strong>Servidores do altar:</strong> crianças, adolescentes e jovens integrantes da pastoral atendidos diretamente.
                </div>
              </div>
              <div class="stat-tile">
                <div class="stat-number" style="color:var(--gold-700);">5 Funções</div>
                <div class="stat-label">
                  <strong>Composição litúrgica:</strong> Mestre, Cruz, Tochas (2), Auxiliar e Missal distribuídos nas missas semanais e dominicais.
                </div>
              </div>
              <div class="stat-tile">
                <div class="stat-number" style="color:var(--text-primary);">R$ 0</div>
                <div class="stat-label">
                  <strong>Sustentabilidade financeira:</strong> ferramenta gratuita, responsiva e sem dependência de licenças pagas.
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 18.18%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 3: O PROBLEMA (SVGs CUSTOMIZADOS E OBJETIVOS)
           ==================================================================== -->
      <section class="slide" data-index="2" data-tag="02 · PROBLEMA">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M1440,0 L1440,310 C1230,245 1060,115 840,75 C690,48 560,22 440,0 Z" fill="#7f1d1d" fill-opacity="0.055" />
            <path d="M0,800 L0,535 C220,615 440,715 760,745 C980,765 1210,730 1440,785 L1440,800 Z" fill="#7f1d1d" fill-opacity="0.05" />
          </svg>
        </div>
        <div class="slide-inner">
          <span class="kicker">Diagnóstico Operacional</span>
          <h2 class="slide-title">Quatro gargalos do controle manual fragmentado</h2>

          <div class="grid-2">
            <div class="problem-card">
              <div class="problem-svg-box">
                <svg width="72" height="72" viewBox="0 0 72 72" fill="none">
                  <rect x="10" y="12" width="52" height="48" rx="6" fill="#ffffff" stroke="#7f1d1d" stroke-width="2" />
                  <line x1="10" y1="24" x2="62" y2="24" stroke="#7f1d1d" stroke-width="2" />
                  <line x1="27" y1="24" x2="27" y2="60" stroke="#d6d3d1" stroke-width="1.5" />
                  <line x1="45" y1="24" x2="45" y2="60" stroke="#d6d3d1" stroke-width="1.5" />
                  <line x1="10" y1="36" x2="62" y2="36" stroke="#d6d3d1" stroke-width="1.5" />
                  <line x1="10" y1="48" x2="62" y2="48" stroke="#d6d3d1" stroke-width="1.5" />
                  <circle cx="53" cy="51" r="11" fill="#d97706" />
                  <path d="M49 47L57 55M57 47L49 55" stroke="#ffffff" stroke-width="2.2" stroke-linecap="round" />
                </svg>
              </div>
              <div>
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--wine-800);margin-bottom:4px;">01 · PLANILHAS ESTÁTICAS</div>
                <h3 style="font-size:17px;font-weight:700;margin-bottom:5px;">Retrabalho manual da coordenação</h3>
                <p style="font-size:13.5px;color:var(--text-secondary);line-height:1.45;">
                  Cruzar disponibilidades mensais manualmente consome horas e gera conflitos de horário e duplicidade em celebrações.
                </p>
              </div>
            </div>

            <div class="problem-card">
              <div class="problem-svg-box">
                <svg width="72" height="72" viewBox="0 0 72 72" fill="none">
                  <rect x="8" y="12" width="36" height="22" rx="6" fill="#ffffff" stroke="#7f1d1d" stroke-width="2" />
                  <path d="M16 34L12 40L22 34" fill="#ffffff" stroke="#7f1d1d" stroke-width="2" stroke-linejoin="round" />
                  <line x1="15" y1="20" x2="36" y2="20" stroke="#a1a1aa" stroke-width="2" stroke-linecap="round" />
                  <line x1="15" y1="26" x2="28" y2="26" stroke="#a1a1aa" stroke-width="2" stroke-linecap="round" />
                  <rect x="28" y="36" width="36" height="22" rx="6" fill="#fef2f2" stroke="#d97706" stroke-width="2" />
                  <path d="M56 58L60 64L50 58" fill="#fef2f2" stroke="#d97706" stroke-width="2" stroke-linejoin="round" />
                  <text x="43" y="51" font-family="JetBrains Mono, monospace" font-size="13" font-weight="700" fill="#b45309">?</text>
                </svg>
              </div>
              <div>
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--wine-800);margin-bottom:4px;">02 · MENSAGENS DISPERSAS</div>
                <h3 style="font-size:17px;font-weight:700;margin-bottom:5px;">Falhas de comunicação de última hora</h3>
                <p style="font-size:13.5px;color:var(--text-secondary);line-height:1.45;">
                  Permutas e avisos de ausência em aplicativos informais se perdem antes das missas, desfalcando a equipe do altar.
                </p>
              </div>
            </div>

            <div class="problem-card">
              <div class="problem-svg-box">
                <svg width="72" height="72" viewBox="0 0 72 72" fill="none">
                  <line x1="36" y1="14" x2="36" y2="58" stroke="#18181b" stroke-width="2.5" stroke-linecap="round" />
                  <line x1="24" y1="58" x2="48" y2="58" stroke="#18181b" stroke-width="2.5" stroke-linecap="round" />
                  <line x1="14" y1="30" x2="58" y2="18" stroke="#7f1d1d" stroke-width="2.5" stroke-linecap="round" />
                  <circle cx="16" cy="38" r="8" fill="#7f1d1d" />
                  <circle cx="56" cy="26" r="5" fill="#d97706" />
                </svg>
              </div>
              <div>
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--gold-700);margin-bottom:4px;">03 · DESEQUILÍBRIO DE CARGA</div>
                <h3 style="font-size:17px;font-weight:700;margin-bottom:5px;">Sobrecarga e repetição de funções</h3>
                <p style="font-size:13.5px;color:var(--text-secondary);line-height:1.45;">
                  Sem teto mensal nem histórico de rodízio, alguns jovens acumulam serviços enquanto outros ficam ociosos.
                </p>
              </div>
            </div>

            <div class="problem-card">
              <div class="problem-svg-box">
                <svg width="72" height="72" viewBox="0 0 72 72" fill="none">
                  <path d="M18 14H44L54 24V58H18V14Z" fill="#ffffff" stroke="#18181b" stroke-width="2" stroke-linejoin="round" />
                  <path d="M44 14V24H54" stroke="#18181b" stroke-width="2" stroke-linejoin="round" />
                  <line x1="25" y1="34" x2="47" y2="34" stroke="#d6d3d1" stroke-width="2" stroke-dasharray="3 3" />
                  <line x1="25" y1="42" x2="47" y2="42" stroke="#d6d3d1" stroke-width="2" stroke-dasharray="3 3" />
                  <circle cx="36" cy="48" r="7" fill="#fef2f2" stroke="#7f1d1d" stroke-width="2" />
                  <line x1="31" y1="53" x2="41" y2="43" stroke="#7f1d1d" stroke-width="2" />
                </svg>
              </div>
              <div>
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--gold-700);margin-bottom:4px;">04 · SEM HISTÓRICO CONSOLIDADO</div>
                <h3 style="font-size:17px;font-weight:700;margin-bottom:5px;">Falta de rastreabilidade de frequência</h3>
                <p style="font-size:13.5px;color:var(--text-secondary);line-height:1.45;">
                  Inexistência de indicadores individuais de presença, faltas justificadas e registro oficial das celebrações realizadas.
                </p>
              </div>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 27.27%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 4: A IDEIA (PONTE ANIMADA EM LOOP + AÇÕES DO GESTOR)
           ==================================================================== -->
      <section class="slide" data-index="3" data-tag="03 · A IDEIA">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,0 L1440,0 L1440,145 C1120,215 760,80 410,155 C210,198 90,145 0,175 Z" fill="#7f1d1d" fill-opacity="0.05" />
            <path d="M0,715 C360,645 720,765 1090,695 C1260,662 1360,685 1440,705 L1440,800 L0,800 Z" fill="#991b1b" fill-opacity="0.045" />
          </svg>
        </div>
        <div class="slide-inner">
          <span class="kicker">Concepção da Solução</span>
          <h2 class="slide-title">Tecnologia conectando o clero, a coordenação e a comunidade</h2>

          <div class="idea-layout">
            <div class="bridge-diagram">
              <div>
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--wine-800);margin-bottom:4px;">
                  FLUXO CONTÍNUO DE GESTÃO E PARTICIPAÇÃO
                </div>
                <p style="font-size:13.5px;color:var(--text-secondary);line-height:1.45;">
                  A plataforma web centraliza a rotina pastoral, integrando a organização das celebrações pela coordenação à resposta rápida dos jovens no altar.
                </p>
              </div>

              <svg class="bridge-svg" viewBox="0 0 540 230" role="img" aria-label="Diagrama animado conectando Clero e Coordenação, Portal Web e Comunidade">
                <rect class="core-halo" x="188" y="48" width="164" height="134" rx="18" fill="none" stroke="#d97706" stroke-width="1.5" />

                <g transform="translate(8, 56)">
                  <rect width="146" height="118" rx="12" fill="#fafaf9" stroke="#7f1d1d" stroke-width="2" />
                  <circle cx="73" cy="30" r="14" fill="#fef2f2" stroke="#7f1d1d" stroke-width="1.6" />
                  <path d="M73 22V38M67 28H79" stroke="#7f1d1d" stroke-width="2" stroke-linecap="round" />
                  <text x="73" y="62" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="9.5" font-weight="700" fill="#7f1d1d">
                    CLERO &amp; GESTÃO
                  </text>
                  <text x="73" y="80" text-anchor="middle" font-family="Inter, sans-serif" font-size="12" font-weight="700" fill="#18181b">
                    Coordenação
                  </text>
                  <text x="73" y="97" text-anchor="middle" font-family="Inter, sans-serif" font-size="10.5" fill="#52525b">
                    Regras e validação
                  </text>
                </g>

                <line x1="154" y1="98" x2="194" y2="98" stroke="#7f1d1d" stroke-width="2" class="flow-line-fwd" />
                <line x1="194" y1="132" x2="154" y2="132" stroke="#d97706" stroke-width="2" class="flow-line-bwd" />
                <circle cx="156" cy="98" r="3.5" fill="#7f1d1d" class="signal-dot-r1" />
                <circle cx="192" cy="132" r="3.5" fill="#d97706" class="signal-dot-l1" />

                <g transform="translate(194, 52)">
                  <rect width="152" height="126" rx="14" fill="#7f1d1d" />
                  <circle cx="76" cy="32" r="15" fill="rgba(255,255,255,0.12)" stroke="#fbbf24" stroke-width="1.6" />
                  <rect x="69" y="25" width="14" height="14" rx="3" stroke="#fbbf24" stroke-width="1.6" fill="none" />
                  <text x="76" y="64" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="9" font-weight="700" fill="#fbbf24">
                    NÚCLEO DIGITAL
                  </text>
                  <text x="76" y="83" text-anchor="middle" font-family="Cinzel, serif" font-size="12.5" font-weight="700" fill="#fafaf9">
                    Portal Web
                  </text>
                  <text x="76" y="102" text-anchor="middle" font-family="Inter, sans-serif" font-size="10.5" fill="#fee2e2">
                    Escala · Trocas · PDF A4
                  </text>
                </g>

                <line x1="346" y1="98" x2="386" y2="98" stroke="#7f1d1d" stroke-width="2" class="flow-line-fwd" />
                <line x1="386" y1="132" x2="346" y2="132" stroke="#d97706" stroke-width="2" class="flow-line-bwd" />
                <circle cx="348" cy="98" r="3.5" fill="#7f1d1d" class="signal-dot-r2" />
                <circle cx="384" cy="132" r="3.5" fill="#d97706" class="signal-dot-l2" />

                <g transform="translate(386, 56)">
                  <rect width="146" height="118" rx="12" fill="#fafaf9" stroke="#d97706" stroke-width="2" />
                  <circle cx="64" cy="30" r="7" fill="#fffbeb" stroke="#b45309" stroke-width="1.6" />
                  <circle cx="82" cy="30" r="7" fill="#fffbeb" stroke="#b45309" stroke-width="1.6" />
                  <text x="73" y="62" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="9.5" font-weight="700" fill="#b45309">
                    COMUNIDADE
                  </text>
                  <text x="73" y="80" text-anchor="middle" font-family="Inter, sans-serif" font-size="12" font-weight="700" fill="#18181b">
                    Coroinhas
                  </text>
                  <text x="73" y="97" text-anchor="middle" font-family="Inter, sans-serif" font-size="10.5" fill="#52525b">
                    Disponibilidade e altar
                  </text>
                </g>
              </svg>

              <div style="display:flex;justify-content:space-between;font-family:var(--font-mono);font-size:10.5px;color:var(--text-muted);border-top:1px solid var(--border-hairline);padding-top:10px;">
                <span>ACESSO VIA NAVEGADOR MOBILE</span>
                <span style="color:var(--wine-800);font-weight:700;">FOLHA OFICIAL A4 NA SACRISTIA</span>
              </div>
            </div>

            <div class="gestor-panel">
              <div>
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--gold-700);margin-bottom:3px;">
                  RECURSOS DA COORDENAÇÃO NA PLATAFORMA
                </div>
                <h3 style="font-size:17px;font-weight:800;color:var(--text-primary);">
                  O que o gestor realiza no sistema
                </h3>
              </div>

              <ul class="gestor-list">
                <li class="gestor-list-item">
                  <span class="gestor-num">01</span>
                  <div>
                    <div class="gestor-item-title">Marcar celebrações e calendário</div>
                    <div class="gestor-item-desc">Gera as missas do mês integradas à Liturgia Diária e define avisos especiais.</div>
                  </div>
                </li>
                <li class="gestor-list-item">
                  <span class="gestor-num">02</span>
                  <div>
                    <div class="gestor-item-title">Organizar horários fixos e turnos</div>
                    <div class="gestor-item-desc">Padroniza missas semanais e dominicais nos turnos Manhã (07h), Tarde (17h) e Noite (19h).</div>
                  </div>
                </li>
                <li class="gestor-list-item">
                  <span class="gestor-num">03</span>
                  <div>
                    <div class="gestor-item-title">Montar e revisar equipes</div>
                    <div class="gestor-item-desc">Gera rascunhos automáticos nas 6 funções do altar e revisa exceções antes de publicar.</div>
                  </div>
                </li>
                <li class="gestor-list-item">
                  <span class="gestor-num">04</span>
                  <div>
                    <div class="gestor-item-title">Cadastrar coroinhas e credenciais</div>
                    <div class="gestor-item-desc">Gerencia membros, papéis internos (Coroinha, Cerimoniário, Coordenação) e senhas.</div>
                  </div>
                </li>
                <li class="gestor-list-item">
                  <span class="gestor-num">05</span>
                  <div>
                    <div class="gestor-item-title">Validar trocas e exportar relatórios</div>
                    <div class="gestor-item-desc">Aprova permutas e chamadas com foto, emitindo fichas e a Folha Oficial A4 em PDF.</div>
                  </div>
                </li>
              </ul>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 36.36%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 5: SEGREGAÇÃO DE RESPONSABILIDADES (HIERARQUIA SVG RBAC)
           ==================================================================== -->
      <section class="slide" data-index="4" data-tag="04 · PERFIS RBAC">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,0 L620,0 C470,95 290,175 0,240 Z" fill="#7f1d1d" fill-opacity="0.055" />
            <path d="M1440,800 L720,800 C930,710 1190,630 1440,520 Z" fill="#7f1d1d" fill-opacity="0.05" />
          </svg>
        </div>
        <div class="slide-inner">
          <span class="kicker">Governança e Controle de Acesso (RBAC)</span>
          <h2 class="slide-title">Hierarquia funcional dos 4 perfis do sistema</h2>

          <div class="rbac-stage">
            <div class="org-chart-card">
              <svg class="org-svg" viewBox="0 0 560 320" role="img" aria-label="Organograma hierárquico dos perfis de acesso RBAC">
                <path d="M280,74 L280,104 L145,104 L145,124" stroke="#7f1d1d" stroke-width="2" fill="none" />
                <path d="M280,104 L415,104 L415,124" stroke="#7f1d1d" stroke-width="2" fill="none" />
                <path d="M145,194 L145,216 L280,216 L280,234" stroke="#a8a29e" stroke-width="2" stroke-dasharray="4 3" fill="none" />
                <path d="M415,194 L415,216 L280,216" stroke="#a8a29e" stroke-width="2" stroke-dasharray="4 3" fill="none" />

                <g class="org-node active" data-role="0" transform="translate(150, 12)">
                  <rect width="260" height="62" rx="10" fill="#fef2f2" stroke="#7f1d1d" stroke-width="2.2" />
                  <text x="130" y="25" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="700" fill="#7f1d1d">
                    NÍVEL GESTÃO INTEGRAL
                  </text>
                  <text x="130" y="46" text-anchor="middle" font-family="Inter, sans-serif" font-size="15" font-weight="800" fill="#18181b">
                    Coordenação
                  </text>
                </g>

                <g class="org-node" data-role="1" transform="translate(20, 124)">
                  <rect width="250" height="70" rx="10" fill="#ffffff" stroke="#d6d3d1" stroke-width="1.8" />
                  <text x="125" y="25" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="700" fill="#b45309">
                    NÍVEL HÍBRIDO
                  </text>
                  <text x="125" y="45" text-anchor="middle" font-family="Inter, sans-serif" font-size="14" font-weight="700" fill="#18181b">
                    Coordenação / Cerimoniário
                  </text>
                  <text x="125" y="61" text-anchor="middle" font-family="Inter, sans-serif" font-size="11" fill="#52525b">
                    Gestão + Condução de Altar
                  </text>
                </g>

                <g class="org-node" data-role="2" transform="translate(290, 124)">
                  <rect width="250" height="70" rx="10" fill="#ffffff" stroke="#d6d3d1" stroke-width="1.8" />
                  <text x="125" y="25" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="700" fill="#7f1d1d">
                    LIDERANÇA DE CELEBRAÇÃO
                  </text>
                  <text x="125" y="45" text-anchor="middle" font-family="Inter, sans-serif" font-size="14" font-weight="700" fill="#18181b">
                    Cerimoniário
                  </text>
                  <text x="125" y="61" text-anchor="middle" font-family="Inter, sans-serif" font-size="11" fill="#52525b">
                    Chamada nominal + Foto do altar
                  </text>
                </g>

                <g class="org-node" data-role="3" transform="translate(150, 234)">
                  <rect width="260" height="68" rx="10" fill="#ffffff" stroke="#d6d3d1" stroke-width="1.8" />
                  <text x="130" y="24" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="700" fill="#52525b">
                    BASE OPERACIONAL
                  </text>
                  <text x="130" y="44" text-anchor="middle" font-family="Inter, sans-serif" font-size="15" font-weight="700" fill="#18181b">
                    Coroinha
                  </text>
                  <text x="130" y="60" text-anchor="middle" font-family="Inter, sans-serif" font-size="11" fill="#52525b">
                    Disponibilidade, Trocas e Escala
                  </text>
                </g>
              </svg>
              <div style="text-align:center;font-family:var(--font-mono);font-size:11px;color:var(--text-muted);">
                Selecione um perfil no organograma para detalhar suas atribuições
              </div>
            </div>

            <div class="rbac-inspector" id="rbacInspector">
              <div>
                <div style="font-family:var(--font-mono);font-size:11.5px;font-weight:700;color:var(--wine-800);margin-bottom:6px;" id="rbacTag">
                  PERFIL 01 · GESTÃO INTEGRAL
                </div>
                <h3 style="font-size:22px;font-weight:800;margin-bottom:10px;" id="rbacTitle">
                  Coordenação
                </h3>
                <p style="font-size:14px;color:var(--text-secondary);line-height:1.5;margin-bottom:14px;" id="rbacSummary">
                  Responsável pela governança da pastoral, configuração dos ciclos mensais e validação das ocorrências operacionais.
                </p>
                <ul class="rbac-modules-list" id="rbacList">
                  <li>Geração e revisão automática das escalas mensais</li>
                  <li>Aprovação de solicitações de troca e chamadas registradas</li>
                  <li>Dashboard analítico com filtros e exportação PDF A4 Paisagem</li>
                  <li>Padronizador de missas, prazos de formulário e controle de acessos</li>
                </ul>
              </div>
              <div style="font-family:var(--font-mono);font-size:11px;color:var(--text-muted);border-top:1px solid var(--border-hairline);padding-top:10px;">
                AUTENTICAÇÃO VIA JWT BEARER + SEGREGAÇÃO DE ROTAS REST
              </div>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 45.45%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 6: ARQUITETURA EM 3 CAMADAS ANIMADAS + SVG CELULAR COM POP-UP
           ==================================================================== -->
      <section class="slide" data-index="5" data-tag="05 · STACK & CELULAR">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,800 L0,565 C290,655 610,550 960,645 C1190,708 1330,665 1440,635 L1440,800 Z" fill="#7f1d1d" fill-opacity="0.055" />
            <path d="M0,625 C340,705 690,585 1040,675 C1230,724 1350,695 1440,675" fill="none" stroke="#7f1d1d" stroke-opacity="0.12" stroke-width="1.5" />
          </svg>
        </div>
        <div class="slide-inner">
          <span class="kicker">Arquitetura Desacoplada</span>
          <h2 class="slide-title">Acesso Mobile-First integrado às três camadas da Stack</h2>

          <div class="arch-layout">
            <div class="phone-svg-wrap" aria-label="Ilustração em SVG de um smartphone exibindo um pop-up do Portal do Coroinha">
              <svg class="phone-illustration-svg" viewBox="0 0 260 350" fill="none" role="img">
                <!-- Sombra suave na base -->
                <ellipse cx="130" cy="336" rx="76" ry="7" fill="#18181b" opacity="0.12" />

                <!-- Botões laterais do aparelho -->
                <rect x="44" y="84" width="3" height="22" rx="1.5" fill="#3f3f46" />
                <rect x="44" y="114" width="3" height="32" rx="1.5" fill="#3f3f46" />
                <rect x="213" y="102" width="3" height="36" rx="1.5" fill="#3f3f46" />

                <!-- Corpo externo do smartphone -->
                <rect x="47" y="14" width="166" height="314" rx="28" fill="#18181b" stroke="#27272a" stroke-width="2" />

                <!-- Tela interna -->
                <rect x="55" y="22" width="150" height="298" rx="21" fill="#fafaf9" />

                <!-- Cabeçalho do sistema na tela -->
                <path d="M55 43C55 31.402 64.402 22 76 22H184C195.598 22 205 31.402 205 43V64H55V43Z" fill="#7f1d1d" />
                <rect x="108" y="28" width="44" height="10" rx="5" fill="#18181b" />
                <circle cx="143" cy="33" r="2" fill="#3f3f46" />

                <text x="67" y="54" font-family="Cinzel, serif" font-size="9.5" font-weight="700" fill="#fafaf9">
                  Portal do Coroinha
                </text>
                <rect x="171" y="45" width="24" height="12" rx="4" fill="rgba(217,119,6,0.28)" />
                <text x="183" y="53.5" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="7" font-weight="700" fill="#fbbf24">
                  WEB
                </text>

                <!-- Conteúdo de fundo da tela (esmaecido sob o pop-up) -->
                <rect x="65" y="74" width="130" height="44" rx="8" fill="#ffffff" stroke="#e7e5e4" />
                <rect x="74" y="83" width="54" height="6" rx="3" fill="#d6d3d1" />
                <rect x="74" y="95" width="96" height="8" rx="4" fill="#a8a29e" />

                <rect x="65" y="126" width="130" height="52" rx="8" fill="#ffffff" stroke="#e7e5e4" />
                <rect x="74" y="136" width="68" height="6" rx="3" fill="#d6d3d1" />
                <rect x="74" y="148" width="110" height="7" rx="3.5" fill="#e7e5e4" />
                <rect x="74" y="160" width="84" height="7" rx="3.5" fill="#e7e5e4" />

                <rect x="65" y="266" width="130" height="28" rx="7" fill="#fef2f2" stroke="#fca5a5" />
                <rect x="92" y="277" width="76" height="6" rx="3" fill="#7f1d1d" opacity="0.55" />

                <!-- Overlay escurecido do modal -->
                <rect x="55" y="64" width="150" height="256" rx="0" fill="#18181b" opacity="0.22" />
                <path d="M55 299H205V299C205 310.598 195.598 320 184 320H76C64.402 320 55 310.598 55 299V299Z" fill="#18181b" opacity="0.22" />

                <!-- POP-UP SIMPLES DO SISTEMA EM DESTAQUE -->
                <g class="phone-popup-group">
                  <rect x="34" y="106" width="192" height="148" rx="14" fill="#18181b" opacity="0.16" />
                  <rect x="32" y="102" width="196" height="148" rx="14" fill="#ffffff" stroke="#7f1d1d" stroke-width="1.8" />

                  <path d="M32 116C32 108.268 38.268 102 46 102H214C221.732 102 228 108.268 228 116V130H32V116Z" fill="#7f1d1d" />
                  <circle cx="46" cy="116" r="4" fill="#fbbf24" />
                  <text x="56" y="119.5" font-family="JetBrains Mono, monospace" font-size="8.5" font-weight="700" fill="#fafaf9">
                    ESCALA PUBLICADA
                  </text>
                  <text x="214" y="119.5" text-anchor="end" font-family="JetBrains Mono, monospace" font-size="9" font-weight="700" fill="#fca5a5">
                    ×
                  </text>

                  <circle cx="54" cy="154" r="13" fill="#fef2f2" stroke="#7f1d1d" stroke-width="1.4" />
                  <path d="M48.5 154.5L52.2 158.2L59.8 150.5" stroke="#7f1d1d" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />

                  <text x="74" y="150" font-family="Inter, sans-serif" font-size="11" font-weight="800" fill="#18181b">
                    Domingo · 19h00
                  </text>
                  <text x="74" y="164" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#b45309">
                    Função: Cruz · Altar
                  </text>

                  <line x1="44" y1="178" x2="216" y2="178" stroke="#e7e5e4" stroke-width="1" />

                  <text x="44" y="193" font-family="Inter, sans-serif" font-size="9" fill="#52525b">
                    Disponibilidade confirmada no ciclo.
                  </text>

                  <rect x="44" y="205" width="84" height="30" rx="7" fill="#7f1d1d" />
                  <text x="86" y="223.5" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="8.5" font-weight="700" fill="#ffffff">
                    CONFIRMAR
                  </text>

                  <rect x="134" y="205" width="82" height="30" rx="7" fill="#fffbeb" stroke="#d97706" stroke-width="1.2" />
                  <text x="175" y="223.5" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="8.5" font-weight="700" fill="#b45309">
                    VER PDF A4
                  </text>
                </g>

                <rect x="104" y="311" width="52" height="4" rx="2" fill="#18181b" opacity="0.35" />
              </svg>
            </div>

            <div class="sheets-canvas">
              <div style="position:absolute;top:12px;right:12px;z-index:10;">
                <button class="btn-mini primary" id="toggleLayersBtn" type="button">Empilhar Folhas</button>
              </div>

              <div class="isometric-stack exploded" id="isometricStack">
                <div class="layer-sheet sheet-1 selected" data-layer="0" title="Camada 1: Cliente">
                  <span style="font-family:var(--font-mono);font-size:10px;font-weight:700;">CAMADA 01 · CLIENTE</span>
                  <span style="font-size:14px;font-weight:800;">SPA Mobile-First</span>
                </div>
                <div class="layer-sheet sheet-2" data-layer="1" title="Camada 2: Servidor">
                  <span style="font-family:var(--font-mono);font-size:10px;font-weight:700;color:var(--gold-700);">CAMADA 02 · SERVIDOR</span>
                  <span style="font-size:14px;font-weight:800;">API REST FastAPI</span>
                </div>
                <div class="layer-sheet sheet-3" data-layer="2" title="Camada 3: Dados">
                  <span style="font-family:var(--font-mono);font-size:10px;font-weight:700;color:#a1a1aa;">CAMADA 03 · DADOS</span>
                  <span style="font-size:14px;font-weight:800;">SQLite + Liturgia</span>
                </div>
              </div>

              <div style="font-family:var(--font-mono);font-size:10.5px;color:var(--text-muted);margin-top:6px;text-align:center;">
                Clique em cada folha para inspecionar a stack
              </div>
            </div>

            <div class="stack-details-list" id="stackDetailsList">
              <div class="stack-detail-item active" data-layer="0">
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--wine-800);margin-bottom:3px;">
                  CAMADA 01 · CLIENTE (NAVEGADOR)
                </div>
                <div style="font-size:13.5px;color:var(--text-secondary);line-height:1.4;">
                  <strong>HTML5, CSS3</strong> (Design Tokens), <strong>JS ES6+</strong>, <strong>Bootstrap 5.3</strong> e <strong>html2pdf.js</strong> (geração local da Folha A4).
                </div>
              </div>

              <div class="stack-detail-item" data-layer="1">
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--gold-700);margin-bottom:3px;">
                  CAMADA 02 · SERVIDOR (API REST)
                </div>
                <div style="font-size:13.5px;color:var(--text-secondary);line-height:1.4;">
                  <strong>Python 3, FastAPI, Uvicorn</strong>, validação <strong>Pydantic</strong>, segurança <strong>JWT/RBAC</strong> e Motor de Escalas.
                </div>
              </div>

              <div class="stack-detail-item" data-layer="2">
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--text-primary);margin-bottom:3px;">
                  CAMADA 03 · DADOS E LITURGIA
                </div>
                <div style="font-size:13.5px;color:var(--text-secondary);line-height:1.4;">
                  <strong>SQLAlchemy + SQLite</strong> e cliente <strong>HTTPX</strong> integrado à <strong>API Pública de Liturgia Diária</strong>.
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 54.54%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 7: PROCESSO DE CRIAÇÃO (ESCADA 3D ASCENDENTE ANIMADA)
           ==================================================================== -->
      <section class="slide" data-index="6" data-tag="06 · CRIAÇÃO">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,800 L1440,800 L1440,360 C1140,485 830,605 470,690 C270,738 120,765 0,785 Z" fill="#7f1d1d" fill-opacity="0.05" />
          </svg>
        </div>
        <div class="slide-inner">
          <div style="display:flex;justify-content:space-between;align-items:flex-end;gap:16px;">
            <div>
              <span class="kicker">Processo de Construção Participativa</span>
              <h2 class="slide-title" style="margin-top:6px;">Evolução incremental em cinco degraus</h2>
            </div>
            <button class="btn-mini primary" id="replayStairsBtn" type="button">Repetir Escada</button>
          </div>

          <div class="staircase-wrapper">
            <div class="staircase-stage" id="staircaseStage">
              <div class="stair-step" data-step="1">
                <div>
                  <div class="stair-badge">DEGRAU 01</div>
                  <h3 class="stair-title">Imersão e Requisitos</h3>
                </div>
                <p class="stair-desc">
                  Diagnóstico com a pastoral para mapear regras litúrgicas, horários fixos e planilhas antigas.
                </p>
              </div>

              <div class="stair-step" data-step="2">
                <div>
                  <div class="stair-badge">DEGRAU 02</div>
                  <h3 class="stair-title">Dados e API REST</h3>
                </div>
                <p class="stair-desc">
                  Modelagem relacional SQLite, endpoints FastAPI, autenticação JWT e heurística de escala.
                </p>
              </div>

              <div class="stair-step" data-step="3">
                <div>
                  <div class="stair-badge">DEGRAU 03</div>
                  <h3 class="stair-title">SPA e Folha A4</h3>
                </div>
                <p class="stair-desc">
                  Interface Mobile-First com painéis por perfil, fluxo de trocas e layout da Folha Oficial A4.
                </p>
              </div>

              <div class="stair-step" data-step="4">
                <div>
                  <div class="stair-badge">DEGRAU 04</div>
                  <h3 class="stair-title">Homologação Real</h3>
                </div>
                <p class="stair-desc">
                  Testes com dados simulados da comunidade e ajustes de prazos de formulário sem perda de respostas.
                </p>
              </div>

              <div class="stair-step" data-step="5">
                <div>
                  <div class="stair-badge" style="color:var(--gold-700);">DEGRAU 05</div>
                  <h3 class="stair-title">Implantação e Oficina</h3>
                </div>
                <p class="stair-desc">
                  Capacitação prática na Comunidade São Judas Tadeu e acompanhamento assistido do ciclo mensal.
                </p>
              </div>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 63.63%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 8: MOTOR DE ESCALONAMENTO (AGENDA ANIMADA SIMPLES)
           ==================================================================== -->
      <section class="slide" data-index="7" data-tag="07 · ESCALONAMENTO">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,0 L1440,0 L1440,160 C1160,95 860,210 520,145 C290,102 130,150 0,185 Z" fill="#7f1d1d" fill-opacity="0.055" />
            <path d="M0,800 L1440,800 L1440,670 C1140,735 810,635 460,700 C250,740 110,705 0,680 Z" fill="#7f1d1d" fill-opacity="0.045" />
          </svg>
        </div>
        <div class="slide-inner" style="gap:14px;">
          <span class="kicker">Automação Inteligente · Zero Custo de API</span>
          <h2 class="slide-title" style="font-size:clamp(22px, 2.5vw, 32px);">Como o motor preenche a agenda mensal automaticamente</h2>

          <div class="agenda-demo-card">
            <div class="agenda-demo-head">
              <div style="font-family:var(--font-mono);font-size:11.5px;font-weight:700;color:var(--wine-800);">
                CALENDÁRIO LITÚRGICO · DISTRIBUIÇÃO AUTOMÁTICA
              </div>
              <div class="agenda-legend">
                <span><i class="legend-dot" style="background:var(--wine-800);"></i>Equipe 6/6 Alocada</span>
                <span><i class="legend-dot" style="background:var(--gold-600);"></i>Alerta de Revisão</span>
              </div>
            </div>

            <div class="agenda-grid-4" aria-label="Exemplo animado da agenda mensal preenchida pelo motor">
              <div class="agenda-col-title">QUINTA · 19H</div>
              <div class="agenda-col-title">SEXTA · 19H</div>
              <div class="agenda-col-title">SÁBADO · 19H</div>
              <div class="agenda-col-title">DOMINGO · 07H / 17H</div>

              <!-- Semana 1 -->
              <div class="agenda-slot d-1">
                <div class="agenda-slot-date"><span>DIA 04</span><span>6/6 OK</span></div>
                <div class="agenda-slot-team">Mestre + 5 Coroinhas</div>
                <div class="agenda-slot-rule">Prioridade semana</div>
              </div>

              <div class="agenda-slot d-2">
                <div class="agenda-slot-date"><span>DIA 05</span><span>6/6 OK</span></div>
                <div class="agenda-slot-team">Mestre + 5 Coroinhas</div>
                <div class="agenda-slot-rule">Rodízio de funções</div>
              </div>

              <div class="agenda-slot d-3">
                <div class="agenda-slot-date"><span>DIA 06</span><span>6/6 OK</span></div>
                <div class="agenda-slot-team">Mestre + 5 Coroinhas</div>
                <div class="agenda-slot-rule">Cerimoniário validado</div>
              </div>

              <div class="agenda-slot d-4">
                <div class="agenda-slot-date"><span>DIA 07</span><span>1/DIA</span></div>
                <div class="agenda-slot-team">07h e 17h sem repetição</div>
                <div class="agenda-slot-rule">Bloqueio mesmo dia</div>
              </div>

              <!-- Semana 2 -->
              <div class="agenda-slot d-5">
                <div class="agenda-slot-date"><span>DIA 11</span><span>6/6 OK</span></div>
                <div class="agenda-slot-team">Mestre + 5 Coroinhas</div>
                <div class="agenda-slot-rule">Menor carga mensal</div>
              </div>

              <div class="agenda-slot d-6">
                <div class="agenda-slot-date"><span>DIA 12</span><span>TETO 5/5</span></div>
                <div class="agenda-slot-team">Mestre + 5 Coroinhas</div>
                <div class="agenda-slot-rule">Limite máximo respeitado</div>
              </div>

              <div class="agenda-slot is-alert d-8">
                <div class="agenda-slot-date"><span>DIA 13</span><span>⚠ VAGA</span></div>
                <div class="agenda-slot-team">Marcar "CONSERTAR"</div>
                <div class="agenda-slot-rule">Sem voluntário livre</div>
              </div>

              <div class="agenda-slot d-7">
                <div class="agenda-slot-date"><span>DIA 14</span><span>PDF A4</span></div>
                <div class="agenda-slot-team">Escala pronta p/ publicar</div>
                <div class="agenda-slot-rule">Folha Oficial da Sacristia</div>
              </div>
            </div>

            <div class="positions-pill-row">
              <span style="font-family:var(--font-mono);font-size:10.5px;font-weight:700;color:var(--text-muted);">
                EQUIPE PADRÃO POR CELEBRAÇÃO (6 VAGAS):
              </span>
              <div style="display:flex;flex-wrap:wrap;gap:6px;">
                <span class="pos-pill highlight">1 MESTRE</span>
                <span class="pos-pill">1 CRUZ</span>
                <span class="pos-pill">2 TOCHAS</span>
                <span class="pos-pill">1 AUXILIAR</span>
                <span class="pos-pill">1 MISSAL</span>
              </div>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 72.72%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 9: IMPLEMENTAÇÃO E ENTREGAS (ROADMAP COM SVGs ANIMADOS)
           ==================================================================== -->
      <section class="slide" data-index="8" data-tag="08 · IMPLANTAÇÃO">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,645 C360,575 720,705 1080,625 C1250,588 1360,615 1440,635 L1440,800 L0,800 Z" fill="#7f1d1d" fill-opacity="0.05" />
            <path d="M0,625 C360,555 720,685 1080,605 C1250,568 1360,595 1440,615" fill="none" stroke="#d97706" stroke-opacity="0.18" stroke-width="1.5" />
          </svg>
        </div>
        <div class="slide-inner">
          <span class="kicker">Roadmap de Implantação e Entregas</span>
          <h2 class="slide-title">Transição progressiva para operação na comunidade</h2>

          <div class="roadmap-track-wrap">
            <div class="roadmap-node-card">
              <div style="display:flex;align-items:center;justify-content:space-between;">
                <span class="node-dot">01</span>
                <span style="font-family:var(--font-mono);font-size:10.5px;color:var(--wine-800);font-weight:700;">CONCLUÍDO</span>
              </div>
              <div class="anim-svg-box">
                <svg width="84" height="52" viewBox="0 0 84 52" fill="none">
                  <rect x="14" y="8" width="56" height="36" rx="5" stroke="#7f1d1d" stroke-width="2" />
                  <path class="draw-path draw-delay-1" d="M32 21L24 26L32 31M52 21L60 26L52 31M45 18L39 34" stroke="#7f1d1d" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </div>
              <h3 style="font-size:15px;font-weight:700;">Código e Arquitetura Local</h3>
              <p style="font-size:13px;color:var(--text-secondary);line-height:1.4;">
                Repositório Git documentado com API FastAPI, banco SQLite e interface SPA operacionais localmente.
              </p>
            </div>

            <div class="roadmap-node-card" style="border-color:var(--gold-600);">
              <div style="display:flex;align-items:center;justify-content:space-between;">
                <span class="node-dot current">02</span>
                <span style="font-family:var(--font-mono);font-size:10.5px;color:var(--gold-700);font-weight:700;">EM ANDAMENTO</span>
              </div>
              <div class="anim-svg-box">
                <svg width="84" height="52" viewBox="0 0 84 52" fill="none">
                  <circle cx="42" cy="26" r="18" stroke="#d97706" stroke-width="2" />
                  <path class="draw-path draw-delay-2" d="M33 26L39 32L52 19" stroke="#b45309" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </div>
              <h3 style="font-size:15px;font-weight:700;">Homologação e Ajustes</h3>
              <p style="font-size:13px;color:var(--text-secondary);line-height:1.4;">
                Validação assistida com coordenação e cerimoniários, refinando fluxos de troca e janelas de resposta.
              </p>
            </div>

            <div class="roadmap-node-card">
              <div style="display:flex;align-items:center;justify-content:space-between;">
                <span class="node-dot next">03</span>
                <span style="font-family:var(--font-mono);font-size:10.5px;color:var(--text-muted);font-weight:700;">PRÓXIMO PASSO</span>
              </div>
              <div class="anim-svg-box">
                <svg width="84" height="52" viewBox="0 0 84 52" fill="none">
                  <circle cx="30" cy="20" r="6" stroke="#18181b" stroke-width="2" />
                  <circle cx="54" cy="20" r="6" stroke="#18181b" stroke-width="2" />
                  <path class="draw-path draw-delay-3" d="M18 40C18 33 24 30 30 30C36 30 42 33 42 40M42 40C42 33 48 30 54 30C60 30 66 33 66 40" stroke="#7f1d1d" stroke-width="2.2" stroke-linecap="round" />
                </svg>
              </div>
              <h3 style="font-size:15px;font-weight:700;">Oficina Comunitária</h3>
              <p style="font-size:13px;color:var(--text-secondary);line-height:1.4;">
                Capacitação presencial na Comunidade São Judas Tadeu e entrega dos guias rápidos por perfil.
              </p>
            </div>

            <div class="roadmap-node-card">
              <div style="display:flex;align-items:center;justify-content:space-between;">
                <span class="node-dot next">04</span>
                <span style="font-family:var(--font-mono);font-size:10.5px;color:var(--text-muted);font-weight:700;">CONSOLIDAÇÃO</span>
              </div>
              <div class="anim-svg-box">
                <svg width="84" height="52" viewBox="0 0 84 52" fill="none">
                  <rect x="20" y="10" width="44" height="32" rx="4" stroke="#18181b" stroke-width="2" />
                  <path class="draw-path draw-delay-4" d="M28 20H56M28 27H56M28 34H44" stroke="#d97706" stroke-width="2.2" stroke-linecap="round" />
                </svg>
              </div>
              <h3 style="font-size:15px;font-weight:700;">Operação e Folha A4</h3>
              <p style="font-size:13px;color:var(--text-secondary);line-height:1.4;">
                Geração mensal automatizada, relatórios analíticos e impressão oficial da escala para a sacristia.
              </p>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 81.81%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 10: DESAFIOS DO PROJETO E APRENDIZADOS
           ==================================================================== -->
      <section class="slide" data-index="9" data-tag="09 · DESAFIOS & APRENDIZADOS">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,0 L760,0 C580,115 340,165 0,210 Z" fill="#7f1d1d" fill-opacity="0.055" />
            <path d="M1440,800 L680,800 C880,695 1140,645 1440,590 Z" fill="#d97706" fill-opacity="0.055" />
          </svg>
        </div>
        <div class="slide-inner">
          <span class="kicker">Reflexão Extensionista e Técnica</span>
          <h2 class="slide-title">Desafios superados e aprendizados da equipe</h2>

          <div class="grid-2">
            <div class="reflection-col challenges">
              <div>
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--wine-800);margin-bottom:3px;">
                  OBSTÁCULOS ENFRENTADOS
                </div>
                <h3 style="font-size:18px;font-weight:800;color:var(--text-primary);">Desafios do Projeto</h3>
              </div>

              <div class="reflection-item">
                <div class="reflection-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#7f1d1d" stroke-width="2.2">
                    <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5" stroke-linecap="round" stroke-linejoin="round" />
                  </svg>
                </div>
                <div>
                  <div style="font-size:14px;font-weight:700;color:var(--text-primary);">Traduzir regras litúrgicas em lógica</div>
                  <div style="font-size:12.5px;color:var(--text-secondary);line-height:1.4;margin-top:2px;">
                    Modelar exceções reais da pastoral (trocas de última hora, tetos mensais e funções específicas) sem tornar o uso complexo.
                  </div>
                </div>
              </div>

              <div class="reflection-item">
                <div class="reflection-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#7f1d1d" stroke-width="2.2">
                    <rect x="5" y="2" width="14" height="20" rx="3" />
                    <line x1="12" y1="18" x2="12.01" y2="18" stroke-linecap="round" />
                  </svg>
                </div>
                <div>
                  <div style="font-size:14px;font-weight:700;color:var(--text-primary);">Interface intuitiva para diferentes idades</div>
                  <div style="font-size:12.5px;color:var(--text-secondary);line-height:1.4;margin-top:2px;">
                    Garantir navegação simples em celulares básicos tanto para crianças e jovens quanto para coordenadores adultos.
                  </div>
                </div>
              </div>

              <div class="reflection-item">
                <div class="reflection-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#7f1d1d" stroke-width="2.2">
                    <circle cx="12" cy="12" r="9" />
                    <path d="M9 12l2 2 4-4" stroke-linecap="round" stroke-linejoin="round" />
                  </svg>
                </div>
                <div>
                  <div style="font-size:14px;font-weight:700;color:var(--text-primary);">Sustentabilidade com custo zero</div>
                  <div style="font-size:12.5px;color:var(--text-secondary);line-height:1.4;margin-top:2px;">
                    Projetar uma arquitetura leve, sem APIs pagas ou servidores caros, assegurando continuidade para a comunidade.
                  </div>
                </div>
              </div>
            </div>

            <div class="reflection-col learnings">
              <div>
                <div style="font-family:var(--font-mono);font-size:11px;font-weight:700;color:var(--gold-700);margin-bottom:3px;">
                  CONHECIMENTOS CONSOLIDADOS
                </div>
                <h3 style="font-size:18px;font-weight:800;color:var(--text-primary);">Aprendizados da Equipe</h3>
              </div>

              <div class="reflection-item">
                <div class="reflection-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#b45309" stroke-width="2.2">
                    <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2" />
                    <circle cx="9" cy="7" r="4" />
                    <path d="M23 21v-2a4 4 0 0 0-3-3.87M16 3.13a4 4 0 0 1 0 7.75" />
                  </svg>
                </div>
                <div>
                  <div style="font-size:14px;font-weight:700;color:var(--text-primary);">Escuta ativa e co-criação comunitária</div>
                  <div style="font-size:12.5px;color:var(--text-secondary);line-height:1.4;margin-top:2px;">
                    Validar protótipos diretamente com a coordenação evitou retrabalho e alinhou o software à rotina real da igreja.
                  </div>
                </div>
              </div>

              <div class="reflection-item">
                <div class="reflection-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#b45309" stroke-width="2.2">
                    <polyline points="16 18 22 12 16 6" stroke-linecap="round" stroke-linejoin="round" />
                    <polyline points="8 6 2 12 8 18" stroke-linecap="round" stroke-linejoin="round" />
                  </svg>
                </div>
                <div>
                  <div style="font-size:14px;font-weight:700;color:var(--text-primary);">Engenharia Full-Stack e Segurança RBAC</div>
                  <div style="font-size:12.5px;color:var(--text-secondary);line-height:1.4;margin-top:2px;">
                    Integração prática entre FastAPI, SQLite, autenticação JWT, regras determinísticas e geração local de PDF A4.
                  </div>
                </div>
              </div>

              <div class="reflection-item">
                <div class="reflection-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#b45309" stroke-width="2.2">
                    <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78L12 21.23l8.84-8.84a5.5 5.5 0 0 0 0-7.78z" />
                  </svg>
                </div>
                <div>
                  <div style="font-size:14px;font-weight:700;color:var(--text-primary);">Impacto social da tecnologia aplicada</div>
                  <div style="font-size:12.5px;color:var(--text-secondary);line-height:1.4;margin-top:2px;">
                    Compreensão de que soluções bem estruturadas fortalecem organizações voluntárias e ampliam o engajamento juvenil.
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="slide-wine-line" style="--line-progress: 90.90%;"></div>
      </section>

      <!-- ====================================================================
           SLIDE 11: ENCERRAMENTO (LINK GITHUB + AGRADECIMENTOS)
           ==================================================================== -->
      <section class="slide slide-white" data-index="10" data-tag="10 · ENCERRAMENTO">
        <div class="slide-bg-waves" aria-hidden="true">
          <svg viewBox="0 0 1440 800" preserveAspectRatio="none">
            <path d="M0,0 L1440,0 L1440,185 C1120,275 820,85 480,165 C250,220 110,145 0,195 Z" fill="#7f1d1d" fill-opacity="0.065" />
            <path d="M0,800 L1440,800 L1440,585 C1140,505 860,685 520,615 C270,565 120,655 0,600 Z" fill="#7f1d1d" fill-opacity="0.075" />
            <path d="M0,635 C290,695 580,575 910,645 C1150,695 1310,630 1440,655" fill="none" stroke="#d97706" stroke-opacity="0.22" stroke-width="1.5" />
          </svg>
        </div>
        <div class="slide-inner closing-center">
          <div class="crest-emblem" style="width:112px;height:112px;">
            <div class="crest-emblem-inner">
              <img src="sao-judas-melhorada-transparente.jpg" alt="Brasão São Judas Tadeu" onerror="this.style.display='none';this.nextElementSibling.style.display='block';" />
              <svg style="display:none;width:82%;height:82%;" viewBox="0 0 120 120" fill="none" aria-label="Brasão Litúrgico São Judas Tadeu">
                <circle cx="60" cy="60" r="52" stroke="#7f1d1d" stroke-width="2.5" fill="#fffbeb" />
                <circle cx="60" cy="60" r="45" stroke="#d97706" stroke-width="1.2" stroke-dasharray="3 2" />
                <path d="M60 22V98M38 46H82" stroke="#7f1d1d" stroke-width="5" stroke-linecap="round" />
                <path d="M60 22V98M38 46H82" stroke="#d97706" stroke-width="1.6" stroke-linecap="round" />
                <text x="60" y="109" text-anchor="middle" font-family="Cinzel, serif" font-size="7.5" font-weight="700" fill="#7f1d1d">SÃO JUDAS TADEU</text>
              </svg>
            </div>
          </div>

          <h2 class="hero-title" style="font-size:clamp(34px, 4vw, 52px);">Muito Obrigado!</h2>

          <div class="thanks-box">
            <p style="font-size:15px;color:var(--text-primary);font-weight:600;line-height:1.5;margin-bottom:6px;">
              Agradecemos à <strong>Comunidade São Judas Tadeu</strong>, à coordenação e aos coroinhas do bairro Timbó pela acolhida, confiança e parceria na construção deste projeto.
            </p>
            <p style="font-size:13px;color:var(--text-secondary);">
              Projeto Extensionista Interdisciplinar · Análise e Desenvolvimento de Sistemas
            </p>
          </div>

          <a
            class="github-card"
            href="https://github.com/joao-vitor-dev/portal-do-coroinha"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Acessar repositório do Portal do Coroinha no GitHub"
          >
            <svg width="28" height="28" viewBox="0 0 24 24" fill="#fafaf9" aria-hidden="true">
              <path d="M12 0.297C5.37 0.297 0 5.67 0 12.297c0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12" />
            </svg>
            <div style="text-align:left;">
              <div style="font-family:var(--font-mono);font-size:10.5px;font-weight:700;color:#fbbf24;">
                CÓDIGO-FONTE ABERTO · REPOSITÓRIO GITHUB
              </div>
              <div style="font-family:var(--font-mono);font-size:13.5px;font-weight:600;color:#fafaf9;">
                github.com/portal-do-coroinha
              </div>
            </div>
            <span style="font-family:var(--font-mono);font-size:16px;color:#fbbf24;">↗</span>
          </a>
        </div>
        <div class="slide-wine-line" style="--line-progress: 100%;"></div>
      </section>

    </main>

    <!-- CONTROLES INFERIORES DISCRETOS -->
    <footer class="bottom-bar">
      <div class="slide-counter" id="slideCounter">01 / 11</div>
      <div class="nav-controls">
        <button class="nav-btn" id="prevBtn" type="button" title="Slide anterior">←</button>
        <button class="nav-btn" id="nextBtn" type="button" title="Próximo slide">→</button>
        <button class="nav-btn" id="fsBtn" type="button" title="Tela cheia (F)">⛶</button>
      </div>
    </footer>
  </div>

  <script>
    (function () {
      /* ======================================================================
         1. NAVEGAÇÃO ENTRE SLIDES E LINHA GUIA CONTÍNUA VINHO
         ====================================================================== */
      const slides = Array.from(document.querySelectorAll('.slide'));
      const guideFill = document.getElementById('wineGuideFill');
      const guideSteps = Array.from(document.querySelectorAll('.guide-step'));
      const sectionTag = document.getElementById('sectionTag');
      const slideCounter = document.getElementById('slideCounter');
      const prevBtn = document.getElementById('prevBtn');
      const nextBtn = document.getElementById('nextBtn');
      const fsBtn = document.getElementById('fsBtn');

      let currentIndex = 0;
      const totalSlides = slides.length;

      function updateSlide(newIndex) {
        if (newIndex < 0 || newIndex >= totalSlides) return;
        currentIndex = newIndex;

        slides.forEach((slide, idx) => {
          slide.classList.remove('active', 'prev');
          if (idx === currentIndex) {
            slide.classList.add('active');
          } else if (idx < currentIndex) {
            slide.classList.add('prev');
          }
        });

        const currentSlide = slides[currentIndex];
        sectionTag.textContent = currentSlide.dataset.tag || '';

        const progressPct = ((currentIndex + 1) / totalSlides) * 100;
        guideFill.style.width = `${progressPct}%`;

        guideSteps.forEach((step, idx) => {
          step.classList.toggle('active', idx === currentIndex);
          step.classList.toggle('passed', idx < currentIndex);
        });

        slideCounter.textContent = `${String(currentIndex + 1).padStart(2, '0')} / ${String(totalSlides).padStart(2, '0')}`;
        prevBtn.disabled = currentIndex === 0;
        nextBtn.disabled = currentIndex === totalSlides - 1;

        if (currentIndex === 6) {
          animateStaircase();
        }
      }

      prevBtn.addEventListener('click', () => updateSlide(currentIndex - 1));
      nextBtn.addEventListener('click', () => updateSlide(currentIndex + 1));

      guideSteps.forEach((step) => {
        step.addEventListener('click', () => {
          updateSlide(parseInt(step.dataset.target, 10));
        });
      });

      document.addEventListener('keydown', (e) => {
        if (e.key === 'ArrowRight' || e.key === ' ' || e.key === 'PageDown') {
          e.preventDefault();
          updateSlide(currentIndex + 1);
        } else if (e.key === 'ArrowLeft' || e.key === 'PageUp') {
          e.preventDefault();
          updateSlide(currentIndex - 1);
        } else if (e.key === 'Home') {
          e.preventDefault();
          updateSlide(0);
        } else if (e.key === 'End') {
          e.preventDefault();
          updateSlide(totalSlides - 1);
        } else if (e.key.toLowerCase() === 'f') {
          toggleFullscreen();
        }
      });

      let touchStartX = 0;
      document.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });

      document.addEventListener('touchend', (e) => {
        const diff = touchStartX - e.changedTouches[0].screenX;
        if (Math.abs(diff) > 48) {
          updateSlide(diff > 0 ? currentIndex + 1 : currentIndex - 1);
        }
      }, { passive: true });

      function toggleFullscreen() {
        if (!document.fullscreenElement) {
          document.documentElement.requestFullscreen().catch(() => {});
        } else {
          document.exitFullscreen().catch(() => {});
        }
      }
      fsBtn.addEventListener('click', toggleFullscreen);

      /* ======================================================================
         2. HIERARQUIA INTERATIVA RBAC (SLIDE 5)
         ====================================================================== */
      const rbacData = [
        {
          tag: 'PERFIL 01 · GESTÃO INTEGRAL',
          title: 'Coordenação',
          summary: 'Responsável pela governança da pastoral, configuração dos ciclos mensais e validação das ocorrências operacionais.',
          modules: [
            'Geração e revisão automática das escalas mensais',
            'Aprovação de solicitações de troca e chamadas registradas',
            'Dashboard analítico com filtros e exportação PDF A4 Paisagem',
            'Padronizador de missas, prazos de formulário e controle de acessos'
          ]
        },
        {
          tag: 'PERFIL 02 · ACESSO HÍBRIDO',
          title: 'Coordenação / Cerimoniário',
          summary: 'Combina a atuação prática na condução do altar com todas as ferramentas gerenciais da coordenação.',
          modules: [
            'Registro de chamada nominal e envio de foto da equipe no altar',
            'Acesso integral ao Painel Administrativo e Relatórios Analíticos',
            'Validação de permutas e revisão de exceções na escala mensal',
            'Acompanhamento direto da equipe nas celebrações'
          ]
        },
        {
          tag: 'PERFIL 03 · LIDERANÇA DE ALTAR',
          title: 'Cerimoniário',
          summary: 'Conduz a equipe litúrgica durante as celebrações e registra a frequência efetiva dos escalados.',
          modules: [
            'Painel de Presença com chamada nominal por celebração',
            'Envio opcional de foto do altar com revisão prévia',
            'Habilitação exclusiva para ocupar a função de Mestre na escala',
            'Todos os recursos operacionais do perfil Coroinha'
          ]
        },
        {
          tag: 'PERFIL 04 · BASE OPERACIONAL',
          title: 'Coroinha',
          summary: 'Acesso individual focado na autonomia, pontualidade e comunicação clara das disponibilidades mensais.',
          modules: [
            'Meu Painel com próximas missas e indicadores de frequência',
            'Preenchimento do Formulário Mensal de Disponibilidade',
            'Solicitação formal de substituição e justificativa de falta',
            'Consulta à Escala Geral Web e download da Folha Oficial A4'
          ]
        }
      ];

      const orgNodes = Array.from(document.querySelectorAll('.org-node'));
      const rbacTag = document.getElementById('rbacTag');
      const rbacTitle = document.getElementById('rbacTitle');
      const rbacSummary = document.getElementById('rbacSummary');
      const rbacList = document.getElementById('rbacList');

      orgNodes.forEach((node) => {
        node.addEventListener('click', () => {
          const roleIdx = Number(node.dataset.role);
          const info = rbacData[roleIdx];
          if (!info) return;

          orgNodes.forEach((n) => n.classList.toggle('active', Number(n.dataset.role) === roleIdx));
          rbacTag.textContent = info.tag;
          rbacTitle.textContent = info.title;
          rbacSummary.textContent = info.summary;
          rbacList.innerHTML = info.modules.map((m) => `<li>${m}</li>`).join('');
        });
      });

      /* ======================================================================
         3. INTERAÇÃO DAS 3 FOLHAS DE CAMADA DA STACK (SLIDE 6)
         ====================================================================== */
      const isometricStack = document.getElementById('isometricStack');
      const toggleLayersBtn = document.getElementById('toggleLayersBtn');
      const layerSheets = Array.from(document.querySelectorAll('.layer-sheet'));
      const stackDetailItems = Array.from(document.querySelectorAll('.stack-detail-item'));
      let isExploded = true;

      toggleLayersBtn.addEventListener('click', () => {
        isExploded = !isExploded;
        isometricStack.classList.toggle('exploded', isExploded);
        isometricStack.classList.toggle('collapsed', !isExploded);
        toggleLayersBtn.textContent = isExploded ? 'Empilhar Folhas' : 'Separar Folhas';
      });

      function selectStackLayer(layerIdx) {
        if (!isExploded) {
          isExploded = true;
          isometricStack.classList.add('exploded');
          isometricStack.classList.remove('collapsed');
          toggleLayersBtn.textContent = 'Empilhar Folhas';
        }
        layerSheets.forEach((s) => s.classList.toggle('selected', Number(s.dataset.layer) === layerIdx));
        stackDetailItems.forEach((d) => d.classList.toggle('active', Number(d.dataset.layer) === layerIdx));
      }

      layerSheets.forEach((sheet) => {
        sheet.addEventListener('click', () => selectStackLayer(Number(sheet.dataset.layer)));
      });

      stackDetailItems.forEach((item) => {
        item.addEventListener('click', () => selectStackLayer(Number(item.dataset.layer)));
      });

      /* ======================================================================
         4. ESCADA 3D ASCENDENTE ANIMADA (SLIDE 7)
         ====================================================================== */
      const stairSteps = Array.from(document.querySelectorAll('.stair-step'));
      const replayStairsBtn = document.getElementById('replayStairsBtn');
      let stairTimers = [];

      function animateStaircase() {
        stairTimers.forEach((id) => clearTimeout(id));
        stairTimers = [];
        stairSteps.forEach((step) => step.classList.remove('visible'));

        stairSteps.forEach((step, idx) => {
          const id = setTimeout(() => {
            step.classList.add('visible');
          }, idx * 140);
          stairTimers.push(id);
        });
      }

      replayStairsBtn.addEventListener('click', animateStaircase);

      updateSlide(0);
    })();
  </script>
</body>
</html>
