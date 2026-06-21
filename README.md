<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NO FLOCKIN — Designed in South Africa</title>
  <meta name="description" content="No Flockin — Premium SA streetwear. The 27 Tracksuit. Taxi stripe heritage. Designed in South Africa.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Barlow:wght@300;400;500;600&family=Barlow+Condensed:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    /* ===== RESET ===== */
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    /* ===== VARIABLES ===== */
    :root {
      --bg-base: #080808;
      --bg-surface: #0f0f0f;
      --bg-elevated: #161616;
      --bg-card: #111111;
      --border: rgba(255,255,255,0.06);
      --border-strong: rgba(255,255,255,0.12);
      --text-primary: #f2f2f2;
      --text-secondary: rgba(242,242,242,0.55);
      --text-muted: rgba(242,242,242,0.3);
      --stripe-red: #d42b2b;
      --stripe-yellow: #f5c518;
      --stripe-green: #1a8a3c;
      --stripe-blue: #1a3a8a;
      --stripe-black: #111;
      --stripe-white: #fff;
      --accent: #d42b2b;
      --accent-glow: rgba(212,43,43,0.3);
      --font-display: 'Bebas Neue', sans-serif;
      --font-body: 'Barlow', sans-serif;
      --font-condensed: 'Barlow Condensed', sans-serif;
      --nav-h: 70px;
    }

    /* ===== BASE ===== */
    body {
      background: var(--bg-base);
      color: var(--text-primary);
      font-family: var(--font-body);
      font-size: 1rem;
      line-height: 1.6;
      overflow-x: hidden;
    }
    body::after {
      content: '';
      position: fixed; inset: 0; z-index: 0; pointer-events: none;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E");
      opacity: 0.4;
    }
    img { display: block; width: 100%; }
    a { text-decoration: none; color: inherit; }
    button { cursor: pointer; font-family: var(--font-body); border: none; background: none; }

    /* ===== TAXI STRIPE BAR ===== */
    .taxi-stripe-bar {
      display: flex;
      height: 4px;
      width: 100%;
    }
    .taxi-stripe-bar span { flex: 1; }
    .taxi-stripe-bar .s1 { background: var(--stripe-red); }
    .taxi-stripe-bar .s2 { background: var(--stripe-yellow); }
    .taxi-stripe-bar .s3 { background: var(--stripe-green); }
    .taxi-stripe-bar .s4 { background: var(--stripe-blue); }
    .taxi-stripe-bar .s5 { background: var(--stripe-black); }
    .taxi-stripe-bar .s6 { background: var(--stripe-white); }

    /* ===== ANNOUNCEMENT BAR ===== */
    .announcement {
      background: var(--bg-surface);
      border-bottom: 1px solid var(--border);
      padding: 10px 20px;
      text-align: center;
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      letter-spacing: 0.1em;
      color: var(--text-secondary);
      display: flex;
      justify-content: center;
      gap: 40px;
      overflow: hidden;
    }
    .announcement span { white-space: nowrap; }

    /* ===== NAV ===== */
    nav {
      position: sticky; top: 0; z-index: 100;
      background: rgba(8,8,8,0.92);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border-bottom: 1px solid var(--border);
      height: var(--nav-h);
      display: flex; align-items: center;
      padding: 0 40px;
      transition: all 0.3s ease;
    }
    .nav-inner {
      max-width: 1400px; margin: 0 auto; width: 100%;
      display: flex; align-items: center; justify-content: space-between;
    }
    .nav-logo {
      font-family: var(--font-display);
      font-size: 1.8rem;
      letter-spacing: 0.05em;
      color: var(--text-primary);
    }
    .nav-logo span { color: var(--accent); }
    .nav-links {
      display: flex; gap: 32px; list-style: none;
    }
    .nav-links a {
      font-family: var(--font-condensed);
      font-size: 0.85rem;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--text-secondary);
      transition: color 0.2s ease;
      position: relative;
    }
    .nav-links a::after {
      content: '';
      position: absolute; bottom: -4px; left: 0;
      width: 0; height: 1px;
      background: var(--accent);
      transition: width 0.3s cubic-bezier(0.16,1,0.3,1);
    }
    .nav-links a:hover { color: var(--text-primary); }
    .nav-links a:hover::after { width: 100%; }
    .nav-actions { display: flex; gap: 16px; align-items: center; }
    .nav-btn {
      background: var(--accent);
      color: #fff;
      padding: 9px 22px;
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      transition: all 0.2s cubic-bezier(0.16,1,0.3,1);
    }
    .nav-btn:hover {
      background: #b82222;
      transform: translateY(-1px);
      box-shadow: 0 6px 20px var(--accent-glow);
    }
    .hamburger {
      display: none;
      flex-direction: column; gap: 5px;
      padding: 4px;
    }
    .hamburger span {
      display: block; width: 24px; height: 2px;
      background: var(--text-primary);
      transition: all 0.3s ease;
    }

    /* Mobile menu */
    .mobile-menu {
      display: none;
      position: fixed; top: 0; right: -100%; width: 80%; max-width: 320px; height: 100vh;
      background: var(--bg-surface);
      border-left: 1px solid var(--border);
      z-index: 200;
      padding: 80px 32px 32px;
      flex-direction: column;
      gap: 8px;
      transition: right 0.4s cubic-bezier(0.16,1,0.3,1);
    }
    .mobile-menu.open { right: 0; display: flex; }
    .mobile-overlay {
      display: none; position: fixed; inset: 0; z-index: 150;
      background: rgba(0,0,0,0.7);
    }
    .mobile-overlay.open { display: block; }
    .mobile-menu a {
      font-family: var(--font-condensed);
      font-size: 1.2rem;
      font-weight: 600;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text-secondary);
      padding: 14px 0;
      border-bottom: 1px solid var(--border);
      transition: color 0.2s ease;
    }
    .mobile-menu a:hover { color: var(--text-primary); }
    .mobile-close {
      position: absolute; top: 24px; right: 24px;
      font-size: 1.5rem; color: var(--text-secondary);
      cursor: pointer;
    }

    /* ===== HERO ===== */
    .hero {
      position: relative;
      min-height: calc(100vh - var(--nav-h));
      display: flex; align-items: center;
      overflow: hidden;
      background: var(--bg-base);
    }
    .hero-bg-stripes {
      position: absolute; top: 0; right: 0;
      width: 50%; height: 100%;
      pointer-events: none;
      opacity: 0.07;
    }
    .hero-stripe-set {
      position: absolute; top: 0; right: 0;
      width: 100%; height: 100%;
      display: flex; gap: 4px;
      transform: skewX(-8deg) translateX(40px);
    }
    .hero-stripe-set div { flex: 1; }
    .hero-stripe-set .hs1 { background: var(--stripe-red); }
    .hero-stripe-set .hs2 { background: var(--stripe-yellow); }
    .hero-stripe-set .hs3 { background: var(--stripe-green); }
    .hero-stripe-set .hs4 { background: var(--stripe-blue); }

    .hero-inner {
      max-width: 1400px; margin: 0 auto; width: 100%;
      padding: 80px 40px;
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 60px; align-items: center;
      position: relative; z-index: 2;
    }
    .hero-text {}
    .hero-label {
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 20px;
      display: flex; align-items: center; gap: 12px;
    }
    .hero-label::before {
      content: '';
      display: block; width: 32px; height: 1px;
      background: var(--accent);
    }
    .hero-title {
      font-family: var(--font-display);
      font-size: clamp(5rem, 10vw, 10rem);
      line-height: 0.9;
      letter-spacing: 0.02em;
      margin-bottom: 12px;
      animation: fadeUp 0.9s cubic-bezier(0.16,1,0.3,1) both;
    }
    .hero-title .line2 {
      color: transparent;
      -webkit-text-stroke: 1px rgba(255,255,255,0.25);
    }
    .hero-sub {
      font-family: var(--font-condensed);
      font-size: 1.1rem;
      font-weight: 400;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--text-secondary);
      margin-bottom: 40px;
      animation: fadeUp 0.9s 0.1s cubic-bezier(0.16,1,0.3,1) both;
    }
    .hero-actions {
      display: flex; gap: 16px; flex-wrap: wrap;
      animation: fadeUp 0.9s 0.2s cubic-bezier(0.16,1,0.3,1) both;
    }
    .btn-primary {
      background: var(--accent);
      color: #fff;
      padding: 16px 40px;
      font-family: var(--font-condensed);
      font-size: 0.9rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      transition: all 0.2s cubic-bezier(0.16,1,0.3,1);
      display: inline-block;
    }
    .btn-primary:hover {
      background: #b82222;
      transform: translateY(-2px);
      box-shadow: 0 12px 32px var(--accent-glow);
    }
    .btn-ghost {
      border: 1px solid var(--border-strong);
      color: var(--text-primary);
      padding: 16px 40px;
      font-family: var(--font-condensed);
      font-size: 0.9rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      transition: all 0.2s cubic-bezier(0.16,1,0.3,1);
      display: inline-block;
    }
    .btn-ghost:hover {
      border-color: var(--text-primary);
      background: rgba(255,255,255,0.04);
      transform: translateY(-2px);
    }
    .hero-visual {
      position: relative;
      animation: fadeUp 0.9s 0.15s cubic-bezier(0.16,1,0.3,1) both;
    }
    .hero-product-frame {
      position: relative;
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      overflow: hidden;
      aspect-ratio: 3/4;
      display: flex; align-items: center; justify-content: center;
    }
    .hero-product-frame::before {
      content: '';
      position: absolute; inset: 0;
      background: radial-gradient(ellipse at 50% 0%, rgba(212,43,43,0.08) 0%, transparent 60%);
    }
    .tracksuit-placeholder {
      width: 75%;
      height: 85%;
      display: flex; align-items: center; justify-content: center;
      position: relative;
    }
    /* SVG tracksuit illustration */
    .hero-tag {
      position: absolute;
      bottom: 24px; left: 24px;
      background: var(--bg-surface);
      border: 1px solid var(--border);
      padding: 16px 20px;
    }
    .hero-tag-name {
      font-family: var(--font-display);
      font-size: 1.4rem;
      letter-spacing: 0.05em;
    }
    .hero-tag-price {
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      color: var(--text-secondary);
      letter-spacing: 0.1em;
      margin-top: 2px;
    }
    .hero-tag-badge {
      position: absolute; top: 24px; right: 24px;
      background: var(--accent);
      color: #fff;
      font-family: var(--font-condensed);
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      padding: 6px 12px;
    }

    /* ===== STRIPE DIVIDER ===== */
    .stripe-divider {
      display: flex;
      height: 6px;
      width: 100%;
    }
    .stripe-divider span { flex: 1; }
    .stripe-divider .d1 { background: var(--stripe-black); }
    .stripe-divider .d2 { background: var(--stripe-yellow); }
    .stripe-divider .d3 { background: var(--stripe-green); }
    .stripe-divider .d4 { background: var(--stripe-red); }
    .stripe-divider .d5 { background: var(--stripe-white); }
    .stripe-divider .d6 { background: var(--stripe-blue); }
    .stripe-divider .d7 { background: var(--stripe-black); }

    /* ===== SCROLL TICKER ===== */
    .ticker {
      background: var(--bg-surface);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      overflow: hidden;
      padding: 18px 0;
    }
    .ticker-track {
      display: flex;
      animation: ticker 25s linear infinite;
      width: max-content;
    }
    .ticker-item {
      font-family: var(--font-display);
      font-size: 1.1rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text-muted);
      padding: 0 40px;
      display: flex; align-items: center; gap: 40px;
      white-space: nowrap;
    }
    .ticker-item .dot {
      width: 6px; height: 6px; border-radius: 50%;
      background: var(--accent);
      flex-shrink: 0;
    }
    @keyframes ticker {
      from { transform: translateX(0); }
      to { transform: translateX(-50%); }
    }

    /* ===== SECTION BASE ===== */
    section { position: relative; }
    .section-inner {
      max-width: 1400px; margin: 0 auto;
      padding: clamp(60px, 10vw, 120px) 40px;
    }
    .section-header {
      margin-bottom: 56px;
      display: flex; align-items: flex-end; justify-content: space-between;
      gap: 20px; flex-wrap: wrap;
    }
    .section-label {
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 10px;
    }
    .section-title {
      font-family: var(--font-display);
      font-size: clamp(2.5rem, 5vw, 4.5rem);
      letter-spacing: 0.02em;
      line-height: 1;
    }
    .view-all {
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--text-secondary);
      display: flex; align-items: center; gap: 8px;
      transition: color 0.2s ease;
      white-space: nowrap;
    }
    .view-all::after { content: '→'; }
    .view-all:hover { color: var(--text-primary); }

    /* ===== PRODUCT GRID ===== */
    .product-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 2px;
    }
    .product-card {
      background: var(--bg-card);
      cursor: pointer;
      position: relative;
      overflow: hidden;
      transition: transform 0.3s cubic-bezier(0.16,1,0.3,1);
    }
    .product-card:hover { transform: translateY(-4px); }
    .product-card:hover .product-overlay { opacity: 1; }
    .product-card:hover .product-img-inner { transform: scale(1.04); }
    .product-img {
      aspect-ratio: 3/4;
      overflow: hidden;
      position: relative;
    }
    .product-img-inner {
      width: 100%; height: 100%;
      background: var(--bg-elevated);
      display: flex; align-items: center; justify-content: center;
      transition: transform 0.5s cubic-bezier(0.16,1,0.3,1);
    }
    .product-overlay {
      position: absolute; inset: 0;
      background: rgba(8,8,8,0.4);
      display: flex; align-items: center; justify-content: center;
      opacity: 0;
      transition: opacity 0.3s ease;
    }
    .overlay-btn {
      background: var(--text-primary);
      color: var(--bg-base);
      padding: 12px 28px;
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
    }
    .product-info {
      padding: 16px;
      border-top: 1px solid var(--border);
    }
    .product-name {
      font-family: var(--font-condensed);
      font-size: 1rem;
      font-weight: 600;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      margin-bottom: 4px;
    }
    .product-price {
      font-family: var(--font-condensed);
      font-size: 0.85rem;
      color: var(--text-secondary);
      letter-spacing: 0.05em;
    }
    .product-badge {
      position: absolute; top: 12px; left: 12px;
      background: var(--accent);
      color: #fff;
      font-family: var(--font-condensed);
      font-size: 0.65rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      padding: 4px 10px;
      z-index: 2;
    }
    .product-badge.new { background: var(--stripe-green); }
    .colourway-dots {
      display: flex; gap: 6px; margin-top: 8px;
    }
    .cdot {
      width: 12px; height: 12px; border-radius: 50%;
      border: 1px solid var(--border-strong);
      cursor: pointer;
      transition: transform 0.2s ease;
    }
    .cdot:hover { transform: scale(1.2); }
    .cdot.black { background: #111; }
    .cdot.grey { background: #888; }

    /* ===== FEATURED (hero product) ===== */
    .featured {
      background: var(--bg-surface);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }
    .featured-inner {
      max-width: 1400px; margin: 0 auto;
      display: grid; grid-template-columns: 1fr 1fr;
      min-height: 600px;
    }
    .featured-visual {
      position: relative;
      background: var(--bg-elevated);
      overflow: hidden;
      display: flex; align-items: center; justify-content: center;
      padding: 60px;
    }
    .featured-visual::before {
      content: '';
      position: absolute; bottom: 0; left: 0; right: 0; height: 4px;
      background: linear-gradient(90deg, var(--stripe-red), var(--stripe-yellow), var(--stripe-green));
    }
    .featured-content {
      padding: clamp(40px, 6vw, 80px);
      display: flex; flex-direction: column; justify-content: center;
    }
    .featured-eyebrow {
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 16px;
      display: flex; align-items: center; gap: 12px;
    }
    .featured-eyebrow::before {
      content: '';
      display: block; width: 32px; height: 1px;
      background: var(--accent);
    }
    .featured-title {
      font-family: var(--font-display);
      font-size: clamp(3rem, 6vw, 6rem);
      line-height: 0.9;
      letter-spacing: 0.02em;
      margin-bottom: 24px;
    }
    .featured-desc {
      color: var(--text-secondary);
      font-size: 0.95rem;
      line-height: 1.8;
      margin-bottom: 32px;
      max-width: 400px;
    }
    .featured-specs {
      display: flex; gap: 32px; margin-bottom: 40px; flex-wrap: wrap;
    }
    .spec-item {}
    .spec-label {
      font-family: var(--font-condensed);
      font-size: 0.7rem;
      font-weight: 600;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 4px;
    }
    .spec-value {
      font-family: var(--font-condensed);
      font-size: 0.9rem;
      font-weight: 600;
      letter-spacing: 0.05em;
    }
    .featured-price {
      font-family: var(--font-display);
      font-size: 2.5rem;
      margin-bottom: 24px;
      letter-spacing: 0.02em;
    }

    /* ===== SIZE SELECTOR ===== */
    .sizes { display: flex; gap: 8px; margin-bottom: 32px; flex-wrap: wrap; }
    .size-btn {
      width: 44px; height: 44px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--text-secondary);
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.05em;
      transition: all 0.2s ease;
    }
    .size-btn:hover, .size-btn.active {
      border-color: var(--text-primary);
      color: var(--text-primary);
      background: rgba(255,255,255,0.04);
    }
    .size-btn.active { background: var(--text-primary); color: var(--bg-base); }

    /* ===== COLOURWAYS SECTION ===== */
    .colourways-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2px;
    }
    .colourway-card {
      position: relative;
      aspect-ratio: 4/5;
      overflow: hidden;
      cursor: pointer;
    }
    .colourway-card-inner {
      width: 100%; height: 100%;
      display: flex; align-items: center; justify-content: center;
      transition: transform 0.5s cubic-bezier(0.16,1,0.3,1);
    }
    .colourway-card:hover .colourway-card-inner { transform: scale(1.03); }
    .cw-01 { background: linear-gradient(160deg, #111 40%, #1a1a1a 100%); }
    .cw-02 { background: linear-gradient(160deg, #b0b0b0 0%, #d0d0d0 60%, #e8e8e8 100%); }
    .colourway-info {
      position: absolute; bottom: 0; left: 0; right: 0;
      padding: 24px;
      background: linear-gradient(to top, rgba(0,0,0,0.8) 0%, transparent 100%);
    }
    .cw-label {
      font-family: var(--font-display);
      font-size: 1.5rem;
      letter-spacing: 0.05em;
    }
    .cw-sub {
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: rgba(255,255,255,0.6);
    }
    .stripe-sample {
      display: flex; gap: 3px; margin-top: 12px; width: 80px;
    }
    .stripe-sample span { flex: 1; height: 4px; }

    /* ===== SPECS TABLE ===== */
    .specs-section { background: var(--bg-surface); }
    .specs-tabs {
      display: flex; gap: 0;
      border-bottom: 1px solid var(--border);
      margin-bottom: 40px;
    }
    .spec-tab {
      font-family: var(--font-condensed);
      font-size: 0.85rem;
      font-weight: 600;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 16px 24px;
      color: var(--text-muted);
      cursor: pointer;
      border-bottom: 2px solid transparent;
      margin-bottom: -1px;
      transition: all 0.2s ease;
    }
    .spec-tab.active { color: var(--text-primary); border-bottom-color: var(--accent); }
    .spec-tab:hover { color: var(--text-secondary); }
    .specs-panel { display: none; }
    .specs-panel.active { display: block; }
    .specs-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1px;
      background: var(--border);
    }
    .spec-row {
      background: var(--bg-surface);
      padding: 20px 24px;
    }
    .spec-key {
      font-family: var(--font-condensed);
      font-size: 0.7rem;
      font-weight: 600;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 6px;
    }
    .spec-val {
      font-family: var(--font-condensed);
      font-size: 0.95rem;
      font-weight: 600;
      letter-spacing: 0.03em;
    }
    /* Measurements table */
    .measurements-table {
      width: 100%;
      border-collapse: collapse;
    }
    .measurements-table th {
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--text-muted);
      padding: 12px 16px;
      text-align: left;
      border-bottom: 1px solid var(--border);
    }
    .measurements-table td {
      font-family: var(--font-condensed);
      font-size: 0.9rem;
      padding: 14px 16px;
      border-bottom: 1px solid var(--border);
      color: var(--text-secondary);
    }
    .measurements-table tr:hover td { background: rgba(255,255,255,0.02); }

    /* ===== EMAIL / NEWSLETTER ===== */
    .email-section {
      background: var(--bg-elevated);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }
    .email-inner {
      max-width: 1400px; margin: 0 auto;
      padding: clamp(60px, 8vw, 100px) 40px;
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 80px; align-items: center;
    }
    .email-text .section-label { margin-bottom: 12px; }
    .email-title {
      font-family: var(--font-display);
      font-size: clamp(2.5rem, 5vw, 5rem);
      line-height: 0.95;
      letter-spacing: 0.02em;
      margin-bottom: 20px;
    }
    .email-desc {
      color: var(--text-secondary);
      font-size: 0.95rem;
      line-height: 1.7;
      max-width: 380px;
    }
    .email-form-wrap {}
    .email-perks {
      display: flex; gap: 24px; flex-wrap: wrap;
      margin-bottom: 32px;
    }
    .perk {
      display: flex; align-items: center; gap: 8px;
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text-secondary);
    }
    .perk-icon { color: var(--accent); font-size: 1rem; }
    .email-form {
      display: flex; gap: 0;
      border: 1px solid var(--border-strong);
    }
    .email-input {
      flex: 1;
      background: transparent;
      border: none;
      padding: 16px 20px;
      color: var(--text-primary);
      font-family: var(--font-body);
      font-size: 0.9rem;
      outline: none;
    }
    .email-input::placeholder { color: var(--text-muted); }
    .email-submit {
      background: var(--accent);
      color: #fff;
      padding: 16px 28px;
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      cursor: pointer;
      border: none;
      transition: background 0.2s ease;
      white-space: nowrap;
    }
    .email-submit:hover { background: #b82222; }
    .email-disclaimer {
      font-size: 0.75rem;
      color: var(--text-muted);
      margin-top: 12px;
    }
    /* Success state */
    .email-success {
      display: none;
      background: rgba(26,138,60,0.1);
      border: 1px solid rgba(26,138,60,0.3);
      padding: 16px 20px;
      font-family: var(--font-condensed);
      font-size: 0.9rem;
      color: #5dba7a;
      letter-spacing: 0.05em;
    }

    /* ===== CHAT WIDGET ===== */
    .chat-widget {
      position: fixed;
      bottom: 32px; right: 32px;
      z-index: 500;
    }
    .chat-bubble {
      width: 56px; height: 56px;
      background: var(--accent);
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      cursor: pointer;
      box-shadow: 0 8px 32px var(--accent-glow);
      transition: all 0.3s cubic-bezier(0.16,1,0.3,1);
      position: relative;
      z-index: 2;
    }
    .chat-bubble:hover { transform: scale(1.1); box-shadow: 0 12px 40px var(--accent-glow); }
    .chat-bubble svg { width: 24px; height: 24px; fill: #fff; }
    .chat-notif {
      position: absolute; top: -4px; right: -4px;
      width: 18px; height: 18px;
      background: var(--stripe-yellow);
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 0.6rem;
      font-weight: 700;
      color: #000;
    }
    .chat-panel {
      position: absolute;
      bottom: 70px; right: 0;
      width: 320px;
      background: var(--bg-surface);
      border: 1px solid var(--border);
      display: none;
      flex-direction: column;
      box-shadow: 0 24px 64px rgba(0,0,0,0.6);
    }
    .chat-panel.open { display: flex; }
    .chat-header {
      background: var(--accent);
      padding: 20px;
      display: flex; align-items: center; gap: 12px;
    }
    .chat-avatar {
      width: 36px; height: 36px;
      background: rgba(255,255,255,0.2);
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-family: var(--font-display);
      font-size: 1rem;
      color: #fff;
    }
    .chat-header-info {}
    .chat-header-name {
      font-family: var(--font-condensed);
      font-size: 0.9rem;
      font-weight: 700;
      letter-spacing: 0.05em;
      color: #fff;
    }
    .chat-header-status {
      font-size: 0.7rem;
      color: rgba(255,255,255,0.7);
      display: flex; align-items: center; gap: 5px;
    }
    .chat-header-status::before {
      content: '';
      width: 6px; height: 6px; border-radius: 50%;
      background: #5dba7a;
    }
    .chat-body {
      padding: 20px;
      display: flex; flex-direction: column; gap: 12px;
      min-height: 180px;
    }
    .chat-msg {
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      padding: 12px 16px;
      font-size: 0.85rem;
      color: var(--text-secondary);
      line-height: 1.6;
      max-width: 85%;
    }
    .chat-msg.bot { align-self: flex-start; }
    .chat-msg.user { align-self: flex-end; background: var(--accent); border-color: var(--accent); color: #fff; }
    .chat-typing {
      display: flex; gap: 4px; align-items: center; padding: 4px 0;
    }
    .chat-dot {
      width: 6px; height: 6px; border-radius: 50%;
      background: var(--text-muted);
      animation: typingDot 1.2s ease-in-out infinite;
    }
    .chat-dot:nth-child(2) { animation-delay: 0.2s; }
    .chat-dot:nth-child(3) { animation-delay: 0.4s; }
    @keyframes typingDot {
      0%, 80%, 100% { opacity: 0.3; transform: scale(1); }
      40% { opacity: 1; transform: scale(1.2); }
    }
    .chat-quick-replies {
      display: flex; flex-wrap: wrap; gap: 6px;
      padding: 0 20px;
    }
    .qr-btn {
      background: transparent;
      border: 1px solid var(--border-strong);
      color: var(--text-secondary);
      padding: 6px 12px;
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.05em;
      cursor: pointer;
      transition: all 0.2s ease;
      text-transform: uppercase;
    }
    .qr-btn:hover { border-color: var(--accent); color: var(--text-primary); }
    .chat-input-row {
      display: flex;
      border-top: 1px solid var(--border);
      margin-top: 16px;
    }
    .chat-input {
      flex: 1;
      background: transparent;
      border: none;
      padding: 14px 16px;
      color: var(--text-primary);
      font-family: var(--font-body);
      font-size: 0.85rem;
      outline: none;
    }
    .chat-input::placeholder { color: var(--text-muted); }
    .chat-send {
      padding: 14px 16px;
      background: transparent;
      border: none;
      color: var(--accent);
      cursor: pointer;
      font-size: 1.1rem;
      transition: transform 0.2s ease;
    }
    .chat-send:hover { transform: translateX(2px); }

    /* ===== STORY SECTION ===== */
    .story-section { background: var(--bg-base); }
    .story-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: center;
    }
    .story-visual {
      position: relative;
    }
    .story-img-main {
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      aspect-ratio: 4/5;
      display: flex; align-items: center; justify-content: center;
      overflow: hidden;
    }
    .story-img-accent {
      position: absolute;
      bottom: -24px; right: -24px;
      width: 50%;
      background: var(--bg-surface);
      border: 1px solid var(--border);
      border-left: 4px solid var(--accent);
      padding: 24px;
    }
    .story-stat {
      font-family: var(--font-display);
      font-size: 2.5rem;
      letter-spacing: 0.02em;
    }
    .story-stat-label {
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--text-muted);
    }
    .story-text {}
    .story-body {
      color: var(--text-secondary);
      font-size: 0.95rem;
      line-height: 1.8;
      margin-bottom: 32px;
    }
    .story-pillars {
      display: grid; grid-template-columns: 1fr 1fr; gap: 16px;
      margin-bottom: 40px;
    }
    .pillar {
      border: 1px solid var(--border);
      padding: 20px;
      background: var(--bg-surface);
    }
    .pillar-icon { font-size: 1.4rem; margin-bottom: 8px; }
    .pillar-name {
      font-family: var(--font-condensed);
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 4px;
    }
    .pillar-desc {
      font-size: 0.8rem;
      color: var(--text-muted);
      line-height: 1.5;
    }

    /* ===== TESTIMONIALS ===== */
    .reviews-section { background: var(--bg-surface); }
    .reviews-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 2px;
    }
    .review-card {
      background: var(--bg-card);
      padding: 32px;
      border: 1px solid var(--border);
      transition: border-color 0.2s ease;
    }
    .review-card:hover { border-color: var(--border-strong); }
    .review-stars {
      display: flex; gap: 4px; margin-bottom: 16px;
    }
    .star { color: var(--stripe-yellow); font-size: 0.9rem; }
    .review-text {
      font-size: 0.9rem;
      color: var(--text-secondary);
      line-height: 1.8;
      margin-bottom: 20px;
      font-style: italic;
    }
    .review-author {
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
    }
    .review-location {
      font-size: 0.75rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    /* ===== SHIPPING / TRUST BAR ===== */
    .trust-bar {
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }
    .trust-inner {
      max-width: 1400px; margin: 0 auto;
      display: grid; grid-template-columns: repeat(4, 1fr);
      border-left: 1px solid var(--border);
    }
    .trust-item {
      padding: 32px 28px;
      border-right: 1px solid var(--border);
      display: flex; flex-direction: column; gap: 8px;
    }
    .trust-icon { font-size: 1.6rem; margin-bottom: 4px; }
    .trust-title {
      font-family: var(--font-condensed);
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
    }
    .trust-desc {
      font-size: 0.8rem;
      color: var(--text-muted);
      line-height: 1.5;
    }

    /* ===== FOOTER ===== */
    footer {
      background: var(--bg-base);
      border-top: 1px solid var(--border);
      padding: 80px 40px 40px;
    }
    .footer-inner {
      max-width: 1400px; margin: 0 auto;
    }
    .footer-top {
      display: grid;
      grid-template-columns: 1.5fr 1fr 1fr 1fr;
      gap: 60px;
      margin-bottom: 60px;
    }
    .footer-brand {}
    .footer-logo {
      font-family: var(--font-display);
      font-size: 2.2rem;
      letter-spacing: 0.05em;
      margin-bottom: 16px;
    }
    .footer-tagline {
      font-family: var(--font-condensed);
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 20px;
    }
    .footer-social {
      display: flex; gap: 12px;
    }
    .social-link {
      width: 36px; height: 36px;
      border: 1px solid var(--border);
      display: flex; align-items: center; justify-content: center;
      font-size: 0.85rem;
      color: var(--text-muted);
      transition: all 0.2s ease;
    }
    .social-link:hover { border-color: var(--text-primary); color: var(--text-primary); }
    .footer-col-title {
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 20px;
    }
    .footer-links { list-style: none; display: flex; flex-direction: column; gap: 10px; }
    .footer-links a {
      font-size: 0.875rem;
      color: var(--text-secondary);
      transition: color 0.2s ease;
    }
    .footer-links a:hover { color: var(--text-primary); }
    .footer-bottom {
      padding-top: 32px;
      border-top: 1px solid var(--border);
      display: flex; justify-content: space-between; align-items: center;
      flex-wrap: wrap; gap: 16px;
    }
    .footer-copy {
      font-family: var(--font-condensed);
      font-size: 0.75rem;
      color: var(--text-muted);
      letter-spacing: 0.08em;
    }
    .footer-flags {
      display: flex; align-items: center; gap: 10px;
    }
    .footer-flag-label {
      font-family: var(--font-condensed);
      font-size: 0.7rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text-muted);
    }
    .sa-flag-mini {
      display: flex; width: 28px; overflow: hidden; height: 16px;
      border: 1px solid var(--border);
    }
    .flag-stripes {
      display: flex; flex-direction: column; width: 100%;
    }
    .flag-stripes div { flex: 1; }

    /* ===== PRODUCT SHOWCASE (SVG drawings) ===== */
    .tracksuit-svg {
      width: 100%; height: 100%;
      max-width: 280px;
    }

    /* ===== ANIMATIONS ===== */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(32px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeIn {
      from { opacity: 0; } to { opacity: 1; }
    }
    .reveal {
      opacity: 0; transform: translateY(28px);
      transition: opacity 0.7s cubic-bezier(0.16,1,0.3,1), transform 0.7s cubic-bezier(0.16,1,0.3,1);
    }
    .reveal.visible { opacity: 1; transform: translateY(0); }
    .reveal:nth-child(2) { transition-delay: 0.1s; }
    .reveal:nth-child(3) { transition-delay: 0.2s; }
    .reveal:nth-child(4) { transition-delay: 0.3s; }

    /* ===== RESPONSIVE ===== */
    @media (max-width: 1024px) {
      .product-grid { grid-template-columns: repeat(2, 1fr); }
      .featured-inner { grid-template-columns: 1fr; }
      .email-inner { grid-template-columns: 1fr; gap: 40px; }
      .story-grid { grid-template-columns: 1fr; gap: 40px; }
      .trust-inner { grid-template-columns: repeat(2, 1fr); }
      .footer-top { grid-template-columns: 1fr 1fr; gap: 40px; }
      .colourways-grid { grid-template-columns: 1fr 1fr; }
    }
    @media (max-width: 768px) {
      nav { padding: 0 20px; }
      .nav-links { display: none; }
      .nav-actions .nav-btn { display: none; }
      .hamburger { display: flex; }
      .hero-inner { grid-template-columns: 1fr; padding: 40px 20px; }
      .hero-visual { order: -1; }
      .hero-title { font-size: clamp(4rem, 15vw, 7rem); }
      .section-inner { padding: 60px 20px; }
      .section-header { flex-direction: column; align-items: flex-start; gap: 12px; }
      .product-grid { grid-template-columns: 1fr 1fr; gap: 1px; }
      .reviews-grid { grid-template-columns: 1fr; }
      .trust-inner { grid-template-columns: 1fr 1fr; }
      .footer-top { grid-template-columns: 1fr; gap: 32px; }
      .featured-content { padding: 32px 20px; }
      .email-inner { padding: 60px 20px; }
      .colourways-grid { grid-template-columns: 1fr; }
      .story-pillars { grid-template-columns: 1fr; }
      .email-form { flex-direction: column; }
      .email-submit { width: 100%; text-align: center; }
      footer { padding: 60px 20px 32px; }
      .chat-widget { bottom: 20px; right: 20px; }
      .chat-panel { width: 290px; }
      .announcement { gap: 20px; font-size: 0.72rem; }
    }
    @media (max-width: 480px) {
      .product-grid { grid-template-columns: 1fr; }
      .trust-inner { grid-template-columns: 1fr; }
      .featured-specs { gap: 16px; }
    }
  </style>
</head>
<body>

<!-- TAXI STRIPE TOP BAR -->
<div class="taxi-stripe-bar">
  <span class="s1"></span><span class="s2"></span><span class="s3"></span>
  <span class="s4"></span><span class="s5"></span><span class="s6"></span>
</div>

<!-- ANNOUNCEMENT BAR -->
<div class="announcement">
  <span>🇿🇦 DESIGNED IN SOUTH AFRICA</span>
  <span>FREE SHIPPING OVER R800</span>
  <span>LIMITED FIRST DROP — 27 TRACKSUIT AVAILABLE NOW</span>
  <span>BUY NOW PAY LATER • PAYFLEX AVAILABLE</span>
</div>

<!-- NAV -->
<nav>
  <div class="nav-inner">
    <a href="#" class="nav-logo">NO <span>F</span>LOCKIN</a>
    <ul class="nav-links">
      <li><a href="#shop">Shop</a></li>
      <li><a href="#27tracksuit">27 Tracksuit</a></li>
      <li><a href="#colourways">Colourways</a></li>
      <li><a href="#specs">Specs</a></li>
      <li><a href="#story">Our Story</a></li>
    </ul>
    <div class="nav-actions">
      <a href="#shop" class="nav-btn">Shop Now</a>
      <button class="hamburger" onclick="toggleMenu()" aria-label="Menu">
        <span></span><span></span><span></span>
      </button>
    </div>
  </div>
</nav>

<!-- MOBILE MENU OVERLAY -->
<div class="mobile-overlay" id="mobileOverlay" onclick="toggleMenu()"></div>
<div class="mobile-menu" id="mobileMenu">
  <button class="mobile-close" onclick="toggleMenu()">✕</button>
  <a href="#shop" onclick="toggleMenu()">Shop</a>
  <a href="#27tracksuit" onclick="toggleMenu()">27 Tracksuit</a>
  <a href="#colourways" onclick="toggleMenu()">Colourways</a>
  <a href="#specs" onclick="toggleMenu()">Specs</a>
  <a href="#story" onclick="toggleMenu()">Our Story</a>
  <a href="#email" onclick="toggleMenu()">Join The Fam</a>
</div>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg-stripes">
    <div class="hero-stripe-set">
      <div class="hs1"></div><div class="hs2"></div><div class="hs3"></div><div class="hs4"></div>
    </div>
  </div>
  <div class="hero-inner">
    <div class="hero-text">
      <p class="hero-label">New Drop — 2026</p>
      <h1 class="hero-title">
        NO<br><span class="line2">FLOCKIN</span>
      </h1>
      <p class="hero-sub">Designed in South Africa &nbsp;•&nbsp; Born from the Streets</p>
      <div class="hero-actions">
        <a href="#shop" class="btn-primary">Shop The Drop</a>
        <a href="#27tracksuit" class="btn-ghost">27 Tracksuit</a>
      </div>
    </div>
    <div class="hero-visual">
      <div class="hero-product-frame">
        <div class="tracksuit-placeholder">
          <!-- SVG Tracksuit Illustration -->
          <svg class="tracksuit-svg" viewBox="0 0 280 380" xmlns="http://www.w3.org/2000/svg">
            <!-- Jacket Body -->
            <rect x="80" y="70" width="120" height="140" rx="4" fill="#111"/>
            <!-- Left sleeve -->
            <path d="M80 80 L30 100 L25 200 L60 200 L70 150 L80 130 Z" fill="#111"/>
            <!-- Right sleeve -->
            <path d="M200 80 L250 100 L255 200 L220 200 L210 150 L200 130 Z" fill="#111"/>
            <!-- Hood -->
            <path d="M100 70 L140 20 L180 70 Z" fill="#111"/>
            <ellipse cx="140" cy="68" rx="20" ry="18" fill="#1a1a1a" stroke="#222" stroke-width="1"/>
            <!-- Zipper line -->
            <line x1="140" y1="72" x2="140" y2="210" stroke="#333" stroke-width="2"/>
            <!-- SA Taxi Stripes on LEFT sleeve -->
            <path d="M50 95 L75 125 L75 135 L50 105 Z" fill="#d42b2b" opacity="0.9"/>
            <path d="M44 98 L69 128 L69 138 L44 108 Z" fill="#f5c518" opacity="0.9"/>
            <path d="M38 101 L63 131 L63 141 L38 111 Z" fill="#1a8a3c" opacity="0.9"/>
            <path d="M32 104 L57 134 L57 144 L32 114 Z" fill="#1a3a8a" opacity="0.9"/>
            <!-- SA Taxi Stripes on RIGHT sleeve -->
            <path d="M230 95 L205 125 L205 135 L230 105 Z" fill="#d42b2b" opacity="0.9"/>
            <path d="M236 98 L211 128 L211 138 L236 108 Z" fill="#f5c518" opacity="0.9"/>
            <path d="M242 101 L217 131 L217 141 L242 111 Z" fill="#1a8a3c" opacity="0.9"/>
            <path d="M248 104 L223 134 L223 144 L248 114 Z" fill="#1a3a8a" opacity="0.9"/>
            <!-- Logo on chest -->
            <text x="120" y="150" font-family="Bebas Neue, sans-serif" font-size="22" fill="rgba(255,255,255,0.15)" text-anchor="middle">F</text>
            <!-- Cuff left -->
            <rect x="25" y="197" width="35" height="12" rx="2" fill="#1a1a1a" stroke="#333" stroke-width="1"/>
            <!-- Cuff right -->
            <rect x="220" y="197" width="35" height="12" rx="2" fill="#1a1a1a" stroke="#333" stroke-width="1"/>
            <!-- Waistband -->
            <rect x="80" y="207" width="120" height="12" rx="2" fill="#1a1a1a" stroke="#333" stroke-width="1"/>
            <!-- Pants -->
            <rect x="85" y="230" width="55" height="140" rx="2" fill="#111"/>
            <rect x="140" y="230" width="55" height="140" rx="2" fill="#111"/>
            <!-- Pant gap -->
            <rect x="135" y="230" width="10" height="60" fill="#080808"/>
            <!-- Left pant stripes -->
            <rect x="85" y="235" width="8" height="130" fill="#d42b2b" opacity="0.85"/>
            <rect x="90" y="235" width="8" height="130" fill="#f5c518" opacity="0.85"/>
            <rect x="95" y="235" width="8" height="130" fill="#1a8a3c" opacity="0.85"/>
            <rect x="100" y="235" width="8" height="130" fill="#1a3a8a" opacity="0.85"/>
            <!-- Right pant stripes -->
            <rect x="187" y="235" width="8" height="130" fill="#d42b2b" opacity="0.85"/>
            <rect x="182" y="235" width="8" height="130" fill="#f5c518" opacity="0.85"/>
            <rect x="177" y="235" width="8" height="130" fill="#1a8a3c" opacity="0.85"/>
            <rect x="172" y="235" width="8" height="130" fill="#1a3a8a" opacity="0.85"/>
            <!-- Waist elastic -->
            <rect x="85" y="220" width="110" height="14" rx="2" fill="#1a1a1a" stroke="#333" stroke-width="1"/>
            <!-- Drawstring -->
            <circle cx="120" cy="227" r="2" fill="#555"/>
            <circle cx="160" cy="227" r="2" fill="#555"/>
            <!-- SA flag label subtle -->
            <rect x="133" y="218" width="14" height="9" rx="1" fill="#d42b2b"/>
            <rect x="133" y="221" width="14" height="3" fill="#fff"/>
            <rect x="133" y="221" width="5" height="9" fill="#1a8a3c"/>
          </svg>
        </div>
        <div class="hero-tag-badge">New Drop</div>
        <div class="hero-tag">
          <div class="hero-tag-name">27 Tracksuit</div>
          <div class="hero-tag-price">Enquire for pricing • XS – XL</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- STRIPE DIVIDER -->
<div class="stripe-divider">
  <span class="d1"></span><span class="d2"></span><span class="d3"></span>
  <span class="d4"></span><span class="d5"></span><span class="d6"></span><span class="d7"></span>
</div>

<!-- TICKER -->
<div class="ticker">
  <div class="ticker-track">
    <div class="ticker-item">NO FLOCKIN <span class="dot"></span></div>
    <div class="ticker-item">DESIGNED IN SOUTH AFRICA <span class="dot"></span></div>
    <div class="ticker-item">27 TRACKSUIT <span class="dot"></span></div>
    <div class="ticker-item">TAXI STRIPE HERITAGE <span class="dot"></span></div>
    <div class="ticker-item">PANTONE BLACK 6C <span class="dot"></span></div>
    <div class="ticker-item">55% COTTON / 45% POLYESTER <span class="dot"></span></div>
    <div class="ticker-item">CUT & SEW PANELS <span class="dot"></span></div>
    <div class="ticker-item">@0FLOCKIN <span class="dot"></span></div>
    <!-- Repeat for seamless loop -->
    <div class="ticker-item">NO FLOCKIN <span class="dot"></span></div>
    <div class="ticker-item">DESIGNED IN SOUTH AFRICA <span class="dot"></span></div>
    <div class="ticker-item">27 TRACKSUIT <span class="dot"></span></div>
    <div class="ticker-item">TAXI STRIPE HERITAGE <span class="dot"></span></div>
    <div class="ticker-item">PANTONE BLACK 6C <span class="dot"></span></div>
    <div class="ticker-item">55% COTTON / 45% POLYESTER <span class="dot"></span></div>
    <div class="ticker-item">CUT & SEW PANELS <span class="dot"></span></div>
    <div class="ticker-item">@0FLOCKIN <span class="dot"></span></div>
  </div>
</div>

<!-- SHOP / PRODUCT GRID -->
<section id="shop">
  <div class="section-inner">
    <div class="section-header reveal">
      <div>
        <p class="section-label">The Drop</p>
        <h2 class="section-title">Shop</h2>
      </div>
      <a href="#" class="view-all">View All</a>
    </div>
    <div class="product-grid">

      <!-- Product 1 -->
      <div class="product-card reveal">
        <div class="product-img">
          <div class="product-img-inner">
            <svg viewBox="0 0 240 300" xmlns="http://www.w3.org/2000/svg" style="max-width:200px">
              <rect x="60" y="50" width="120" height="140" rx="4" fill="#111"/>
              <path d="M60 60 L20 80 L15 170 L50 170 L60 120 Z" fill="#111"/>
              <path d="M180 60 L220 80 L225 170 L190 170 L180 120 Z" fill="#111"/>
              <path d="M85 50 L120 10 L155 50 Z" fill="#111"/>
              <ellipse cx="120" cy="48" rx="18" ry="16" fill="#1a1a1a" stroke="#222" stroke-width="1"/>
              <line x1="120" y1="52" x2="120" y2="190" stroke="#333" stroke-width="2"/>
              <!-- Stripes left sleeve -->
              <path d="M30 75 L58 108 L58 118 L30 85 Z" fill="#d42b2b" opacity="0.9"/>
              <path d="M24 78 L52 111 L52 121 L24 88 Z" fill="#f5c518" opacity="0.9"/>
              <path d="M18 81 L46 114 L46 124 L18 91 Z" fill="#1a8a3c" opacity="0.9"/>
              <!-- Stripes right sleeve -->
              <path d="M210 75 L182 108 L182 118 L210 85 Z" fill="#d42b2b" opacity="0.9"/>
              <path d="M216 78 L188 111 L188 121 L216 88 Z" fill="#f5c518" opacity="0.9"/>
              <path d="M222 81 L194 114 L194 124 L222 91 Z" fill="#1a8a3c" opacity="0.9"/>
              <rect x="60" y="187" width="120" height="10" rx="2" fill="#1a1a1a"/>
              <!-- Pants -->
              <rect x="65" y="200" width="50" height="95" rx="2" fill="#111"/>
              <rect x="125" y="200" width="50" height="95" rx="2" fill="#111"/>
              <rect x="65" y="205" width="7" height="85" fill="#d42b2b" opacity="0.8"/>
              <rect x="71" y="205" width="7" height="85" fill="#f5c518" opacity="0.8"/>
              <rect x="77" y="205" width="7" height="85" fill="#1a8a3c" opacity="0.8"/>
              <rect x="168" y="205" width="7" height="85" fill="#d42b2b" opacity="0.8"/>
              <rect x="162" y="205" width="7" height="85" fill="#f5c518" opacity="0.8"/>
              <rect x="156" y="205" width="7" height="85" fill="#1a8a3c" opacity="0.8"/>
            </svg>
          </div>
          <div class="product-overlay">
            <button class="overlay-btn">Quick View</button>
          </div>
        </div>
        <div class="product-info">
          <div class="product-name">27 Tracksuit — Black</div>
          <div class="product-price">Enquire for Pricing</div>
          <div class="colourway-dots">
            <div class="cdot black" title="Black"></div>
            <div class="cdot grey" title="Grey"></div>
          </div>
        </div>
        <div class="product-badge">New Drop</div>
      </div>

      <!-- Product 2: Hoodie Only -->
      <div class="product-card reveal">
        <div class="product-img">
          <div class="product-img-inner">
            <svg viewBox="0 0 240 260" xmlns="http://www.w3.org/2000/svg" style="max-width:200px">
              <rect x="55" y="55" width="130" height="145" rx="4" fill="#1c1c1c"/>
              <path d="M55 65 L15 85 L10 175 L48 175 L55 130 Z" fill="#1c1c1c"/>
              <path d="M185 65 L225 85 L230 175 L192 175 L185 130 Z" fill="#1c1c1c"/>
              <path d="M80 55 L120 12 L160 55 Z" fill="#1c1c1c"/>
              <ellipse cx="120" cy="53" rx="22" ry="20" fill="#252525" stroke="#333" stroke-width="1"/>
              <line x1="120" y1="57" x2="120" y2="200" stroke="#3a3a3a" stroke-width="2"/>
              <path d="M22 80 L52 115 L52 125 L22 90 Z" fill="#d42b2b" opacity="0.9"/>
              <path d="M15 83 L45 118 L45 128 L15 93 Z" fill="#f5c518" opacity="0.9"/>
              <path d="M218 80 L188 115 L188 125 L218 90 Z" fill="#d42b2b" opacity="0.9"/>
              <path d="M225 83 L195 118 L195 128 L225 93 Z" fill="#f5c518" opacity="0.9"/>
              <text x="120" y="145" font-family="serif" font-size="26" fill="rgba(255,255,255,0.1)" text-anchor="middle" font-weight="bold">F</text>
              <rect x="55" y="197" width="130" height="11" rx="3" fill="#252525" stroke="#333" stroke-width="1"/>
            </svg>
          </div>
          <div class="product-overlay">
            <button class="overlay-btn">Quick View</button>
          </div>
        </div>
        <div class="product-info">
          <div class="product-name">27 Tracksuit Top</div>
          <div class="product-price">Enquire for Pricing</div>
          <div class="colourway-dots">
            <div class="cdot black" title="Black"></div>
            <div class="cdot grey" title="Grey"></div>
          </div>
        </div>
        <div class="product-badge new">Limited</div>
      </div>

      <!-- Product 3: Pants -->
      <div class="product-card reveal">
        <div class="product-img">
          <div class="product-img-inner">
            <svg viewBox="0 0 240 320" xmlns="http://www.w3.org/2000/svg" style="max-width:180px">
              <rect x="55" y="60" width="130" height="16" rx="3" fill="#1c1c1c" stroke="#333" stroke-width="1"/>
              <circle cx="100" cy="68" r="3" fill="#555"/>
              <circle cx="140" cy="68" r="3" fill="#555"/>
              <rect x="55" y="76" width="60" height="230" rx="3" fill="#111"/>
              <rect x="125" y="76" width="60" height="230" rx="3" fill="#111"/>
              <rect x="110" y="76" width="20" height="70" fill="#080808"/>
              <!-- Left stripes -->
              <rect x="55" y="82" width="8" height="218" fill="#d42b2b" opacity="0.85"/>
              <rect x="62" y="82" width="8" height="218" fill="#f5c518" opacity="0.85"/>
              <rect x="69" y="82" width="8" height="218" fill="#1a8a3c" opacity="0.85"/>
              <rect x="76" y="82" width="8" height="218" fill="#1a3a8a" opacity="0.85"/>
              <!-- Right stripes -->
              <rect x="177" y="82" width="8" height="218" fill="#d42b2b" opacity="0.85"/>
              <rect x="170" y="82" width="8" height="218" fill="#f5c518" opacity="0.85"/>
              <rect x="163" y="82" width="8" height="218" fill="#1a8a3c" opacity="0.85"/>
              <rect x="156" y="82" width="8" height="218" fill="#1a3a8a" opacity="0.85"/>
              <!-- Logo left leg -->
              <text x="95" y="150" font-family="serif" font-size="16" fill="rgba(255,255,255,0.12)" text-anchor="middle" font-weight="bold">F</text>
            </svg>
          </div>
          <div class="product-overlay">
            <button class="overlay-btn">Quick View</button>
          </div>
        </div>
        <div class="product-info">
          <div class="product-name">27 Tracksuit Pants</div>
          <div class="product-price">Enquire for Pricing</div>
          <div class="colourway-dots">
            <div class="cdot black" title="Black"></div>
            <div class="cdot grey" title="Grey"></div>
          </div>
        </div>
        <div class="product-badge">New Drop</div>
      </div>

    </div>
  </div>
</section>

<!-- FEATURED PRODUCT -->
<section class="featured" id="27tracksuit">
  <div class="featured-inner">
    <div class="featured-visual">
      <!-- Large tracksuit visual -->
      <svg viewBox="0 0 320 440" xmlns="http://www.w3.org/2000/svg" style="max-width:340px; max-height:440px;">
        <!-- Jacket -->
        <rect x="90" y="80" width="140" height="160" rx="6" fill="#0d0d0d"/>
        <path d="M90 92 L32 115 L26 230 L70 230 L85 170 L90 148 Z" fill="#0d0d0d"/>
        <path d="M230 92 L288 115 L294 230 L250 230 L235 170 L230 148 Z" fill="#0d0d0d"/>
        <path d="M112 80 L160 24 L208 80 Z" fill="#0d0d0d"/>
        <ellipse cx="160" cy="78" rx="26" ry="22" fill="#161616" stroke="#2a2a2a" stroke-width="1.5"/>
        <line x1="160" y1="84" x2="160" y2="240" stroke="#2a2a2a" stroke-width="2.5"/>
        <!-- Left sleeve stripes bold -->
        <path d="M40 108 L80 155 L80 170 L40 123 Z" fill="#d42b2b"/>
        <path d="M33 112 L73 159 L73 174 L33 127 Z" fill="#f5c518"/>
        <path d="M26 116 L66 163 L66 178 L26 131 Z" fill="#1a8a3c"/>
        <path d="M19 120 L59 167 L59 182 L19 135 Z" fill="#1a3a8a"/>
        <!-- Right sleeve stripes bold -->
        <path d="M280 108 L240 155 L240 170 L280 123 Z" fill="#d42b2b"/>
        <path d="M287 112 L247 159 L247 174 L287 127 Z" fill="#f5c518"/>
        <path d="M294 116 L254 163 L254 178 L294 131 Z" fill="#1a8a3c"/>
        <path d="M301 120 L261 167 L261 182 L301 135 Z" fill="#1a3a8a"/>
        <!-- Logo -->
        <text x="160" y="178" font-family="Bebas Neue, serif" font-size="28" fill="rgba(255,255,255,0.08)" text-anchor="middle">F</text>
        <!-- Waistband -->
        <rect x="90" y="236" width="140" height="14" rx="3" fill="#161616" stroke="#2a2a2a" stroke-width="1"/>
        <!-- Cuffs -->
        <rect x="26" y="227" width="44" height="14" rx="3" fill="#161616" stroke="#2a2a2a"/>
        <rect x="250" y="227" width="44" height="14" rx="3" fill="#161616" stroke="#2a2a2a"/>
        <!-- Pants -->
        <rect x="95" y="262" width="65" height="168" rx="4" fill="#0d0d0d"/>
        <rect x="160" y="262" width="65" height="168" rx="4" fill="#0d0d0d"/>
        <rect x="153" y="262" width="14" height="80" fill="#060606"/>
        <!-- Pant stripe left -->
        <rect x="95" y="268" width="9" height="156" fill="#d42b2b" opacity="0.9"/>
        <rect x="103" y="268" width="9" height="156" fill="#f5c518" opacity="0.9"/>
        <rect x="111" y="268" width="9" height="156" fill="#1a8a3c" opacity="0.9"/>
        <rect x="119" y="268" width="9" height="156" fill="#1a3a8a" opacity="0.9"/>
        <!-- Pant stripe right -->
        <rect x="216" y="268" width="9" height="156" fill="#d42b2b" opacity="0.9"/>
        <rect x="208" y="268" width="9" height="156" fill="#f5c518" opacity="0.9"/>
        <rect x="200" y="268" width="9" height="156" fill="#1a8a3c" opacity="0.9"/>
        <rect x="192" y="268" width="9" height="156" fill="#1a3a8a" opacity="0.9"/>
        <!-- Drawstring -->
        <rect x="95" y="252" width="130" height="14" rx="3" fill="#161616" stroke="#2a2a2a" stroke-width="1"/>
        <circle cx="140" cy="259" r="3" fill="#444"/>
        <circle cx="180" cy="259" r="3" fill="#444"/>
        <!-- Pocket zip -->
        <line x1="115" y1="295" x2="150" y2="295" stroke="#333" stroke-width="1.5"/>
        <line x1="170" y1="295" x2="205" y2="295" stroke="#333" stroke-width="1.5"/>
        <!-- SA Flag label on pants back waist area -->
        <rect x="148" y="252" width="24" height="14" rx="1" fill="#d42b2b"/>
        <rect x="148" y="256" width="24" height="5" fill="#fff"/>
        <rect x="148" y="252" width="9" height="14" fill="#1a8a3c"/>
        <text x="160" y="263" font-size="5" fill="rgba(0,0,0,0.5)" text-anchor="middle">🇿🇦</text>
      </svg>
    </div>

    <div class="featured-content">
      <p class="featured-eyebrow">The 27 Collection</p>
      <h2 class="featured-title">27 TRACK SUIT</h2>
      <p class="featured-desc">
        Inspired by the iconic SA taxi stripe, the No Flockin 27 Tracksuit is a cut-and-sew heavyweight piece — 300GSM brushed fleece, full-black construction, and woven taxi-stripe panels running sleeve-to-ankle.
      </p>
      <div class="featured-specs">
        <div class="spec-item">
          <div class="spec-label">Fabric</div>
          <div class="spec-value">55% Cotton / 45% Poly</div>
        </div>
        <div class="spec-item">
          <div class="spec-label">Weight</div>
          <div class="spec-value">300–340 GSM</div>
        </div>
        <div class="spec-item">
          <div class="spec-label">Sizes</div>
          <div class="spec-value">XS – XL</div>
        </div>
        <div class="spec-item">
          <div class="spec-label">Colour</div>
          <div class="spec-value">Pantone Black 6C</div>
        </div>
      </div>
      <div class="sizes" id="sizeSelector">
        <button class="size-btn" onclick="selectSize(this)">XS</button>
        <button class="size-btn" onclick="selectSize(this)">S</button>
        <button class="size-btn active" onclick="selectSize(this)">M</button>
        <button class="size-btn" onclick="selectSize(this)">L</button>
        <button class="size-btn" onclick="selectSize(this)">XL</button>
      </div>
      <div style="display:flex; gap:12px; flex-wrap:wrap;">
        <a href="#email" class="btn-primary">Enquire / Pre-Order</a>
        <a href="#specs" class="btn-ghost">View Specs</a>
      </div>
    </div>
  </div>
</section>

<!-- COLOURWAYS -->
<section id="colourways">
  <div class="section-inner">
    <div class="section-header reveal">
      <div>
        <p class="section-label">Available In</p>
        <h2 class="section-title">Colourways</h2>
      </div>
    </div>
    <div class="colourways-grid">
      <div class="colourway-card reveal">
        <div class="colourway-card-inner cw-01">
          <svg viewBox="0 0 200 280" xmlns="http://www.w3.org/2000/svg" style="max-width:180px">
            <rect x="50" y="50" width="100" height="120" rx="4" fill="#111"/>
            <path d="M50 58 L18 74 L14 150 L42 150 L50 110 Z" fill="#111"/>
            <path d="M150 58 L182 74 L186 150 L158 150 L150 110 Z" fill="#111"/>
            <path d="M68 50 L100 16 L132 50 Z" fill="#111"/>
            <ellipse cx="100" cy="48" rx="16" ry="14" fill="#1a1a1a"/>
            <path d="M22 70 L46 98 L46 106 L22 78 Z" fill="#d42b2b"/>
            <path d="M16 73 L40 101 L40 109 L16 81 Z" fill="#f5c518"/>
            <path d="M178 70 L154 98 L154 106 L178 78 Z" fill="#d42b2b"/>
            <path d="M184 73 L160 101 L160 109 L184 81 Z" fill="#f5c518"/>
            <rect x="50" y="168" width="100" height="10" rx="2" fill="#1a1a1a"/>
            <rect x="55" y="182" width="40" height="92" rx="2" fill="#111"/>
            <rect x="105" y="182" width="40" height="92" rx="2" fill="#111"/>
            <rect x="55" y="186" width="6" height="84" fill="#d42b2b" opacity="0.9"/>
            <rect x="60" y="186" width="6" height="84" fill="#f5c518" opacity="0.9"/>
            <rect x="65" y="186" width="6" height="84" fill="#1a8a3c" opacity="0.9"/>
            <rect x="139" y="186" width="6" height="84" fill="#d42b2b" opacity="0.9"/>
            <rect x="134" y="186" width="6" height="84" fill="#f5c518" opacity="0.9"/>
            <rect x="129" y="186" width="6" height="84" fill="#1a8a3c" opacity="0.9"/>
          </svg>
        </div>
        <div class="colourway-info">
          <div class="cw-label">Colourway 01</div>
          <div class="cw-sub">Black — Pantone Black 6C</div>
          <div class="stripe-sample">
            <span style="background:#d42b2b"></span>
            <span style="background:#f5c518"></span>
            <span style="background:#1a8a3c"></span>
            <span style="background:#1a3a8a"></span>
            <span style="background:#111"></span>
            <span style="background:#fff"></span>
          </div>
        </div>
      </div>
      <div class="colourway-card reveal">
        <div class="colourway-card-inner cw-02">
          <svg viewBox="0 0 200 280" xmlns="http://www.w3.org/2000/svg" style="max-width:180px">
            <rect x="50" y="50" width="100" height="120" rx="4" fill="#c8c8c8"/>
            <path d="M50 58 L18 74 L14 150 L42 150 L50 110 Z" fill="#c8c8c8"/>
            <path d="M150 58 L182 74 L186 150 L158 150 L150 110 Z" fill="#c8c8c8"/>
            <path d="M68 50 L100 16 L132 50 Z" fill="#c8c8c8"/>
            <ellipse cx="100" cy="48" rx="16" ry="14" fill="#d0d0d0"/>
            <path d="M22 70 L46 98 L46 106 L22 78 Z" fill="#d42b2b"/>
            <path d="M16 73 L40 101 L40 109 L16 81 Z" fill="#f5c518"/>
            <path d="M10 76 L34 104 L34 112 L10 84 Z" fill="#1a8a3c"/>
            <path d="M178 70 L154 98 L154 106 L178 78 Z" fill="#d42b2b"/>
            <path d="M184 73 L160 101 L160 109 L184 81 Z" fill="#f5c518"/>
            <path d="M190 76 L166 104 L166 112 L190 84 Z" fill="#1a8a3c"/>
            <rect x="50" y="168" width="100" height="10" rx="2" fill="#d0d0d0"/>
            <rect x="55" y="182" width="40" height="92" rx="2" fill="#c8c8c8"/>
            <rect x="105" y="182" width="40" height="92" rx="2" fill="#c8c8c8"/>
            <rect x="55" y="186" width="6" height="84" fill="#d42b2b" opacity="0.9"/>
            <rect x="60" y="186" width="6" height="84" fill="#f5c518" opacity="0.9"/>
            <rect x="65" y="186" width="6" height="84" fill="#1a8a3c" opacity="0.9"/>
            <rect x="139" y="186" width="6" height="84" fill="#d42b2b" opacity="0.9"/>
            <rect x="134" y="186" width="6" height="84" fill="#f5c518" opacity="0.9"/>
            <rect x="129" y="186" width="6" height="84" fill="#1a8a3c" opacity="0.9"/>
          </svg>
        </div>
        <div class="colourway-info">
          <div class="cw-label">Colourway 02</div>
          <div class="cw-sub">Grey — Cool Gray 3C</div>
          <div class="stripe-sample">
            <span style="background:#d42b2b"></span>
            <span style="background:#f5c518"></span>
            <span style="background:#1a8a3c"></span>
            <span style="background:#1a3a8a"></span>
            <span style="background:#888"></span>
            <span style="background:#fff"></span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- STRIPE DIVIDER -->
<div class="stripe-divider">
  <span class="d3"></span><span class="d2"></span><span class="d1"></span>
  <span class="d4"></span><span class="d5"></span><span class="d6"></span><span class="d7"></span>
</div>

<!-- SPECS SECTION -->
<section class="specs-section" id="specs">
  <div class="section-inner">
    <div class="section-header reveal">
      <div>
        <p class="section-label">Technical</p>
        <h2 class="section-title">Specifications</h2>
      </div>
    </div>
    <div class="specs-tabs">
      <button class="spec-tab active" onclick="switchTab('materials', this)">Materials</button>
      <button class="spec-tab" onclick="switchTab('construction', this)">Construction</button>
      <button class="spec-tab" onclick="switchTab('measurements', this)">Measurements</button>
      <button class="spec-tab" onclick="switchTab('branding', this)">Branding</button>
    </div>

    <div class="specs-panel active" id="tab-materials">
      <div class="specs-grid">
        <div class="spec-row reveal"><div class="spec-key">Fabric Composition</div><div class="spec-val">55% Cotton / 45% Polyester</div></div>
        <div class="spec-row reveal"><div class="spec-key">Weight</div><div class="spec-val">300–340 GSM</div></div>
        <div class="spec-row reveal"><div class="spec-key">Fabric Feel</div><div class="spec-val">Brushed Fleece, Matte Finish</div></div>
        <div class="spec-row reveal"><div class="spec-key">Ribbing</div><div class="spec-val">2×2 Rib Knit — High Stretch Recovery</div></div>
        <div class="spec-row reveal"><div class="spec-key">Zipper</div><div class="spec-val">Nylon, Black Matte, Smooth Glide</div></div>
        <div class="spec-row reveal"><div class="spec-key">Drawstrings</div><div class="spec-val">Flat Cotton, Black, Matte Finish</div></div>
        <div class="spec-row reveal"><div class="spec-key">Garment Colour</div><div class="spec-val">Pantone Black 6C (Full Black)</div></div>
        <div class="spec-row reveal"><div class="spec-key">Stripe Colours</div><div class="spec-val">Red / Yellow / Green (SA Taxi)</div></div>
      </div>
    </div>

    <div class="specs-panel" id="tab-construction">
      <div class="specs-grid">
        <div class="spec-row"><div class="spec-key">Stripe Method</div><div class="spec-val">Cut & Sew Panels</div></div>
        <div class="spec-row"><div class="spec-key">Stripe Alignment</div><div class="spec-val">Must Align Top and Bottom</div></div>
        <div class="spec-row"><div class="spec-key">Seams</div><div class="spec-val">Reinforced, Double Stitched Stress Areas</div></div>
        <div class="spec-row"><div class="spec-key">Finish</div><div class="spec-val">Clean — No Loose Threads</div></div>
        <div class="spec-row"><div class="spec-key">Pockets</div><div class="spec-val">Side Pockets (Hoodie + Pants), Zipper Closure</div></div>
        <div class="spec-row"><div class="spec-key">Quality</div><div class="spec-val">No Pilling, No Fading, Minimal Shrinkage</div></div>
        <div class="spec-row"><div class="spec-key">SA Flag Label</div><div class="spec-val">Back Waist — ~1.5–2cm Width, Woven</div></div>
        <div class="spec-row"><div class="spec-key">Care</div><div class="spec-val">Machine Wash Cold, Wash Inside Out</div></div>
      </div>
    </div>

    <div class="specs-panel" id="tab-measurements">
      <p style="font-family: var(--font-condensed); font-size:0.8rem; letter-spacing:0.12em; text-transform:uppercase; color:var(--text-muted); margin-bottom:24px;">Tracksuit Top (cm)</p>
      <div style="overflow-x:auto; margin-bottom:40px;">
        <table class="measurements-table">
          <thead><tr>
            <th>Measurement</th><th>XS</th><th>S</th><th>M</th><th>L</th><th>XL</th>
          </tr></thead>
          <tbody>
            <tr><td>Chest Width (flat)</td><td>51</td><td>53</td><td>55</td><td>57</td><td>59</td></tr>
            <tr><td>Body Length</td><td>64</td><td>66</td><td>68</td><td>70</td><td>72</td></tr>
            <tr><td>Shoulder Width</td><td>43</td><td>45</td><td>47</td><td>49</td><td>51</td></tr>
            <tr><td>Sleeve Length</td><td>61</td><td>62</td><td>63</td><td>64</td><td>65</td></tr>
            <tr><td>Bottom Rib</td><td>41</td><td>43</td><td>45</td><td>47</td><td>49</td></tr>
          </tbody>
        </table>
      </div>
      <p style="font-family: var(--font-condensed); font-size:0.8rem; letter-spacing:0.12em; text-transform:uppercase; color:var(--text-muted); margin-bottom:24px;">Tracksuit Pants (cm)</p>
      <div style="overflow-x:auto;">
        <table class="measurements-table">
          <thead><tr>
            <th>Measurement</th><th>XS</th><th>S</th><th>M</th><th>L</th><th>XL</th>
          </tr></thead>
          <tbody>
            <tr><td>Waist (Relaxed)</td><td>33</td><td>35</td><td>37</td><td>39</td><td>41</td></tr>
            <tr><td>Waist (Stretched)</td><td>45</td><td>47</td><td>49</td><td>51</td><td>53</td></tr>
            <tr><td>Hip Width</td><td>49</td><td>51</td><td>53</td><td>55</td><td>57</td></tr>
            <tr><td>Thigh Width</td><td>28</td><td>29</td><td>30</td><td>31</td><td>32</td></tr>
            <tr><td>Leg Opening</td><td>11</td><td>11.5</td><td>12.5</td><td>13.5</td><td>14.5</td></tr>
            <tr><td>Inseam</td><td>69</td><td>71</td><td>73</td><td>75</td><td>77</td></tr>
          </tbody>
        </table>
      </div>
    </div>

    <div class="specs-panel" id="tab-branding">
      <div class="specs-grid">
        <div class="spec-row"><div class="spec-key">Logo Colour</div><div class="spec-val">Black (Tone-on-Tone)</div></div>
        <div class="spec-row"><div class="spec-key">Logo Application</div><div class="spec-val">Embroidery + Print Fill</div></div>
        <div class="spec-row"><div class="spec-key">Embroidery</div><div class="spec-val">High-Density Satin Stitch</div></div>
        <div class="spec-row"><div class="spec-key">Print Fill</div><div class="spec-val">Matte Screen / Rubber Print</div></div>
        <div class="spec-row"><div class="spec-key">Logo Placement</div><div class="spec-val">Left Chest — 5–7cm</div></div>
        <div class="spec-row"><div class="spec-key">Flag Label</div><div class="spec-val">Back Waist, 1.5–2cm, Standard SA Colors</div></div>
        <div class="spec-row"><div class="spec-key">Hangtag</div><div class="spec-val">10×5cm, 350GSM Cardstock, Matte, Black String</div></div>
        <div class="spec-row"><div class="spec-key">Polybag</div><div class="spec-val">30×40cm, Frosted PE, Zip-Lock, Cool Gray 10C</div></div>
      </div>
    </div>
  </div>
</section>

<!-- TRUST BAR -->
<div class="trust-bar">
  <div class="trust-inner">
    <div class="trust-item">
      <div class="trust-icon">🚀</div>
      <div class="trust-title">Fast Shipping</div>
      <div class="trust-desc">5–10 business days. Free delivery on orders over R800.</div>
    </div>
    <div class="trust-item">
      <div class="trust-icon">🔒</div>
      <div class="trust-title">Secure Payment</div>
      <div class="trust-desc">100% secure transactions. Buy now, pay later available.</div>
    </div>
    <div class="trust-item">
      <div class="trust-icon">🔄</div>
      <div class="trust-title">Easy Returns</div>
      <div class="trust-desc">Returns accepted within 14 days. No stress.</div>
    </div>
    <div class="trust-item">
      <div class="trust-icon">🇿🇦</div>
      <div class="trust-title">Designed in SA</div>
      <div class="trust-desc">Proudly South African design, rooted in the streets.</div>
    </div>
  </div>
</div>

<!-- OUR STORY -->
<section class="story-section" id="story">
  <div class="section-inner">
    <div class="story-grid">
      <div class="story-visual reveal">
        <div class="story-img-main">
          <svg viewBox="0 0 300 380" xmlns="http://www.w3.org/2000/svg" style="max-width:300px; opacity:0.85;">
            <text x="150" y="230" font-family="Bebas Neue, sans-serif" font-size="160" fill="rgba(255,255,255,0.04)" text-anchor="middle">NF</text>
            <text x="150" y="195" font-family="Bebas Neue, sans-serif" font-size="52" fill="rgba(255,255,255,0.5)" text-anchor="middle">NO</text>
            <text x="150" y="265" font-family="Bebas Neue, sans-serif" font-size="52" fill="rgba(255,255,255,0.08)" text-anchor="middle">FLOCKIN</text>
            <!-- Mini tracksuit centered -->
            <rect x="112" y="80" width="76" height="90" rx="3" fill="#1a1a1a"/>
            <path d="M112 87 L84 98 L81 155 L104 155 L112 122 Z" fill="#1a1a1a"/>
            <path d="M188 87 L216 98 L219 155 L196 155 L188 122 Z" fill="#1a1a1a"/>
            <path d="M124 80 L150 52 L176 80 Z" fill="#1a1a1a"/>
            <path d="M88 95 L105 118 L105 125 L88 102 Z" fill="#d42b2b"/>
            <path d="M83 97 L100 120 L100 127 L83 104 Z" fill="#f5c518"/>
            <path d="M212 95 L195 118 L195 125 L212 102 Z" fill="#d42b2b"/>
            <path d="M217 97 L200 120 L200 127 L217 104 Z" fill="#f5c518"/>
            <!-- stripe across bottom -->
            <rect x="0" y="340" width="300" height="4" fill="#d42b2b"/>
            <rect x="0" y="344" width="300" height="4" fill="#f5c518"/>
            <rect x="0" y="348" width="300" height="4" fill="#1a8a3c"/>
            <rect x="0" y="352" width="300" height="4" fill="#1a3a8a"/>
          </svg>
        </div>
        <div class="story-img-accent">
          <div class="story-stat">27</div>
          <div class="story-stat-label">The Number. The Culture.</div>
        </div>
      </div>
      <div class="story-text reveal">
        <p class="section-label">The Brand</p>
        <h2 class="section-title" style="margin-bottom:24px;">Born From<br>the Streets</h2>
        <p class="story-body">
          No Flockin isn't just a brand — it's a statement. Born from South African street culture, inspired by the taxi ranks, the kasi energy, the people who move different. We don't follow trends. We set our own lane.
        </p>
        <p class="story-body">
          The 27 Tracksuit is our first drop — a premium heavyweight piece that fuses SA heritage with world-class construction. Every stripe tells a story. Every stitch is intentional.
        </p>
        <div class="story-pillars">
          <div class="pillar reveal">
            <div class="pillar-icon">🧵</div>
            <div class="pillar-name">Premium Build</div>
            <div class="pillar-desc">300–340GSM brushed fleece. Reinforced seams. Made to last.</div>
          </div>
          <div class="pillar reveal">
            <div class="pillar-icon">🇿🇦</div>
            <div class="pillar-name">SA Heritage</div>
            <div class="pillar-desc">Taxi stripe DNA. Designed here, proud of where we from.</div>
          </div>
          <div class="pillar reveal">
            <div class="pillar-icon">✂️</div>
            <div class="pillar-name">Cut & Sew</div>
            <div class="pillar-desc">Real panels, not prints. Aligned top to bottom, every time.</div>
          </div>
          <div class="pillar reveal">
            <div class="pillar-icon">🔥</div>
            <div class="pillar-name">Limited Drops</div>
            <div class="pillar-desc">No mass production. Every drop is exclusive, every piece counts.</div>
          </div>
        </div>
        <a href="#email" class="btn-primary">Join The Fam</a>
      </div>
    </div>
  </div>
</section>

<!-- REVIEWS -->
<section class="reviews-section">
  <div class="section-inner">
    <div class="section-header reveal">
      <div>
        <p class="section-label">What People Say</p>
        <h2 class="section-title">Reviews</h2>
      </div>
    </div>
    <div class="reviews-grid">
      <div class="review-card reveal">
        <div class="review-stars">⭐⭐⭐⭐⭐</div>
        <p class="review-text">"The quality is unreal. The stripe detail is clean, the fleece is thick without being heavy. This isn't like any other SA brand I've bought from. It's the real deal."</p>
        <div class="review-author">Sipho M.</div>
        <div class="review-location">Johannesburg, SA</div>
      </div>
      <div class="review-card reveal">
        <div class="review-stars">⭐⭐⭐⭐⭐</div>
        <p class="review-text">"First drop and they came correct. The taxi stripe detail hits different in person — the colours align perfectly sleeve to pants. Waited long for something like this."</p>
        <div class="review-author">Nandi K.</div>
        <div class="review-location">Cape Town, SA</div>
      </div>
      <div class="review-card reveal">
        <div class="review-stars">⭐⭐⭐⭐⭐</div>
        <p class="review-text">"Ordered the grey colourway. The fabric feels premium, the embroidery is clean and the fit is on point. Packaging was next level too. No Flockin is on another level."</p>
        <div class="review-author">Keamo D.</div>
        <div class="review-location">Pretoria, SA</div>
      </div>
    </div>
  </div>
</section>

<!-- EMAIL / NEWSLETTER -->
<section class="email-section" id="email">
  <div class="email-inner">
    <div class="email-text reveal">
      <p class="section-label">Stay In The Loop</p>
      <h2 class="email-title">JOIN THE<br>FAM</h2>
      <p class="email-desc">Be first to know about drops, collabs, restocks, and exclusive access. No spam — just the good stuff.</p>
    </div>
    <div class="email-form-wrap reveal">
      <div class="email-perks">
        <div class="perk"><span class="perk-icon">✦</span> Early Drop Access</div>
        <div class="perk"><span class="perk-icon">✦</span> Exclusive Discounts</div>
        <div class="perk"><span class="perk-icon">✦</span> Behind the Scenes</div>
      </div>
      <div id="emailFormContainer">
        <div class="email-form">
          <input class="email-input" type="email" id="emailInput" placeholder="your@email.com">
          <button class="email-submit" onclick="submitEmail()">Join Now</button>
        </div>
        <p class="email-disclaimer">By subscribing you agree to receive emails from No Flockin. Unsubscribe anytime.</p>
      </div>
      <div class="email-success" id="emailSuccess">
        ✓ &nbsp;You're in the fam! Watch your inbox for the first drop.
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<div class="stripe-divider">
  <span class="d1"></span><span class="d2"></span><span class="d3"></span>
  <span class="d4"></span><span class="d5"></span><span class="d6"></span><span class="d7"></span>
</div>
<footer>
  <div class="footer-inner">
    <div class="footer-top">
      <div class="footer-brand">
        <div class="footer-logo">NO FLOCKIN</div>
        <div class="footer-tagline">Designed in South Africa</div>
        <p style="font-size:0.85rem; color:var(--text-muted); line-height:1.7; margin-bottom:24px; max-width:280px;">
          SA streetwear rooted in taxi culture. Born from the streets. Built to last.
        </p>
        <div class="footer-social">
          <a class="social-link" href="#" aria-label="Instagram">IG</a>
          <a class="social-link" href="#" aria-label="Twitter/X">X</a>
          <a class="social-link" href="#" aria-label="TikTok">TT</a>
          <a class="social-link" href="#" aria-label="Facebook">FB</a>
        </div>
      </div>
      <div>
        <div class="footer-col-title">Shop</div>
        <ul class="footer-links">
          <li><a href="#shop">27 Tracksuit</a></li>
          <li><a href="#colourways">Colourways</a></li>
          <li><a href="#shop">New Arrivals</a></li>
          <li><a href="#shop">Best Sellers</a></li>
        </ul>
      </div>
      <div>
        <div class="footer-col-title">Info</div>
        <ul class="footer-links">
          <li><a href="#story">Our Story</a></li>
          <li><a href="#specs">Tech Specs</a></li>
          <li><a href="#email">Newsletter</a></li>
          <li><a href="#" onclick="openChat()">Contact Us</a></li>
        </ul>
      </div>
      <div>
        <div class="footer-col-title">Support</div>
        <ul class="footer-links">
          <li><a href="#">Shipping Policy</a></li>
          <li><a href="#">Returns</a></li>
          <li><a href="#">Sizing Guide</a></li>
          <li><a href="#">FAQs</a></li>
          <li><a href="#">Privacy Policy</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <div class="footer-copy">© 2026 NO FLOCKIN — @0FLOCKIN — ALL RIGHTS RESERVED</div>
      <div class="footer-flags">
        <span class="footer-flag-label">Designed in</span>
        <div style="display:flex; gap:3px; align-items:center;">
          <div style="width:28px; height:16px; display:grid; grid-template-rows: repeat(3,1fr); border:1px solid rgba(255,255,255,0.1); overflow:hidden; border-radius:1px;">
            <div style="background:#d42b2b;"></div>
            <div style="background:#fff;"></div>
            <div style="background:#1a3a8a;"></div>
          </div>
        </div>
        <span class="footer-flag-label">South Africa</span>
      </div>
    </div>
  </div>
</footer>

<!-- CHAT WIDGET -->
<div class="chat-widget">
  <div class="chat-panel" id="chatPanel">
    <div class="chat-header">
      <div class="chat-avatar">NF</div>
      <div class="chat-header-info">
        <div class="chat-header-name">No Flockin Support</div>
        <div class="chat-header-status">Usually replies in minutes</div>
      </div>
    </div>
    <div class="chat-body" id="chatBody">
      <div class="chat-msg bot">Hey 👋 Welcome to No Flockin. What can we help you with?</div>
    </div>
    <div class="chat-quick-replies" id="quickReplies">
      <button class="qr-btn" onclick="sendQuickReply(this, 'track')">Track Order</button>
      <button class="qr-btn" onclick="sendQuickReply(this, 'sizing')">Sizing Help</button>
      <button class="qr-btn" onclick="sendQuickReply(this, 'preorder')">Pre-Order Info</button>
      <button class="qr-btn" onclick="sendQuickReply(this, 'shipping')">Shipping</button>
    </div>
    <div class="chat-input-row">
      <input class="chat-input" id="chatInputField" type="text" placeholder="Type a message..." onkeydown="if(event.key==='Enter') sendChatMsg()">
      <button class="chat-send" onclick="sendChatMsg()">→</button>
    </div>
  </div>
  <div class="chat-bubble" onclick="openChat()" id="chatBubble">
    <svg viewBox="0 0 24 24"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zm-2 12H6v-2h12v2zm0-3H6V9h12v2zm0-3H6V6h12v2z"/></svg>
    <div class="chat-notif" id="chatNotif">1</div>
  </div>
</div>

<!-- SCRIPTS -->
<script>
  // ===== SCROLL REVEAL =====
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.08, rootMargin: '0px 0px -40px 0px' });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

  // ===== NAV SCROLL =====
  window.addEventListener('scroll', () => {
    const nav = document.querySelector('nav');
    if (window.scrollY > 60) {
      nav.style.borderBottomColor = 'rgba(255,255,255,0.1)';
    } else {
      nav.style.borderBottomColor = 'rgba(255,255,255,0.06)';
    }
  });

  // ===== MOBILE MENU =====
  function toggleMenu() {
    const menu = document.getElementById('mobileMenu');
    const overlay = document.getElementById('mobileOverlay');
    const isOpen = menu.classList.contains('open');
    if (isOpen) {
      menu.classList.remove('open');
      overlay.classList.remove('open');
    } else {
      menu.classList.add('open');
      overlay.classList.add('open');
    }
  }

  // ===== SIZES =====
  function selectSize(btn) {
    document.querySelectorAll('.size-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
  }

  // ===== SPEC TABS =====
  function switchTab(id, btn) {
    document.querySelectorAll('.specs-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.spec-tab').forEach(t => t.classList.remove('active'));
    document.getElementById('tab-' + id).classList.add('active');
    btn.classList.add('active');
  }

  // ===== EMAIL SUBSCRIBE =====
  function submitEmail() {
    const input = document.getElementById('emailInput');
    const val = input.value.trim();
    const emailReg = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailReg.test(val)) {
      input.style.borderBottom = '2px solid #d42b2b';
      input.placeholder = 'Enter a valid email';
      setTimeout(() => { input.style.borderBottom = ''; input.placeholder = 'your@email.com'; }, 2000);
      return;
    }
    document.getElementById('emailFormContainer').style.display = 'none';
    document.getElementById('emailSuccess').style.display = 'block';
  }

  // ===== CHAT =====
  let chatOpen = false;
  function openChat() {
    chatOpen = !chatOpen;
    const panel = document.getElementById('chatPanel');
    const notif = document.getElementById('chatNotif');
    if (chatOpen) {
      panel.classList.add('open');
      notif.style.display = 'none';
    } else {
      panel.classList.remove('open');
    }
  }

  const botResponses = {
    track: "To track your order, head to the email we sent you with a tracking link. Still can't find it? DM us @0flockin on Instagram 🔍",
    sizing: "Our sizing runs true to size. For the 27 Tracksuit, we recommend sizing up if you want an oversized fit. Check the Specs tab for exact measurements 📐",
    preorder: "The 27 Tracksuit is dropping very soon! Sign up to the newsletter to get early access before anyone else. 🔥",
    shipping: "We deliver across SA in 5–10 business days. Free shipping on orders over R800. International shipping coming soon 🇿🇦"
  };

  function sendQuickReply(btn, key) {
    const body = document.getElementById('chatBody');
    const qr = document.getElementById('quickReplies');
    // User message
    const userMsg = document.createElement('div');
    userMsg.className = 'chat-msg user';
    userMsg.textContent = btn.textContent;
    body.appendChild(userMsg);
    qr.style.display = 'none';
    // Typing indicator
    const typing = document.createElement('div');
    typing.className = 'chat-typing';
    typing.innerHTML = '<div class="chat-dot"></div><div class="chat-dot"></div><div class="chat-dot"></div>';
    body.appendChild(typing);
    body.scrollTop = body.scrollHeight;
    setTimeout(() => {
      typing.remove();
      const botMsg = document.createElement('div');
      botMsg.className = 'chat-msg bot';
      botMsg.textContent = botResponses[key];
      body.appendChild(botMsg);
      body.scrollTop = body.scrollHeight;
    }, 1200);
  }

  function sendChatMsg() {
    const input = document.getElementById('chatInputField');
    const msg = input.value.trim();
    if (!msg) return;
    const body = document.getElementById('chatBody');
    const qr = document.getElementById('quickReplies');
    const userMsg = document.createElement('div');
    userMsg.className = 'chat-msg user';
    userMsg.textContent = msg;
    body.appendChild(userMsg);
    qr.style.display = 'none';
    input.value = '';
    body.scrollTop = body.scrollHeight;
    const typing = document.createElement('div');
    typing.className = 'chat-typing';
    typing.innerHTML = '<div class="chat-dot"></div><div class="chat-dot"></div><div class="chat-dot"></div>';
    body.appendChild(typing);
    body.scrollTop = body.scrollHeight;
    setTimeout(() => {
      typing.remove();
      const botMsg = document.createElement('div');
      botMsg.className = 'chat-msg bot';
      const lmsg = msg.toLowerCase();
      if (lmsg.includes('size') || lmsg.includes('fit')) {
        botMsg.textContent = "For sizing: the 27 Tracksuit runs true to size. Size up for an oversized fit. XS–XL available. Check the Specs tab for exact measurements 📐";
      } else if (lmsg.includes('price') || lmsg.includes('cost') || lmsg.includes('how much')) {
        botMsg.textContent = "Pricing details are dropping with the full collection. Sign up to our newsletter to be first to know! 🔥";
      } else if (lmsg.includes('ship') || lmsg.includes('deliver')) {
        botMsg.textContent = "We deliver across SA in 5–10 business days. Free shipping over R800. 🇿🇦";
      } else if (lmsg.includes('return') || lmsg.includes('refund')) {
        botMsg.textContent = "Returns are accepted within 14 days of delivery. Item must be unworn and in original packaging. DM us @0flockin for the process.";
      } else if (lmsg.includes('drop') || lmsg.includes('when') || lmsg.includes('available')) {
        botMsg.textContent = "The 27 Tracksuit is coming very soon 🔥 Sign up to the newsletter to get early access — you don't want to miss this one.";
      } else {
        botMsg.textContent = "Thanks for reaching out! For anything else, DM us @0flockin on Instagram or email us at hello@noflockin.co.za — we'll get back to you ASAP 💬";
      }
      body.appendChild(botMsg);
      body.scrollTop = body.scrollHeight;
    }, 1200);
  }
</script>
</body>
</html>
