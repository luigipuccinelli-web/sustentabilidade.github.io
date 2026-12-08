[sustentasesi-v2.html](https://github.com/user-attachments/files/36060542/sustentasesi-v2.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SUSTENTASESI — SENAI Pomerode</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,400;0,9..40,500;0,9..40,700&family=Fredoka:wght@500;600;700&family=Nunito:wght@600;700;800;900&family=Syne:wght@700;800&family=Tenor+Sans&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-main: #000000;
      --surface-card: #141211;
      --surface-elevated: #2C1C0F;
      --surface-visual: #090808;
      --hero-bg: linear-gradient(135deg, #000000 0%, #2C1C0F 50%, #141211 100%);
      --navbar-bg: rgba(0, 0, 0, 0.88);

      --text-primary: #FFFFFF;
      --text-soft: #DEC0B8;
      --text-muted: #9A8D8D;
      --accent-hover: #9E4F3E;
      --accent-good: #5E8C61;

      --btn-primary-bg: #FFFFFF;
      --btn-primary-text: #000000;

      --ring-subtle: inset 0 0 0 1px rgba(255, 255, 255, 0.11);
      --ring-top-highlight: inset 0 1px 0 0 rgba(255, 255, 255, 0.16);
      --ring-hover: inset 0 0 0 1px rgba(158, 79, 62, 0.75);
      --shadow-card: var(--ring-subtle), var(--ring-top-highlight), 0 8px 24px -6px rgba(0, 0, 0, 0.75);
      --shadow-card-hover: var(--ring-hover), var(--ring-top-highlight), 0 12px 28px -6px rgba(0, 0, 0, 0.85);
      --shadow-pill: inset 0 0 0 1px rgba(255, 255, 255, 0.16), 0 2px 6px rgba(0, 0, 0, 0.4);
      --shadow-pill-hover: inset 0 0 0 1px rgba(255, 255, 255, 0.35), 0 4px 12px rgba(0, 0, 0, 0.5);
      --shadow-primary-btn: inset 0 1px 0 rgba(255, 255, 255, 0.9), 0 4px 14px rgba(0, 0, 0, 0.5);
      --divider-line: rgba(255, 255, 255, 0.1);

      --svg-stroke: #FFFFFF;
      --botanical-opacity: 0.16;

      --font-logo: 'Syne', sans-serif;
      --font-display: 'Tenor Sans', serif;
      --font-sans: 'DM Sans', sans-serif;

      --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-in-expo: cubic-bezier(0.7, 0, 0.84, 0);
      --ease-tactile: cubic-bezier(0.2, 0, 0, 1);

      --sp-1: 8px;
      --sp-2: 16px;
      --sp-3: 24px;
      --sp-4: 32px;
      --sp-6: 48px;
      --sp-8: 64px;
      --sp-12: 96px;

      --bin-red: #9E4F3E;
      --bin-blue: #4A6B82;
      --bin-yellow: #B59449;
      --bin-green: #5E8C61;
      --bin-brown: #6E4E3A;
      --bin-gray: #6B6565;

      --base-font-size: 16px;
      --line-height-body: 1.5;
      --letter-spacing-body: 0em;
    }

    html[data-theme="light"] {
      --bg-main: #F6F3EE;
      --surface-card: #FFFFFF;
      --surface-elevated: #EAE3D9;
      --surface-visual: #EFECE6;
      --hero-bg: linear-gradient(135deg, #F6F3EE 0%, #EAE3D9 55%, #FFFFFF 100%);
      --navbar-bg: rgba(246, 243, 238, 0.9);

      --text-primary: #141211;
      --text-soft: #4A382E;
      --text-muted: #665B56;
      --accent-hover: #9E4F3E;
      --accent-good: #3F6E42;

      --btn-primary-bg: #141211;
      --btn-primary-text: #FFFFFF;

      --ring-subtle: inset 0 0 0 1px rgba(20, 18, 17, 0.09);
      --ring-top-highlight: inset 0 1px 0 0 rgba(255, 255, 255, 0.85);
      --ring-hover: inset 0 0 0 1px rgba(158, 79, 62, 0.65);
      --shadow-card: var(--ring-subtle), var(--ring-top-highlight), 0 6px 20px -4px rgba(20, 18, 17, 0.08);
      --shadow-card-hover: var(--ring-hover), var(--ring-top-highlight), 0 10px 24px -4px rgba(20, 18, 17, 0.14);
      --shadow-pill: inset 0 0 0 1px rgba(20, 18, 17, 0.14), 0 1px 3px rgba(20, 18, 17, 0.06);
      --shadow-pill-hover: inset 0 0 0 1px rgba(20, 18, 17, 0.35), 0 3px 8px rgba(20, 18, 17, 0.1);
      --shadow-primary-btn: inset 0 1px 0 rgba(255, 255, 255, 0.2), 0 4px 12px rgba(20, 18, 17, 0.18);
      --divider-line: rgba(20, 18, 17, 0.1);

      --svg-stroke: #141211;
      --botanical-opacity: 0.1;
    }

    html[data-contrast="high"] {
      --ring-subtle: inset 0 0 0 2px currentColor;
      --shadow-pill: inset 0 0 0 2px currentColor;
      --divider-line: currentColor;
      --text-soft: var(--text-primary);
      --text-muted: var(--text-primary);
    }

    html[data-spacing="wide"] {
      --line-height-body: 1.8;
      --letter-spacing-body: 0.03em;
    }

    html[data-motion="reduced"] * {
      transition: none !important;
      animation: none !important;
      scroll-behavior: auto !important;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--bg-main);
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-size: var(--base-font-size);
      line-height: var(--line-height-body);
      letter-spacing: var(--letter-spacing-body);
      -webkit-font-smoothing: antialiased;
    }

    body {
      background-color: var(--bg-main);
      color: var(--text-primary);
      overflow-x: hidden;
    }

    .container {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding-left: 16px;
      padding-right: 16px;
    }

    @media (min-width: 768px) {
      .container {
        padding-left: var(--sp-3);
        padding-right: var(--sp-3);
      }
    }

    h1, h2, h3 {
      font-family: var(--font-display);
      font-weight: 400;
    }

    p {
      max-width: 600px;
      text-align: left;
    }

    .eyebrow {
      font-family: var(--font-sans);
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--text-soft);
      display: inline-block;
      margin-bottom: var(--sp-1);
    }

    .section-title {
      font-size: clamp(1.6rem, 3vw, 2.25rem);
      line-height: 1.2;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      margin-bottom: var(--sp-1);
    }

    .section-subtitle {
      font-size: 0.9375rem;
      color: var(--text-soft);
      margin-bottom: var(--sp-4);
    }

    section {
      position: relative;
      padding-top: var(--sp-8);
      padding-bottom: var(--sp-8);
      border-bottom: 1px solid var(--divider-line);
      overflow: hidden;
    }

    @media (min-width: 768px) {
      section {
        padding-top: var(--sp-12);
        padding-bottom: var(--sp-12);
      }
    }

    .botanical-corner {
      position: absolute;
      pointer-events: none;
      opacity: var(--botanical-opacity);
      z-index: 0;
    }

    .botanical-top-right { top: 0; right: 0; width: 200px; height: 200px; }
    .botanical-bottom-left { bottom: 0; left: 0; width: 180px; height: 180px; }

    /* Navbar */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 100;
      background-color: var(--navbar-bg);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      box-shadow: inset 0 -1px 0 0 var(--divider-line), 0 4px 20px rgba(0, 0, 0, 0.25);
    }

    .navbar-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 68px;
      gap: var(--sp-1);
    }

    .brand-logo {
      font-family: var(--font-logo);
      font-weight: 800;
      font-size: clamp(0.82rem, 2.3vw, 1.2rem);
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: var(--text-primary);
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      white-space: nowrap;
      flex-shrink: 0;
      transition: transform 130ms var(--ease-tactile);
    }

    .brand-logo:active { transform: scale(0.97); }

    .brand-mark {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 28px;
      height: 28px;
      border-radius: 7px;
      background-color: var(--surface-elevated);
      box-shadow: var(--shadow-pill);
      color: var(--text-primary);
      flex-shrink: 0;
    }

    .nav-links {
      display: none;
      align-items: center;
      gap: var(--sp-2);
    }

    @media (min-width: 960px) {
      .nav-links { display: flex; }
    }

    .nav-links a,
    .nav-tab-btn {
      font-family: var(--font-sans);
      font-size: 0.8125rem;
      font-weight: 500;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text-soft);
      text-decoration: none;
      background: transparent;
      border: none;
      padding: 6px 12px;
      border-radius: 999px;
      white-space: nowrap;
      cursor: pointer;
      transition: color 130ms var(--ease-tactile), background-color 130ms var(--ease-tactile), transform 120ms var(--ease-tactile);
    }

    .nav-tab-btn:active { transform: scale(0.96); }

    @media (hover: hover) {
      .nav-links a:hover,
      .nav-tab-btn:hover {
        color: var(--text-primary);
        background-color: rgba(255, 255, 255, 0.06);
      }
      html[data-theme="light"] .nav-links a:hover,
      html[data-theme="light"] .nav-tab-btn:hover {
        background-color: rgba(20, 18, 17, 0.06);
      }
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 4px;
      flex-shrink: 0;
    }

    @media (min-width: 480px) {
      .nav-actions { gap: 6px; }
    }

    @media (max-width: 420px) {
      .nav-actions .btn-pill-secondary { padding: 7px 9px; font-size: 0.72rem; }
      .nav-actions .btn-pill-primary { padding: 7px 10px; font-size: 0.68rem; }
      .brand-mark { width: 24px; height: 24px; }
    }

    .btn-pill-primary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      background-color: var(--btn-primary-bg);
      color: var(--btn-primary-text);
      font-family: var(--font-sans);
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      text-decoration: none;
      padding: 9px 14px;
      border-radius: 999px;
      border: none;
      white-space: nowrap;
      flex-shrink: 0;
      box-shadow: var(--shadow-primary-btn);
      cursor: pointer;
      transition: transform 120ms var(--ease-tactile), opacity 130ms var(--ease-tactile);
    }

    @media (min-width: 640px) {
      .btn-pill-primary { font-size: 0.8125rem; padding: 10px 18px; }
    }

    @media (hover: hover) {
      .btn-pill-primary:hover { opacity: 0.9; }
    }

    .btn-pill-primary:active { transform: scale(0.97); }

    .btn-pill-secondary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      background-color: var(--surface-card);
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-size: 0.8125rem;
      font-weight: 500;
      padding: 9px 14px;
      border-radius: 999px;
      border: none;
      white-space: nowrap;
      box-shadow: var(--shadow-pill);
      cursor: pointer;
      transition: transform 120ms var(--ease-tactile), box-shadow 130ms var(--ease-tactile), background-color 130ms var(--ease-tactile), color 130ms var(--ease-tactile);
    }

    .btn-label-desktop { display: none; }
    @media (min-width: 480px) { .btn-label-desktop { display: inline; } }

    .mobile-games-trigger { display: inline-flex; }
    @media (min-width: 960px) { .mobile-games-trigger { display: none; } }

    @media (hover: hover) {
      .btn-pill-secondary:hover { box-shadow: var(--shadow-pill-hover); }
    }

    .btn-pill-secondary:active { transform: scale(0.97); }

    .btn-pill-secondary.active {
      background-color: var(--btn-primary-bg);
      color: var(--btn-primary-text);
      box-shadow: var(--shadow-primary-btn);
      font-weight: 700;
    }

    /* ==========================================================
       ABA JOGOS (VITRINE + JOGOS NATIVOS)
       ========================================================== */
    .games-overlay {
      position: fixed;
      inset: 0;
      z-index: 250;
      background-color: var(--bg-main);
      display: none;
      flex-direction: column;
    }

    .games-overlay.open {
      display: flex;
      animation: cardEnter 220ms var(--ease-out-expo) both;
    }

    .games-topbar {
      width: 100%;
      height: 68px;
      background-color: var(--surface-card);
      box-shadow: inset 0 -1px 0 0 var(--divider-line), 0 4px 20px rgba(0, 0, 0, 0.35);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 16px;
      flex-shrink: 0;
    }

    @media (min-width: 768px) {
      .games-topbar { padding: 0 32px; }
    }

    .games-topbar-title {
      font-family: var(--font-logo);
      font-weight: 800;
      font-size: clamp(0.95rem, 2.5vw, 1.2rem);
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text-primary);
      text-align: center;
    }

    .games-stage {
      flex: 1;
      overflow-y: auto;
      padding: var(--sp-3) 16px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
    }

    .games-hub {
      width: 100%;
      max-width: 900px;
      display: flex;
      flex-direction: column;
      gap: var(--sp-3);
      margin-top: var(--sp-2);
    }

    .games-cards-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: var(--sp-4);
    }

    @media (min-width: 680px) {
      .games-cards-grid { grid-template-columns: repeat(2, 1fr); }
    }

    .game-select-card {
      background-color: var(--surface-card);
      box-shadow: var(--shadow-card);
      border-radius: 18px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      text-align: left;
      border: none;
      cursor: pointer;
      transition: transform 140ms var(--ease-tactile), box-shadow 160ms var(--ease-tactile);
    }

    @media (hover: hover) {
      .game-select-card:not(.disabled):hover {
        box-shadow: var(--shadow-card-hover);
        transform: translateY(-2px);
      }
    }

    .game-select-card:not(.disabled):active { transform: scale(0.98); }

    .game-card-header {
      width: 100%;
      padding: 14px 18px;
      background-color: var(--surface-elevated);
      border-bottom: 1px solid var(--divider-line);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .game-card-name {
      font-family: var(--font-display);
      font-size: 1.15rem;
      color: var(--text-primary);
    }

    .game-card-tag {
      font-family: var(--font-sans);
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 3px 10px;
      border-radius: 999px;
      color: var(--accent-good);
      box-shadow: inset 0 0 0 1px var(--accent-good);
    }

    .game-card-cover {
      width: 100%;
      aspect-ratio: 4 / 3;
      background: linear-gradient(180deg, #1a2e3b 0%, #141211 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      position: relative;
    }

    .game-card-cover.cover-mv {
      background: linear-gradient(145deg, #134e4a 0%, #141211 52%, #0c4a6e 100%);
    }

    .game-card-cta {
      margin-top: 14px;
      font-family: var(--font-sans);
      font-size: 0.8125rem;
      font-weight: 700;
      color: #FFFFFF;
      background: rgba(0, 0, 0, 0.55);
      padding: 6px 14px;
      border-radius: 999px;
      box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.2);
    }

    /* ==========================================================
       JOGO 1: SEPARAÇÃO RÁPIDA
       ========================================================== */
    .game-player-view {
      width: 100%;
      max-width: 620px;
      height: calc(100dvh - 100px);
      max-height: 780px;
      display: none;
      flex-direction: column;
      background: linear-gradient(180deg, #bae6fd 0%, #e0f2fe 70%, #dcfce7 100%);
      border-radius: 22px;
      box-shadow: var(--shadow-card);
      overflow: hidden;
      position: relative;
      color: #1e293b;
      font-family: 'Nunito', sans-serif;
      user-select: none;
      -webkit-user-select: none;
    }

    .game-player-view.active {
      display: flex;
      animation: cardEnter 220ms var(--ease-out-expo) both;
    }

    .g-hud {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 14px;
      background: rgba(255, 255, 255, 0.9);
      border-bottom: 2px solid rgba(0, 0, 0, 0.06);
      gap: 6px;
      z-index: 5;
    }

    .g-hud-group {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .g-stat-box {
      background: #f8fafc;
      border: 2px solid #e2e8f0;
      border-radius: 12px;
      padding: 3px 10px;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-width: 60px;
    }

    .g-stat-label {
      font-size: 0.62rem;
      text-transform: uppercase;
      font-weight: 800;
      color: #64748b;
    }

    .g-stat-value {
      font-family: 'Fredoka', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: #0f172a;
    }

    .g-diff-pill {
      background: #e0f2fe;
      color: #0369a1;
      border: 1.5px solid #bae6fd;
      font-size: 0.7rem;
      font-weight: 800;
      padding: 3px 8px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .g-combo-badge {
      background: linear-gradient(135deg, #f59e0b, #ea580c);
      color: white;
      font-family: 'Fredoka', sans-serif;
      font-weight: 700;
      font-size: 0.78rem;
      padding: 3px 9px;
      border-radius: 999px;
      transform: scale(0);
      transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .g-combo-badge.active { transform: scale(1); }

    .g-lives {
      display: flex;
      gap: 2px;
      font-size: 0.95rem;
    }

    .g-heart.lost {
      opacity: 0.2;
      filter: grayscale(100%);
    }

    .g-icon-btn {
      background: #f1f5f9;
      border: 2px solid #cbd5e1;
      border-radius: 10px;
      width: 34px;
      height: 34px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.95rem;
      cursor: pointer;
    }

    .g-canvas-wrap {
      position: relative;
      flex: 1;
      width: 100%;
      overflow: hidden;
      cursor: ew-resize;
      touch-action: none;
    }

    #game-canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    .g-tip-banner {
      position: absolute;
      top: 10px;
      left: 50%;
      transform: translateX(-50%) translateY(-150%);
      background: rgba(15, 23, 42, 0.92);
      color: #fff;
      padding: 8px 14px;
      border-radius: 12px;
      font-size: 0.82rem;
      font-weight: 700;
      text-align: center;
      z-index: 8;
      pointer-events: none;
      transition: transform 0.25s ease;
      width: 90%;
      max-width: 400px;
    }

    .g-tip-banner.visible { transform: translateX(-50%) translateY(0); }

    .g-controls {
      background: rgba(255, 255, 255, 0.94);
      padding: 8px 8px 12px;
      border-top: 2px solid rgba(0, 0, 0, 0.08);
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
      z-index: 5;
    }

    .g-bin-btn {
      position: relative;
      border: none;
      border-radius: 12px;
      padding: 8px 2px;
      color: white;
      font-family: 'Fredoka', sans-serif;
      font-weight: 600;
      font-size: 0.78rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      cursor: pointer;
      box-shadow: 0 3px 0 rgba(0, 0, 0, 0.22);
    }

    .g-bin-btn.selected {
      transform: translateY(-3px) scale(1.03);
      box-shadow: 0 5px 10px rgba(0, 0, 0, 0.25), 0 0 0 2px #ffffff, 0 0 0 4px #0f172a;
    }

    .g-bin-btn[data-type="papel"] { background: #2563eb; }
    .g-bin-btn[data-type="plastico"] { background: #dc2626; }
    .g-bin-btn[data-type="metal"] { background: #eab308; color: #1e293b; }
    .g-bin-btn[data-type="vidro"] { background: #16a34a; }
    .g-bin-btn[data-type="organico"] { background: #854d0e; }

    .g-overlay {
      position: absolute;
      inset: 0;
      background: rgba(15, 23, 42, 0.75);
      backdrop-filter: blur(5px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 15;
    }

    .g-overlay.hidden { display: none; }

    .g-modal {
      background: #ffffff;
      border-radius: 20px;
      padding: 18px 16px;
      width: 100%;
      max-width: 430px;
      text-align: center;
      max-height: 92%;
      overflow-y: auto;
    }

    .g-title {
      font-family: 'Fredoka', sans-serif;
      font-size: 1.7rem;
      font-weight: 700;
      color: #15803d;
      margin-bottom: 4px;
    }

    .g-sub {
      color: #475569;
      font-size: 0.88rem;
      margin-bottom: 12px;
      font-weight: 700;
      text-align: center;
    }

    .g-diff-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 6px;
      margin-bottom: 12px;
    }

    .g-diff-btn {
      background: #f8fafc;
      border: 2px solid #cbd5e1;
      border-radius: 12px;
      padding: 7px;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      font-family: 'Nunito', sans-serif;
    }

    .g-diff-btn.selected { background: #eff6ff; border-color: #2563eb; }
    .g-diff-name { font-family: 'Fredoka', sans-serif; font-size: 0.92rem; color: #0f172a; }
    .g-diff-desc { font-size: 0.7rem; color: #64748b; font-weight: 700; }

    .g-legend {
      display: grid;
      gap: 5px;
      margin-bottom: 12px;
      text-align: left;
      font-size: 0.8rem;
    }

    .g-legend-row {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 5px 8px;
      border-radius: 10px;
      background: #f8fafc;
      border: 1px solid #e2e8f0;
    }

    .g-dot {
      width: 22px;
      height: 22px;
      border-radius: 6px;
      color: #fff;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .g-primary-btn {
      background: linear-gradient(135deg, #22c55e, #15803d);
      color: white;
      border: none;
      border-radius: 14px;
      padding: 12px 20px;
      font-family: 'Fredoka', sans-serif;
      font-size: 1.1rem;
      font-weight: 700;
      cursor: pointer;
      width: 100%;
      box-shadow: 0 4px 0 #14532d;
    }

    .g-secondary-btn {
      background: #f1f5f9;
      color: #334155;
      border: 2px solid #cbd5e1;
      border-radius: 14px;
      padding: 9px 16px;
      font-family: 'Fredoka', sans-serif;
      font-size: 0.95rem;
      cursor: pointer;
      width: 100%;
      margin-top: 8px;
    }

    .g-stats-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin: 12px 0;
    }

    .g-go-box {
      background: #f1f5f9;
      padding: 10px;
      border-radius: 12px;
      border: 2px solid #e2e8f0;
    }

    .g-go-val {
      font-family: 'Fredoka', sans-serif;
      font-size: 1.5rem;
      color: #0f172a;
    }

    /* ==========================================================
       JOGO 2: MEMÓRIA VERDE (JOGO DA MEMÓRIA SUSTENTÁVEL)
       ========================================================== */
    .mv-player-view {
      position: relative;
      width: 100%;
      max-width: 780px;
      height: calc(100dvh - 100px);
      max-height: 850px;
      background: linear-gradient(180deg, #ecfdf5 0%, #f0f9ff 55%, #f8fafc 100%);
      border-radius: 26px;
      box-shadow: var(--shadow-card);
      display: none;
      flex-direction: column;
      overflow: hidden;
      color: #0f172a;
      font-family: 'Nunito', sans-serif;
      user-select: none;
      -webkit-user-select: none;
      touch-action: manipulation;
    }

    .mv-player-view.active {
      display: flex;
      animation: cardEnter 220ms var(--ease-out-expo) both;
    }

    .mv-player-view p {
      max-width: none;
      text-align: center;
    }

    .mv-hud {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 14px;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(8px);
      border-bottom: 2px solid rgba(15, 23, 42, 0.07);
      gap: 6px;
      z-index: 10;
      flex-wrap: wrap;
    }

    .mv-hud-group {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .mv-stat-pill {
      background: #f8fafc;
      border: 2px solid #e2e8f0;
      border-radius: 13px;
      padding: 3px 10px;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-width: 64px;
    }

    .mv-stat-label {
      font-size: 0.6rem;
      text-transform: uppercase;
      font-weight: 800;
      color: #64748b;
      letter-spacing: 0.4px;
    }

    .mv-stat-val {
      font-family: 'Fredoka', sans-serif;
      font-size: 1.08rem;
      font-weight: 700;
      color: #0f172a;
      font-variant-numeric: tabular-nums;
    }

    .mv-diff-badge {
      font-size: 0.74rem;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 999px;
      background: #dcfce7;
      color: #15803d;
      border: 1.5px solid #86efac;
    }

    .mv-combo-pill {
      background: linear-gradient(135deg, #f59e0b, #ea580c);
      color: #ffffff;
      font-family: 'Fredoka', sans-serif;
      font-size: 0.78rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      box-shadow: 0 3px 8px rgba(234, 88, 12, 0.3);
      transform: scale(0);
      transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .mv-combo-pill.active {
      transform: scale(1);
    }

    .mv-action-btn {
      background: #f1f5f9;
      border: 2px solid #cbd5e1;
      border-radius: 12px;
      height: 36px;
      padding: 0 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      font-family: 'Nunito', sans-serif;
      font-size: 0.85rem;
      font-weight: 800;
      color: #334155;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .mv-action-btn:hover:not(:disabled) {
      background: #e2e8f0;
      transform: translateY(-1px);
    }

    .mv-action-btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .mv-action-btn.peek-ready {
      background: #fef3c7;
      border-color: #f59e0b;
      color: #92400e;
    }

    .mv-board-wrapper {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 10px 14px;
      min-height: 0;
      overflow: hidden;
    }

    .mv-cards-grid {
      display: grid;
      width: 100%;
      height: 100%;
      max-width: 700px;
      gap: 10px;
      grid-template-columns: repeat(4, 1fr);
      grid-template-rows: repeat(4, 1fr);
    }

    .mv-cards-grid.grid-facil {
      grid-template-columns: repeat(4, 1fr);
      grid-template-rows: repeat(4, 1fr);
    }

    .mv-cards-grid.grid-medio {
      grid-template-columns: repeat(5, 1fr);
      grid-template-rows: repeat(4, 1fr);
    }

    .mv-cards-grid.grid-dificil {
      grid-template-columns: repeat(6, 1fr);
      grid-template-rows: repeat(4, 1fr);
    }

    .mv-memory-card {
      position: relative;
      width: 100%;
      height: 100%;
      perspective: 1000px;
      cursor: pointer;
      border-radius: 18px;
      outline: none;
      transition: transform 0.42s cubic-bezier(0.34, 1.3, 0.64, 1);
      will-change: transform;
    }

    .mv-memory-card.focused .mv-card-inner {
      box-shadow: 0 0 0 3px #0284c7, 0 8px 18px rgba(2, 132, 199, 0.28);
    }

    .mv-card-inner {
      position: relative;
      width: 100%;
      height: 100%;
      border-radius: 18px;
      transition: transform 0.45s cubic-bezier(0.34, 1.45, 0.64, 1);
      transform-style: preserve-3d;
      box-shadow: 0 6px 14px rgba(15, 23, 42, 0.12);
    }

    .mv-memory-card.flipped .mv-card-inner,
    .mv-memory-card.matched .mv-card-inner {
      transform: rotateY(180deg);
    }

    .mv-memory-card.matched .mv-card-inner {
      animation: mvMatchPulse 0.45s ease;
    }

    .mv-memory-card.mismatch .mv-card-inner {
      animation: mvMismatchShake 0.4s ease;
    }

    @keyframes mvMatchPulse {
      0% { transform: rotateY(180deg) scale(1); }
      50% { transform: rotateY(180deg) scale(1.07); }
      100% { transform: rotateY(180deg) scale(1); }
    }

    @keyframes mvMismatchShake {
      0%, 100% { transform: rotateY(180deg) translateX(0); }
      25% { transform: rotateY(180deg) translateX(-6px); }
      75% { transform: rotateY(180deg) translateX(6px); }
    }

    .mv-card-face {
      position: absolute;
      inset: 0;
      border-radius: 18px;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 6px;
      text-align: center;
    }

    .mv-card-back {
      background: linear-gradient(135deg, #16a34a 0%, #0d9488 100%);
      border: 3px solid #ffffff;
      color: #ffffff;
      box-shadow: inset 0 0 0 3px rgba(255, 255, 255, 0.22);
    }

    .mv-memory-card:hover:not(.flipped):not(.matched) .mv-card-back {
      filter: brightness(1.06);
    }

    .mv-back-emblem {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.45rem;
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.14);
    }

    .mv-card-front {
      background: #ffffff;
      border: 3px solid #cbd5e1;
      transform: rotateY(180deg);
      justify-content: space-between;
      padding: 7px 5px;
    }

    .mv-memory-card.matched .mv-card-front {
      background: linear-gradient(180deg, #f0fdf4 0%, #ffffff 100%);
      border-color: #16a34a;
      box-shadow: inset 0 0 0 2px rgba(22, 163, 74, 0.2);
    }

    .mv-card-category {
      font-size: 0.56rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.3px;
      padding: 2px 6px;
      border-radius: 999px;
      background: #f1f5f9;
      color: #475569;
      max-width: 100%;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .mv-memory-card.matched .mv-card-category {
      background: #dcfce7;
      color: #15803d;
    }

    .mv-card-emoji {
      font-size: clamp(1.55rem, 4vw, 2.35rem);
      line-height: 1.1;
      margin: auto 0;
    }

    .mv-card-title {
      font-family: 'Fredoka', sans-serif;
      font-size: clamp(0.68rem, 1.65vw, 0.86rem);
      font-weight: 700;
      color: #0f172a;
      line-height: 1.12;
    }

    .mv-eco-footer {
      min-height: 68px;
      padding: 8px 14px 12px;
      background: rgba(255, 255, 255, 0.94);
      border-top: 2px solid rgba(15, 23, 42, 0.07);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 10;
    }

    .mv-eco-tip-box {
      width: 100%;
      background: #f0fdf4;
      border: 1.5px solid #bbf7d0;
      border-left: 5px solid #16a34a;
      border-radius: 14px;
      padding: 8px 12px;
      font-size: 0.84rem;
      font-weight: 700;
      color: #1e293b;
      line-height: 1.32;
      transition: transform 0.25s ease, background-color 0.25s ease;
    }

    .mv-eco-tip-box.highlight {
      background: #dcfce7;
      transform: scale(1.01);
    }

    .mv-overlay-screen {
      position: absolute;
      inset: 0;
      background: rgba(15, 23, 42, 0.78);
      backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 30;
      transition: opacity 0.25s ease;
    }

    .mv-overlay-screen.hidden {
      opacity: 0;
      pointer-events: none;
    }

    .mv-modal-card {
      background: #ffffff;
      border-radius: 26px;
      padding: 24px 20px;
      width: 100%;
      max-width: 480px;
      text-align: center;
      box-shadow: 0 25px 55px rgba(0, 0, 0, 0.45);
      border: 3px solid #ffffff;
      max-height: 92%;
      overflow-y: auto;
    }

    .mv-game-title {
      font-family: 'Fredoka', sans-serif;
      font-size: 2.05rem;
      font-weight: 700;
      background: linear-gradient(135deg, #16a34a, #0284c7);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 6px;
      line-height: 1.15;
    }

    .mv-subtitle {
      color: #475569;
      font-size: 0.94rem;
      margin-bottom: 16px;
      font-weight: 600;
      line-height: 1.4;
      text-align: center;
    }

    .mv-difficulty-section {
      margin-bottom: 16px;
    }

    .mv-section-label {
      font-size: 0.78rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #475569;
      margin-bottom: 8px;
    }

    .mv-difficulty-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .mv-diff-btn {
      background: #f8fafc;
      border: 2px solid #cbd5e1;
      border-radius: 16px;
      padding: 10px 6px;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      transition: all 0.15s ease;
    }

    .mv-diff-btn:hover {
      background: #f1f5f9;
      transform: translateY(-2px);
    }

    .mv-diff-btn.selected[data-mv-diff="facil"] {
      background: #f0fdf4;
      border-color: #16a34a;
      box-shadow: 0 4px 12px rgba(22, 163, 74, 0.22);
    }

    .mv-diff-btn.selected[data-mv-diff="medio"] {
      background: #fefce8;
      border-color: #ca8a04;
      box-shadow: 0 4px 12px rgba(202, 138, 4, 0.22);
    }

    .mv-diff-btn.selected[data-mv-diff="dificil"] {
      background: #fef2f2;
      border-color: #dc2626;
      box-shadow: 0 4px 12px rgba(220, 38, 38, 0.22);
    }

    .mv-diff-name {
      font-family: 'Fredoka', sans-serif;
      font-size: 0.98rem;
      font-weight: 700;
      color: #0f172a;
    }

    .mv-diff-desc {
      font-size: 0.72rem;
      font-weight: 700;
      color: #64748b;
    }

    .mv-rules-box {
      background: #f8fafc;
      border: 1.5px solid #e2e8f0;
      border-radius: 16px;
      padding: 12px 14px;
      text-align: left;
      font-size: 0.85rem;
      color: #334155;
      line-height: 1.42;
      margin-bottom: 16px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .mv-primary-btn {
      background: linear-gradient(135deg, #16a34a, #0d9488);
      color: #ffffff;
      border: none;
      border-radius: 18px;
      padding: 14px 26px;
      font-family: 'Fredoka', sans-serif;
      font-size: 1.22rem;
      font-weight: 700;
      cursor: pointer;
      width: 100%;
      box-shadow: 0 5px 0 #14532d, 0 12px 22px rgba(22, 163, 74, 0.3);
      transition: transform 0.12s ease, filter 0.12s ease;
    }

    .mv-primary-btn:hover {
      filter: brightness(1.05);
      transform: translateY(-2px);
    }

    .mv-primary-btn:active {
      transform: translateY(3px);
      box-shadow: 0 2px 0 #14532d;
    }

    .mv-secondary-btn {
      background: #f1f5f9;
      color: #334155;
      border: 2px solid #cbd5e1;
      border-radius: 16px;
      padding: 10px 20px;
      font-family: 'Fredoka', sans-serif;
      font-size: 1.02rem;
      font-weight: 600;
      cursor: pointer;
      width: 100%;
      margin-top: 10px;
      transition: background 0.15s ease;
    }

    .mv-secondary-btn:hover {
      background: #e2e8f0;
    }

    .mv-stars-row {
      font-size: 2.2rem;
      margin: 6px 0 10px;
      letter-spacing: 4px;
    }

    .mv-victory-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin: 14px 0;
    }

    .mv-v-stat {
      background: #f1f5f9;
      border: 2px solid #e2e8f0;
      border-radius: 15px;
      padding: 10px 6px;
    }

    .mv-v-stat-val {
      font-family: 'Fredoka', sans-serif;
      font-size: 1.45rem;
      font-weight: 700;
      color: #0f172a;
    }

    .mv-new-record-tag {
      display: inline-block;
      background: #fef08a;
      color: #854d0e;
      font-weight: 800;
      font-size: 0.76rem;
      padding: 3px 10px;
      border-radius: 999px;
      margin-bottom: 6px;
      border: 1px solid #facc15;
    }

    @media (max-width: 520px) {
      .mv-cards-grid {
        gap: 7px;
      }
      .mv-cards-grid.grid-facil {
        grid-template-columns: repeat(4, 1fr);
        grid-template-rows: repeat(4, 1fr);
      }
      .mv-cards-grid.grid-medio {
        grid-template-columns: repeat(4, 1fr);
        grid-template-rows: repeat(5, 1fr);
      }
      .mv-cards-grid.grid-dificil {
        grid-template-columns: repeat(4, 1fr);
        grid-template-rows: repeat(6, 1fr);
      }
      .mv-card-category {
        display: none;
      }
      .mv-card-front {
        padding: 5px 3px;
      }
      .mv-back-emblem {
        width: 32px;
        height: 32px;
        font-size: 1.15rem;
      }
      .mv-stat-pill {
        min-width: 54px;
        padding: 3px 6px;
      }
      .mv-stat-val {
        font-size: 0.96rem;
      }
      .mv-game-title {
        font-size: 1.75rem;
      }
    }

    /* ==========================================================
       ABA RELATÓRIO (ETAPA 1 — PESQUISA DE CAMPO)
       ========================================================== */
    .report-overlay {
      position: fixed;
      inset: 0;
      z-index: 245;
      background-color: var(--bg-main);
      display: none;
      flex-direction: column;
    }

    .report-overlay.open {
      display: flex;
      animation: cardEnter 220ms var(--ease-out-expo) both;
    }

    .report-stage {
      flex: 1;
      overflow-y: auto;
      padding: var(--sp-4) 16px var(--sp-8);
      scroll-behavior: smooth;
    }

    .report-container {
      width: 100%;
      max-width: 920px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: var(--sp-4);
    }

    .report-hero-card {
      background-color: var(--surface-card);
      box-shadow: var(--shadow-card);
      border-radius: 20px;
      padding: var(--sp-3);
      display: flex;
      flex-direction: column;
      gap: var(--sp-2);
    }

    @media (min-width: 768px) {
      .report-hero-card { padding: var(--sp-4); }
    }

    .report-meta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 4px;
    }

    .report-meta-pill {
      font-size: 0.75rem;
      font-weight: 700;
      color: var(--text-soft);
      background-color: var(--surface-elevated);
      box-shadow: var(--ring-subtle);
      padding: 4px 12px;
      border-radius: 999px;
    }

    .report-toc {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      padding: 12px 14px;
      background-color: var(--surface-card);
      box-shadow: var(--shadow-card);
      border-radius: 16px;
    }

    .report-topic-card {
      background-color: var(--surface-card);
      box-shadow: var(--shadow-card);
      border-radius: 18px;
      padding: var(--sp-3);
      display: flex;
      flex-direction: column;
      gap: var(--sp-2);
    }

    @media (min-width: 768px) {
      .report-topic-card { padding: 28px; }
    }

    .report-topic-header {
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      justify-content: space-between;
      gap: 8px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--divider-line);
    }

    .report-topic-title {
      font-family: var(--font-display);
      font-size: clamp(1.2rem, 2.4vw, 1.5rem);
      color: var(--text-primary);
      line-height: 1.25;
    }

    .report-topic-badge {
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-muted);
      box-shadow: var(--ring-subtle);
      padding: 3px 10px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .report-table-wrap {
      width: 100%;
      overflow-x: auto;
      border-radius: 12px;
      box-shadow: var(--ring-subtle);
      background-color: var(--surface-visual);
    }

    .report-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.875rem;
      text-align: left;
    }

    .report-table th {
      padding: 11px 14px;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-soft);
      background-color: var(--surface-elevated);
      border-bottom: 1px solid var(--divider-line);
    }

    .report-table td {
      padding: 10px 14px;
      color: var(--text-primary);
      border-bottom: 1px solid var(--divider-line);
    }

    .report-table tr:last-child td {
      border-bottom: none;
    }

    .report-table td.num,
    .report-table th.num {
      text-align: right;
      white-space: nowrap;
      font-variant-numeric: tabular-nums;
    }

    .report-chart-box {
      background-color: var(--surface-visual);
      box-shadow: var(--ring-subtle);
      border-radius: 14px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .report-chart-caption {
      font-size: 0.75rem;
      font-weight: 700;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 6px;
    }

    .r-bar-row {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .r-bar-meta {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 12px;
      font-size: 0.85rem;
    }

    .r-bar-label {
      color: var(--text-primary);
      font-weight: 500;
    }

    .r-bar-val {
      color: var(--text-soft);
      font-weight: 700;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .r-bar-track {
      width: 100%;
      height: 10px;
      background-color: var(--surface-card);
      box-shadow: var(--ring-subtle);
      border-radius: 999px;
      overflow: hidden;
    }

    .r-bar-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 450ms var(--ease-out-expo);
    }

    .r-bar-fill.teal { background-color: #2E8B7A; }
    .r-bar-fill.blue { background-color: #3B73B9; }
    .r-bar-fill.amber { background-color: #B8652B; }
    .r-bar-fill.crimson { background-color: #B83A4B; }

    .report-conclusion {
      background-color: var(--surface-elevated);
      box-shadow: var(--ring-subtle);
      border-left: 3px solid var(--accent-good);
      border-radius: 12px;
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .report-conclusion-label {
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--accent-good);
    }

    .report-conclusion p {
      font-size: 0.9rem;
      color: var(--text-primary);
      max-width: none;
    }

    .report-bullet-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .report-bullet-list li {
      padding: 12px 14px;
      background-color: var(--surface-visual);
      box-shadow: var(--ring-subtle);
      border-radius: 10px;
      font-size: 0.9rem;
      color: var(--text-primary);
    }

    .report-bullet-list li strong {
      color: var(--text-soft);
    }

    .report-summary-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: var(--sp-2);
    }

    @media (min-width: 720px) {
      .report-summary-grid { grid-template-columns: repeat(2, 1fr); }
    }

    .report-summary-item {
      background-color: var(--surface-visual);
      box-shadow: var(--ring-subtle);
      border-radius: 12px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .report-summary-item h4 {
      font-family: var(--font-sans);
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .report-summary-item p {
      font-size: 0.875rem;
      color: var(--text-soft);
      max-width: none;
    }

    /* Painel Lateral de Preferências */
    .a11y-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.65);
      backdrop-filter: blur(4px);
      z-index: 300;
      display: none;
    }

    .a11y-backdrop.open { display: block; }

    .a11y-drawer {
      position: fixed;
      top: 0;
      right: 0;
      width: 100%;
      max-width: 360px;
      height: 100vh;
      background-color: var(--surface-card);
      box-shadow: inset 1px 0 0 0 var(--divider-line), -16px 0 40px rgba(0, 0, 0, 0.6);
      z-index: 310;
      padding: var(--sp-3);
      display: none;
      flex-direction: column;
      justify-content: space-between;
      overflow-y: auto;
    }

    .a11y-drawer.open {
      display: flex;
      animation: cardEnter 200ms var(--ease-out-expo) both;
    }

    .a11y-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-bottom: var(--sp-2);
      border-bottom: 1px solid var(--divider-line);
      margin-bottom: var(--sp-3);
    }

    .a11y-group { margin-bottom: var(--sp-3); }

    .a11y-label {
      display: block;
      font-size: 0.875rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 8px;
    }

    .a11y-options {
      display: flex;
      flex-wrap: wrap;
      gap: var(--sp-1);
    }

    /* Hero */
    .hero { background: var(--hero-bg); }
    .hero-content { position: relative; z-index: 1; }

    .hero-title {
      font-size: clamp(1.8rem, 4vw, 2.85rem);
      line-height: 1.15;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      max-width: 720px;
      margin-bottom: var(--sp-1);
    }

    .hero-lead {
      font-size: 1rem;
      color: var(--text-soft);
      margin-bottom: var(--sp-3);
    }

    .search-box {
      position: relative;
      max-width: 600px;
      margin-bottom: var(--sp-2);
    }

    .search-input {
      width: 100%;
      height: 50px;
      background-color: var(--surface-card);
      border: none;
      box-shadow: var(--shadow-card);
      border-radius: 999px;
      padding: 0 20px 0 46px;
      font-family: var(--font-sans);
      font-size: 0.9375rem;
      color: var(--text-primary);
      outline: none;
    }

    .search-input::placeholder { color: var(--text-muted); }

    .search-input:focus {
      box-shadow: var(--ring-hover), var(--ring-top-highlight), 0 8px 24px -4px rgba(0, 0, 0, 0.65);
    }

    .search-icon {
      position: absolute;
      left: 16px;
      top: 50%;
      transform: translateY(-50%);
      color: var(--text-soft);
      pointer-events: none;
    }

    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: var(--sp-1);
      margin-bottom: var(--sp-3);
    }

    .bins-legend {
      display: flex;
      flex-wrap: wrap;
      gap: var(--sp-2);
      padding: 12px 16px;
      background-color: var(--surface-card);
      box-shadow: var(--shadow-card);
      border-radius: 16px;
      margin-bottom: var(--sp-4);
    }

    .bin-tag {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.8125rem;
      color: var(--text-soft);
    }

    .bin-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.35);
      flex-shrink: 0;
    }

    @keyframes cardEnter {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Cards de Materiais */
    .materials-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: var(--sp-2);
    }

    @media (min-width: 768px) {
      .materials-grid { grid-template-columns: repeat(2, 1fr); gap: var(--sp-3); }
    }

    @media (min-width: 1024px) {
      .materials-grid { grid-template-columns: repeat(3, 1fr); }
    }

    .material-card {
      background-color: var(--surface-card);
      box-shadow: var(--shadow-card);
      border-radius: 16px;
      padding: var(--sp-3);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: var(--sp-2);
      animation: cardEnter 220ms var(--ease-out-expo) both;
    }

    .card-header {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: var(--sp-1);
      border-bottom: 1px solid var(--divider-line);
      padding-bottom: 12px;
    }

    .card-title { font-size: 1.15rem; color: var(--text-primary); line-height: 1.3; }

    .badge-reusable {
      font-size: 0.7rem;
      font-weight: 700;
      color: var(--accent-good);
      box-shadow: inset 0 0 0 1px var(--accent-good);
      padding: 3px 9px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .badge-discard {
      font-size: 0.7rem;
      font-weight: 700;
      color: var(--text-soft);
      box-shadow: var(--ring-subtle);
      padding: 3px 9px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .qa-list { display: flex; flex-direction: column; gap: 12px; }

    .qa-item-label {
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-muted);
      display: block;
    }

    .qa-item-text { font-size: 0.9rem; color: var(--text-primary); }

    .card-footer-bin {
      display: flex;
      align-items: center;
      gap: 8px;
      padding-top: 12px;
      border-top: 1px solid var(--divider-line);
      font-size: 0.8125rem;
      color: var(--text-soft);
    }

    /* Mapa */
    .map-layout {
      display: grid;
      grid-template-columns: 1fr;
      gap: var(--sp-3);
    }

    @media (min-width: 960px) {
      .map-layout { grid-template-columns: 1.25fr 0.75fr; align-items: start; }
    }

    .blueprint-wrapper {
      background-color: var(--surface-card);
      box-shadow: var(--shadow-card);
      border-radius: 16px;
      padding: var(--sp-2);
    }

    @media (min-width: 768px) {
      .blueprint-wrapper { padding: var(--sp-3); }
    }

    .blueprint-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: var(--sp-1);
      margin-bottom: var(--sp-2);
    }

    .blueprint-caption { font-size: 0.8125rem; color: var(--text-muted); }
    .blueprint-svg { width: 100%; height: auto; display: block; }

    .room-node { cursor: pointer; }
    .room-node rect {
      fill: var(--bg-main);
      stroke: var(--divider-line);
      stroke-width: 1.5;
    }
    .room-node.selected rect {
      fill: var(--surface-elevated);
      stroke: var(--text-primary);
      stroke-width: 2;
    }
    .room-node text {
      fill: var(--text-primary);
      font-family: 'DM Sans', sans-serif;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 0.03em;
      pointer-events: none;
    }
    .room-node .room-sub { fill: var(--text-soft); font-size: 8.5px; font-weight: 400; }

    .room-detail-panel {
      background-color: var(--surface-elevated);
      box-shadow: var(--shadow-card);
      border-radius: 16px;
      padding: var(--sp-3);
      display: flex;
      flex-direction: column;
      gap: var(--sp-2);
    }

    .sector-pills {
      display: flex;
      flex-wrap: wrap;
      gap: var(--sp-1);
      margin-bottom: var(--sp-3);
    }

    .collector-list { list-style: none; display: flex; flex-direction: column; gap: var(--sp-1); }
    .collector-list li {
      padding: 12px 14px;
      background-color: var(--surface-card);
      box-shadow: var(--ring-subtle);
      border-radius: 8px;
      font-size: 0.9rem;
    }

    .nr-tag {
      display: inline-block;
      font-size: 0.7rem;
      color: var(--text-muted);
      box-shadow: var(--ring-subtle);
      border-radius: 4px;
      padding: 2px 6px;
      margin-right: 4px;
    }

    /* Ideias */
    .tabs-bar { display: flex; flex-wrap: wrap; gap: var(--sp-1); margin-bottom: var(--sp-3); }
    .ideas-grid { display: grid; grid-template-columns: 1fr; gap: var(--sp-3); }
    @media (min-width: 768px) { .ideas-grid { grid-template-columns: repeat(2, 1fr); } }

    .idea-card {
      background-color: var(--surface-card);
      box-shadow: var(--shadow-card);
      border-radius: 16px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .idea-visual {
      width: 100%;
      height: 140px;
      background-color: var(--surface-visual);
      border-bottom: 1px solid var(--divider-line);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: var(--sp-2);
      position: relative;
    }

    .idea-visual-badge {
      position: absolute;
      top: 12px;
      left: 12px;
      font-size: 0.7rem;
      font-weight: 700;
      color: var(--text-soft);
      background-color: var(--surface-card);
      box-shadow: var(--shadow-pill);
      padding: 3px 10px;
      border-radius: 999px;
    }

    .idea-body { padding: var(--sp-3); display: flex; flex-direction: column; gap: 12px; flex: 1; }
    .idea-steps { list-style: none; display: flex; flex-direction: column; gap: 6px; padding-top: 12px; border-top: 1px solid var(--divider-line); }
    .idea-steps li { font-size: 0.875rem; color: var(--text-soft); }

    /* FAQ */
    .faq-list { display: flex; flex-direction: column; gap: var(--sp-2); max-width: 780px; }
    .faq-item { background-color: var(--surface-card); box-shadow: var(--shadow-card); border-radius: 16px; overflow: hidden; }
    .faq-summary {
      list-style: none;
      padding: 18px 20px;
      font-size: 1rem;
      font-weight: 500;
      color: var(--text-primary);
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--sp-2);
    }
    .faq-summary::-webkit-details-marker { display: none; }
    .faq-icon { flex-shrink: 0; transition: transform 180ms var(--ease-out-expo); color: var(--text-soft); }
    .faq-item[open] .faq-icon { transform: rotate(45deg); }
    .faq-answer { padding: 12px 20px 18px 20px; color: var(--text-soft); font-size: 0.9rem; border-top: 1px solid var(--divider-line); }

    /* Rodapé */
    .footer { background-color: var(--bg-main); padding-top: var(--sp-6); padding-bottom: var(--sp-6); }
    .footer-grid { display: grid; grid-template-columns: 1fr; gap: var(--sp-3); padding-bottom: var(--sp-4); border-bottom: 1px solid var(--divider-line); }
    @media (min-width: 768px) { .footer-grid { grid-template-columns: 1.4fr 1fr 1fr; } }
    .footer-links { list-style: none; display: flex; flex-direction: column; gap: 6px; }
    .footer-links a, .footer-links button {
      color: var(--text-muted);
      text-decoration: none;
      background: none;
      border: none;
      font-family: var(--font-sans);
      font-size: 0.875rem;
      cursor: pointer;
      text-align: left;
    }
    .footer-bottom { padding-top: var(--sp-3); display: flex; flex-direction: column; gap: 6px; font-size: 0.8125rem; color: var(--text-muted); }
    @media (min-width: 768px) { .footer-bottom { flex-direction: row; justify-content: space-between; align-items: center; } }
    .empty-state { grid-column: 1 / -1; padding: var(--sp-3); background-color: var(--surface-card); box-shadow: var(--shadow-card); border-radius: 16px; }
  </style>
</head>
<body>

  <!-- NAVBAR -->
  <header class="navbar">
    <div class="container navbar-inner">
      <a href="#topo" class="brand-logo" aria-label="SUSTENTASESI Início">
        <span class="brand-mark" aria-hidden="true">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
            <path d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z"/>
          </svg>
        </span>
        SUSTENTASESI
      </a>

      <nav class="nav-links" aria-label="Navegação Principal">
        <a href="#guia-rapido">GUIA</a>
        <a href="#mapa-coleta">MAPA</a>
        <a href="#ideias-processos">IDEIAS</a>
        <a href="#faq-oficinas">FAQ</a>
        <button type="button" class="nav-tab-btn" id="openReportNavBtn">RELATÓRIO</button>
        <button type="button" class="nav-tab-btn" id="openGamesNavBtn">JOGOS</button>
      </nav>

      <div class="nav-actions">
        <button type="button" id="openReportMobileBtn" class="btn-pill-secondary mobile-games-trigger" aria-label="Abrir relatório">
          <span>Relatório</span>
        </button>

        <button type="button" id="openGamesMobileBtn" class="btn-pill-secondary mobile-games-trigger" aria-label="Abrir jogos">
          <span>Jogos</span>
        </button>

        <button type="button" id="openA11yBtn" class="btn-pill-secondary" aria-label="Preferências e acessibilidade">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
            <circle cx="12" cy="12" r="3"></circle>
            <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
          </svg>
          <span class="btn-label-desktop">Ajustes</span>
        </button>

        <a href="#mapa-coleta" class="btn-pill-primary">Mapa de Coleta</a>
      </div>
    </div>
  </header>

  
  <!-- ABA RELATÓRIO FINAL — PESQUISA DE RECICLAGEM E REAPROVEITAMENTO -->
  <div class="report-overlay" id="reportOverlay" role="dialog" aria-modal="true" aria-labelledby="reportOverlayTitle">
    <div class="games-topbar">
      <button type="button" id="backFromReportBtn" class="btn-pill-secondary">← Voltar</button>
      <span class="games-topbar-title" id="reportOverlayTitle">RELATÓRIO DA PESQUISA</span>
      <div style="width: 78px;"></div>
    </div>

    <div class="report-stage" id="reportStage">
      <div class="report-container">

        <!-- Cabeçalho do Relatório -->
        <div class="report-hero-card">
          <span class="eyebrow">ETAPA 1 • SITUAÇÃO DE APRENDIZAGEM</span>
          <h2 class="section-title" style="margin-bottom: 4px;">
            Relatório Final — Pesquisa de Reciclagem e Reaproveitamento de Materiais
          </h2>
          <p class="qa-item-text" style="color: var(--text-soft); max-width: none;">
            Levantamento realizado em <strong>02/12/2026</strong> com <strong>8 estudantes</strong> entrevistados via formulário <em>Pesquisa: Reciclagem e Reaproveitamento de Materiais — Escola SENAI</em>. O objetivo é mapear os materiais que mais sobram nas aulas práticas, identificar gargalos no descarte e definir prioridades de conteúdo e funcionalidades para o site da escola.
          </p>
          <div class="report-meta-row">
            <span class="report-meta-pill">Autores: Luigi, Gustavo e João H.</span>
            <span class="report-meta-pill">Amostra: N = 8 respondentes</span>
            <span class="report-meta-pill">Data: 02/12/2026</span>
            <span class="report-meta-pill">SENAI Pomerode</span>
          </div>
        </div>

        <!-- Índice Rápido -->
        <nav class="report-toc" aria-label="Navegação do relatório">
          <button type="button" class="btn-pill-secondary active" data-rfilter="todos">Todos os Tópicos</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="t1">1. Materiais</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="t2">2. Destino</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="t3">3. Pontos de Coleta</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="t4">4. Dificuldades</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="t5">5. Dúvidas Específicas</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="t6">6. Recursos Úteis</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="t7">7. Ideias de Reuso</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="t8">8. Acessibilidade</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="geral">Conclusão Geral</button>
          <button type="button" class="btn-pill-secondary" data-rfilter="renato">Notas Prof. Renato</button>
        </nav>

        <!-- TÓPICO 1 -->
        <article class="report-topic-card" data-rtopic="t1">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Tópico 1 — Materiais que costumam sobrar nas aulas práticas</h3>
            <span class="report-topic-badge">Múltipla seleção • N = 8</span>
          </div>

          <div class="report-table-wrap">
            <table class="report-table">
              <thead>
                <tr>
                  <th>Material Mapeado</th>
                  <th class="num">Frequência Absoluta</th>
                  <th class="num">Percentual (%)</th>
                </tr>
              </thead>
              <tbody>
                <tr><td>Plástico (embalagens, tubos, peças)</td><td class="num">7 respostas</td><td class="num">87,5%</td></tr>
                <tr><td>Papel e papelão</td><td class="num">2 respostas</td><td class="num">25,0%</td></tr>
                <tr><td>Madeira (retalhos, chapas)</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
                <tr><td>Metal (chapas, cavacos, parafusos, retalhos)</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
                <tr><td>Fios e cabos</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
                <tr><td>Não sei informar</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
                <tr><td>Outro (campo livre preenchido)</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
              </tbody>
            </table>
          </div>

          <div class="report-chart-box">
            <div class="report-chart-caption">
              <span>Gráfico 1 — Materiais que costumam sobrar nas aulas práticas</span>
              <span>% sobre o total de alunos</span>
            </div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Plástico (embalagens, tubos, peças)</span><span class="r-bar-val">7 (87,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 87.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Papel e papelão</span><span class="r-bar-val">2 (25,0%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 25%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Madeira (retalhos, chapas)</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 12.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Metal (chapas, cavacos, parafusos, retalhos)</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 12.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Fios e cabos</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 12.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Não sei informar</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 12.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Outro (nome inserido no campo)</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 12.5%;"></div></div></div>
          </div>

          <div class="report-conclusion">
            <span class="report-conclusion-label">Conclusão do Tópico 1</span>
            <p>
              O plástico é de longe o resíduo mais recorrente nas aulas práticas da turma entrevistada (presente em 87,5% das respostas), seguido por papel e papelão (25,0%). Madeira, metal e fios/cabos aparecem com menor frequência (12,5% cada), mas ainda exigem tratamento específico. Para o site, a página inicial e o guia de busca devem dar prioridade máxima ao plástico e ao papelão, sem deixar de contemplar os demais materiais das oficinas.
            </p>
          </div>
        </article>

        <!-- TÓPICO 2 -->
        <article class="report-topic-card" data-rtopic="t2">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Tópico 2 — Destino do material na última aula prática</h3>
            <span class="report-topic-badge">Escolha única • N = 8</span>
          </div>

          <div class="report-table-wrap">
            <table class="report-table">
              <thead>
                <tr>
                  <th>Destino Informado</th>
                  <th class="num">Frequência Absoluta</th>
                  <th class="num">Percentual (%)</th>
                </tr>
              </thead>
              <tbody>
                <tr><td>Foi reaproveitado na própria atividade</td><td class="num">4 respostas</td><td class="num">50,0%</td></tr>
                <tr><td>Foi guardado para outra aula</td><td class="num">2 respostas</td><td class="num">25,0%</td></tr>
                <tr><td>Foi separado para reciclagem</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
                <tr><td>Foi colocado no lixo comum</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
              </tbody>
            </table>
          </div>

          <div class="report-chart-box">
            <div class="report-chart-caption">
              <span>Gráfico 2 — Destino do material na última aula prática</span>
              <span>Escolha única (N = 8)</span>
            </div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Foi reaproveitado na própria atividade</span><span class="r-bar-val">4 (50,0%)</span></div><div class="r-bar-track"><div class="r-bar-fill blue" style="width: 50%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Foi guardado para outra aula</span><span class="r-bar-val">2 (25,0%)</span></div><div class="r-bar-track"><div class="r-bar-fill blue" style="width: 25%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Foi separado para reciclagem</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill blue" style="width: 12.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Foi colocado no lixo comum</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill blue" style="width: 12.5%;"></div></div></div>
          </div>

          <div class="report-conclusion">
            <span class="report-conclusion-label">Conclusão do Tópico 2</span>
            <p>
              Há uma predisposição positiva ao reuso dentro da própria oficina (75,0% somando reaproveitamento imediato e guarda para outra aula), mas apenas 12,5% efetivamente separaram sobras para reciclagem e outros 12,5% descartaram no lixo comum. Isso mostra que o site precisa consolidar o hábito de reaproveitamento e, ao mesmo tempo, reduzir o descarte no lixo comum oferecendo orientação rápida de triagem e encaminhamento para coleta seletiva.
            </p>
          </div>
        </article>

        <!-- TÓPICO 3 -->
        <article class="report-topic-card" data-rtopic="t3">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Tópico 3 — Conhecimento dos pontos de coleta seletiva e armazenamento</h3>
            <span class="report-topic-badge">Escolha única • N = 8</span>
          </div>

          <div class="report-table-wrap">
            <table class="report-table">
              <thead>
                <tr>
                  <th>Nível de Conhecimento</th>
                  <th class="num">Frequência Absoluta</th>
                  <th class="num">Percentual (%)</th>
                </tr>
              </thead>
              <tbody>
                <tr><td>Conheço apenas alguns pontos</td><td class="num">6 respostas</td><td class="num">75,0%</td></tr>
                <tr><td>Sim, conheço todos os pontos</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
                <tr><td>Não tenho certeza de onde ficam</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
              </tbody>
            </table>
          </div>

          <div class="report-chart-box">
            <div class="report-chart-caption">
              <span>Gráfico 3 — Conhecimento dos pontos de coleta e armazenamento</span>
              <span>Escolha única (N = 8)</span>
            </div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Conheço apenas alguns pontos</span><span class="r-bar-val">6 (75,0%)</span></div><div class="r-bar-track"><div class="r-bar-fill amber" style="width: 75%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Sim, conheço todos os pontos</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill amber" style="width: 12.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Não tenho certeza de onde ficam</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill amber" style="width: 12.5%;"></div></div></div>
          </div>

          <div class="report-conclusion">
            <span class="report-conclusion-label">Conclusão do Tópico 3</span>
            <p>
              Apenas 1 em cada 8 alunos (12,5%) conhece todos os pontos de coleta e armazenamento da escola, enquanto 87,5% têm conhecimento apenas parcial ou incerto. Mesmo que o aluno queira separar corretamente, a falta de visibilidade dos pontos trava o processo. O site deve incluir um mapa ou guia visual direto com a localização dos coletores e locais de guarda em cada bloco ou oficina.
            </p>
          </div>
        </article>

        <!-- TÓPICO 4 -->
        <article class="report-topic-card" data-rtopic="t4">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Tópico 4 — Maior dificuldade ao decidir o destino da sobra</h3>
            <span class="report-topic-badge">Escolha única • N = 8</span>
          </div>

          <div class="report-table-wrap">
            <table class="report-table">
              <thead>
                <tr>
                  <th>Dificuldade Principal</th>
                  <th class="num">Frequência Absoluta</th>
                  <th class="num">Percentual (%)</th>
                </tr>
              </thead>
              <tbody>
                <tr><td>Não saber se o material pode ser reutilizado ou se vai para reciclagem</td><td class="num">4 respostas</td><td class="num">50,0%</td></tr>
                <tr><td>Não saber como limpar ou preparar o material antes de reciclar</td><td class="num">2 respostas</td><td class="num">25,0%</td></tr>
                <tr><td>Falta de tempo ou de orientação rápida durante a aula</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
                <tr><td>Não saber em qual coletor ou lixeira descartar</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
              </tbody>
            </table>
          </div>

          <div class="report-chart-box">
            <div class="report-chart-caption">
              <span>Gráfico 4 — Maior dificuldade ao decidir o destino da sobra</span>
              <span>Escolha única (N = 8)</span>
            </div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Dúvida entre reutilizar ou reciclar</span><span class="r-bar-val">4 (50,0%)</span></div><div class="r-bar-track"><div class="r-bar-fill crimson" style="width: 50%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Como limpar ou preparar para reciclar</span><span class="r-bar-val">2 (25,0%)</span></div><div class="r-bar-track"><div class="r-bar-fill crimson" style="width: 25%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Não saber em qual coletor descartar</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill crimson" style="width: 12.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Falta de tempo ou orientação rápida</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill crimson" style="width: 12.5%;"></div></div></div>
          </div>

          <div class="report-conclusion">
            <span class="report-conclusion-label">Conclusão do Tópico 4</span>
            <p>
              Metade dos entrevistados (50,0%) trava na decisão básica entre reutilizar ou reciclar, e outros 25,0% não sabem higienizar ou preparar o resíduo antes do descarte. O site não deve ser um texto longo e teórico: precisa funcionar como uma ferramenta de decisão rápida ("Reaproveitar ou Reciclar?") com regras simples de preparo e indicação exata do coletor.
            </p>
          </div>
        </article>

        <!-- TÓPICO 5 -->
        <article class="report-topic-card" data-rtopic="t5">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Tópico 5 — Dúvidas específicas sobre separação, reaproveitamento e descarte</h3>
            <span class="report-topic-badge">Respostas Abertas</span>
          </div>

          <ul class="report-bullet-list">
            <li><strong>Fios, cabos e eletrônicos (3 menções):</strong> Dúvidas diretas com termos como <em>"Fios e cabos"</em>, <em>"Cabos"</em> e <em>"Eletrônicos"</em>.</li>
            <li><strong>Materiais compostos ou embalagens metalizadas (2 menções):</strong> Casos como <em>"Material composto, onde tem plástico e metal por exemplo"</em> e <em>"Latas de salgadinho"</em>.</li>
            <li><strong>Contaminação por restos orgânicos (1 menção):</strong> Recipientes cujo material mudou de condição por restos orgânicos antes do consumo.</li>
            <li><strong>Critério geral de triagem (1 menção):</strong> Dúvida básica sobre <em>"Se ele pode ser reaproveitado ou descartado"</em>.</li>
          </ul>

          <div class="report-conclusion">
            <span class="report-conclusion-label">Conclusão do Tópico 5</span>
            <p>
              As dúvidas abertas concentram-se em três casos críticos que normalmente não são óbvios: resíduos eletroeletrônicos (fios, cabos e componentes), materiais multicamadas/compostos (plástico + metal, embalagens de salgadinho) e embalagens contaminadas com matéria orgânica. Esses três temas devem ganhar destaque na seção de Dúvidas Frequentes (FAQ) do site, com respostas objetivas sobre o que é reciclável, o que exige descarte especial e o que vai para rejeito.
            </p>
          </div>
        </article>

        <!-- TÓPICO 6 -->
        <article class="report-topic-card" data-rtopic="t6">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Tópico 6 — Recurso do site considerado mais útil nas oficinas</h3>
            <span class="report-topic-badge">Escolha única • N = 8</span>
          </div>

          <div class="report-table-wrap">
            <table class="report-table">
              <thead>
                <tr>
                  <th>Recurso Mais Útil</th>
                  <th class="num">Frequência Absoluta</th>
                  <th class="num">Percentual (%)</th>
                </tr>
              </thead>
              <tbody>
                <tr><td>Guia por material (com busca rápida)</td><td class="num">4 respostas</td><td class="num">50,0%</td></tr>
                <tr><td>Passo a passo de reaproveitamento nas oficinas</td><td class="num">2 respostas</td><td class="num">25,0%</td></tr>
                <tr><td>Indicação de pontos de coleta na escola</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
                <tr><td>Respostas a dúvidas frequentes</td><td class="num">1 resposta</td><td class="num">12,5%</td></tr>
              </tbody>
            </table>
          </div>

          <div class="report-chart-box">
            <div class="report-chart-caption">
              <span>Gráfico 6 — Recurso do site considerado mais útil nas oficinas</span>
              <span>Escolha única (N = 8)</span>
            </div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Guia por material (com busca rápida)</span><span class="r-bar-val">4 (50,0%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 50%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Passo a passo de reaproveitamento nas oficinas</span><span class="r-bar-val">2 (25,0%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 25%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Respostas a dúvidas frequentes</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 12.5%;"></div></div></div>
            <div class="r-bar-row"><div class="r-bar-meta"><span class="r-bar-label">Indicação de pontos de coleta na escola</span><span class="r-bar-val">1 (12,5%)</span></div><div class="r-bar-track"><div class="r-bar-fill teal" style="width: 12.5%;"></div></div></div>
          </div>

          <div class="report-conclusion">
            <span class="report-conclusion-label">Conclusão do Tópico 6</span>
            <p>
              A preferência clara é por um "Guia por material com busca rápida" (50,0%), seguido por tutoriais de "Passo a passo de reaproveitamento nas oficinas" (25,0%). Isso valida diretamente o requisito do projeto: a arquitetura principal do site deve girar em torno de uma barra de pesquisa e filtros por tipo de material (Plástico, Papelão, Madeira, Metal, Fios/Cabos), entregando em segundos a destinação e ideias práticas de uso.
            </p>
          </div>
        </article>

        <!-- TÓPICO 7 -->
        <article class="report-topic-card" data-rtopic="t7">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Tópico 7 — Ideias de reaproveitamento sugeridas pelos estudantes</h3>
            <span class="report-topic-badge">Sugestões da Turma</span>
          </div>

          <ul class="report-bullet-list">
            <li><strong>Reutilização de papelão para maquetes e trabalhos (5 menções):</strong> Recorrência expressiva com sugestões como <em>"Papelão para algumas maquetes"</em>, <em>"Papelão, para alguns trabalhos"</em>, <em>"Papelão"</em>, <em>"Papelão para maquetes"</em> e <em>"Papelão para alguns trabalhos"</em>.</li>
            <li><strong>Reaproveitamento técnico com polímeros (1 menção):</strong> Sugestão focada em <em>"Utilizando resíduos industriais com resina polimérica tentando um novo produto"</em>.</li>
          </ul>

          <div class="report-conclusion">
            <span class="report-conclusion-label">Conclusão do Tópico 7</span>
            <p>
              O papelão aparece como o material com maior apelo prático imediato entre os estudantes, especialmente para confecção de maquetes e trabalhos acadêmicos alinhado ao exemplo da própria Situação de Aprendizagem. Além disso, há interesse em projetos mais avançados com resíduos industriais e resina polimérica. O site deve incluir uma galeria ou seção de ideias dividida entre projetos rápidos (como maquetes e organizadores de oficina em papelão) e projetos técnicos de oficina.
            </p>
          </div>
        </article>

        <!-- TÓPICO 8 -->
        <article class="report-topic-card" data-rtopic="t8">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Tópico 8 — Recursos de acessibilidade e utilidade recomendados para o site</h3>
            <span class="report-topic-badge">Experiência Mobile</span>
          </div>

          <ul class="report-bullet-list">
            <li><strong>Reconhecimento ou busca visual por imagem (3 menções):</strong> Propostas como <em>"Busca por foto"</em>, <em>"Imagens"</em> e <em>"Tirar foto do negócio e aparecer lá se ele é descartável ou não"</em>.</li>
            <li><strong>Orientações visuais e práticas passo a passo (2 menções):</strong> Recomendações diretas de <em>"Como usar e como podemos reutilizar"</em> e <em>"Como usar, onde reciclar e como podemos reaproveitar"</em>.</li>
          </ul>

          <div class="report-conclusion">
            <span class="report-conclusion-label">Conclusão do Tópico 8</span>
            <p>
              Os alunos valorizam fortemente recursos visuais e de baixa fricção no celular, com destaque para a ideia de buscar ou identificar materiais por foto/imagens e instruções diretas ("como usar, onde reciclar e como reaproveitar"). Mesmo que uma busca automática por câmera dependa de recursos avançados na Etapa 2, o site deve usar fotos reais dos materiais e dos coletores da escola, ícones claros e fluxos visuais curtos para facilitar o acesso rápido no celular.
            </p>
          </div>
        </article>

        <!-- CONCLUSÃO GERAL -->
        <article class="report-topic-card" data-rtopic="geral">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Conclusão Geral e Resultados para o Desenvolvimento do Site</h3>
            <span class="report-topic-badge">Diretrizes do Projeto</span>
          </div>

          <div class="report-summary-grid">
            <div class="report-summary-item">
              <h4>1. Foco principal nos materiais críticos</h4>
              <p>Priorizar o Plástico (presente em 87,5% das sobras) e o Papelão (25,0% nas sobras e principal insumo sugerido para maquetes). Reservar áreas dedicadas para materiais de alta dúvida, como Fios/Cabos, Eletrônicos e Embalagens Compostas/Metalizadas.</p>
            </div>
            <div class="report-summary-item">
              <h4>2. Estrutura centrada na busca rápida</h4>
              <p>Implementar a funcionalidade de Guia por Material com barra de pesquisa instantânea e cards informativos simples. Cada card deve responder a três perguntas imediatas: "Posso reutilizar?", "Como preparar/higienizar?" e "Onde descartar?".</p>
            </div>
            <div class="report-summary-item">
              <h4>3. Mapeamento dos pontos de coleta</h4>
              <p>Criar um mapa interativo ou guia visual discriminado por bloco e oficina da Escola SENAI, resolvendo a falta de conhecimento apontada por 87,5% dos estudantes sobre a localização dos coletores e depósitos de material.</p>
            </div>
            <div class="report-summary-item">
              <h4>4. Design Mobile-First e apoio visual amplo</h4>
              <p>Desenvolver uma interface leve otimizada para smartphones, utilizando fotos reais de materiais, ícones instrutivos e uma seção detalhada de FAQ cobrindo casos de contaminação orgânica e descarte de eletrônicos.</p>
            </div>
          </div>
        </article>

        <!-- ANOTAÇÕES DO PROFESSOR RENATO -->
        <article class="report-topic-card" data-rtopic="renato">
          <div class="report-topic-header">
            <h3 class="report-topic-title">Anotações do Professor Renato</h3>
            <span class="report-topic-badge">Processos Industriais</span>
          </div>

          <div class="report-summary-grid">
            <div class="report-summary-item">
              <h4>1. A Injetora (Moldagem por Injeção)</h4>
              <p>O material é adicionado em um funil que segue para o molde selecionado e é injetado em alta pressão, fazendo assim o objeto de preferência como partes internas de automóveis, potes para ração de cachorro, canecas de plástico e entre outros.</p>
            </div>
            <div class="report-summary-item">
              <h4>2. Extrusora</h4>
              <p>Na máquina conforme ela é alimentada ela vai produzindo sem parar baseado na sua matriz programada, ela também pode ser usada para fazer filamento de impressora 3D, canos de PVC, perfis para janelas.</p>
            </div>
          </div>
        </article>

      </div>
    </div>
  </div>

  <!-- NOVA INTERFACE DA ABA JOGOS -->
  <div class="games-overlay" id="gamesOverlay" role="dialog" aria-modal="true" aria-labelledby="gamesOverlayTitle">
    <div class="games-topbar">
      <button type="button" id="backFromGamesBtn" class="btn-pill-secondary">← Voltar</button>
      <span class="games-topbar-title" id="gamesOverlayTitle">JOGOS</span>
      <div style="width: 78px;"></div>
    </div>

    <div class="games-stage">
      <!-- VITRINE DE JOGOS -->
      <div class="games-hub" id="gamesHub">
        <div class="games-cards-grid">
          <!-- JOGO 1 -->
          <button type="button" class="game-select-card" id="launchGame1Btn">
            <div class="game-card-header">
              <span class="game-card-name">Separação Rápida</span>
              <span class="game-card-tag">Jogar</span>
            </div>
            <div class="game-card-cover">
              <svg width="220" height="130" viewBox="0 0 220 130" fill="none" aria-hidden="true">
                <circle cx="52" cy="26" r="14" fill="rgba(255,255,255,0.12)" stroke="rgba(255,255,255,0.3)"/>
                <text x="52" y="31" text-anchor="middle" font-size="14">🧴</text>
                <circle cx="110" cy="18" r="14" fill="rgba(255,255,255,0.12)" stroke="rgba(255,255,255,0.3)"/>
                <text x="110" y="23" text-anchor="middle" font-size="14">📰</text>
                <circle cx="168" cy="30" r="14" fill="rgba(255,255,255,0.12)" stroke="rgba(255,255,255,0.3)"/>
                <text x="168" y="35" text-anchor="middle" font-size="14">🥫</text>

                <rect x="14" y="76" width="32" height="40" rx="6" fill="#2563eb"/>
                <rect x="54" y="76" width="32" height="40" rx="6" fill="#dc2626"/>
                <rect x="94" y="76" width="32" height="40" rx="6" fill="#eab308"/>
                <rect x="134" y="76" width="32" height="40" rx="6" fill="#16a34a"/>
                <rect x="174" y="76" width="32" height="40" rx="6" fill="#854d0e"/>
                <text x="110" y="101" text-anchor="middle" font-size="13" fill="#1e293b">♻️</text>
              </svg>
              <span class="game-card-cta">Clique para jogar</span>
            </div>
          </button>

          <!-- JOGO 2 -->
          <button type="button" class="game-select-card" id="launchGame2Btn">
            <div class="game-card-header">
              <span class="game-card-name">Memória Verde</span>
              <span class="game-card-tag">Jogar</span>
            </div>
            <div class="game-card-cover cover-mv">
              <svg width="220" height="130" viewBox="0 0 220 130" fill="none" aria-hidden="true">
                <rect x="28" y="20" width="66" height="88" rx="12" fill="rgba(22,163,74,0.28)" stroke="#4ade80" stroke-width="1.6"/>
                <circle cx="61" cy="64" r="18" fill="rgba(255,255,255,0.16)"/>
                <text x="61" y="70" text-anchor="middle" font-size="20">🌿</text>

                <rect x="126" y="20" width="66" height="88" rx="12" fill="rgba(255,255,255,0.92)" stroke="#38bdf8" stroke-width="1.6"/>
                <text x="159" y="62" text-anchor="middle" font-size="24">☀️</text>
                <text x="159" y="88" text-anchor="middle" font-size="10" font-weight="800" fill="#0f172a">SOLAR</text>
              </svg>
              <span class="game-card-cta">Clique para jogar</span>
            </div>
          </button>
        </div>
      </div>

      <!-- JOGO 1 NATIVO: SEPARAÇÃO RÁPIDA -->
      <div class="game-player-view" id="gamePlayerView">
        <div class="g-hud">
          <div class="g-hud-group">
            <div class="g-stat-box">
              <span class="g-stat-label">Pontos</span>
              <span class="g-stat-value" id="g-score">0</span>
            </div>
            <div class="g-stat-box">
              <span class="g-stat-label">Recorde</span>
              <span class="g-stat-value" id="g-highscore">0</span>
            </div>
            <span class="g-diff-pill" id="g-diff-badge">🌱 Fácil</span>
            <span class="g-combo-badge" id="g-combo">Combo x2!</span>
          </div>
          <div class="g-hud-group">
            <div class="g-lives" id="g-lives">
              <span class="g-heart">❤️</span>
              <span class="g-heart">❤️</span>
              <span class="g-heart">❤️</span>
              <span class="g-heart">❤️</span>
              <span class="g-heart">❤️</span>
            </div>
            <button type="button" class="g-icon-btn" id="g-pause-btn" title="Pausar">⏸️</button>
            <button type="button" class="g-icon-btn" id="g-mute-btn" title="Som">🔊</button>
          </div>
        </div>

        <div class="g-canvas-wrap" id="g-canvas-wrap">
          <div class="g-tip-banner" id="g-tip"></div>
          <canvas id="game-canvas"></canvas>
        </div>

        <div class="g-controls" id="g-controls">
          <button type="button" class="g-bin-btn selected" data-type="papel"><span>📄</span><span>Papel</span></button>
          <button type="button" class="g-bin-btn" data-type="plastico"><span>🧴</span><span>Plástico</span></button>
          <button type="button" class="g-bin-btn" data-type="metal"><span>🥫</span><span>Metal</span></button>
          <button type="button" class="g-bin-btn" data-type="vidro"><span>🍾</span><span>Vidro</span></button>
          <button type="button" class="g-bin-btn" data-type="organico"><span>🍌</span><span>Orgânico</span></button>
        </div>

        <!-- Menu Inicial do Jogo 1 -->
        <div class="g-overlay" id="g-start-screen">
          <div class="g-modal">
            <h2 class="g-title">♻️ Separação Rápida</h2>
            <p class="g-sub">Apare os resíduos na lixeira da cor certa!</p>

            <div class="g-diff-grid">
              <button type="button" class="g-diff-btn selected" data-diff="facil">
                <span class="g-diff-name">🌱 Fácil</span>
                <span class="g-diff-desc">1 objeto • Lento</span>
              </button>
              <button type="button" class="g-diff-btn" data-diff="medio">
                <span class="g-diff-name">⚡ Médio</span>
                <span class="g-diff-desc">Até 2 objetos</span>
              </button>
              <button type="button" class="g-diff-btn" data-diff="dificil">
                <span class="g-diff-name">🔥 Difícil</span>
                <span class="g-diff-desc">2 objetos • Rápido</span>
              </button>
              <button type="button" class="g-diff-btn" data-diff="extremo">
                <span class="g-diff-name">💀 Extremo</span>
                <span class="g-diff-desc">2 a 3 objetos</span>
              </button>
            </div>

            <div class="g-legend">
              <div class="g-legend-row"><span class="g-dot" style="background:#2563eb;">1</span><span><b>Azul:</b> Papel e papelão</span></div>
              <div class="g-legend-row"><span class="g-dot" style="background:#dc2626;">2</span><span><b>Vermelho:</b> Plástico</span></div>
              <div class="g-legend-row"><span class="g-dot" style="background:#eab308;color:#1e293b;">3</span><span><b>Amarelo:</b> Metal</span></div>
              <div class="g-legend-row"><span class="g-dot" style="background:#16a34a;">4</span><span><b>Verde:</b> Vidro</span></div>
              <div class="g-legend-row"><span class="g-dot" style="background:#854d0e;">5</span><span><b>Marrom:</b> Orgânico</span></div>
            </div>

            <button type="button" class="g-primary-btn" id="g-start-btn">▶ Começar</button>
          </div>
        </div>

        <!-- Tela Fim de Jogo 1 -->
        <div class="g-overlay hidden" id="g-gameover-screen">
          <div class="g-modal">
            <h2 class="g-title">Fim de Jogo! 🌍</h2>
            <div class="g-stats-grid">
              <div class="g-go-box">
                <div class="g-stat-label">Pontos</div>
                <div class="g-go-val" id="g-final-score">0</div>
              </div>
              <div class="g-go-box">
                <div class="g-stat-label">Recorde</div>
                <div class="g-go-val" id="g-final-high">0</div>
              </div>
            </div>
            <button type="button" class="g-primary-btn" id="g-restart-btn">🔄 Jogar de Novo</button>
            <button type="button" class="g-secondary-btn" id="g-go-menu-btn">⚙️ Dificuldade</button>
          </div>
        </div>

        <!-- Tela Pausa Jogo 1 -->
        <div class="g-overlay hidden" id="g-pause-screen">
          <div class="g-modal">
            <h2 class="g-title">⏸️ Pausado</h2>
            <button type="button" class="g-primary-btn" id="g-resume-btn">▶ Continuar</button>
            <button type="button" class="g-secondary-btn" id="g-pause-menu-btn">⚙️ Menu</button>
          </div>
        </div>
      </div>

      <!-- JOGO 2 NATIVO: MEMÓRIA VERDE -->
      <div class="mv-player-view" id="game2PlayerView">
        <header class="mv-hud">
          <div class="mv-hud-group">
            <div class="mv-stat-pill">
              <span class="mv-stat-label">Pares</span>
              <span class="mv-stat-val" id="mv-pairs-display">0/8</span>
            </div>
            <div class="mv-stat-pill">
              <span class="mv-stat-label">Jogadas</span>
              <span class="mv-stat-val" id="mv-moves-display">0</span>
            </div>
            <div class="mv-stat-pill">
              <span class="mv-stat-label">Tempo</span>
              <span class="mv-stat-val" id="mv-time-display">00:00</span>
            </div>
            <span class="mv-diff-badge" id="mv-hud-diff-badge">🌱 Fácil</span>
            <span class="mv-combo-pill" id="mv-combo-pill">Combo x2!</span>
          </div>

          <div class="mv-hud-group">
            <button type="button" class="mv-action-btn peek-ready" id="mv-peek-btn" title="Revelar cartas rapidamente (1 uso por partida)">
              👁️ Espiar
            </button>
            <button type="button" class="mv-action-btn" id="mv-restart-hud-btn" title="Reiniciar Partida">🔄</button>
            <button type="button" class="mv-action-btn" id="mv-menu-hud-btn" title="Voltar ao Menu">🏠</button>
            <button type="button" class="mv-action-btn" id="mv-mute-btn" title="Som Ligado/Desligado">🔊</button>
          </div>
        </header>

        <div class="mv-board-wrapper">
          <div class="mv-cards-grid grid-facil" id="mv-cards-grid"></div>
        </div>

        <footer class="mv-eco-footer">
          <div class="mv-eco-tip-box" id="mv-eco-tip-box">
            🌿 <strong>Dica:</strong> Clique em duas cartas para encontrar os pares sustentáveis e desbloquear curiosidades ecológicas!
          </div>
        </footer>

        <!-- Tela Inicial Jogo 2 -->
        <div class="mv-overlay-screen" id="mv-start-screen">
          <div class="mv-modal-card">
            <h2 class="mv-game-title">🌿 Memória Verde</h2>
            <p class="mv-subtitle">Encontre todos os pares de ações e tecnologias sustentáveis com o menor número de jogadas!</p>

            <div class="mv-difficulty-section">
              <div class="mv-section-label">Escolha o Tamanho do Tabuleiro</div>
              <div class="mv-difficulty-grid">
                <button type="button" class="mv-diff-btn selected" data-mv-diff="facil">
                  <span class="mv-diff-name">🌱 Fácil</span>
                  <span class="mv-diff-desc">16 cartas (8 pares)</span>
                </button>
                <button type="button" class="mv-diff-btn" data-mv-diff="medio">
                  <span class="mv-diff-name">⚡ Médio</span>
                  <span class="mv-diff-desc">20 cartas (10 pares)</span>
                </button>
                <button type="button" class="mv-diff-btn" data-mv-diff="dificil">
                  <span class="mv-diff-name">🔥 Difícil</span>
                  <span class="mv-diff-desc">24 cartas (12 pares)</span>
                </button>
              </div>
            </div>

            <div class="mv-rules-box">
              <div>🔀 <strong>Embaralhamento Real:</strong> Antes de virar, as cartas são embaralhadas no tabuleiro a cada nova partida.</div>
              <div>👀 <strong>Memorização Rápida:</strong> Em seguida, todas as cartas são exibidas por 1,5 segundo para ajudar você a começar!</div>
              <div>🔥 <strong>Sequência de Acertos:</strong> Acertar pares seguidos ativa o multiplicador de combo e rende mais pontos.</div>
              <div>👁️ <strong>Botão Espiar:</strong> Você tem 1 chance por partida para revelar o tabuleiro novamente se precisar.</div>
            </div>

            <button type="button" class="mv-primary-btn" id="mv-start-btn">▶ Iniciar Jogo da Memória</button>
          </div>
        </div>

        <!-- Tela de Vitória Jogo 2 -->
        <div class="mv-overlay-screen hidden" id="mv-victory-screen">
          <div class="mv-modal-card">
            <h2 class="mv-game-title" style="font-size: 1.95rem;">Parabéns! 🌍✨</h2>
            <p class="mv-subtitle">Você completou todos os pares sustentáveis!</p>

            <div class="mv-stars-row" id="mv-victory-stars">⭐⭐⭐</div>
            <div id="mv-new-record-tag" class="mv-new-record-tag" style="display: none;">🏆 Novo Recorde de Eficiência!</div>

            <div class="mv-victory-stats">
              <div class="mv-v-stat">
                <div class="mv-stat-label">Jogadas</div>
                <div class="mv-v-stat-val" id="mv-final-moves">0</div>
              </div>
              <div class="mv-v-stat">
                <div class="mv-stat-label">Tempo</div>
                <div class="mv-v-stat-val" id="mv-final-time">00:00</div>
              </div>
              <div class="mv-v-stat">
                <div class="mv-stat-label">Recorde</div>
                <div class="mv-v-stat-val" id="mv-final-record">--</div>
              </div>
            </div>

            <button type="button" class="mv-primary-btn" id="mv-play-again-btn">🔄 Jogar Novamente</button>
            <button type="button" class="mv-secondary-btn" id="mv-change-diff-btn">⚙️ Mudar Dificuldade</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- PAINEL DE PREFERÊNCIAS E ACESSIBILIDADE -->
  <div class="a11y-backdrop" id="a11yBackdrop"></div>
  <aside class="a11y-drawer" id="a11yDrawer" role="dialog" aria-modal="true" aria-labelledby="a11yTitle">
    <div>
      <div class="a11y-header">
        <h2 class="card-title" id="a11yTitle">Ajustes de Tela</h2>
        <button type="button" id="closeA11yBtn" class="btn-pill-secondary">Fechar</button>
      </div>

      <div class="a11y-group">
        <span class="a11y-label">Tema</span>
        <div class="a11y-options">
          <button type="button" class="btn-pill-secondary active" data-pref-theme="dark">Escuro</button>
          <button type="button" class="btn-pill-secondary" data-pref-theme="light">Claro</button>
        </div>
      </div>

      <div class="a11y-group">
        <span class="a11y-label">Tamanho da Letra</span>
        <div class="a11y-options">
          <button type="button" class="btn-pill-secondary active" data-pref-size="16px">Normal</button>
          <button type="button" class="btn-pill-secondary" data-pref-size="18px">Médio</button>
          <button type="button" class="btn-pill-secondary" data-pref-size="20px">Grande</button>
        </div>
      </div>

      <div class="a11y-group">
        <span class="a11y-label">Contraste</span>
        <div class="a11y-options">
          <button type="button" class="btn-pill-secondary active" data-pref-contrast="normal">Padrão</button>
          <button type="button" class="btn-pill-secondary" data-pref-contrast="high">Alto</button>
        </div>
      </div>

      <div class="a11y-group">
        <span class="a11y-label">Espaçamento</span>
        <div class="a11y-options">
          <button type="button" class="btn-pill-secondary active" data-pref-spacing="normal">Normal</button>
          <button type="button" class="btn-pill-secondary" data-pref-spacing="wide">Amplo</button>
        </div>
      </div>

      <div class="a11y-group">
        <span class="a11y-label">Animações</span>
        <div class="a11y-options">
          <button type="button" class="btn-pill-secondary active" data-pref-motion="normal">Ligadas</button>
          <button type="button" class="btn-pill-secondary" data-pref-motion="reduced">Desligadas</button>
        </div>
      </div>
    </div>

    <div style="padding-top: 16px; border-top: 1px solid var(--divider-line);">
      <button type="button" id="resetA11yBtn" class="btn-pill-secondary" style="width: 100%;">
        Restaurar Padrão
      </button>
    </div>
  </aside>

  <main id="topo">

    <!-- HERO + GUIA RÁPIDO -->
    <section id="guia-rapido" class="hero">
      <svg class="botanical-corner botanical-top-right" viewBox="0 0 240 240" fill="none" stroke="var(--svg-stroke)" stroke-width="1.2" aria-hidden="true">
        <path d="M240 10C180 40 140 95 120 170"/>
        <path d="M175 55C150 45 125 55 115 75C138 80 162 72 175 55Z"/>
        <path d="M150 98C122 92 98 108 92 132C116 132 138 118 150 98Z"/>
      </svg>

      <div class="container hero-content">
        <span class="eyebrow">SENAI POMERODE</span>

        <h1 class="hero-title">
          O que fazer com as sobras da aula
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" style="vertical-align: middle;" aria-hidden="true">
            <path d="M12 2L14 10L22 12L14 14L12 22L10 14L2 12L10 10L12 2Z"/>
          </svg>
        </h1>

        <p class="hero-lead">
          Busque o material para ver se dá para reutilizar, como limpar e onde descartar.
        </p>

        <div class="search-box">
          <svg class="search-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
            <circle cx="11" cy="11" r="8"></circle>
            <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
          </svg>
          <input
            type="search"
            id="materialSearch"
            class="search-input"
            placeholder="Buscar: plástico, papelão, fio, cavaco, salgadinho..."
            aria-label="Buscar material"
          >
        </div>

        <div class="filter-bar" role="group" aria-label="Filtrar por material">
          <button type="button" class="btn-pill-secondary active" data-filter="todos">Todos</button>
          <button type="button" class="btn-pill-secondary" data-filter="plastico">Plástico (87,5%)</button>
          <button type="button" class="btn-pill-secondary" data-filter="papel">Papel e Papelão (25%)</button>
          <button type="button" class="btn-pill-secondary" data-filter="eletronicos">Fios e Eletrônicos</button>
          <button type="button" class="btn-pill-secondary" data-filter="metal">Metal</button>
          <button type="button" class="btn-pill-secondary" data-filter="madeira">Madeira</button>
          <button type="button" class="btn-pill-secondary" data-filter="compostos">Metalizados</button>
        </div>

        <div class="bins-legend" aria-label="Cores das lixeiras">
          <span class="bin-tag"><span class="bin-dot" style="background-color: var(--bin-red);"></span>Vermelho: Plástico</span>
          <span class="bin-tag"><span class="bin-dot" style="background-color: var(--bin-blue);"></span>Azul: Papel</span>
          <span class="bin-tag"><span class="bin-dot" style="background-color: var(--bin-yellow);"></span>Amarelo: Metal</span>
          <span class="bin-tag"><span class="bin-dot" style="background-color: var(--bin-green);"></span>Verde: Vidro</span>
          <span class="bin-tag"><span class="bin-dot" style="background-color: var(--bin-brown);"></span>Marrom: Orgânico</span>
          <span class="bin-tag"><span class="bin-dot" style="background-color: var(--bin-gray);"></span>Cinza: Rejeito</span>
        </div>

        <div id="materialsGrid" class="materials-grid" aria-live="polite"></div>
      </div>
    </section>

    <!-- MAPA DA ESCOLA -->
    <section id="mapa-coleta">
      <div class="container">
        <span class="eyebrow">MAPA DA UNIDADE</span>
        <h2 class="section-title">Coletores por sala e oficina</h2>
        <p class="section-subtitle">
          Toque em uma sala na planta para ver as lixeiras disponíveis.
        </p>

        <div class="sector-pills" role="group" aria-label="Filtrar salas">
          <button type="button" class="btn-pill-secondary active" data-sector="todos">Todas</button>
          <button type="button" class="btn-pill-secondary" data-sector="norte">Fundo (CNC, Usinagem, Solda)</button>
          <button type="button" class="btn-pill-secondary" data-sector="leste">Direita (Plástico, Elétrica, Modelagem)</button>
          <button type="button" class="btn-pill-secondary" data-sector="oeste">Esquerda (Desenho, Salas, TI)</button>
          <button type="button" class="btn-pill-secondary" data-sector="central">Corredor e Entrada</button>
        </div>

        <div class="map-layout">
          <div class="blueprint-wrapper">
            <div class="blueprint-header">
              <strong style="font-size: 0.875rem;">PLANTA SENAI POMERODE</strong>
              <span class="blueprint-caption">Toque na sala</span>
            </div>

            <svg class="blueprint-svg" viewBox="0 0 760 660" role="img" aria-label="Planta baixa do SENAI Pomerode">
              <rect x="10" y="10" width="740" height="640" fill="none" stroke="var(--divider-line)" stroke-width="1.5" rx="8"/>

              <rect x="295" y="95" width="170" height="445" fill="var(--surface-visual)" stroke="var(--divider-line)" stroke-dasharray="4 4"/>
              <g class="room-node" data-room="corredor">
                <rect x="315" y="210" width="130" height="220" rx="6"/>
                <text x="380" y="315" text-anchor="middle">CORREDOR</text>
                <text x="380" y="332" text-anchor="middle" class="room-sub">Todas as lixeiras</text>
              </g>

              <g class="room-node" data-room="lab-cnc">
                <rect x="20" y="20" width="230" height="65" rx="4"/>
                <text x="32" y="45">LABORATÓRIO CNC</text>
                <text x="32" y="62" class="room-sub">NR6 • NR10 • NR12 • NR17</text>
              </g>

              <g class="room-node" data-room="lab-usinagem">
                <rect x="265" y="20" width="230" height="65" rx="4"/>
                <text x="277" y="45">LABORATÓRIO DE USINAGEM</text>
                <text x="277" y="62" class="room-sub">NR6 • NR10 • NR12</text>
              </g>

              <g class="room-node" data-room="lab-soldagem">
                <rect x="510" y="20" width="230" height="65" rx="4"/>
                <text x="522" y="45">LABORATÓRIO DE SOLDAGEM</text>
                <text x="522" y="62" class="room-sub">NR6 • NR10 • NR12 • NR35</text>
              </g>

              <g class="room-node" data-room="lab-desenho">
                <rect x="20" y="105" width="125" height="90" rx="4"/>
                <text x="30" y="132">LAB DE DESENHO</text>
                <text x="30" y="150" class="room-sub">NR10 • NR17</text>
              </g>

              <g class="room-node" data-room="lab-eletrica-predial">
                <rect x="155" y="105" width="125" height="90" rx="4"/>
                <text x="163" y="128">LAB ELETRICIDADE</text>
                <text x="163" y="141">PREDIAL</text>
                <text x="163" y="158" class="room-sub">NR6 • NR10 • NR12 • NR35</text>
              </g>

              <g class="room-node" data-room="sala-aula-1">
                <rect x="20" y="235" width="125" height="90" rx="4"/>
                <text x="30" y="265">SALA DE AULA 1</text>
                <text x="30" y="283" class="room-sub">NR10 • NR17</text>
              </g>

              <g class="room-node" data-room="sala-aula-2">
                <rect x="155" y="235" width="125" height="90" rx="4"/>
                <text x="165" y="265">SALA DE AULA 2</text>
                <text x="165" y="283" class="room-sub">NR10 • NR17</text>
              </g>

              <g class="room-node" data-room="lab-info-1">
                <rect x="20" y="385" width="125" height="95" rx="4"/>
                <text x="30" y="415">LAB 1 INFORMÁTICA</text>
                <text x="30" y="433" class="room-sub">NR10 • NR17</text>
              </g>

              <g class="room-node" data-room="lab-info-2">
                <rect x="155" y="385" width="125" height="95" rx="4"/>
                <text x="165" y="415">LAB 2 INFORMÁTICA</text>
                <text x="165" y="433" class="room-sub">NR10 • NR17</text>
              </g>

              <g class="room-node" data-room="lab-plastico">
                <rect x="480" y="105" width="125" height="90" rx="4"/>
                <text x="490" y="132">LAB DE PLÁSTICO</text>
                <text x="490" y="150" class="room-sub">NR6 • NR10 • NR12</text>
              </g>

              <g class="room-node" data-room="lab-eletrica-industrial">
                <rect x="615" y="105" width="125" height="90" rx="4"/>
                <text x="623" y="128">LAB ELETRICIDADE</text>
                <text x="623" y="141">INDUSTRIAL</text>
                <text x="623" y="158" class="room-sub">NR6 • NR10 • NR12</text>
              </g>

              <g>
                <rect x="480" y="235" width="115" height="80" rx="4" fill="var(--surface-visual)" stroke="var(--divider-line)"/>
                <text x="537" y="278" text-anchor="middle" fill="var(--text-muted)" font-size="10" font-family="DM Sans">BANHEIRO</text>
              </g>

              <g class="room-node" data-room="lab-info-leste">
                <rect x="605" y="235" width="135" height="80" rx="4"/>
                <text x="615" y="262">LAB. INFORMÁTICA</text>
                <text x="615" y="280" class="room-sub">NR10 • NR17</text>
              </g>

              <g class="room-node" data-room="lab-modelagem">
                <rect x="480" y="375" width="260" height="105" rx="4"/>
                <text x="495" y="408">LABORATÓRIO DE MODELAGEM</text>
                <text x="495" y="426" class="room-sub">NR10 • NR12 • NR17</text>
              </g>

              <g class="room-node" data-room="recepcao">
                <rect x="20" y="555" width="230" height="80" rx="4"/>
                <text x="32" y="585">RECEPÇÃO</text>
                <text x="32" y="603" class="room-sub">NR17</text>
              </g>

              <g class="room-node" data-room="biblioteca">
                <rect x="265" y="555" width="230" height="80" rx="4"/>
                <text x="277" y="585">BIBLIOTECA</text>
                <text x="277" y="603" class="room-sub">NR10 • NR17</text>
              </g>

              <g class="room-node" data-room="sala-reuniao">
                <rect x="510" y="555" width="230" height="80" rx="4"/>
                <text x="522" y="585">SALA DE REUNIÃO</text>
                <text x="522" y="603" class="room-sub">NR10 • NR17</text>
              </g>
            </svg>
          </div>

          <aside class="room-detail-panel" aria-live="polite">
            <div>
              <span class="eyebrow" id="detailSector">LADO DIREITO</span>
              <h3 class="card-title" id="detailTitle" style="font-size: 1.35rem; margin-bottom: 6px;">Laboratório de Plástico</h3>
              <div id="detailNrs"></div>
            </div>

            <div>
              <span class="qa-item-label">Coletores na sala</span>
              <ul class="collector-list" id="detailCollectors"></ul>
            </div>

            <div>
              <span class="qa-item-label">Reuso</span>
              <p class="qa-item-text" id="detailReuse"></p>
            </div>
          </aside>
        </div>
      </div>
    </section>

    <!-- IDEIAS E PROCESSOS -->
    <section id="ideias-processos">
      <div class="container">
        <span class="eyebrow">NA PRÁTICA</span>
        <h2 class="section-title">Como reaproveitar</h2>
        <p class="section-subtitle">
          Projetos rápidos na bancada e reciclagem nas máquinas.
        </p>

        <div class="tabs-bar" role="tablist" aria-label="Tipo de projeto">
          <button type="button" class="btn-pill-secondary active" role="tab" aria-selected="true" data-tab="oficina">
            Projetos na Oficina
          </button>
          <button type="button" class="btn-pill-secondary" role="tab" aria-selected="false" data-tab="industrial">
            Injetora e Extrusora
          </button>
        </div>

        <div id="ideasGrid" class="ideas-grid"></div>
      </div>
    </section>

    <!-- FAQ -->
    <section id="faq-oficinas">
      <svg class="botanical-corner botanical-bottom-left" viewBox="0 0 220 220" fill="none" stroke="var(--svg-stroke)" stroke-width="1.2" aria-hidden="true">
        <path d="M10 210C55 165 95 120 125 50"/>
        <path d="M52 168C78 175 102 162 110 138C86 135 64 148 52 168Z"/>
      </svg>

      <div class="container" style="position: relative; z-index: 1;">
        <span class="eyebrow">DÚVIDAS RÁPIDAS</span>
        <h2 class="section-title">Perguntas frequentes</h2>

        <div class="faq-list" style="margin-top: 24px;">
          <details class="faq-item" open>
            <summary class="faq-summary">
              <span>Onde jogar fios, cabos e eletrônicos?</span>
              <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <line x1="12" y1="5" x2="12" y2="19"></line>
                <line x1="5" y1="12" x2="19" y2="12"></line>
              </svg>
            </summary>
            <div class="faq-answer">
              Fios maiores que 15 cm vão na caixa de reuso dos Labs de Eletricidade. Pontas curtas e peças queimadas vão na caixa de lixo eletrônico.
            </div>
          </details>

          <details class="faq-item">
            <summary class="faq-summary">
              <span>Pacote de salgadinho vai na lixeira de plástico?</span>
              <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <line x1="12" y1="5" x2="12" y2="19"></line>
                <line x1="5" y1="12" x2="19" y2="12"></line>
              </svg>
            </summary>
            <div class="faq-answer">
              Não. Como mistura plástico e metal, não derrete nas máquinas. Jogue na lixeira Cinza (rejeito).
            </div>
          </details>

          <details class="faq-item">
            <summary class="faq-summary">
              <span>Pote ou papelão sujo de comida recicla?</span>
              <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <line x1="12" y1="5" x2="12" y2="19"></line>
                <line x1="5" y1="12" x2="19" y2="12"></line>
              </svg>
            </summary>
            <div class="faq-answer">
              Pote plástico só vai no Vermelho depois de lavado. Papelão engordurado vai no Cinza (rejeito) e a comida vai no Marrom (orgânico).
            </div>
          </details>

          <details class="faq-item">
            <summary class="faq-summary">
              <span>Onde descartar cavaco e pano com óleo?</span>
              <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <line x1="12" y1="5" x2="12" y2="19"></line>
                <line x1="5" y1="12" x2="19" y2="12"></line>
              </svg>
            </summary>
            <div class="faq-answer">
              Cavacos vão nos tambores metálicos da oficina. Estopas com óleo vão no tambor de contaminados da oficina, nunca no corredor.
            </div>
          </details>
        </div>
      </div>
    </section>

  </main>

  <!-- RODAPÉ -->
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div>
          <a href="#topo" class="brand-logo" style="margin-bottom: 10px;">
            <span class="brand-mark" aria-hidden="true">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                <path d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z"/>
              </svg>
            </span>
            SUSTENTASESI
          </a>
          <p style="font-size: 0.875rem; color: var(--text-muted);">
            Guia rápido de descarte e reuso nas oficinas do SENAI Pomerode.
          </p>
        </div>

        <div>
          <span class="eyebrow">SEÇÕES</span>
          <ul class="footer-links">
            <li><a href="#guia-rapido">Buscar Material</a></li>
            <li><a href="#mapa-coleta">Mapa das Salas</a></li>
            <li><a href="#ideias-processos">Ideias e Máquinas</a></li>
            <li><a href="#faq-oficinas">FAQ</a></li>
            <li><button type="button" id="openReportFooterBtn">Relatório</button></li>
            <li><button type="button" id="openGamesFooterBtn">Jogos</button></li>
          </ul>
        </div>

        <div>
          <span class="eyebrow">LIXEIRAS</span>
          <ul class="footer-links">
            <li>Vermelho: Plástico • Azul: Papel</li>
            <li>Amarelo: Metal • Verde: Vidro</li>
            <li>Marrom: Orgânico • Cinza: Rejeito</li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <span>Desenvolvido por Luigi, Gustavo e João H. — Turma de Gestão de Materiais.</span>
        <span>SENAI Pomerode • SC</span>
      </div>
    </div>
  </footer>

  <script>
    document.addEventListener('DOMContentLoaded', function () {
      // ==========================================
      
      // ==========================================
      // 0. CONTROLE DA ABA RELATÓRIO
      // ==========================================
      const reportOverlay = document.getElementById('reportOverlay');
      const reportStage = document.getElementById('reportStage');
      const reportFilterBtns = document.querySelectorAll('[data-rfilter]');
      const reportTopicCards = document.querySelectorAll('[data-rtopic]');

      function syncBodyScrollLock() {
        const anyOpen =
          reportOverlay.classList.contains('open') ||
          gamesOverlay.classList.contains('open') ||
          a11yDrawer.classList.contains('open');
        document.body.style.overflow = anyOpen ? 'hidden' : '';
      }

      function openReportOverlay() {
        if (gamesOverlay.classList.contains('open')) {
          activeGameId = null;
          gameState = 'menu';
          mvStopSession();
          gamesOverlay.classList.remove('open');
        }
        reportOverlay.classList.add('open');
        if (reportStage) reportStage.scrollTop = 0;
        syncBodyScrollLock();
      }

      function closeReportOverlay() {
        reportOverlay.classList.remove('open');
        syncBodyScrollLock();
      }

      document.getElementById('openReportNavBtn').addEventListener('click', openReportOverlay);
      document.getElementById('openReportMobileBtn').addEventListener('click', openReportOverlay);
      document.getElementById('openReportFooterBtn').addEventListener('click', openReportOverlay);
      document.getElementById('backFromReportBtn').addEventListener('click', closeReportOverlay);

      reportFilterBtns.forEach(btn => {
        btn.addEventListener('click', () => {
          reportFilterBtns.forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          const key = btn.dataset.rfilter;
          reportTopicCards.forEach(card => {
            card.style.display = (key === 'todos' || card.dataset.rtopic === key) ? 'flex' : 'none';
          });
          if (reportStage) reportStage.scrollTop = 0;
        });
      });

      // 1. CONTROLE DA ABA JOGOS (HUB + 2 JOGOS)
      // ==========================================
      const gamesOverlay = document.getElementById('gamesOverlay');
      const gamesOverlayTitle = document.getElementById('gamesOverlayTitle');
      const gamesHub = document.getElementById('gamesHub');
      const gamePlayerView = document.getElementById('gamePlayerView');
      const game2PlayerView = document.getElementById('game2PlayerView');
      const backFromGamesBtn = document.getElementById('backFromGamesBtn');

      let activeGameId = null; // null | 'game1' | 'game2'
      let gameState = 'menu';

      function openGamesHub() {
        if (reportOverlay.classList.contains('open')) {
          reportOverlay.classList.remove('open');
        }
        activeGameId = null;
        gameState = 'menu';
        mvStopSession();
        clearTimeout(tipTimer);
        const tipEl = document.getElementById('g-tip');
        if (tipEl) tipEl.classList.remove('visible');
        gamesOverlayTitle.textContent = 'JOGOS';
        backFromGamesBtn.textContent = '← Voltar';
        gamesHub.style.display = 'flex';
        gamePlayerView.classList.remove('active');
        game2PlayerView.classList.remove('active');
        gamesOverlay.classList.add('open');
        syncBodyScrollLock();
      }

      function launchGame1() {
        activeGameId = 'game1';
        gameState = 'menu';
        mvStopSession();
        gamesOverlayTitle.textContent = 'SEPARAÇÃO RÁPIDA';
        backFromGamesBtn.textContent = '← Jogos';
        gamesHub.style.display = 'none';
        game2PlayerView.classList.remove('active');
        gamePlayerView.classList.add('active');
        document.getElementById('g-start-screen').classList.remove('hidden');
        document.getElementById('g-gameover-screen').classList.add('hidden');
        document.getElementById('g-pause-screen').classList.add('hidden');
        resizeGameCanvas();
      }

      function launchGame2() {
        activeGameId = 'game2';
        gameState = 'menu';
        mvStopSession();
        gamesOverlayTitle.textContent = 'MEMÓRIA VERDE';
        backFromGamesBtn.textContent = '← Jogos';
        gamesHub.style.display = 'none';
        gamePlayerView.classList.remove('active');
        game2PlayerView.classList.add('active');
        mvReturnToMenu();
        mvSelectDifficulty(mvState.difficulty, true);
        mvUpdateHUD();
      }

      function handleGamesBack() {
        if (activeGameId !== null) {
          openGamesHub();
        } else {
          gameState = 'menu';
          mvStopSession();
          gamesOverlay.classList.remove('open');
          syncBodyScrollLock();
        }
      }

      document.getElementById('openGamesNavBtn').addEventListener('click', openGamesHub);
      document.getElementById('openGamesMobileBtn').addEventListener('click', openGamesHub);
      document.getElementById('openGamesFooterBtn').addEventListener('click', openGamesHub);
      document.getElementById('launchGame1Btn').addEventListener('click', launchGame1);
      document.getElementById('launchGame2Btn').addEventListener('click', launchGame2);
      backFromGamesBtn.addEventListener('click', handleGamesBack);

      // ==========================================
      // 2. MOTOR DO JOGO 1: SEPARAÇÃO RÁPIDA
      // ==========================================
      const CATEGORIES = {
        papel: { label: 'PAPEL', color: '#2563eb', dark: '#1d4ed8', text: '#fff', tip: 'Papel e papelão vão na lixeira AZUL!', items: ['📰', '📦', '📓', '✉️'] },
        plastico: { label: 'PLÁSTICO', color: '#dc2626', dark: '#b91c1c', text: '#fff', tip: 'Plásticos vão na lixeira VERMELHA!', items: ['🧴', '🥤', '🛍️'] },
        metal: { label: 'METAL', color: '#eab308', dark: '#ca8a04', text: '#1e293b', tip: 'Metais vão na lixeira AMARELA!', items: ['🥫', '📎', '🔧', '🔩'] },
        vidro: { label: 'VIDRO', color: '#16a34a', dark: '#15803d', text: '#fff', tip: 'Vidros vão na lixeira VERDE!', items: ['🍾', '🫙', '🍷', '🧪'] },
        organico: { label: 'ORGÂNICO', color: '#854d0e', dark: '#713f12', text: '#fff', tip: 'Restos orgânicos vão na lixeira MARROM!', items: ['🍌', '🍎', '🍂', '🍉'] }
      };
      const CAT_KEYS = ['papel', 'plastico', 'metal', 'vidro', 'organico'];
      const DIFFS = {
        facil: { id: 'facil', badge: '🌱 Fácil', speed: 70, interval: 2.7, minInt: 1.8, minSim: 1, maxSim: 1, mult: 1.0 },
        medio: { id: 'medio', badge: '⚡ Médio', speed: 95, interval: 2.5, minInt: 1.6, minSim: 1, maxSim: 2, mult: 1.2 },
        dificil: { id: 'dificil', badge: '🔥 Difícil', speed: 122, interval: 2.3, minInt: 1.5, minSim: 2, maxSim: 2, mult: 1.5 },
        extremo: { id: 'extremo', badge: '💀 Extremo', speed: 150, interval: 2.1, minInt: 1.4, minSim: 2, maxSim: 3, mult: 2.0 }
      };

      const gCanvas = document.getElementById('game-canvas');
      const gCtx = gCanvas.getContext('2d');
      const gWrap = document.getElementById('g-canvas-wrap');
      let currentDiff = DIFFS.facil;
      let selectedBin = 'papel';
      let gScore = 0;
      let gCombo = 0;
      let gLives = 5;
      let gItems = [];
      let gParticles = [];
      let gSpawnTimer = 0;
      let gLastTime = 0;
      let gMuted = false;
      let audioCtx = null;
      let tipTimer = null;
      let gHighs = { facil: 0, medio: 0, dificil: 0, extremo: 0 };

      try {
        const s = JSON.parse(localStorage.getItem('separacao_rapida_highs'));
        if (s) gHighs = { ...gHighs, ...s };
      } catch (e) {}

      const gBin = { x: 0, y: 0, w: 84, h: 60, speed: 500 };
      const gKeys = { left: false, right: false };

      function beep(freq, type, dur, slide) {
        if (gMuted) return;
        try {
          if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
          if (audioCtx.state === 'suspended') audioCtx.resume();
          const now = audioCtx.currentTime;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          if (slide) osc.frequency.exponentialRampToValueAtTime(slide, now + dur);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now);
          osc.stop(now + dur);
        } catch (e) {}
      }

      function resizeGameCanvas() {
        const rect = gWrap.getBoundingClientRect();
        if (rect.width > 0 && rect.height > 0) {
          gCanvas.width = rect.width;
          gCanvas.height = rect.height;
          gBin.y = gCanvas.height - gBin.h - 14;
          if (gBin.x === 0) gBin.x = gCanvas.width / 2;
          gBin.x = Math.max(gBin.w / 2 + 8, Math.min(gCanvas.width - gBin.w / 2 - 8, gBin.x));
        }
      }
      window.addEventListener('resize', resizeGameCanvas);

      function selectGameBin(type) {
        if (!CATEGORIES[type]) return;
        selectedBin = type;
        document.querySelectorAll('.g-bin-btn').forEach(b => b.classList.toggle('selected', b.dataset.type === type));
        beep(520, 'sine', 0.06, 650);
      }

      function showGameTip(txt) {
        const el = document.getElementById('g-tip');
        el.textContent = txt;
        el.classList.add('visible');
        clearTimeout(tipTimer);
        tipTimer = setTimeout(() => el.classList.remove('visible'), 2200);
      }

      function updateGameHUD() {
        document.getElementById('g-score').textContent = gScore;
        document.getElementById('g-highscore').textContent = gHighs[currentDiff.id] || 0;
        const cEl = document.getElementById('g-combo');
        if (gCombo >= 2) {
          cEl.textContent = 'Combo x' + gCombo + '!';
          cEl.classList.add('active');
        } else {
          cEl.classList.remove('active');
        }
        document.querySelectorAll('.g-heart').forEach((h, i) => h.classList.toggle('lost', i >= gLives));
      }

      function startGameLoop() {
        resizeGameCanvas();
        gScore = 0;
        gCombo = 0;
        gLives = 5;
        gItems = [];
        gParticles = [];
        gSpawnTimer = 0.3;
        gBin.x = gCanvas.width / 2;
        selectGameBin('papel');
        updateGameHUD();
        document.getElementById('g-start-screen').classList.add('hidden');
        document.getElementById('g-gameover-screen').classList.add('hidden');
        document.getElementById('g-pause-screen').classList.add('hidden');
        gameState = 'playing';
        gLastTime = performance.now();
        requestAnimationFrame(gameTick);
      }

      function endGameLoop() {
        gameState = 'gameover';
        beep(300, 'triangle', 0.25, 160);
        if (gScore > (gHighs[currentDiff.id] || 0)) {
          gHighs[currentDiff.id] = gScore;
          try { localStorage.setItem('separacao_rapida_highs', JSON.stringify(gHighs)); } catch (e) {}
        }
        document.getElementById('g-final-score').textContent = gScore;
        document.getElementById('g-final-high').textContent = gHighs[currentDiff.id] || 0;
        document.getElementById('g-gameover-screen').classList.remove('hidden');
      }

      function gameTick(now) {
        if (activeGameId !== 'game1' || gameState !== 'playing') return;
        const dt = Math.min(0.05, (now - gLastTime) / 1000);
        gLastTime = now;

        let dir = (gKeys.right ? 1 : 0) - (gKeys.left ? 1 : 0);
        gBin.x += dir * gBin.speed * dt;
        gBin.x = Math.max(gBin.w / 2 + 8, Math.min(gCanvas.width - gBin.w / 2 - 8, gBin.x));

        gSpawnTimer -= dt;
        if (gSpawnTimer <= 0) {
          const count = currentDiff.minSim + Math.floor(Math.random() * (currentDiff.maxSim - currentDiff.minSim + 1));
          const slotW = Math.max(100, gCanvas.width - 80) / count;
          for (let i = 0; i < count; i++) {
            const catKey = CAT_KEYS[Math.floor(Math.random() * CAT_KEYS.length)];
            const icons = CATEGORIES[catKey].items;
            gItems.push({
              x: 40 + slotW * i + slotW * (0.2 + Math.random() * 0.6),
              y: -25 - i * 40,
              r: 24,
              cat: catKey,
              icon: icons[Math.floor(Math.random() * icons.length)],
              speed: currentDiff.speed * (1 + Math.min(0.5, gScore * 0.0015)),
              wob: Math.random() * 6
            });
          }
          gSpawnTimer = Math.max(currentDiff.minInt, currentDiff.interval - gScore * 0.002);
        }

        for (let i = gItems.length - 1; i >= 0; i--) {
          const it = gItems[i];
          it.y += it.speed * dt;
          it.wob += dt * 3;

          if (Math.abs(it.x - gBin.x) < gBin.w * 0.54 && it.y + it.r >= gBin.y && it.y - it.r <= gBin.y + gBin.h * 0.55) {
            if (it.cat === selectedBin) {
              gCombo++;
              gScore += Math.round((10 + Math.min(gCombo, 10) * 2) * currentDiff.mult);
              beep(540 + Math.min(gCombo, 10) * 30, 'triangle', 0.1, 700);
              for (let p = 0; p < 12; p++) {
                const a = (Math.PI * 2 * p) / 12;
                gParticles.push({ x: it.x, y: gBin.y, vx: Math.cos(a) * 120, vy: Math.sin(a) * 120 - 30, life: 0.5, color: CATEGORIES[selectedBin].color });
              }
            } else {
              gCombo = 0;
              gLives--;
              beep(180, 'sawtooth', 0.22, 110);
              showGameTip('❌ ' + CATEGORIES[it.cat].tip);
            }
            gItems.splice(i, 1);
            updateGameHUD();
            if (gLives <= 0) { endGameLoop(); return; }
            continue;
          }

          if (it.y - it.r > gCanvas.height) {
            gCombo = 0;
            gLives--;
            beep(180, 'sawtooth', 0.22, 110);
            showGameTip('⚠️ Caiu! ' + CATEGORIES[it.cat].tip);
            gItems.splice(i, 1);
            updateGameHUD();
            if (gLives <= 0) { endGameLoop(); return; }
          }
        }

        for (let i = gParticles.length - 1; i >= 0; i--) {
          const p = gParticles[i];
          p.x += p.vx * dt;
          p.y += p.vy * dt;
          p.vy += 280 * dt;
          p.life -= dt;
          if (p.life <= 0) gParticles.splice(i, 1);
        }

        gCtx.clearRect(0, 0, gCanvas.width, gCanvas.height);
        gCtx.fillStyle = '#86efac';
        gCtx.fillRect(0, gCanvas.height - 14, gCanvas.width, 14);

        for (const it of gItems) {
          gCtx.save();
          gCtx.translate(it.x, it.y);
          gCtx.rotate(Math.sin(it.wob) * 0.12);
          gCtx.beginPath();
          gCtx.arc(0, 0, it.r, 0, Math.PI * 2);
          gCtx.fillStyle = 'rgba(255,255,255,0.92)';
          gCtx.fill();
          gCtx.font = '24px sans-serif';
          gCtx.textAlign = 'center';
          gCtx.textBaseline = 'middle';
          gCtx.fillText(it.icon, 0, 2);
          gCtx.restore();
        }

        const cat = CATEGORIES[selectedBin];
        const bx = gBin.x - gBin.w / 2;
        gCtx.fillStyle = cat.color;
        gCtx.beginPath();
        if (typeof gCtx.roundRect === 'function') {
          gCtx.roundRect(bx + 4, gBin.y + 10, gBin.w - 8, gBin.h - 10, [4, 4, 10, 10]);
        } else {
          gCtx.rect(bx + 4, gBin.y + 10, gBin.w - 8, gBin.h - 10);
        }
        gCtx.fill();
        gCtx.fillStyle = cat.dark;
        gCtx.beginPath();
        if (typeof gCtx.roundRect === 'function') {
          gCtx.roundRect(bx, gBin.y, gBin.w, 11, 5);
        } else {
          gCtx.rect(bx, gBin.y, gBin.w, 11);
        }
        gCtx.fill();
        gCtx.fillStyle = cat.text;
        gCtx.font = '800 11px Nunito, sans-serif';
        gCtx.textAlign = 'center';
        gCtx.fillText('♻️ ' + cat.label, gBin.x, gBin.y + 38);

        for (const p of gParticles) {
          gCtx.globalAlpha = Math.max(0, p.life * 2);
          gCtx.fillStyle = p.color;
          gCtx.beginPath();
          gCtx.arc(p.x, p.y, 4, 0, Math.PI * 2);
          gCtx.fill();
        }
        gCtx.globalAlpha = 1;

        requestAnimationFrame(gameTick);
      }

      document.querySelectorAll('.g-diff-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          currentDiff = DIFFS[btn.dataset.diff] || DIFFS.facil;
          document.querySelectorAll('.g-diff-btn').forEach(b => b.classList.toggle('selected', b === btn));
          document.getElementById('g-diff-badge').textContent = currentDiff.badge;
          document.getElementById('g-highscore').textContent = gHighs[currentDiff.id] || 0;
        });
      });

      document.querySelectorAll('.g-bin-btn').forEach(btn => {
        btn.addEventListener('click', () => selectGameBin(btn.dataset.type));
      });

      document.getElementById('g-start-btn').addEventListener('click', startGameLoop);
      document.getElementById('g-restart-btn').addEventListener('click', startGameLoop);

      document.getElementById('g-pause-btn').addEventListener('click', () => {
        if (gameState === 'playing') {
          gameState = 'paused';
          document.getElementById('g-pause-screen').classList.remove('hidden');
        } else if (gameState === 'paused') {
          gameState = 'playing';
          document.getElementById('g-pause-screen').classList.add('hidden');
          gLastTime = performance.now();
          requestAnimationFrame(gameTick);
        }
      });

      document.getElementById('g-resume-btn').addEventListener('click', () => {
        gameState = 'playing';
        document.getElementById('g-pause-screen').classList.add('hidden');
        gLastTime = performance.now();
        requestAnimationFrame(gameTick);
      });

      function showGameMenu() {
        gameState = 'menu';
        document.getElementById('g-gameover-screen').classList.add('hidden');
        document.getElementById('g-pause-screen').classList.add('hidden');
        document.getElementById('g-start-screen').classList.remove('hidden');
      }
      document.getElementById('g-go-menu-btn').addEventListener('click', showGameMenu);
      document.getElementById('g-pause-menu-btn').addEventListener('click', showGameMenu);

      document.getElementById('g-mute-btn').addEventListener('click', (e) => {
        gMuted = !gMuted;
        e.currentTarget.textContent = gMuted ? '🔇' : '🔊';
      });

      function moveBinPointer(clientX) {
        if (activeGameId !== 'game1' || gameState !== 'playing') return;
        const rect = gWrap.getBoundingClientRect();
        gBin.x = Math.max(gBin.w / 2 + 8, Math.min(gCanvas.width - gBin.w / 2 - 8, clientX - rect.left));
      }
      gWrap.addEventListener('mousemove', e => moveBinPointer(e.clientX));
      gWrap.addEventListener('touchmove', e => { if (e.touches[0]) moveBinPointer(e.touches[0].clientX); }, { passive: true });
      gWrap.addEventListener('touchstart', e => { if (e.touches[0]) moveBinPointer(e.touches[0].clientX); }, { passive: true });

      // ==========================================
      // 3. MOTOR DO JOGO 2: MEMÓRIA VERDE
      // ==========================================
      const MV_CARDS_POOL = [
        { id: 'energia_solar', category: 'Energia Limpa', title: 'Energia Solar', icon: '☀️', tip: 'Painéis fotovoltaicos transformam a luz do sol em eletricidade renovável sem emitir gases de efeito estufa.' },
        { id: 'energia_eolica', category: 'Energia Limpa', title: 'Energia Eólica', icon: '🌬️', tip: 'Turbinas eólicas aproveitam a força dos ventos para gerar energia limpa com baixíssimo impacto ambiental.' },
        { id: 'coleta_seletiva', category: 'Reciclagem', title: 'Coleta Seletiva', icon: '♻️', tip: 'Separar papel, plástico, metal e vidro evita que materiais recicláveis acabem em aterros sanitários.' },
        { id: 'compostagem', category: 'Orgânicos', title: 'Compostagem', icon: '🌱', tip: 'Transformar cascas e restos de alimentos em adubo reduz a emissão de metano nos lixões e nutre o solo.' },
        { id: 'reuso_agua', category: 'Água', title: 'Água da Chuva', icon: '🌧️', tip: 'Captar água da chuva para regar jardins e lavar calçadas economiza milhares de litros de água potável.' },
        { id: 'mobilidade_bike', category: 'Mobilidade', title: 'Bicicleta', icon: '🚲', tip: 'Pedalar em trajetos curtos elimina emissões de CO₂, melhora a saúde e reduz congestionamentos.' },
        { id: 'reflorestamento', category: 'Biodiversidade', title: 'Reflorestamento', icon: '🌳', tip: 'Plantar árvores nativas recupera nascentes, protege a fauna e sequestra carbono da atmosfera.' },
        { id: 'ecobag', category: 'Consumo', title: 'Sacola Retornável', icon: '🛍️', tip: 'Reutilizar ecobags nas compras evita o descarte de centenas de sacolas plásticas de uso único por ano.' },
        { id: 'garrafa_reutilizavel', category: 'Plástico Zero', title: 'Garrafa Durável', icon: '🍶', tip: 'Usar uma garrafa reutilizável substitui dezenas de garrafas PET descartáveis todos os meses.' },
        { id: 'transporte_coletivo', category: 'Mobilidade', title: 'Transporte Público', icon: '🚌', tip: 'Um único ônibus cheio pode retirar dezenas de carros das ruas, reduzindo poluição e gasto de combustível.' },
        { id: 'carro_eletrico', category: 'Tecnologia', title: 'Veículo Elétrico', icon: '🔋', tip: 'Quando abastecidos por fontes renováveis, veículos elétricos reduzem drasticamente as emissões urbanas.' },
        { id: 'lampada_led', category: 'Eficiência', title: 'Lâmpada LED', icon: '💡', tip: 'Lâmpadas LED consomem até 80% menos energia elétrica e duram até 25 vezes mais que lâmpadas comuns.' },
        { id: 'horta_urbana', category: 'Alimentação', title: 'Horta Urbana', icon: '🥬', tip: 'Cultivar alimentos localmente reduz emissões de transporte e aproxima as pessoas da natureza.' },
        { id: 'economia_circular', category: 'Consumo', title: 'Reutilizar', icon: '🔁', tip: 'Consertar, doar e reaproveitar objetos prolonga a vida útil dos materiais e evita novos resíduos.' }
      ];

      const MV_DIFFICULTIES = {
        facil: { id: 'facil', badge: '🌱 Fácil', pairsCount: 8, gridClass: 'grid-facil', idealMoves: 13 },
        medio: { id: 'medio', badge: '⚡ Médio', pairsCount: 10, gridClass: 'grid-medio', idealMoves: 17 },
        dificil: { id: 'dificil', badge: '🔥 Difícil', pairsCount: 12, gridClass: 'grid-dificil', idealMoves: 21 }
      };

      const MV_STORAGE_KEY = 'memoria_verde_best_moves_v2';
      let mvBestMoves = { facil: null, medio: null, dificil: null };
      try {
        const raw = localStorage.getItem(MV_STORAGE_KEY);
        if (raw) mvBestMoves = { ...mvBestMoves, ...JSON.parse(raw) };
      } catch (e) {}

      function mvSaveBestMoves() {
        try { localStorage.setItem(MV_STORAGE_KEY, JSON.stringify(mvBestMoves)); } catch (e) {}
      }

      const mvState = {
        difficulty: 'facil',
        deck: [],
        flippedIndices: [],
        matchedIds: new Set(),
        moves: 0,
        combo: 0,
        secondsElapsed: 0,
        timerInterval: null,
        boardLocked: false,
        peekUsed: false,
        focusedIndex: 0,
        sessionId: 0
      };

      function mvPlayShuffle() {
        for (let i = 0; i < 6; i++) {
          setTimeout(() => {
            beep(260 + i * 35, 'triangle', 0.055, 340 + i * 35);
          }, i * 65);
        }
      }

      function mvPlayMatch(combo) {
        const base = 523.25 + Math.min(combo, 8) * 35;
        beep(base, 'triangle', 0.13, base * 1.25);
        setTimeout(() => beep(base * 1.5, 'triangle', 0.18), 90);
      }

      function mvPlayMismatch() {
        beep(220, 'sawtooth', 0.18, 150);
      }

      function mvPlayWin() {
        const notes = [523.25, 659.25, 783.99, 1046.5];
        notes.forEach((n, idx) => {
          setTimeout(() => beep(n, 'triangle', 0.22), idx * 110);
        });
      }

      function mvShuffleArray(list) {
        const arr = [...list];
        for (let i = arr.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [arr[i], arr[j]] = [arr[j], arr[i]];
        }
        return arr;
      }

      function mvFormatTime(totalSec) {
        const mins = String(Math.floor(totalSec / 60)).padStart(2, '0');
        const secs = String(totalSec % 60).padStart(2, '0');
        return mins + ':' + secs;
      }

      function mvStopSession() {
        mvState.sessionId += 1;
        clearInterval(mvState.timerInterval);
        mvState.timerInterval = null;
      }

      function mvSelectDifficulty(diffId, silent) {
        if (!MV_DIFFICULTIES[diffId]) return;
        mvState.difficulty = diffId;
        document.querySelectorAll('.mv-diff-btn').forEach(btn => {
          btn.classList.toggle('selected', btn.dataset.mvDiff === diffId);
        });
        document.getElementById('mv-hud-diff-badge').textContent = MV_DIFFICULTIES[diffId].badge;
        if (!silent) beep(420, 'sine', 0.08, 580);
      }

      function mvStartGame() {
        mvStopSession();
        const currentSession = mvState.sessionId;

        const diff = MV_DIFFICULTIES[mvState.difficulty];
        const chosenItems = mvShuffleArray(MV_CARDS_POOL).slice(0, diff.pairsCount);
        mvState.deck = mvShuffleArray([...chosenItems, ...chosenItems]);

        mvState.flippedIndices = [];
        mvState.matchedIds = new Set();
        mvState.moves = 0;
        mvState.combo = 0;
        mvState.secondsElapsed = 0;
        mvState.boardLocked = true;
        mvState.peekUsed = false;
        mvState.focusedIndex = 0;

        const peekBtn = document.getElementById('mv-peek-btn');
        peekBtn.disabled = false;
        peekBtn.classList.add('peek-ready');

        document.getElementById('mv-start-screen').classList.add('hidden');
        document.getElementById('mv-victory-screen').classList.add('hidden');

        mvRenderBoard();
        mvUpdateHUD();
        mvSetEcoTip('🔀 Embaralhando as cartas no tabuleiro...', false);

        mvPlayShuffle();
        mvAnimateShuffleBeforeFlip(() => {
          if (mvState.sessionId !== currentSession || activeGameId !== 'game2') return;

          mvState.deck = mvShuffleArray(mvState.deck);
          mvRenderBoard();
          mvSetEcoTip('👀 Memorize as posições! As cartas vão virar em instantes...', false);

          const allCards = document.querySelectorAll('#mv-cards-grid .mv-memory-card');
          allCards.forEach(c => c.classList.add('flipped'));

          setTimeout(() => {
            if (mvState.sessionId !== currentSession || activeGameId !== 'game2') return;
            allCards.forEach(c => c.classList.remove('flipped'));
            mvState.boardLocked = false;
            mvSetEcoTip('🌿 Clique em duas cartas para encontrar os pares sustentáveis!', false);

            mvState.timerInterval = setInterval(() => {
              if (mvState.sessionId !== currentSession || activeGameId !== 'game2') return;
              mvState.secondsElapsed += 1;
              document.getElementById('mv-time-display').textContent = mvFormatTime(mvState.secondsElapsed);
            }, 1000);
          }, 1500);
        });
      }

      function mvAnimateShuffleBeforeFlip(onComplete) {
        const gridEl = document.getElementById('mv-cards-grid');
        const cards = Array.from(gridEl.querySelectorAll('.mv-memory-card'));
        const gridRect = gridEl.getBoundingClientRect();
        const centerX = gridRect.left + gridRect.width / 2;
        const centerY = gridRect.top + gridRect.height / 2;

        cards.forEach((card, idx) => {
          const rect = card.getBoundingClientRect();
          const dx = centerX - (rect.left + rect.width / 2);
          const dy = centerY - (rect.top + rect.height / 2);
          const angle = (idx % 2 === 0 ? 1 : -1) * (4 + (idx % 5) * 2);
          card.style.zIndex = String(10 + idx);
          card.style.transform = 'translate(' + dx + 'px, ' + dy + 'px) rotate(' + angle + 'deg) scale(0.9)';
        });

        setTimeout(() => {
          cards.forEach((card) => {
            card.style.transform = 'translate(0px, 0px) rotate(0deg) scale(1)';
          });
        }, 430);

        setTimeout(() => {
          cards.forEach((card) => {
            card.style.zIndex = '';
            card.style.transform = '';
          });
          if (typeof onComplete === 'function') onComplete();
        }, 880);
      }

      function mvRenderBoard() {
        const gridEl = document.getElementById('mv-cards-grid');
        const diff = MV_DIFFICULTIES[mvState.difficulty];
        gridEl.className = 'mv-cards-grid ' + diff.gridClass;
        gridEl.innerHTML = '';

        mvState.deck.forEach((item, index) => {
          const card = document.createElement('div');
          card.className = 'mv-memory-card';
          card.dataset.index = String(index);
          card.setAttribute('role', 'button');
          card.setAttribute('aria-label', 'Carta ' + (index + 1));

          card.innerHTML =
            '<div class="mv-card-inner">' +
              '<div class="mv-card-face mv-card-back">' +
                '<div class="mv-back-emblem">🌿</div>' +
              '</div>' +
              '<div class="mv-card-face mv-card-front">' +
                '<span class="mv-card-category">' + item.category + '</span>' +
                '<div class="mv-card-emoji">' + item.icon + '</div>' +
                '<div class="mv-card-title">' + item.title + '</div>' +
              '</div>' +
            '</div>';

          card.addEventListener('click', () => mvFlipCard(index));
          gridEl.appendChild(card);
        });
      }

      function mvFlipCard(index) {
        if (mvState.boardLocked) return;
        const item = mvState.deck[index];
        if (!item) return;
        if (mvState.matchedIds.has(item.id)) return;
        if (mvState.flippedIndices.includes(index)) return;

        beep(420, 'sine', 0.08, 580);

        const cardEl = document.querySelector('#mv-cards-grid .mv-memory-card[data-index="' + index + '"]');
        if (cardEl) cardEl.classList.add('flipped');

        mvState.flippedIndices.push(index);
        mvState.focusedIndex = index;

        if (mvState.flippedIndices.length === 2) {
          mvState.moves += 1;
          mvUpdateHUD();
          mvCheckMatch();
        }
      }

      function mvCheckMatch() {
        const currentSession = mvState.sessionId;
        const [idxA, idxB] = mvState.flippedIndices;
        const itemA = mvState.deck[idxA];
        const itemB = mvState.deck[idxB];
        const cardA = document.querySelector('#mv-cards-grid .mv-memory-card[data-index="' + idxA + '"]');
        const cardB = document.querySelector('#mv-cards-grid .mv-memory-card[data-index="' + idxB + '"]');

        if (itemA.id === itemB.id) {
          mvState.matchedIds.add(itemA.id);
          mvState.combo += 1;
          mvState.flippedIndices = [];

          mvPlayMatch(mvState.combo);
          if (cardA) cardA.classList.add('matched');
          if (cardB) cardB.classList.add('matched');

          mvSetEcoTip('✨ <strong>' + itemA.title + ':</strong> ' + itemA.tip, true);
          mvUpdateHUD();

          const diff = MV_DIFFICULTIES[mvState.difficulty];
          if (mvState.matchedIds.size === diff.pairsCount) {
            setTimeout(() => {
              if (mvState.sessionId === currentSession) mvHandleVictory();
            }, 550);
          }
        } else {
          mvState.boardLocked = true;
          mvState.combo = 0;
          mvUpdateHUD();

          setTimeout(() => {
            if (mvState.sessionId !== currentSession) return;
            mvPlayMismatch();
            if (cardA) cardA.classList.add('mismatch');
            if (cardB) cardB.classList.add('mismatch');
          }, 220);

          setTimeout(() => {
            if (mvState.sessionId !== currentSession) return;
            if (cardA) cardA.classList.remove('flipped', 'mismatch');
            if (cardB) cardB.classList.remove('flipped', 'mismatch');
            mvState.flippedIndices = [];
            mvState.boardLocked = false;
          }, 820);
        }
      }

      function mvUsePeek() {
        if (mvState.peekUsed || mvState.boardLocked) return;
        const currentSession = mvState.sessionId;
        mvState.peekUsed = true;
        mvState.boardLocked = true;

        const peekBtn = document.getElementById('mv-peek-btn');
        peekBtn.disabled = true;
        peekBtn.classList.remove('peek-ready');

        beep(420, 'sine', 0.08, 580);
        mvSetEcoTip('👁️ Espiando as cartas por 1,2 segundo...', false);

        const cards = document.querySelectorAll('#mv-cards-grid .mv-memory-card');
        cards.forEach((cardEl, idx) => {
          const item = mvState.deck[idx];
          if (!mvState.matchedIds.has(item.id) && !mvState.flippedIndices.includes(idx)) {
            cardEl.classList.add('flipped');
          }
        });

        setTimeout(() => {
          if (mvState.sessionId !== currentSession) return;
          cards.forEach((cardEl, idx) => {
            const item = mvState.deck[idx];
            if (!mvState.matchedIds.has(item.id) && !mvState.flippedIndices.includes(idx)) {
              cardEl.classList.remove('flipped');
            }
          });
          mvState.boardLocked = false;
          mvSetEcoTip('🌿 Continue combinando os pares sustentáveis!', false);
        }, 1200);
      }

      function mvHandleVictory() {
        clearInterval(mvState.timerInterval);
        mvState.timerInterval = null;
        mvPlayWin();

        const diff = MV_DIFFICULTIES[mvState.difficulty];
        const prevBest = mvBestMoves[mvState.difficulty];
        let isNewRecord = false;

        if (prevBest === null || mvState.moves < prevBest) {
          mvBestMoves[mvState.difficulty] = mvState.moves;
          mvSaveBestMoves();
          isNewRecord = true;
        }

        let stars = '⭐⭐⭐';
        if (mvState.moves > diff.idealMoves + 6) {
          stars = '⭐☆☆';
        } else if (mvState.moves > diff.idealMoves) {
          stars = '⭐⭐☆';
        }

        document.getElementById('mv-victory-stars').textContent = stars;
        document.getElementById('mv-final-moves').textContent = mvState.moves;
        document.getElementById('mv-final-time').textContent = mvFormatTime(mvState.secondsElapsed);
        document.getElementById('mv-final-record').textContent = mvBestMoves[mvState.difficulty] + ' jog.';
        document.getElementById('mv-new-record-tag').style.display = isNewRecord ? 'inline-block' : 'none';

        document.getElementById('mv-victory-screen').classList.remove('hidden');
      }

      function mvReturnToMenu() {
        mvStopSession();
        document.getElementById('mv-victory-screen').classList.add('hidden');
        document.getElementById('mv-start-screen').classList.remove('hidden');
      }

      function mvUpdateHUD() {
        const diff = MV_DIFFICULTIES[mvState.difficulty];
        document.getElementById('mv-pairs-display').textContent = mvState.matchedIds.size + '/' + diff.pairsCount;
        document.getElementById('mv-moves-display').textContent = mvState.moves;
        document.getElementById('mv-time-display').textContent = mvFormatTime(mvState.secondsElapsed);
        document.getElementById('mv-hud-diff-badge').textContent = diff.badge;

        const comboEl = document.getElementById('mv-combo-pill');
        if (mvState.combo >= 2) {
          comboEl.textContent = 'Combo x' + mvState.combo + '!';
          comboEl.classList.add('active');
        } else {
          comboEl.classList.remove('active');
        }
      }

      function mvSetEcoTip(htmlStr, highlight) {
        const box = document.getElementById('mv-eco-tip-box');
        box.innerHTML = htmlStr;
        box.classList.remove('highlight');
        if (highlight) {
          void box.offsetWidth;
          box.classList.add('highlight');
        }
      }

      function mvUpdateKeyboardFocus() {
        document.querySelectorAll('#mv-cards-grid .mv-memory-card').forEach((c, idx) => {
          c.classList.toggle('focused', idx === mvState.focusedIndex);
        });
      }

      document.querySelectorAll('.mv-diff-btn').forEach(btn => {
        btn.addEventListener('click', () => mvSelectDifficulty(btn.dataset.mvDiff, false));
      });
      document.getElementById('mv-start-btn').addEventListener('click', mvStartGame);
      document.getElementById('mv-play-again-btn').addEventListener('click', mvStartGame);
      document.getElementById('mv-change-diff-btn').addEventListener('click', mvReturnToMenu);
      document.getElementById('mv-restart-hud-btn').addEventListener('click', mvStartGame);
      document.getElementById('mv-menu-hud-btn').addEventListener('click', mvReturnToMenu);
      document.getElementById('mv-peek-btn').addEventListener('click', mvUsePeek);

      document.getElementById('mv-mute-btn').addEventListener('click', (e) => {
        gMuted = !gMuted;
        const icon = gMuted ? '🔇' : '🔊';
        e.currentTarget.textContent = icon;
        document.getElementById('g-mute-btn').textContent = icon;
      });

      // Controles de Teclado Unificados por Jogo Ativo
      window.addEventListener('keydown', e => {
        if (activeGameId === 'game1') {
          if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') gKeys.left = true;
          if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') gKeys.right = true;
          if (e.key >= '1' && e.key <= '5') selectGameBin(CAT_KEYS[parseInt(e.key, 10) - 1]);
          if (e.code === 'Space' && gameState === 'playing') {
            e.preventDefault();
            selectGameBin(CAT_KEYS[(CAT_KEYS.indexOf(selectedBin) + 1) % CAT_KEYS.length]);
          }
        } else if (activeGameId === 'game2') {
          const startVisible = !document.getElementById('mv-start-screen').classList.contains('hidden');
          const victoryVisible = !document.getElementById('mv-victory-screen').classList.contains('hidden');
          if (startVisible || victoryVisible || mvState.deck.length === 0) return;

          let cols = 4;
          if (window.innerWidth > 520) {
            cols = mvState.difficulty === 'dificil' ? 6 : (mvState.difficulty === 'medio' ? 5 : 4);
          }
          const total = mvState.deck.length;

          if (e.code === 'ArrowRight') {
            mvState.focusedIndex = (mvState.focusedIndex + 1) % total;
            mvUpdateKeyboardFocus();
          } else if (e.code === 'ArrowLeft') {
            mvState.focusedIndex = (mvState.focusedIndex - 1 + total) % total;
            mvUpdateKeyboardFocus();
          } else if (e.code === 'ArrowDown') {
            mvState.focusedIndex = (mvState.focusedIndex + cols) % total;
            mvUpdateKeyboardFocus();
          } else if (e.code === 'ArrowUp') {
            mvState.focusedIndex = (mvState.focusedIndex - cols + total) % total;
            mvUpdateKeyboardFocus();
          } else if (e.code === 'Enter' || e.code === 'Space') {
            e.preventDefault();
            mvFlipCard(mvState.focusedIndex);
          }
        }
      });

      window.addEventListener('keyup', e => {
        if (activeGameId === 'game1') {
          if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') gKeys.left = false;
          if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') gKeys.right = false;
        }
      });

      // ==========================================
      // 4. AJUSTES DE TELA E ACESSIBILIDADE
      // ==========================================
      const a11yDrawer = document.getElementById('a11yDrawer');
      const a11yBackdrop = document.getElementById('a11yBackdrop');
      const openA11yBtn = document.getElementById('openA11yBtn');
      const closeA11yBtn = document.getElementById('closeA11yBtn');
      const resetA11yBtn = document.getElementById('resetA11yBtn');

      const defaultPrefs = { theme: 'dark', size: '16px', contrast: 'normal', spacing: 'normal', motion: 'normal' };
      let userPrefs = { ...defaultPrefs };

      try {
        const saved = localStorage.getItem('sustentasesi_prefs');
        if (saved) userPrefs = { ...defaultPrefs, ...JSON.parse(saved) };
      } catch (e) {}

      function applyPrefs() {
        const root = document.documentElement;
        root.setAttribute('data-theme', userPrefs.theme);
        root.style.setProperty('--base-font-size', userPrefs.size);
        root.setAttribute('data-contrast', userPrefs.contrast);
        root.setAttribute('data-spacing', userPrefs.spacing);
        root.setAttribute('data-motion', userPrefs.motion);

        document.querySelectorAll('[data-pref-theme]').forEach(btn => btn.classList.toggle('active', btn.dataset.prefTheme === userPrefs.theme));
        document.querySelectorAll('[data-pref-size]').forEach(btn => btn.classList.toggle('active', btn.dataset.prefSize === userPrefs.size));
        document.querySelectorAll('[data-pref-contrast]').forEach(btn => btn.classList.toggle('active', btn.dataset.prefContrast === userPrefs.contrast));
        document.querySelectorAll('[data-pref-spacing]').forEach(btn => btn.classList.toggle('active', btn.dataset.prefSpacing === userPrefs.spacing));
        document.querySelectorAll('[data-pref-motion]').forEach(btn => btn.classList.toggle('active', btn.dataset.prefMotion === userPrefs.motion));

        try { localStorage.setItem('sustentasesi_prefs', JSON.stringify(userPrefs)); } catch (e) {}
      }

      function toggleDrawer(open) {
        a11yDrawer.classList.toggle('open', open);
        a11yBackdrop.classList.toggle('open', open);
        syncBodyScrollLock();
      }

      openA11yBtn.addEventListener('click', () => toggleDrawer(true));
      closeA11yBtn.addEventListener('click', () => toggleDrawer(false));
      a11yBackdrop.addEventListener('click', () => toggleDrawer(false));

      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          if (a11yDrawer.classList.contains('open')) toggleDrawer(false);
          else if (reportOverlay.classList.contains('open')) closeReportOverlay();
          else if (gamesOverlay.classList.contains('open')) handleGamesBack();
        }
      });

      document.querySelectorAll('[data-pref-theme]').forEach(btn => btn.addEventListener('click', () => { userPrefs.theme = btn.dataset.prefTheme; applyPrefs(); }));
      document.querySelectorAll('[data-pref-size]').forEach(btn => btn.addEventListener('click', () => { userPrefs.size = btn.dataset.prefSize; applyPrefs(); }));
      document.querySelectorAll('[data-pref-contrast]').forEach(btn => btn.addEventListener('click', () => { userPrefs.contrast = btn.dataset.prefContrast; applyPrefs(); }));
      document.querySelectorAll('[data-pref-spacing]').forEach(btn => btn.addEventListener('click', () => { userPrefs.spacing = btn.dataset.prefSpacing; applyPrefs(); }));
      document.querySelectorAll('[data-pref-motion]').forEach(btn => btn.addEventListener('click', () => { userPrefs.motion = btn.dataset.prefMotion; applyPrefs(); }));
      resetA11yBtn.addEventListener('click', () => { userPrefs = { ...defaultPrefs }; applyPrefs(); });

      applyPrefs();

      // ==========================================
      // 5. BUSCA DE MATERIAIS
      // ==========================================
      const materialsData = [
        { category: 'plastico', title: 'Plástico Duro e Peças 3D', reusable: true, badgeText: 'Reaproveitável', reuse: 'Sim. Sobras limpas viram peças novas ou filamento 3D.', prep: 'Tire etiquetas, metal e deixe seco.', where: 'Bombona do Lab de Plástico ou lixeira Vermelha.', binColor: 'var(--bin-red)' },
        { category: 'plastico', title: 'Garrafas PET e Potes', reusable: true, badgeText: 'Reciclável', reuse: 'Sim. Servem para guardar parafusos na bancada.', prep: 'Esvazie, enxágue rápido e amasse.', where: 'Lixeira Vermelha (Corredor ou Salas).', binColor: 'var(--bin-red)' },
        { category: 'papel', title: 'Caixas de Papelão', reusable: true, badgeText: 'Reuso alto', reuse: 'Sim. Ideal para maquetes, moldes e organizadores.', prep: 'Tire fitas adesivas, grampos e desmonte.', where: 'Bancada do Lab de Modelagem ou lixeira Azul.', binColor: 'var(--bin-blue)' },
        { category: 'papel', title: 'Folhas A4 e Rascunhos', reusable: true, badgeText: 'Reuso no verso', reuse: 'Sim. Use o verso limpo para cálculos.', prep: 'Não amasse e não suje de óleo ou comida.', where: 'Bandeja de rascunho ou lixeira Azul.', binColor: 'var(--bin-blue)' },
        { category: 'eletronicos', title: 'Fios, Cabos e Peças', reusable: true, badgeText: 'Reuso em aula', reuse: 'Sim. Fios acima de 15 cm voltam para montagens.', prep: 'Enrole fios bons; separe peças queimadas.', where: 'Caixa dos Labs de Eletricidade ou lixo eletrônico.', binColor: 'var(--bin-gray)' },
        { category: 'metal', title: 'Chapas, Cavacos e Parafusos', reusable: true, badgeText: 'Sucata / Reuso', reuse: 'Sim. Retalhos servem para treino de solda.', prep: 'Separe aço de alumínio e escorra o óleo.', where: 'Tambores das oficinas ou lixeira Amarela.', binColor: 'var(--bin-yellow)' },
        { category: 'madeira', title: 'Retalhos de MDF e Madeira', reusable: true, badgeText: 'Reaproveitável', reuse: 'Sim. Pedaços acima de 10 cm viram base de protótipo.', prep: 'Tire pregos, parafusos e pó de serra.', where: 'Suporte de madeiras no Lab de Modelagem.', binColor: 'var(--bin-brown)' },
        { category: 'compostos', title: 'Embalagens Metalizadas', reusable: false, badgeText: 'Rejeito', reuse: 'Não. Mistura plástico e metal, não derrete na máquina.', prep: 'Tire farelos e mantenha seco.', where: 'Lixeira Cinza no corredor.', binColor: 'var(--bin-gray)' }
      ];

      const materialsGrid = document.getElementById('materialsGrid');
      const searchInput = document.getElementById('materialSearch');
      const filterButtons = document.querySelectorAll('.filter-bar .btn-pill-secondary');
      let currentFilter = 'todos';

      function renderMaterials() {
        const term = searchInput.value.trim().toLowerCase();
        const filtered = materialsData.filter(item => {
          const matchesCat = currentFilter === 'todos' || item.category === currentFilter;
          const matchesText = item.title.toLowerCase().includes(term) || item.reuse.toLowerCase().includes(term) || item.prep.toLowerCase().includes(term) || item.where.toLowerCase().includes(term);
          return matchesCat && matchesText;
        });

        if (filtered.length === 0) {
          const safeTerm = searchInput.value.replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
          materialsGrid.innerHTML = `<div class="empty-state"><h3 class="card-title" style="margin-bottom: 4px;">Nada encontrado para "${safeTerm}"</h3><p class="qa-item-text" style="color: var(--text-soft);">Consulte o FAQ abaixo ou pergunte ao instrutor da sala.</p></div>`;
          return;
        }

        materialsGrid.innerHTML = filtered.map(item => `
          <article class="material-card">
            <div>
              <div class="card-header">
                <h3 class="card-title">${item.title}</h3>
                <span class="${item.reusable ? 'badge-reusable' : 'badge-discard'}">${item.badgeText}</span>
              </div>
              <div class="qa-list" style="margin-top: 12px;">
                <div><span class="qa-item-label">Reutilizar?</span><p class="qa-item-text">${item.reuse}</p></div>
                <div><span class="qa-item-label">Preparo</span><p class="qa-item-text">${item.prep}</p></div>
                <div><span class="qa-item-label">Descarte</span><p class="qa-item-text">${item.where}</p></div>
              </div>
            </div>
            <div class="card-footer-bin">
              <span class="bin-dot" style="background-color: ${item.binColor};"></span>
              <span>SENAI Pomerode</span>
            </div>
          </article>
        `).join('');
      }

      filterButtons.forEach(btn => {
        btn.addEventListener('click', () => {
          filterButtons.forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          currentFilter = btn.dataset.filter;
          renderMaterials();
        });
      });

      searchInput.addEventListener('input', renderMaterials);
      renderMaterials();

      // ==========================================
      // 6. MAPA DAS SALAS
      // ==========================================
      const roomsData = {
        'lab-plastico': { sector: 'DIREITA', sectorKey: 'leste', title: 'Laboratório de Plástico', nrs: ['NR6', 'NR10', 'NR12'], collectors: ['Bombonas por tipo de plástico (PP, ABS, PET).', 'Lixeira Vermelha para plástico limpo.'], reuse: 'Sobras limpas são moídas e voltam para a injetora e extrusora.' },
        'lab-cnc': { sector: 'FUNDO', sectorKey: 'norte', title: 'Laboratório CNC', nrs: ['NR6', 'NR10', 'NR12', 'NR17'], collectors: ['Caçamba com grade para cavacos com óleo.', 'Tambor fechado para estopas sujas.'], reuse: 'Blocos de alumínio ou nylon são guardados para novos testes.' },
        'lab-usinagem': { sector: 'FUNDO', sectorKey: 'norte', title: 'Laboratório de Usinagem', nrs: ['NR6', 'NR10', 'NR12'], collectors: ['Tambores separados para cavaco de aço e alumínio.', 'Lixeira Amarela para metais limpos.'], reuse: 'Pontas de barras acima de 8 cm viram pinos e buchas.' },
        'lab-soldagem': { sector: 'FUNDO', sectorKey: 'norte', title: 'Laboratório de Soldagem', nrs: ['NR6', 'NR10', 'NR12', 'NR35'], collectors: ['Balde metálico para pontas quentes de eletrodo.', 'Caçamba para chapas soldadas.'], reuse: 'Use os dois lados da chapa para treinar cordão de solda.' },
        'lab-eletrica-industrial': { sector: 'DIREITA', sectorKey: 'leste', title: 'Lab Eletricidade Industrial', nrs: ['NR6', 'NR10', 'NR12'], collectors: ['Caixa para sobras de fios e canaletas.', 'Caixa de lixo eletrônico.'], reuse: 'Cabos maiores que 15 cm voltam para montagem de painéis.' },
        'lab-modelagem': { sector: 'DIREITA', sectorKey: 'leste', title: 'Laboratório de Modelagem', nrs: ['NR10', 'NR12', 'NR17'], collectors: ['Suporte para chapas de papelão e retalhos de MDF.', 'Lixeira Azul para papelão limpo.'], reuse: 'Ponto principal para pegar papelão e madeira para maquetes.' },
        'lab-desenho': { sector: 'ESQUERDA', sectorKey: 'oeste', title: 'Lab de Desenho', nrs: ['NR10', 'NR17'], collectors: ['Bandeja para folhas A4/A3 com verso limpo.', 'Lixeira Azul para papéis.'], reuse: 'Folhas grandes sem amassado servem para rascunho.' },
        'lab-eletrica-predial': { sector: 'ESQUERDA', sectorKey: 'oeste', title: 'Lab Eletricidade Predial', nrs: ['NR6', 'NR10', 'NR12', 'NR35'], collectors: ['Caixa para sobras de fios e conduítes.', 'Caixa para lâmpadas e eletrônicos.'], reuse: 'Eletrodutos e fios são reaproveitados nas cabines.' },
        'sala-aula-1': { sector: 'ESQUERDA', sectorKey: 'oeste', title: 'Sala de Aula 1', nrs: ['NR10', 'NR17'], collectors: ['Lixeira Azul (Papel) e Vermelha (Plástico).'], reuse: 'Folhas limpas de um lado vão para rascunho.' },
        'sala-aula-2': { sector: 'ESQUERDA', sectorKey: 'oeste', title: 'Sala de Aula 2', nrs: ['NR10', 'NR17'], collectors: ['Lixeira Azul (Papel) e Vermelha (Plástico).'], reuse: 'Caixas de papelão vão para o Lab de Modelagem.' },
        'lab-info-1': { sector: 'ESQUERDA', sectorKey: 'oeste', title: 'Lab 1 Informática', nrs: ['NR10', 'NR17'], collectors: ['Lixeira Azul e caixa para cabos/periféricos.'], reuse: 'Cabos bons ficam no armário técnico.' },
        'lab-info-2': { sector: 'ESQUERDA', sectorKey: 'oeste', title: 'Lab 2 Informática', nrs: ['NR10', 'NR17'], collectors: ['Lixeira Azul (Papel) e Vermelha (Plástico).'], reuse: 'Peças funcionais servem para aulas de montagem.' },
        'lab-info-leste': { sector: 'DIREITA', sectorKey: 'leste', title: 'Laboratório de Informática', nrs: ['NR10', 'NR17'], collectors: ['Lixeira Azul, Vermelha e coletor de pilhas.'], reuse: 'Papéis de um lado só viram rascunho.' },
        'corredor': { sector: 'CENTRO', sectorKey: 'central', title: 'Corredor Central', nrs: ['NR17'], collectors: ['Todas as lixeiras: Vermelho, Azul, Amarelo, Verde, Marrom e Cinza.'], reuse: 'Use aqui se a sua sala não tiver o coletor específico.' },
        'recepcao': { sector: 'ENTRADA', sectorKey: 'central', title: 'Recepção', nrs: ['NR17'], collectors: ['Papel, Plástico, Rejeito e coletor de pilhas.'], reuse: 'Devolva crachás provisórios na saída.' },
        'biblioteca': { sector: 'ENTRADA', sectorKey: 'central', title: 'Biblioteca', nrs: ['NR10', 'NR17'], collectors: ['Lixeira Azul e bandeja de rascunho.'], reuse: 'Use folhas da bandeja para anotações.' },
        'sala-reuniao': { sector: 'ENTRADA', sectorKey: 'central', title: 'Sala de Reunião', nrs: ['NR10', 'NR17'], collectors: ['Lixeira Azul, Vermelha e Marrom.'], reuse: 'Pastas plásticas são guardadas para eventos.' }
      };

      const roomNodes = document.querySelectorAll('.room-node');
      const sectorButtons = document.querySelectorAll('.sector-pills .btn-pill-secondary');

      function selectRoom(roomId) {
        const data = roomsData[roomId];
        if (!data) return;
        roomNodes.forEach(node => node.classList.toggle('selected', node.dataset.room === roomId));
        document.getElementById('detailSector').textContent = data.sector;
        document.getElementById('detailTitle').textContent = data.title;
        document.getElementById('detailNrs').innerHTML = data.nrs.map(nr => `<span class="nr-tag">${nr}</span>`).join('');
        document.getElementById('detailCollectors').innerHTML = data.collectors.map(col => `<li>${col}</li>`).join('');
        document.getElementById('detailReuse').textContent = data.reuse;
      }

      roomNodes.forEach(node => node.addEventListener('click', () => selectRoom(node.dataset.room)));

      sectorButtons.forEach(btn => {
        btn.addEventListener('click', () => {
          sectorButtons.forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          const sector = btn.dataset.sector;
          roomNodes.forEach(node => {
            const roomInfo = roomsData[node.dataset.room];
            if (!roomInfo) return;
            node.style.opacity = (sector === 'todos' || roomInfo.sectorKey === sector) ? '1' : '0.25';
          });
          const firstMatch = Object.keys(roomsData).find(key => sector === 'todos' || roomsData[key].sectorKey === sector);
          if (firstMatch) selectRoom(firstMatch);
        });
      });

      selectRoom('lab-plastico');

      // ==========================================
      // 7. IDEIAS E MÁQUINAS
      // ==========================================
      const ideasData = {
        oficina: [
          {
            badge: 'PAPELÃO',
            title: 'Maquetes e Protótipos',
            desc: 'Teste medidas e formatos em papelão antes de cortar madeira ou metal.',
            steps: ['1. Pegue chapas no Lab de Modelagem.', '2. Corte com régua metálica e estilete.', '3. Monte por encaixe para reciclar depois.'],
            svg: `<svg width="140" height="90" viewBox="0 0 160 110" fill="none" stroke="var(--svg-stroke)" stroke-width="1.5"><polygon points="30,75 80,95 130,75 80,55" stroke="var(--accent-hover)"/><polyline points="30,75 30,40 80,60 130,40 130,75"/><polyline points="30,40 80,20 130,40"/><line x1="80" y1="60" x2="80" y2="95"/></svg>`
          },
          {
            badge: 'PAPELÃO + POTES',
            title: 'Organizador de Bancada',
            desc: 'Divisórias de papelão e fundos de garrafa PET para separar parafusos.',
            steps: ['1. Corte tiras de 8 cm e encaixe em cruz.', '2. Use fundos de potes limpos como bandejas.', '3. Identifique cada nicho com etiqueta.'],
            svg: `<svg width="140" height="90" viewBox="0 0 160 110" fill="none" stroke="var(--svg-stroke)" stroke-width="1.5"><rect x="25" y="25" width="110" height="65" rx="4"/><line x1="62" y1="25" x2="62" y2="90"/><line x1="98" y1="25" x2="98" y2="90"/><line x1="25" y1="57" x2="135" y2="57" stroke="var(--accent-hover)"/></svg>`
          }
        ],
        industrial: [
          {
            badge: 'INJETORA',
            title: 'Injetora de Plástico',
            desc: 'Derrete sobras moídas e injeta sob pressão em um molde fechado.',
            steps: ['1. Plástico moído entra pelo funil.', '2. Cilindro aquece e funde o material.', '3. Molde preenche, esfria e libera a peça pronta.'],
            svg: `<svg width="200" height="90" viewBox="0 0 220 110" fill="none" stroke="var(--svg-stroke)" stroke-width="1.5"><polygon points="45,15 75,15 65,40 55,40" stroke="var(--accent-good)"/><rect x="35" y="40" width="95" height="24" rx="2"/><line x1="42" y1="52" x2="122" y2="52" stroke-dasharray="4 3"/><polygon points="130,46 142,52 130,58"/><rect x="142" y="28" width="42" height="48" rx="3" stroke="var(--accent-hover)"/><rect x="155" y="42" width="16" height="20" stroke="var(--accent-good)"/></svg>`
          },
          {
            badge: 'EXTRUSORA',
            title: 'Extrusora de Filamento',
            desc: 'Empurra plástico derretido por um bico calibrado para fazer filamento 3D.',
            steps: ['1. Rosca interna empurra e derrete o plástico.', '2. Massa passa pelo bico redondo calibrado.', '3. Fio esfria na água e enrola no carretel.'],
            svg: `<svg width="200" height="90" viewBox="0 0 220 110" fill="none" stroke="var(--svg-stroke)" stroke-width="1.5"><polygon points="30,18 56,18 48,42 38,42" stroke="var(--accent-good)"/><rect x="25" y="42" width="105" height="22" rx="2"/><rect x="130" y="45" width="14" height="16" stroke="var(--accent-hover)"/><path d="M144 53 C165 53, 165 78, 185 78" stroke="var(--accent-good)" stroke-width="2"/><circle cx="192" cy="68" r="16"/><circle cx="192" cy="68" r="5"/></svg>`
          }
        ]
      };

      const ideasGrid = document.getElementById('ideasGrid');
      const tabButtons = document.querySelectorAll('.tabs-bar .btn-pill-secondary');

      function renderIdeas(tabKey) {
        const list = ideasData[tabKey] || ideasData.oficina;
        ideasGrid.innerHTML = list.map(idea => `
          <article class="idea-card">
            <div class="idea-visual">
              <span class="idea-visual-badge">${idea.badge}</span>
              ${idea.svg}
            </div>
            <div class="idea-body">
              <h3 class="card-title">${idea.title}</h3>
              <p class="qa-item-text" style="color: var(--text-soft);">${idea.desc}</p>
              <ul class="idea-steps">${idea.steps.map(step => `<li>${step}</li>`).join('')}</ul>
            </div>
          </article>
        `).join('');
      }

      tabButtons.forEach(btn => {
        btn.addEventListener('click', () => {
          tabButtons.forEach(b => { b.classList.remove('active'); b.setAttribute('aria-selected', 'false'); });
          btn.classList.add('active');
          btn.setAttribute('aria-selected', 'true');
          renderIdeas(btn.dataset.tab);
        });
      });

      renderIdeas('oficina');
    });
  </script>
</body>
</html>
