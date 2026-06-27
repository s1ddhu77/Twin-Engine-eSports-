<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Twin Engine eSports</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@500;600;700&family=Orbitron:wght@700;900&family=Exo+2:wght@400;600&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --fire: #FF4500;
    --amber: #FFA200;
    --glow: #FF6A00;
    --dark: #080A0F;
    --panel: #0D1117;
    --steel: #1A2035;
    --silver: #A8B2C8;
    --white: #EAEEF5;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--dark);
    color: var(--white);
    font-family: 'Exo 2', sans-serif;
    overflow-x: hidden;
  }

  /* SCANLINE OVERLAY */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background: repeating-linear-gradient(
      0deg,
      transparent,
      transparent 2px,
      rgba(0,0,0,0.07) 2px,
      rgba(0,0,0,0.07) 4px
    );
    pointer-events: none;
    z-index: 9999;
  }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 18px 48px;
    background: rgba(8,10,15,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(255,69,0,0.25);
  }

  .nav-logo {
    font-family: 'Orbitron', monospace;
    font-size: 1.1rem;
    font-weight: 900;
    letter-spacing: 0.12em;
    color: var(--white);
    text-decoration: none;
  }
  .nav-logo span { color: var(--fire); }

  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a {
    font-family: 'Rajdhani', sans-serif;
    font-weight: 600;
    font-size: 0.95rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--silver);
    text-decoration: none;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--fire); }

  .nav-ig {
    display: flex;
    align-items: center;
    gap: 8px;
    font-family: 'Rajdhani', sans-serif;
    font-weight: 600;
    font-size: 0.85rem;
    letter-spacing: 0.08em;
    color: var(--silver);
    text-decoration: none;
    border: 1px solid rgba(255,69,0,0.4);
    padding: 7px 16px;
    transition: all 0.2s;
  }
  .nav-ig:hover { color: var(--fire); border-color: var(--fire); background: rgba(255,69,0,0.08); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    text-align: center;
    padding: 120px 24px 80px;
    overflow: hidden;
  }

  /* Animated fire grid bg */
  .hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 50% 100%, rgba(255,69,0,0.22) 0%, transparent 70%),
      radial-gradient(ellipse 50% 40% at 20% 50%, rgba(255,162,0,0.08) 0%, transparent 60%),
      radial-gradient(ellipse 50% 40% at 80% 50%, rgba(255,69,0,0.08) 0%, transparent 60%);
  }

  /* Grid lines */
  .hero::after {
    content: '';
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(255,69,0,0.06) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,69,0,0.06) 1px, transparent 1px);
    background-size: 60px 60px;
    animation: gridPulse 4s ease-in-out infinite;
  }

  @keyframes gridPulse {
    0%, 100% { opacity: 0.5; }
    50% { opacity: 1; }
  }

  .hero-content { position: relative; z-index: 2; }

  .hero-eyebrow {
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--fire);
    margin-bottom: 24px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
  }
  .hero-eyebrow::before,
  .hero-eyebrow::after {
    content: '';
    width: 40px;
    height: 1px;
    background: var(--fire);
    opacity: 0.6;
  }

  .hero-title {
    font-family: 'Orbitron', monospace;
    font-weight: 900;
    font-size: clamp(3rem, 9vw, 8rem);
    line-height: 0.92;
    letter-spacing: -0.01em;
    text-transform: uppercase;
    margin-bottom: 12px;
  }

  .hero-title .line1 { display: block; color: var(--white); }
  .hero-title .line2 {
    display: block;
    color: transparent;
    -webkit-text-stroke: 2px var(--fire);
    text-shadow: 0 0 40px rgba(255,69,0,0.5), 0 0 80px rgba(255,69,0,0.25);
    animation: flicker 3s ease-in-out infinite;
  }

  @keyframes flicker {
    0%, 95%, 100% { opacity: 1; }
    96% { opacity: 0.85; }
    97% { opacity: 1; }
    98% { opacity: 0.9; }
  }

  .hero-sub {
    font-family: 'Rajdhani', sans-serif;
    font-size: clamp(1.1rem, 2.5vw, 1.5rem);
    font-weight: 500;
    letter-spacing: 0.2em;
    color: var(--silver);
    text-transform: uppercase;
    margin-top: 20px;
    margin-bottom: 48px;
  }

  .hero-ctas {
    display: flex;
    gap: 16px;
    justify-content: center;
    flex-wrap: wrap;
  }

  .btn-primary {
    font-family: 'Rajdhani', sans-serif;
    font-size: 1rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    text-decoration: none;
    color: var(--dark);
    background: linear-gradient(135deg, var(--fire), var(--amber));
    padding: 14px 36px;
    clip-path: polygon(12px 0%, 100% 0%, calc(100% - 12px) 100%, 0% 100%);
    transition: all 0.2s;
    box-shadow: 0 0 30px rgba(255,69,0,0.4);
  }
  .btn-primary:hover {
    box-shadow: 0 0 50px rgba(255,69,0,0.7);
    transform: translateY(-2px);
  }

  .btn-outline {
    font-family: 'Rajdhani', sans-serif;
    font-size: 1rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    text-decoration: none;
    color: var(--fire);
    border: 1.5px solid var(--fire);
    padding: 14px 36px;
    clip-path: polygon(12px 0%, 100% 0%, calc(100% - 12px) 100%, 0% 100%);
    transition: all 0.2s;
  }
  .btn-outline:hover {
    background: rgba(255,69,0,0.1);
    box-shadow: 0 0 30px rgba(255,69,0,0.2);
    transform: translateY(-2px);
  }

  /* STATS BAR */
  .stats-bar {
    background: var(--panel);
    border-top: 1px solid rgba(255,69,0,0.2);
    border-bottom: 1px solid rgba(255,69,0,0.2);
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 0;
  }

  .stat {
    padding: 28px 60px;
    text-align: center;
    border-right: 1px solid rgba(255,69,0,0.12);
    flex: 1;
    min-width: 160px;
  }
  .stat:last-child { border-right: none; }

  .stat-num {
    font-family: 'Orbitron', monospace;
    font-size: 2.2rem;
    font-weight: 900;
    color: var(--fire);
    line-height: 1;
    text-shadow: 0 0 20px rgba(255,69,0,0.5);
  }

  .stat-label {
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--silver);
    margin-top: 6px;
  }

  /* SECTIONS */
  section { padding: 100px 48px; }

  .section-eyebrow {
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.4em;
    text-transform: uppercase;
    color: var(--fire);
    margin-bottom: 12px;
  }

  .section-title {
    font-family: 'Orbitron', monospace;
    font-size: clamp(1.8rem, 4vw, 3rem);
    font-weight: 900;
    line-height: 1.05;
    text-transform: uppercase;
    margin-bottom: 16px;
  }

  .section-title em {
    font-style: normal;
    color: var(--fire);
  }

  /* TOURNAMENTS */
  #tournaments { background: var(--dark); }

  .tournaments-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2px;
    margin-top: 56px;
    background: rgba(255,69,0,0.1);
    border: 1px solid rgba(255,69,0,0.15);
  }

  .tourney-card {
    background: var(--panel);
    padding: 36px 32px;
    position: relative;
    overflow: hidden;
    transition: all 0.25s;
  }

  .tourney-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--fire), transparent);
    transform: scaleX(0);
    transition: transform 0.3s;
  }
  .tourney-card:hover::before { transform: scaleX(1); }
  .tourney-card:hover { background: rgba(20, 25, 40, 1); }

  .tourney-badge {
    display: inline-block;
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.7rem;
    font-weight: 700;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    padding: 4px 12px;
    margin-bottom: 20px;
  }
  .badge-live { background: rgba(255,69,0,0.15); color: var(--fire); border: 1px solid rgba(255,69,0,0.4); }
  .badge-live::before { content: '● '; animation: blink 1s step-end infinite; }
  @keyframes blink { 50% { opacity: 0; } }
  .badge-upcoming { background: rgba(168,178,200,0.1); color: var(--silver); border: 1px solid rgba(168,178,200,0.25); }
  .badge-open { background: rgba(255,162,0,0.1); color: var(--amber); border: 1px solid rgba(255,162,0,0.3); }

  .tourney-name {
    font-family: 'Orbitron', monospace;
    font-size: 1.2rem;
    font-weight: 700;
    text-transform: uppercase;
    margin-bottom: 10px;
    line-height: 1.2;
  }

  .tourney-meta {
    font-family: 'Exo 2', sans-serif;
    font-size: 0.85rem;
    color: var(--silver);
    margin-bottom: 24px;
    line-height: 1.7;
  }

  .tourney-prize {
    font-family: 'Orbitron', monospace;
    font-size: 1.5rem;
    font-weight: 900;
    color: var(--amber);
    text-shadow: 0 0 20px rgba(255,162,0,0.4);
    margin-bottom: 4px;
  }

  .tourney-prize-label {
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--silver);
    opacity: 0.6;
  }

  .tourney-divider {
    height: 1px;
    background: rgba(255,69,0,0.12);
    margin: 20px 0;
  }

  .tourney-register {
    display: inline-block;
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.85rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--fire);
    text-decoration: none;
    transition: all 0.2s;
  }
  .tourney-register:hover { color: var(--amber); letter-spacing: 0.2em; }
  .tourney-register::after { content: ' →'; }

  /* WHY US */
  #why {
    background: var(--panel);
    border-top: 1px solid rgba(255,69,0,0.1);
    border-bottom: 1px solid rgba(255,69,0,0.1);
  }

  .why-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: start;
    max-width: 1200px;
    margin: 0 auto;
  }

  .why-features { margin-top: 20px; }

  .feature {
    display: flex;
    gap: 20px;
    margin-bottom: 36px;
    padding-bottom: 36px;
    border-bottom: 1px solid rgba(255,69,0,0.08);
  }
  .feature:last-child { border-bottom: none; margin-bottom: 0; padding-bottom: 0; }

  .feature-icon {
    font-size: 1.8rem;
    flex-shrink: 0;
    width: 52px;
    height: 52px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(255,69,0,0.08);
    border: 1px solid rgba(255,69,0,0.2);
  }

  .feature-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 1.1rem;
    font-weight: 700;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    margin-bottom: 6px;
  }

  .feature-desc {
    font-size: 0.9rem;
    color: var(--silver);
    line-height: 1.65;
  }

  .why-visual {
    position: relative;
    height: 500px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* Animated engine logo */
  .engine-emblem {
    position: relative;
    width: 300px;
    height: 300px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .engine-ring {
    position: absolute;
    border-radius: 50%;
    border: 1px solid rgba(255,69,0,0.3);
  }

  .ring-1 {
    width: 300px; height: 300px;
    animation: spinSlow 20s linear infinite;
    border-color: rgba(255,69,0,0.2);
    border-top-color: var(--fire);
  }
  .ring-2 {
    width: 240px; height: 240px;
    animation: spinSlow 14s linear infinite reverse;
    border-color: rgba(255,162,0,0.15);
    border-right-color: var(--amber);
  }
  .ring-3 {
    width: 180px; height: 180px;
    animation: spinSlow 8s linear infinite;
    border-color: rgba(255,69,0,0.1);
    border-bottom-color: var(--fire);
  }

  @keyframes spinSlow { to { transform: rotate(360deg); } }

  .engine-core {
    position: relative;
    z-index: 2;
    text-align: center;
  }

  .engine-core-icon {
    font-size: 4rem;
    display: block;
    filter: drop-shadow(0 0 20px rgba(255,69,0,0.8));
    animation: pulse 2s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { transform: scale(1); filter: drop-shadow(0 0 20px rgba(255,69,0,0.8)); }
    50% { transform: scale(1.05); filter: drop-shadow(0 0 35px rgba(255,69,0,1)); }
  }

  .engine-core-text {
    font-family: 'Orbitron', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--fire);
    margin-top: 8px;
  }

  /* JOIN */
  #join { background: var(--dark); text-align: center; }

  .join-inner { max-width: 700px; margin: 0 auto; }

  .join-desc {
    font-size: 1.05rem;
    color: var(--silver);
    line-height: 1.75;
    margin: 16px 0 40px;
  }

  .ig-card {
    display: inline-flex;
    align-items: center;
    gap: 14px;
    background: linear-gradient(135deg, rgba(255,69,0,0.08), rgba(255,162,0,0.06));
    border: 1px solid rgba(255,69,0,0.25);
    padding: 20px 36px;
    text-decoration: none;
    transition: all 0.25s;
    margin-top: 16px;
  }

  .ig-card:hover {
    background: linear-gradient(135deg, rgba(255,69,0,0.15), rgba(255,162,0,0.1));
    border-color: var(--fire);
    box-shadow: 0 0 40px rgba(255,69,0,0.2);
    transform: translateY(-3px);
  }

  .ig-icon { font-size: 1.8rem; }

  .ig-handle {
    font-family: 'Orbitron', monospace;
    font-size: 0.95rem;
    font-weight: 700;
    color: var(--white);
    display: block;
    letter-spacing: 0.05em;
  }

  .ig-follow {
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--fire);
    display: block;
    margin-top: 2px;
  }

  /* FOOTER */
  footer {
    background: var(--panel);
    border-top: 1px solid rgba(255,69,0,0.15);
    padding: 48px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 24px;
  }

  .footer-logo {
    font-family: 'Orbitron', monospace;
    font-size: 1rem;
    font-weight: 900;
    letter-spacing: 0.1em;
    color: var(--white);
  }
  .footer-logo span { color: var(--fire); }

  .footer-tagline {
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--silver);
    opacity: 0.5;
    margin-top: 4px;
  }

  .footer-copy {
    font-family: 'Rajdhani', sans-serif;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    color: var(--silver);
    opacity: 0.4;
  }

  @media (max-width: 768px) {
    nav { padding: 16px 20px; }
    .nav-links { display: none; }
    section { padding: 70px 20px; }
    .why-inner { grid-template-columns: 1fr; gap: 40px; }
    .why-visual { height: 280px; }
    .engine-emblem { width: 220px; height: 220px; }
    .ring-1 { width: 220px; height: 220px; }
    .ring-2 { width: 175px; height: 175px; }
    .ring-3 { width: 130px; height: 130px; }
    .stat { padding: 20px 24px; }
    footer { padding: 32px 20px; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">TWIN<span>ENGINE</span></a>
  <ul class="nav-links">
    <li><a href="#tournaments">Tournaments</a></li>
    <li><a href="#why">About</a></li>
    <li><a href="#join">Join Us</a></li>
  </ul>
  <a href="https://instagram.com/twinengine_esports" target="_blank" class="nav-ig">
    📸 @twinengine_esports
  </a>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-content">
    <div class="hero-eyebrow">Free Fire Esports · Est. 2024</div>
    <h1 class="hero-title">
      <span class="line1">Twin</span>
      <span class="line2">Engine</span>
    </h1>
    <p class="hero-sub">eSports · Where Legends Are Made</p>
    <div class="hero-ctas">
      <a href="#tournaments" class="btn-primary">View Tournaments</a>
      <a href="https://instagram.com/twinengine_esports" target="_blank" class="btn-outline">Follow Us</a>
    </div>
  </div>
</section>

<!-- STATS -->
<div class="stats-bar">
  <div class="stat">
    <div class="stat-num">50+</div>
    <div class="stat-label">Tournaments Hosted</div>
  </div>
  <div class="stat">
    <div class="stat-num">1K+</div>
    <div class="stat-label">Players Competed</div>
  </div>
  <div class="stat">
    <div class="stat-num">100+</div>
    <div class="stat-label">Teams Registered</div>
  </div>
  <div class="stat">
    <div class="stat-num">🔥</div>
    <div class="stat-label">Free Fire Only</div>
  </div>
</div>

<!-- TOURNAMENTS -->
<section id="tournaments">
  <div class="section-eyebrow">Battlegrounds</div>
  <h2 class="section-title">Upcoming <em>Tournaments</em></h2>
  <div class="tournaments-grid">

    <div class="tourney-card">
      <div class="tourney-badge badge-live">Live Now</div>
      <div class="tourney-name">Inferno Cup<br>Season 3</div>
      <div class="tourney-meta">
        📅 June 28, 2026<br>
        🎮 Free Fire · Squad Mode<br>
        👥 32 Teams · Online
      </div>
      <div class="tourney-prize">₹5,000</div>
      <div class="tourney-prize-label">Prize Pool</div>
      <div class="tourney-divider"></div>
      <a href="https://instagram.com/twinengine_esports" target="_blank" class="tourney-register">Register Now</a>
    </div>

    <div class="tourney-card">
      <div class="tourney-badge badge-open">Registration Open</div>
      <div class="tourney-name">Twin Clash<br>Solo Showdown</div>
      <div class="tourney-meta">
        📅 July 12, 2026<br>
        🎮 Free Fire · Solo Mode<br>
        👥 64 Players · Online
      </div>
      <div class="tourney-prize">₹3,000</div>
      <div class="tourney-prize-label">Prize Pool</div>
      <div class="tourney-divider"></div>
      <a href="https://instagram.com/twinengine_esports" target="_blank" class="tourney-register">Register Now</a>
    </div>

    <div class="tourney-card">
      <div class="tourney-badge badge-upcoming">Coming Soon</div>
      <div class="tourney-name">Engine Wars<br>Grand Finals</div>
      <div class="tourney-meta">
        📅 August 2026<br>
        🎮 Free Fire · Squad Mode<br>
        👥 16 Teams · Grand Event
      </div>
      <div class="tourney-prize">₹15,000</div>
      <div class="tourney-prize-label">Prize Pool</div>
      <div class="tourney-divider"></div>
      <a href="https://instagram.com/twinengine_esports" target="_blank" class="tourney-register">Stay Tuned</a>
    </div>

  </div>
</section>

<!-- WHY US -->
<section id="why">
  <div class="why-inner">
    <div>
      <div class="section-eyebrow">Our DNA</div>
      <h2 class="section-title">Built For<br><em>Warriors</em></h2>
      <div class="why-features">
        <div class="feature">
          <div class="feature-icon">⚡</div>
          <div>
            <div class="feature-title">Fast & Competitive</div>
            <div class="feature-desc">High-intensity tournaments designed to test your skills under real pressure. No casual play here — every match counts.</div>
          </div>
        </div>
        <div class="feature">
          <div class="feature-icon">🛡️</div>
          <div>
            <div class="feature-title">Fair Play Guaranteed</div>
            <div class="feature-desc">Strict anti-cheat monitoring and dedicated admins ensure every match is clean and competitive.</div>
          </div>
        </div>
        <div class="feature">
          <div class="feature-icon">🔥</div>
          <div>
            <div class="feature-title">Commun
