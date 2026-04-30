<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>By.Agency — Parceira Clubes e Atletas de Base</title>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,400;0,700;0,900;1,400&family=Barlow:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --red: #9B0000;
    --red-bright: #CC0000;
    --red-dark: #6B0000;
    --gold: #C9A84C;
    --gold-light: #E8C87A;
    --black: #0A0A0A;
    --dark: #111111;
    --dark2: #1a1a1a;
    --gray: #2a2a2a;
    --white: #F5F5F5;
    --text-muted: #aaaaaa;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--black);
    color: var(--white);
    font-family: 'Barlow', sans-serif;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 1000;
    padding: 18px 60px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: rgba(10,10,10,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(155,0,0,0.25);
    transition: background 0.3s;
  }

  .logo {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.5rem;
    font-weight: 900;
    letter-spacing: 1px;
    color: var(--white);
  }

  .logo span {
    background: var(--red-bright);
    color: #fff;
    padding: 2px 8px;
    border-radius: 4px;
    margin-right: 4px;
  }

  nav ul {
    list-style: none;
    display: flex;
    gap: 32px;
  }

  nav ul a {
    color: var(--text-muted);
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 500;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    transition: color 0.3s;
  }

  nav ul a:hover { color: var(--red-bright); }

  /* ── PARALLAX SECTIONS ── */
  .parallax-section {
    position: relative;
    min-height: 100vh;
    display: flex;
    align-items: center;
    overflow: hidden;
  }

  .parallax-bg {
    position: absolute;
    inset: -20%;
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    will-change: transform;
  }

  .parallax-overlay {
    position: absolute;
    inset: 0;
  }

  .section-content {
    position: relative;
    z-index: 2;
    width: 100%;
  }

  /* ── HERO ── */
  #hero .parallax-bg {
    background-image:
      linear-gradient(105deg, rgba(10,10,10,0.92) 45%, rgba(80,0,0,0.5) 100%),
      url('https://images.unsplash.com/photo-1551854838-212c9a50e03e?w=1600&auto=format&fit=crop');
  }

  .hero-inner {
    padding: 0 60px;
    max-width: 1200px;
    margin: 0 auto;
  }

  .tag-line {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    font-size: 0.78rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 20px;
  }

  .tag-line::before {
    content: '';
    display: block;
    width: 40px;
    height: 2px;
    background: var(--gold);
  }

  .hero-sub {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: clamp(1rem, 2.5vw, 1.4rem);
    font-weight: 400;
    color: var(--red-bright);
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 10px;
  }

  .hero-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: clamp(4rem, 10vw, 9rem);
    font-weight: 900;
    line-height: 0.9;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 20px;
  }

  .hero-title em {
    display: block;
    color: var(--red-bright);
    font-style: normal;
  }

  .hero-description {
    font-size: 1rem;
    color: var(--text-muted);
    max-width: 420px;
    line-height: 1.7;
    margin-bottom: 40px;
    letter-spacing: 2px;
    text-transform: uppercase;
    font-weight: 300;
  }

  .hero-cta {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    background: var(--red);
    color: #fff;
    text-decoration: none;
    padding: 16px 36px;
    font-weight: 700;
    font-size: 0.9rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: background 0.3s, transform 0.2s;
    clip-path: polygon(0 0, calc(100% - 12px) 0, 100% 100%, 12px 100%);
  }

  .hero-cta:hover { background: var(--red-bright); transform: translateY(-2px); }

  .hero-scroll-hint {
    position: absolute;
    bottom: 40px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    color: var(--text-muted);
    font-size: 0.7rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    animation: bounce 2s infinite;
  }

  .hero-scroll-hint::after {
    content: '';
    display: block;
    width: 1px;
    height: 50px;
    background: linear-gradient(to bottom, var(--red-bright), transparent);
  }

  @keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(8px); }
  }

  /* ── GENERIC SECTION STYLES ── */
  .section-pad {
    padding: 100px 60px;
    max-width: 1200px;
    margin: 0 auto;
  }

  .section-eyebrow {
    font-size: 0.72rem;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .section-eyebrow::before {
    content: '';
    display: block;
    width: 32px;
    height: 2px;
    background: var(--gold);
  }

  .section-heading {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: clamp(3rem, 6vw, 6rem);
    font-weight: 900;
    line-height: 0.9;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 24px;
  }

  .section-heading span { color: var(--red-bright); }

  .section-body {
    font-size: 1rem;
    line-height: 1.8;
    color: var(--text-muted);
    max-width: 560px;
  }

  /* ── ABOUT ── */
  #about {
    background: var(--dark);
  }

  #about .parallax-bg {
    background-image:
      linear-gradient(90deg, rgba(17,17,17,1) 50%, rgba(17,17,17,0.3) 100%),
      url('https://images.unsplash.com/photo-1570498839593-e565b39455fc?w=1400&auto=format&fit=crop');
    background-attachment: fixed;
  }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }

  .hexagon-frame {
    position: relative;
    width: 340px;
    height: 380px;
    margin: 0 auto;
  }

  .hexagon-frame::before {
    content: '';
    position: absolute;
    inset: -8px;
    background: linear-gradient(135deg, var(--red), var(--gold));
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    z-index: 0;
  }

  .hexagon-frame img {
    position: relative;
    z-index: 1;
    width: 100%;
    height: 100%;
    object-fit: cover;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
  }

  .stat-row {
    display: flex;
    gap: 40px;
    margin-top: 36px;
  }

  .stat-item {
    text-align: center;
  }

  .stat-number {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 3rem;
    font-weight: 900;
    color: var(--red-bright);
    line-height: 1;
  }

  .stat-label {
    font-size: 0.75rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-top: 4px;
  }

  /* ── FLOW SECTION ── */
  #flow {
    background: var(--black);
    position: relative;
  }

  #flow::before {
    content: '';
    position: absolute;
    inset: 0;
    background: url('https://images.unsplash.com/photo-1518604666860-9ed391f76460?w=1600&auto=format&fit=crop') center/cover no-repeat fixed;
    opacity: 0.06;
  }

  .flow-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
    margin-top: 60px;
  }

  .flow-card {
    background: var(--dark2);
    padding: 36px 28px;
    border-top: 3px solid transparent;
    transition: border-color 0.3s, transform 0.3s;
    position: relative;
  }

  .flow-card:hover {
    border-color: var(--red-bright);
    transform: translateY(-4px);
  }

  .flow-card:nth-child(2) { border-color: var(--red); }

  .flow-icon {
    width: 48px;
    height: 48px;
    border-radius: 10px;
    background: rgba(155,0,0,0.2);
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 20px;
    font-size: 1.4rem;
  }

  .flow-card h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.3rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: var(--white);
    margin-bottom: 10px;
  }

  .flow-card p {
    font-size: 0.9rem;
    color: var(--text-muted);
    line-height: 1.7;
  }

  /* ── CASES ── */
  #cases {
    background: var(--dark);
  }

  #cases .parallax-bg {
    background-image:
      linear-gradient(180deg, rgba(17,17,17,0.97) 0%, rgba(17,17,17,0.85) 50%, rgba(17,17,17,0.97) 100%),
      url('https://images.unsplash.com/photo-1517466787929-bc90951d0974?w=1600&auto=format&fit=crop');
    background-attachment: fixed;
  }

  .cases-tabs {
    display: flex;
    gap: 4px;
    margin-bottom: 40px;
  }

  .tab-btn {
    background: var(--gray);
    border: none;
    color: var(--text-muted);
    padding: 12px 28px;
    font-size: 0.82rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    font-family: 'Barlow', sans-serif;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.3s, color 0.3s;
  }

  .tab-btn.active {
    background: var(--red);
    color: #fff;
  }

  .case-panel { display: none; }
  .case-panel.active { display: grid; grid-template-columns: 1fr 1.6fr; gap: 60px; align-items: center; }

  .mock-phone {
    background: #1e1e1e;
    border-radius: 28px;
    border: 2px solid #333;
    padding: 24px 16px;
    max-width: 240px;
    margin: 0 auto;
    box-shadow: 0 20px 60px rgba(0,0,0,0.6);
  }

  .mock-phone .profile-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 14px;
  }

  .avatar-circle {
    width: 46px;
    height: 46px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--red), var(--gold));
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.2rem;
    flex-shrink: 0;
  }

  .profile-info h4 { font-size: 0.85rem; font-weight: 700; }
  .profile-info span { font-size: 0.72rem; color: var(--text-muted); }

  .mock-stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    text-align: center;
    border-top: 1px solid #333;
    border-bottom: 1px solid #333;
    padding: 14px 0;
    margin-bottom: 14px;
  }

  .mock-stats div { font-size: 0.75rem; color: var(--text-muted); }
  .mock-stats strong { display: block; font-size: 1rem; color: var(--white); }

  .results-list {
    list-style: none;
  }

  .results-list li {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    padding: 14px 0;
    border-bottom: 1px solid rgba(255,255,255,0.06);
    font-size: 0.95rem;
    color: var(--text-muted);
    line-height: 1.5;
  }

  .results-list li::before {
    content: '→';
    color: var(--red-bright);
    font-weight: 700;
    flex-shrink: 0;
    margin-top: 2px;
  }

  .results-list li strong { color: var(--white); }

  /* ── PARCERIA PARA QUEM É ── */
  #audience {
    background: var(--black);
    position: relative;
  }

  .audience-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    margin-top: 50px;
  }

  .audience-card {
    background: var(--dark2);
    border: 1px solid rgba(155,0,0,0.2);
    padding: 36px;
    position: relative;
    overflow: hidden;
    transition: border-color 0.3s;
  }

  .audience-card:hover { border-color: var(--red); }

  .audience-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 4px;
    background: linear-gradient(90deg, var(--red), var(--gold));
  }

  .audience-card h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.6rem;
    font-weight: 900;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 4px;
  }

  .audience-card .subtitle {
    font-size: 0.75rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--red-bright);
    margin-bottom: 16px;
  }

  .audience-card p {
    font-size: 0.9rem;
    color: var(--text-muted);
    line-height: 1.7;
  }

  .modalities-row {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 40px;
  }

  .mod-tag {
    background: rgba(155,0,0,0.15);
    border: 1px solid rgba(155,0,0,0.4);
    color: var(--white);
    padding: 8px 18px;
    font-size: 0.8rem;
    letter-spacing: 1px;
    text-transform: uppercase;
    font-weight: 600;
    border-radius: 3px;
    transition: background 0.3s;
  }

  .mod-tag:hover { background: rgba(155,0,0,0.4); }

  .benefits-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
    margin-top: 40px;
  }

  .benefit-item {
    text-align: center;
    padding: 24px 16px;
    background: var(--dark2);
    border-radius: 4px;
  }

  .benefit-item .icon { font-size: 1.8rem; margin-bottom: 10px; }
  .benefit-item h4 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1rem;
    font-weight: 700;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 6px;
    letter-spacing: 1px;
  }
  .benefit-item p { font-size: 0.8rem; color: var(--text-muted); line-height: 1.5; }

  /* ── STEPS ── */
  #steps {
    background: var(--dark);
    position: relative;
  }

  .steps-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 32px;
    margin-top: 50px;
  }

  .steps-block {
    background: var(--dark2);
    border-radius: 6px;
    overflow: hidden;
  }

  .steps-block-header {
    padding: 20px 28px;
    display: flex;
    align-items: center;
    gap: 14px;
  }

  .steps-block:first-child .steps-block-header { background: var(--red-dark); }
  .steps-block:last-child .steps-block-header { background: #1a3a1a; }

  .steps-block-header h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.1rem;
    font-weight: 900;
    text-transform: uppercase;
    letter-spacing: 2px;
  }

  .step-item {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 16px 28px;
    border-bottom: 1px solid rgba(255,255,255,0.05);
  }

  .step-num {
    width: 32px;
    height: 32px;
    border-radius: 6px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 900;
    font-size: 0.85rem;
    flex-shrink: 0;
  }

  .steps-block:first-child .step-num { background: var(--red); color: #fff; }
  .steps-block:last-child .step-num { background: #2d7a2d; color: #fff; }

  .step-content h4 {
    font-size: 0.88rem;
    font-weight: 700;
    color: var(--white);
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 4px;
  }

  .step-content p { font-size: 0.82rem; color: var(--text-muted); line-height: 1.5; }

  .step-badge {
    margin-left: auto;
    background: rgba(45,122,45,0.3);
    border: 1px solid #2d7a2d;
    color: #7dcd7d;
    padding: 3px 10px;
    font-size: 0.72rem;
    letter-spacing: 1px;
    border-radius: 3px;
    white-space: nowrap;
    flex-shrink: 0;
  }

  /* ── PARTNERS ── */
  #partners {
    background: var(--black);
  }

  .partners-row {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
    margin-top: 40px;
  }

  .partner-chip {
    background: var(--dark2);
    border: 1px solid rgba(201,168,76,0.25);
    padding: 16px 28px;
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--gold-light);
    letter-spacing: 1px;
    text-transform: uppercase;
    display: flex;
    align-items: center;
    gap: 10px;
    border-radius: 4px;
    transition: border-color 0.3s, transform 0.2s;
  }

  .partner-chip:hover { border-color: var(--gold); transform: translateY(-2px); }

  /* ── PLANOS ── */
  #plans {
    background: var(--dark);
    position: relative;
  }

  #plans::before {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 60% 40% at 50% 0%, rgba(155,0,0,0.15) 0%, transparent 70%);
    pointer-events: none;
  }

  .plans-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
    margin-top: 60px;
  }

  .plan-card {
    background: var(--dark2);
    padding: 48px 36px;
    position: relative;
    transition: transform 0.3s;
    border-bottom: 4px solid transparent;
  }

  .plan-card:hover { transform: translateY(-8px); }

  .plan-card.featured {
    background: var(--red-dark);
    border-bottom-color: var(--gold);
    z-index: 1;
    transform: scale(1.03);
  }

  .plan-card.featured:hover { transform: scale(1.03) translateY(-8px); }

  .plan-badge {
    position: absolute;
    top: -1px; right: 24px;
    background: var(--gold);
    color: #000;
    font-size: 0.7rem;
    font-weight: 800;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 4px 14px;
  }

  .plan-name {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 4px;
  }

  .plan-card.featured .plan-name { color: rgba(255,255,255,0.7); }

  .plan-capacity {
    font-size: 0.8rem;
    color: var(--gold);
    letter-spacing: 1px;
    margin-bottom: 20px;
  }

  .plan-price {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 5rem;
    font-weight: 900;
    line-height: 1;
    color: var(--white);
    margin-bottom: 4px;
  }

  .plan-price span {
    font-size: 1.5rem;
    color: var(--text-muted);
    vertical-align: super;
  }

  .plan-sub {
    font-size: 0.78rem;
    color: var(--text-muted);
    margin-bottom: 32px;
    letter-spacing: 1px;
  }

  .plan-divider {
    height: 1px;
    background: rgba(255,255,255,0.1);
    margin-bottom: 28px;
  }

  .plan-features {
    list-style: none;
    margin-bottom: 36px;
  }

  .plan-features li {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 9px 0;
    font-size: 0.88rem;
    color: var(--text-muted);
    border-bottom: 1px solid rgba(255,255,255,0.04);
  }

  .plan-features li::before {
    content: '✓';
    color: var(--red-bright);
    font-weight: 900;
    flex-shrink: 0;
  }

  .plan-card.featured .plan-features li::before { color: var(--gold); }

  .plan-viability {
    background: rgba(0,0,0,0.3);
    padding: 16px;
    border-radius: 4px;
    margin-bottom: 28px;
    font-size: 0.82rem;
    color: var(--text-muted);
    line-height: 1.6;
  }

  .plan-viability strong { color: var(--white); }

  .plan-btn {
    display: block;
    text-align: center;
    padding: 14px;
    background: var(--red);
    color: #fff;
    text-decoration: none;
    font-weight: 700;
    font-size: 0.85rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: background 0.3s;
  }

  .plan-btn:hover { background: var(--red-bright); }
  .plan-card.featured .plan-btn { background: var(--gold); color: #000; }
  .plan-card.featured .plan-btn:hover { background: var(--gold-light); }

  .bonus-banner {
    margin-top: 40px;
    background: linear-gradient(135deg, var(--red-dark), #3a0a0a);
    border: 1px solid rgba(201,168,76,0.4);
    padding: 28px 40px;
    display: flex;
    align-items: center;
    gap: 24px;
  }

  .bonus-tag {
    background: var(--gold);
    color: #000;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.4rem;
    font-weight: 900;
    text-transform: uppercase;
    padding: 8px 20px;
    letter-spacing: 3px;
    white-space: nowrap;
  }

  .bonus-text h4 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.1rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--gold-light);
    margin-bottom: 4px;
  }

  .bonus-text p { font-size: 0.88rem; color: var(--text-muted); }

  /* ── CTA ── */
  #cta {
    position: relative;
    min-height: 70vh;
    display: flex;
    align-items: center;
  }

  #cta .parallax-bg {
    background-image:
      linear-gradient(135deg, rgba(10,10,10,0.9) 0%, rgba(80,0,0,0.8) 100%),
      url('https://images.unsplash.com/photo-1508098682722-e99c43a406b2?w=1600&auto=format&fit=crop');
    background-attachment: fixed;
  }

  .cta-inner {
    padding: 0 60px;
    max-width: 1200px;
    margin: 0 auto;
    text-align: center;
  }

  .cta-inner .section-heading {
    font-size: clamp(2.5rem, 5vw, 5.5rem);
  }

  .cta-inner p {
    color: var(--text-muted);
    font-size: 1rem;
    max-width: 480px;
    margin: 0 auto 40px;
    line-height: 1.7;
  }

  .contact-row {
    display: flex;
    justify-content: center;
    gap: 32px;
    flex-wrap: wrap;
    margin-top: 20px;
  }

  .contact-item {
    display: flex;
    align-items: center;
    gap: 12px;
    color: var(--text-muted);
    text-decoration: none;
    font-size: 0.9rem;
    transition: color 0.3s;
    padding: 14px 24px;
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 3px;
  }

  .contact-item:hover { color: var(--white); border-color: var(--red-bright); }
  .contact-icon { font-size: 1.3rem; }

  .cta-buttons {
    display: flex;
    justify-content: center;
    gap: 16px;
    margin-bottom: 40px;
  }

  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: var(--red);
    color: #fff;
    text-decoration: none;
    padding: 18px 44px;
    font-weight: 700;
    font-size: 0.9rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: background 0.3s, transform 0.2s;
    clip-path: polygon(0 0, calc(100% - 12px) 0, 100% 100%, 12px 100%);
  }

  .btn-primary:hover { background: var(--red-bright); transform: translateY(-2px); }

  .btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: transparent;
    color: var(--white);
    text-decoration: none;
    padding: 18px 44px;
    font-weight: 700;
    font-size: 0.9rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    border: 2px solid rgba(255,255,255,0.3);
    transition: border-color 0.3s, transform 0.2s;
  }

  .btn-secondary:hover { border-color: var(--white); transform: translateY(-2px); }

  /* ── FOOTER ── */
  footer {
    background: #050505;
    padding: 40px 60px;
    border-top: 1px solid rgba(155,0,0,0.2);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .footer-copy {
    font-size: 0.8rem;
    color: var(--text-muted);
    letter-spacing: 1px;
  }

  .footer-tagline {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 0.9rem;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--red);
  }

  /* ── REVEAL ANIMATIONS ── */
  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
  .reveal-delay-4 { transition-delay: 0.4s; }
  .reveal-delay-5 { transition-delay: 0.5s; }

  /* ── DIVIDER ── */
  .red-divider {
    height: 4px;
    background: linear-gradient(90deg, var(--red-bright), transparent);
    margin: 0;
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 900px) {
    nav ul { display: none; }
    .section-pad { padding: 80px 24px; }
    .hero-inner { padding: 0 24px; }
    .about-grid, .audience-grid, .steps-grid, .case-panel.active, .plans-grid { grid-template-columns: 1fr; }
    .plan-card.featured { transform: none; }
    .benefits-row { grid-template-columns: repeat(2, 1fr); }
    footer { flex-direction: column; gap: 16px; text-align: center; }
    .cta-inner { padding: 0 24px; }
    .bonus-banner { flex-direction: column; text-align: center; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo"><span>By</span>.Agency</div>
  <ul>
    <li><a href="#about">Sobre</a></li>
    <li><a href="#flow">Serviços</a></li>
    <li><a href="#cases">Cases</a></li>
    <li><a href="#audience">Parceria</a></li>
    <li><a href="#plans">Planos</a></li>
    <li><a href="#cta">Contato</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="parallax-section" id="hero" style="min-height:100vh;">
  <div class="parallax-bg"></div>
  <div class="section-content hero-inner" style="padding-top:120px; padding-bottom:80px;">
    <div class="tag-line reveal">Potencializando o que já é forte</div>
    <p class="hero-sub reveal reveal-delay-1">Parceira</p>
    <h1 class="hero-title reveal reveal-delay-2">
      Clubes e<br>
      <em>Atletas</em>
      De Base
    </h1>
    <p class="hero-description reveal reveal-delay-3">Marketing digital especializado no universo esportivo</p>
    <a href="#plans" class="hero-cta reveal reveal-delay-4">Ver Planos ↓</a>
  </div>
  <div class="hero-scroll-hint">Role</div>
</section>

<div class="red-divider"></div>

<!-- ABOUT -->
<section class="parallax-section" id="about">
  <div class="parallax-bg"></div>
  <div class="section-content">
    <div class="section-pad">
      <div class="about-grid">
        <div>
          <p class="section-eyebrow reveal">Jogada Estratégica</p>
          <h2 class="section-heading reveal reveal-delay-1">Quem<br><span>Somos</span></h2>
          <p class="section-body reveal reveal-delay-2">
            Mais de <strong>20 anos de experiência</strong> em marketing digital, atuando de forma estratégica em crescimento, posicionamento e geração de resultados. Além disso, vivi o futebol por 20 anos, o que me trouxe uma visão prática e profunda do universo esportivo.
          </p>
          <p class="section-body reveal reveal-delay-3" style="margin-top:16px;">
            A partir dessa combinação, decidi focar no marketing esportivo, ajudando atletas e clubes a construírem visibilidade, fortalecerem sua imagem e ampliarem suas oportunidades dentro e fora de campo.
          </p>
          <div class="stat-row reveal reveal-delay-4">
            <div class="stat-item">
              <div class="stat-number">20+</div>
              <div class="stat-label">Anos de<br>Experiência</div>
            </div>
            <div class="stat-item">
              <div class="stat-number">30%</div>
              <div class="stat-label">Aumento na<br>Captação</div>
            </div>
            <div class="stat-item">
              <div class="stat-number">100%</div>
              <div class="stat-label">Foco no<br>Esporte</div>
            </div>
          </div>
        </div>
        <div class="reveal reveal-delay-2">
          <div class="hexagon-frame">
            <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?w=600&auto=format&fit=crop" alt="Ana Itacarambi - By.Agency">
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="red-divider"></div>

<!-- FLOW / SERVICES -->
<section id="flow" style="padding: 100px 0; position: relative;">
  <div style="position: absolute; inset: 0; background: url('https://images.unsplash.com/photo-1518604666860-9ed391f76460?w=1600&auto=format&fit=crop') center/cover no-repeat fixed; opacity: 0.05; pointer-events: none;"></div>
  <div class="section-pad" style="position: relative; z-index: 2;">
    <p class="section-eyebrow reveal">O que entregamos</p>
    <h2 class="section-heading reveal reveal-delay-1">Posicionamento<br><span>Estratégico</span><br>no Esporte</h2>
    <p class="section-body reveal reveal-delay-2" style="margin-bottom: 10px;">Processo Integrado de Gestão de Imagem e Oportunidades</p>

    <div class="flow-grid" style="margin-top:50px;">
      <div class="flow-card reveal">
        <div class="flow-icon">🎯</div>
        <h3>Posicionamento Estratégico Completo</h3>
        <p>Perfil estruturado para gerar visibilidade e oportunidades.</p>
      </div>
      <div class="flow-card reveal reveal-delay-1" style="border-color: var(--red);">
        <div class="flow-icon">🎥</div>
        <h3>Conteúdo Profissional e Estratégico</h3>
        <p>Reels, vídeos e posts focados em engajamento e autoridade.</p>
      </div>
      <div class="flow-card reveal reveal-delay-2">
        <div class="flow-icon">📈</div>
        <h3>Crescimento e Otimização de Perfil</h3>
        <p>Atração de seguidores qualificados e aumento de relevância.</p>
      </div>
      <div class="flow-card reveal reveal-delay-1">
        <div class="flow-icon">🌐</div>
        <h3>Website Profissional do Atleta/Clube</h3>
        <p>Página estratégica para centralizar informações, fortalecer autoridade e ampliar oportunidades.</p>
      </div>
      <div class="flow-card reveal reveal-delay-2">
        <div class="flow-icon">📅</div>
        <h3>Planejamento Direcionado ao Nicho Esportivo</h3>
        <p>Conteúdos que conectam atletas, clubes e oportunidades.</p>
      </div>
      <div class="flow-card reveal reveal-delay-3">
        <div class="flow-icon">📊</div>
        <h3>Análise e Melhoria Contínua</h3>
        <p>Ajustes estratégicos para maximizar resultados ao longo do tempo.</p>
      </div>
      <div class="flow-card reveal" style="grid-column: 1 / -1; border-color: var(--gold);">
        <div class="flow-icon">📖</div>
        <h3>Storytelling da Evolução do Atleta</h3>
        <p>Registro de treinos, jogos e conquistas — construindo a narrativa de carreira do atleta desde cedo, como Neymar, cujo trabalho ao longo da carreira potencializa o destaque e o valor do atleta.</p>
      </div>
    </div>
  </div>
</section>

<div class="red-divider"></div>

<!-- CASES -->
<section class="parallax-section" id="cases">
  <div class="parallax-bg"></div>
  <div class="section-content">
    <div class="section-pad">
      <p class="section-eyebrow reveal">Joga Junto</p>
      <h2 class="section-heading reveal reveal-delay-1">Cases<br><span>Reais</span></h2>
      <p class="section-body reveal reveal-delay-2" style="margin-bottom: 40px;">Resultados concretos com clientes que apostaram na estratégia digital.</p>

      <div class="cases-tabs reveal reveal-delay-2">
        <button class="tab-btn active" onclick="showCase('futsal')">CT Futsal Vicentino</button>
        <button class="tab-btn" onclick="showCase('escalada')">Via Crux Escalada</button>
        <button class="tab-btn" onclick="showCase('escape')">Escape Time Brasil</button>
        <button class="tab-btn" onclick="showCase('outros')">Outros Clientes</button>
      </div>

      <div id="case-futsal" class="case-panel active">
        <div class="mock-phone">
          <div class="profile-header">
            <div class="avatar-circle">⚽</div>
            <div class="profile-info">
              <h4>C.T. Futsal Vicentino</h4>
              <span>Escola de Futsal Infantil</span>
            </div>
          </div>
          <div class="mock-stats">
            <div><strong>343</strong>posts</div>
            <div><strong>2.630</strong>seguidores</div>
            <div><strong>617</strong>seguindo</div>
          </div>
          <p style="font-size:0.75rem; color:var(--text-muted);">Av. Martins Fontes, nº735<br>São Vicente, SP</p>
        </div>
        <div>
          <h3 style="font-family:'Barlow Condensed',sans-serif; font-size:1.6rem; text-transform:uppercase; margin-bottom:20px; color:var(--white);">📈 Resultados Reais</h3>
          <ul class="results-list">
            <li>Aumento de <strong>visibilidade e reconhecimento</strong> regional</li>
            <li>Fortalecimento da <strong>imagem do atleta e do clube</strong></li>
            <li>Maior <strong>engajamento com o público</strong> e comunidade</li>
            <li>Crescimento consistente de <strong>seguidores qualificados</strong></li>
            <li>Até <strong>30% de aumento</strong> na captação de novos alunos/atletas</li>
          </ul>
        </div>
      </div>

      <div id="case-escalada" class="case-panel">
        <div class="mock-phone">
          <div class="profile-header">
            <div class="avatar-circle">🧗</div>
            <div class="profile-info">
              <h4>Via Crux | Escalada</h4>
              <span>Praia Grande, SP</span>
            </div>
          </div>
          <div class="mock-stats">
            <div><strong>129</strong>posts</div>
            <div><strong>3.294</strong>seguidores</div>
            <div><strong>2.005</strong>seguindo</div>
          </div>
          <p style="font-size:0.75rem; color:var(--text-muted);">A 1ª Academia de escalada<br>Indoor na baixada santista</p>
        </div>
        <div>
          <h3 style="font-family:'Barlow Condensed',sans-serif; font-size:1.6rem; text-transform:uppercase; margin-bottom:20px; color:var(--white);">📈 Resultados Reais</h3>
          <ul class="results-list">
            <li>Aumento de <strong>visibilidade e reconhecimento</strong> na região</li>
            <li>Fortalecimento da <strong>imagem do atleta e do clube</strong></li>
            <li>Maior <strong>engajamento com o público</strong></li>
            <li>Crescimento consistente de <strong>seguidores qualificados</strong></li>
            <li>Até <strong>30% de aumento</strong> na captação de novos alunos/atletas</li>
          </ul>
        </div>
      </div>

      <div id="case-escape" class="case-panel">
        <div class="mock-phone">
          <div class="profile-header">
            <div class="avatar-circle">⏱️</div>
            <div class="profile-info">
              <h4>Escape Time Brasil</h4>
              <span>Verificado ✓</span>
            </div>
          </div>
          <div class="mock-stats">
            <div><strong>1.597</strong>posts</div>
            <div><strong>25 mil</strong>seguidores</div>
            <div><strong>4.286</strong>seguindo</div>
          </div>
          <p style="font-size:0.75rem; color:var(--text-muted);">Sala de jogo de fuga<br>60 minutos. Um desafio.</p>
        </div>
        <div>
          <h3 style="font-family:'Barlow Condensed',sans-serif; font-size:1.6rem; text-transform:uppercase; margin-bottom:20px; color:var(--white);">📈 Resultados Reais</h3>
          <ul class="results-list">
            <li>Aumento de <strong>40%</strong> no número de clientes</li>
            <li>Crescimento direto na demanda através de <strong>estratégias digitais</strong></li>
            <li>Participação em podcasts para <strong>fortalecimento de autoridade</strong></li>
            <li>Presença no <strong>Idasa Podcast</strong>, ampliando reconhecimento e posicionamento da marca</li>
            <li>Conexões estratégicas com empresas como a <strong>Amazon</strong>, elevando credibilidade e alcance</li>
          </ul>
        </div>
      </div>

      <div id="case-outros" class="case-panel">
        <div style="text-align:center; padding: 20px 0; width: 100%;">
          <h3 style="font-family:'Barlow Condensed',sans-serif; font-size:1.6rem; text-transform:uppercase; margin-bottom:20px; color:var(--white);">Outros Clientes Atendidos</h3>
          <div style="display:flex; gap:24px; justify-content:center; flex-wrap:wrap;">
            <div class="mock-phone" style="max-width:200px;">
              <div class="profile-header">
                <div class="avatar-circle">💅</div>
                <div class="profile-info"><h4>Thamires Lisboa</h4><span>Nail Designer</span></div>
              </div>
              <div class="mock-stats">
                <div><strong>166</strong>posts</div>
                <div><strong>501</strong>seg.</div>
                <div><strong>540</strong>seg.</div>
              </div>
              <p style="font-size:0.75rem;color:var(--text-muted);">Beleza | Cuidado e Autoestima</p>
            </div>
            <div class="mock-phone" style="max-width:200px;">
              <div class="profile-header">
                <div class="avatar-circle">🏠</div>
                <div class="profile-info"><h4>Vando Cruz</h4><span>Corretor de Imóveis</span></div>
              </div>
              <div class="mock-stats">
                <div><strong>104</strong>posts</div>
                <div><strong>655</strong>seg.</div>
                <div><strong>1.185</strong>seg.</div>
              </div>
              <p style="font-size:0.75rem;color:var(--text-muted);">Lançamentos no litoral</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="red-divider"></div>

<!-- AUDIENCE -->
<section id="audience" style="padding: 100px 0; background: var(--black);">
  <div class="section-pad">
    <p class="section-eyebrow reveal">Parceria — Para Quem É</p>
    <h2 class="section-heading reveal reveal-delay-1">Nossa parceria é<br><span>para você?</span></h2>
    <p class="section-body reveal reveal-delay-2">Voltada para instituições e equipes que acreditam no poder da comunicação e no desenvolvimento de atletas dentro e fora das quadras.</p>

    <div class="audience-grid" style="margin-top: 50px;">
      <div class="audience-card reveal">
        <h3>Times de Competição</h3>
        <p class="subtitle">Masculinos e Femininos</p>
        <p>Clubes e equipes que participam de competições oficiais em diferentes modalidades esportivas.</p>
      </div>
      <div class="audience-card reveal reveal-delay-1">
        <h3>Equipes de Formação e Escolinhas</h3>
        <p class="subtitle">Masculinas e Femininas</p>
        <p>Escolinhas, projetos e categorias de base que desejam fortalecer sua marca, atrair mais alunos e dar visibilidade aos atletas.</p>
      </div>
    </div>

    <div style="margin-top: 50px;">
      <p class="section-eyebrow reveal" style="margin-bottom: 20px;">Modalidades que atendemos</p>
      <div class="modalities-row reveal reveal-delay-1">
        <span class="mod-tag">🏀 Basquete</span>
        <span class="mod-tag">🏐 Vôlei</span>
        <span class="mod-tag">🤾 Handball</span>
        <span class="mod-tag">🎾 Tênis</span>
        <span class="mod-tag">⚽ Futsal</span>
        <span class="mod-tag">🏊 Natação</span>
        <span class="mod-tag">🏃 Atletismo</span>
        <span class="mod-tag">+ E muito mais</span>
      </div>
    </div>

    <div class="benefits-row" style="margin-top: 50px;">
      <div class="benefit-item reveal">
        <div class="icon">👁️</div>
        <h4>Mais Visibilidade</h4>
        <p>Para o clube e para os atletas</p>
      </div>
      <div class="benefit-item reveal reveal-delay-1">
        <div class="icon">🏆</div>
        <h4>Fortalecimento da Marca</h4>
        <p>Da imagem da instituição</p>
      </div>
      <div class="benefit-item reveal reveal-delay-2">
        <div class="icon">📊</div>
        <h4>Crescimento Sustentável</h4>
        <p>E profissional</p>
      </div>
      <div class="benefit-item reveal reveal-delay-1">
        <div class="icon">⭐</div>
        <h4>Atração e Retenção</h4>
        <p>De talentos e novos alunos</p>
      </div>
      <div class="benefit-item reveal reveal-delay-2">
        <div class="icon">📱</div>
        <h4>Conteúdo Estratégico</h4>
        <p>De alto impacto</p>
      </div>
      <div class="benefit-item reveal reveal-delay-3">
        <div class="icon">🎯</div>
        <h4>Desempenho e Resultados</h4>
        <p>Dentro e fora das competições</p>
      </div>
    </div>

    <!-- ORIGIN FLOW -->
    <div style="margin-top: 70px; background: var(--dark2); padding: 40px; border-left: 4px solid var(--red);">
      <p class="section-eyebrow reveal" style="margin-bottom:20px;">A Origem da Iniciativa</p>
      <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px,1fr)); gap: 20px;">
        <div class="reveal" style="padding: 20px; background:rgba(255,255,255,0.03); border-radius:4px;">
          <div style="font-size:1.5rem; margin-bottom:10px;">💬</div>
          <h4 style="font-size:0.9rem; font-weight:700; text-transform:uppercase; color:var(--white); margin-bottom:8px;">1. Origem da Iniciativa</h4>
          <p style="font-size:0.82rem; color:var(--text-muted); line-height:1.6;">Conversas diretas com atletas da base revelaram um padrão: <strong style="color:var(--white);">muitos talentos não têm direcionamento no digital</strong> e perdem visibilidade e oportunidades fora de campo.</p>
        </div>
        <div class="reveal reveal-delay-1" style="padding: 20px; background:rgba(255,255,255,0.03); border-radius:4px;">
          <div style="font-size:1.5rem; margin-bottom:10px;">🎯</div>
          <h4 style="font-size:0.9rem; font-weight:700; text-transform:uppercase; color:var(--white); margin-bottom:8px;">2. Solução Proposta</h4>
          <p style="font-size:0.82rem; color:var(--text-muted); line-height:1.6;">Desenvolvemos um modelo de gestão estratégica de Instagram voltado apenas para os atletas. Sem interferência no marketing do clube. Trabalho totalmente paralelo e complementar.</p>
        </div>
        <div class="reveal reveal-delay-2" style="padding: 20px; background:rgba(255,255,255,0.03); border-radius:4px;">
          <div style="font-size:1.5rem; margin-bottom:10px;">📈</div>
          <h4 style="font-size:0.9rem; font-weight:700; text-transform:uppercase; color:var(--white); margin-bottom:8px;">3. Objetivo</h4>
          <p style="font-size:0.82rem; color:var(--text-muted); line-height:1.6;">Fortalecer a presença digital dos jogadores desde cedo, <strong style="color:var(--white);">aumentando percepção de valor e exposição</strong> de forma organizada e alinhada com o clube.</p>
        </div>
        <div class="reveal reveal-delay-3" style="padding: 20px; background:rgba(255,255,255,0.03); border-radius:4px;">
          <div style="font-size:1.5rem; margin-bottom:10px;">📢</div>
          <h4 style="font-size:0.9rem; font-weight:700; text-transform:uppercase; color:var(--white); margin-bottom:8px;">4. Impacto para o Clube</h4>
          <p style="font-size:0.82rem; color:var(--text-muted); line-height:1.6;">Atletas mais visíveis = clube mais conectado. Exposição dos atletas → Alcance orgânico e engajamento → Fortalecimento da marca → Atração de patrocinadores e oportunidades.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="red-divider"></div>

<!-- STEPS -->
<section id="steps" style="padding: 100px 0; background: var(--dark);">
  <div class="section-pad">
    <p class="section-eyebrow reveal">Processo</p>
    <h2 class="section-heading reveal reveal-delay-1">Como<br><span>Funciona</span></h2>

    <div class="steps-grid">
      <div class="steps-block reveal">
        <div class="steps-block-header">
          <span style="font-size:1.4rem;">🎯</span>
          <h3>Etapas do Projeto</h3>
        </div>
        <div class="step-item">
          <div class="step-num">1</div>
          <div class="step-content">
            <h4>Alinhamento Inicial</h4>
            <p>Criação do grupo no WhatsApp com responsáveis e apresentação do projeto.</p>
          </div>
        </div>
        <div class="step-item">
          <div class="step-num">2</div>
          <div class="step-content">
            <h4>Cadastro do Atleta</h4>
            <p>Coleta de informações básicas sobre o atleta e seus objetivos.</p>
          </div>
        </div>
        <div class="step-item">
          <div class="step-num">3</div>
          <div class="step-content">
            <h4>Acessos e Estrutura Digital</h4>
            <p>Liberação de acesso ao Instagram e Meta Business para gestão.</p>
          </div>
        </div>
        <div class="step-item">
          <div class="step-num">4</div>
          <div class="step-content">
            <h4>Entrevista Estratégica</h4>
            <p>Conversa com atleta/responsável para entender perfil, rotina e objetivos.</p>
          </div>
        </div>
        <div class="step-item">
          <div class="step-num">5</div>
          <div class="step-content">
            <h4>Construção de Identidade</h4>
            <p>Ajuste de perfil, identidade visual e definição de linha de conteúdo.</p>
          </div>
        </div>
        <div class="step-item">
          <div class="step-num">6</div>
          <div class="step-content">
            <h4>Planejamento de Conteúdo</h4>
            <p>Criação do calendário editorial e definição dos pilares de conteúdo.</p>
          </div>
        </div>
        <div class="step-item">
          <div class="step-num">7</div>
          <div class="step-content">
            <h4>Acompanhamento e Otimização</h4>
            <p>Monitoramento de resultados e ajustes estratégicos contínuos.</p>
          </div>
        </div>
      </div>

      <div class="steps-block reveal reveal-delay-1">
        <div class="steps-block-header">
          <span style="font-size:1.4rem;">🎬</span>
          <h3>Etapas de Produção de Conteúdo</h3>
        </div>
        <div class="step-item">
          <div class="step-num">1</div>
          <div class="step-content">
            <h4>Conhecer o Jogador</h4>
            <p>Análise do que o atleta já tem e entendimento dos objetivos no clube e na carreira.</p>
          </div>
          <div class="step-badge">3 dias</div>
        </div>
        <div class="step-item">
          <div class="step-num">2</div>
          <div class="step-content">
            <h4>Criar Postagens para o Editorial</h4>
            <p>Produção de conteúdos sobre: saúde, treinos, técnica e dia a dia.</p>
          </div>
          <div class="step-badge">6 dias</div>
        </div>
        <div class="step-item">
          <div class="step-num">3</div>
          <div class="step-content">
            <h4>Trabalhar Banco de Imagens</h4>
            <p>Organização e seleção de fotos e vídeos para o conteúdo.</p>
          </div>
          <div class="step-badge">5 dias</div>
        </div>
        <div class="step-item">
          <div class="step-num">4</div>
          <div class="step-content">
            <h4>Aprovação</h4>
            <p>Validação e aprovação dos conteúdos com o atleta/responsável.</p>
          </div>
          <div class="step-badge">2 dias</div>
        </div>
        <div class="step-item">
          <div class="step-num">5</div>
          <div class="step-content">
            <h4>Programação de Postagens</h4>
            <p>Agendamento estratégico das postagens nas redes sociais.</p>
          </div>
          <div class="step-badge">1 dia</div>
        </div>
        <div class="step-item">
          <div class="step-num">6</div>
          <div class="step-content">
            <h4>Análise de Desempenho</h4>
            <p>Análise de desempenho de um mês (com meta de alcance de 10%). Após um mês, um comparativo de evolução.</p>
          </div>
          <div class="step-badge" style="background:rgba(155,0,0,0.3); border-color:var(--red); color:#ff7777;">Contínuo</div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="red-divider"></div>

<!-- PARTNERS -->
<section id="partners" style="padding: 100px 0; background: var(--black);">
  <div class="section-pad">
    <p class="section-eyebrow reveal">Campeões</p>
    <h2 class="section-heading reveal reveal-delay-1">Nossa<br><span>Rede</span></h2>
    <p class="section-body reveal reveal-delay-2">Nosso valor é a colaboração — por isso temos parceiros especializados para entregar o melhor resultado.</p>

    <div class="partners-row" style="margin-top: 40px;">
      <div class="partner-chip reveal">📷 Fotógrafos</div>
      <div class="partner-chip reveal reveal-delay-1">🎬 Filmakers</div>
      <div class="partner-chip reveal reveal-delay-2">📱 Social Medias</div>
      <div class="partner-chip reveal reveal-delay-3">📰 Assessoria de Imprensa</div>
      <div class="partner-chip reveal reveal-delay-4">📊 Gestores de Tráfego</div>
    </div>
  </div>
</section>

<div class="red-divider"></div>

<!-- PLANS -->
<section id="plans" style="padding: 100px 0; background: var(--dark); position: relative;">
  <div style="position: absolute; inset: 0; background: radial-gradient(ellipse 60% 40% at 50% 0%, rgba(155,0,0,0.15) 0%, transparent 70%); pointer-events: none;"></div>
  <div class="section-pad" style="position: relative; z-index: 2;">
    <p class="section-eyebrow reveal">Somente Instagram</p>
    <h2 class="section-heading reveal reveal-delay-1">Planos<br><span>Oferecemos</span></h2>
    <p class="section-body reveal reveal-delay-2">Escolha o plano ideal para o tamanho e objetivos do seu clube.</p>

    <div class="plans-grid">
      <!-- START -->
      <div class="plan-card reveal">
        <div class="plan-name">Plano Start</div>
        <div class="plan-capacity">até 10 atletas</div>
        <div class="plan-price"><span>R$</span>5K</div>
        <div class="plan-sub">Entrada estratégica para iniciar o projeto no clube.</div>
        <div class="plan-divider"></div>
        <ul class="plan-features">
          <li>Gestão de até 10 atletas</li>
          <li>3 posts semanais por atleta</li>
          <li>1 vídeo semanal por atleta</li>
          <li>Identidade visual padronizada</li>
          <li>Destaques (treinos, jogos, evolução)</li>
          <li>Planejamento mensal</li>
        </ul>
        <div class="plan-viability">
          <strong>Modelo de viabilização:</strong> O clube pode incluir, no momento da matrícula, um acréscimo de aproximadamente <strong>R$ 30 mensais</strong> por atleta, destinado ao projeto de visibilidade e desenvolvimento digital.
          <br><br>🔄 <strong>Revisão estratégica trimestral:</strong> A cada 3 meses, reavaliamos o projeto conforme a demanda.
        </div>
        <a href="https://wa.me/5511970664653" target="_blank" class="plan-btn">Quero este plano</a>
      </div>

      <!-- PRO -->
      <div class="plan-card featured reveal reveal-delay-1">
        <div class="plan-badge">Mais Popular</div>
        <div class="plan-name">Plano Pro</div>
        <div class="plan-capacity">até 20 atletas</div>
        <div class="plan-price"><span>R$</span>10K</div>
        <div class="plan-sub">A escolha ideal para clubes em crescimento.</div>
        <div class="plan-divider"></div>
        <ul class="plan-features">
          <li>4 posts semanais por atleta</li>
          <li>2 vídeos semanais por atleta</li>
          <li>Conteúdo coletivo (jogos e bastidores)</li>
          <li>Integração atleta + clube</li>
          <li>Relatório básico de performance</li>
        </ul>
        <div class="plan-viability">
          <strong>Modelo de viabilização:</strong> O clube pode incluir, no momento da matrícula, um acréscimo de aproximadamente <strong>R$ 40 mensais</strong> por atleta, destinado ao projeto de visibilidade e desenvolvimento digital.
          <br><br>🔄 <strong>Revisão estratégica trimestral:</strong> A cada 3 meses, reavaliamos o projeto conforme a demanda.
        </div>
        <a href="https://wa.me/5511970664653" target="_blank" class="plan-btn">Quero este plano</a>
      </div>

      <!-- ELITE -->
      <div class="plan-card reveal reveal-delay-2">
        <div class="plan-name">Plano Elite</div>
        <div class="plan-capacity">até 35 atletas</div>
        <div class="plan-price"><span>R$</span>17K</div>
        <div class="plan-sub">A experiência completa para clubes de alto impacto.</div>
        <div class="plan-divider"></div>
        <ul class="plan-features">
          <li>5 posts semanais por atleta</li>
          <li>2 a 3 vídeos semanais por atleta</li>
          <li>Cobertura mais frequente de jogos</li>
          <li>Conteúdo storytelling (evolução dos atletas)</li>
          <li>Estratégia de crescimento e posicionamento</li>
        </ul>
        <div class="plan-viability">
          <strong>Modelo de viabilização:</strong> O clube pode incluir, no momento da matrícula, um acréscimo de aproximadamente <strong>R$ 40 mensais</strong> por atleta, destinado ao projeto de visibilidade e desenvolvimento digital.
          <br><br>🔄 <strong>Revisão estratégica trimestral:</strong> A cada 3 meses, reavaliamos o projeto conforme a demanda.
        </div>
        <a href="https://wa.me/5511970664653" target="_blank" class="plan-btn">Quero este plano</a>
      </div>
    </div>

    <!-- BONUS -->
    <div class="bonus-banner reveal" style="margin-top: 40px;">
      <div class="bonus-tag">🎁 Bônus</div>
      <div class="bonus-text">
        <h4>Plano Elite — Oferta Exclusiva</h4>
        <p>R$ 300 reais de tráfego pago durante 3 meses para o clube. Amplie seu alcance e atraia ainda mais alunos e visibilidade.</p>
      </div>
    </div>
  </div>
</section>

<div class="red-divider"></div>

<!-- CTA -->
<section class="parallax-section" id="cta">
  <div class="parallax-bg" style="background-image: linear-gradient(135deg, rgba(10,10,10,0.92) 0%, rgba(80,0,0,0.85) 100%), url('https://images.unsplash.com/photo-1508098682722-e99c43a406b2?w=1600&auto=format&fit=crop'); background-attachment: fixed;"></div>
  <div class="section-content cta-inner">
    <p class="section-eyebrow reveal" style="justify-content:center;">O que falta para o próximo passo?</p>
    <h2 class="section-heading reveal reveal-delay-1" style="font-size: clamp(2.5rem, 5vw, 6rem); text-align:center;">Vamos<br><span>Jogar</span><br>Junto</h2>
    <p class="reveal reveal-delay-2">Mais visibilidade, mais autoridade e mais oportunidades — dentro e fora de campo.</p>
    <div class="cta-buttons reveal reveal-delay-3">
      <a href="https://wa.me/5511970664653" target="_blank" class="btn-primary">📲 Falar pelo WhatsApp</a>
      <a href="https://byagency.marketing/" target="_blank" class="btn-secondary">🌐 Nosso Site</a>
    </div>
    <div class="contact-row reveal reveal-delay-4">
      <a class="contact-item" href="tel:+5511970664653">
        <span class="contact-icon">📞</span>
        <span>11 97066-4653</span>
      </a>
      <a class="contact-item" href="https://byagency.marketing/" target="_blank">
        <span class="contact-icon">🌐</span>
        <span>byagency.marketing</span>
      </a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="logo"><span>By</span>.Agency</div>
  <div class="footer-tagline">Potencializando o que já é forte</div>
  <div class="footer-copy">© 2024 By.Agency — Todos os direitos reservados</div>
</footer>

<script>
  // PARALLAX
  const parallaxBgs = document.querySelectorAll('.parallax-bg');
  window.addEventListener('scroll', () => {
    const scrollY = window.scrollY;
    parallaxBgs.forEach(bg => {
      const section = bg.parentElement;
      const rect = section.getBoundingClientRect();
      if (rect.top < window.innerHeight && rect.bottom > 0) {
        const speed = 0.3;
        const offset = (rect.top + rect.height / 2 - window.innerHeight / 2) * speed;
        bg.style.transform = `translateY(${offset}px)`;
      }
    });
  });

  // REVEAL ON SCROLL
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
      }
    });
  }, { threshold: 0.12 });
  reveals.forEach(r => observer.observe(r));

  // CASES TABS
  function showCase(id) {
    document.querySelectorAll('.case-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById('case-' + id).classList.add('active');
    event.target.classList.add('active');
  }

  // NAV SCROLL STYLE
  const nav = document.querySelector('nav');
  window.addEventListener('scroll', () => {
    if (window.scrollY > 60) {
      nav.style.background = 'rgba(5,5,5,0.98)';
    } else {
      nav.style.background = 'rgba(10,10,10,0.85)';
    }
  });
</script>

</body>
</html>
