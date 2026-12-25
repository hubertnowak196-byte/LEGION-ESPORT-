<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#10091b">
  <meta name="description" content="HUBERTFNN — społeczność Fortnite. Dołącz do nas na Discordzie!">
  <title>HUBERTFNN | Fortnite Community</title>
  <style>
    :root {
      --bg: #09070e;
      --panel: #151020;
      --panel-2: #1d142b;
      --purple: #9b5cff;
      --purple-light: #c9a5ff;
      --text: #f7f2ff;
      --muted: #b8abc9;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--text);
      background:
        radial-gradient(ellipse at 50% -15%, rgba(128, 54, 220, .28), transparent 48%),
        var(--bg);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif;
      line-height: 1.6;
    }
    a { color: inherit; text-decoration: none; }
    .wrap { width: min(1100px, calc(100% - 40px)); margin: auto; }
    header {
      position: sticky; top: 0; z-index: 5;
      background: rgba(9, 7, 14, .82);
      border-bottom: 1px solid rgba(201,165,255,.13);
      backdrop-filter: blur(14px);
    }
    nav { min-height: 72px; display:flex; align-items:center; justify-content:space-between; gap:20px; }
    .brand { font-weight: 950; letter-spacing: .08em; font-size: 1.25rem; }
    .brand span { color: var(--purple-light); }
    .nav-links { display:flex; gap:24px; color:var(--muted); font-size:.92rem; }
    .nav-links a:hover { color:white; }
    .hero { min-height: 590px; display:grid; place-items:center; text-align:center; padding:90px 0 80px; }
    .eyebrow {
      display:inline-flex; align-items:center; gap:9px; padding:7px 13px;
      border:1px solid rgba(201,165,255,.3); border-radius:999px;
      color:var(--purple-light); background:rgba(155,92,255,.09);
      font-size:.78rem; font-weight:800; letter-spacing:.12em; text-transform:uppercase;
    }
    .dot { width:8px; height:8px; border-radius:50%; background:#a879ff; box-shadow:0 0 14px #a879ff; }
    h1 { margin:22px 0 12px; font-size:clamp(3.2rem, 10vw, 7rem); line-height:.98; letter-spacing:-.07em; font-weight:1000; }
    h1 span { color:var(--purple-light); text-shadow:0 0 36px rgba(155,92,255,.4); }
    .hero p { max-width:650px; margin:0 auto 30px; color:var(--muted); font-size:clamp(1rem, 2.5vw, 1.2rem); }
    .actions { display:flex; justify-content:center; flex-wrap:wrap; gap:13px; }
    .btn { display:inline-flex; justify-content:center; align-items:center; padding:14px 23px; border-radius:12px; font-weight:900; transition:.2s; }
    .btn-primary { background:linear-gradient(135deg,#a86aff,#7133c9); box-shadow:0 10px 35px rgba(128,54,220,.25); }
    .btn-secondary { border:1px solid rgba(201,165,255,.28); background:rgba(255,255,255,.03); }
    .btn:hover { transform:translateY(-3px); filter:brightness(1.12); }
    section { padding:65px 0; }
    .section-head { text-align:center; margin-bottom:30px; }
    .section-head h2 { margin:0 0 8px; font-size:clamp(1.8rem,5vw,2.7rem); letter-spacing:-.04em; }
    .section-head p { margin:0; color:var(--muted); }
    .grid { display:grid; grid-template-columns:repeat(3,1fr); gap:16px; }
    .card {
      background:linear-gradient(160deg,rgba(35,24,52,.95),rgba(17,13,25,.95));
      border:1px solid rgba(201,165,255,.13); border-radius:18px; padding:23px;
      box-shadow:0 15px 40px rgba(0,0,0,.15);
    }
    .icon { font-size:1.8rem; }
    .card h3 { margin:10px 0 5px; font-size:1.12rem; }
    .card p { margin:0; color:var(--muted); font-size:.94rem; }
    .join-panel {
      text-align:center; padding:42px 25px; border-radius:22px;
      border:1px solid rgba(201,165,255,.22);
      background:radial-gradient(ellipse at 50% 0%,rgba(139,72,225,.25),transparent 65%),var(--panel);
    }
    .join-panel h2 { margin:0 0 10px; font-size:clamp(1.8rem,5vw,2.7rem); }
    .join-panel p { color:var(--muted); margin:0 auto 22px; max-width:580px; }
    footer { border-top:1px solid rgba(201,165,255,.12); padding:25px 0; color:var(--muted); font-size:.85rem; text-align:center; }
    @media (max-width:720px) {
      .nav-links { gap:12px; font-size:.8rem; }
      .grid { grid-template-columns:1fr; }
      .hero { min-height:520px; padding:70px 0; }
    }
    @media (max-width:430px) {
      .wrap { width:min(100% - 28px,1100px); }
      nav { min-height:64px; }
      .nav-links a:nth-child(2) { display:none; }
      .brand { font-size:1.05rem; }
    }
  </style>
</head>
<body>
  <header>
    <nav class="wrap">
      <a class="brand" href="#top">HUBERT<span>FNN</span></a>
      <div class="nav-links">
        <a href="#o-nas">O nas</a>
        <a href="#spolecznosc">Społeczność</a>
        <a href="#dolacz">Dołącz</a>
      </div>
    </nav>
  </header>

  <main id="top">
    <section class="hero wrap">
      <div>
        <div class="eyebrow"><span class="dot"></span> Fortnite Community</div>
        <h1>WBIJAJ DO<br><span>HUBERTFNN</span></h1>
        <p>Gramy razem, organizujemy customy i tworzymy społeczność dla fanów Fortnite. Znajdź ekipę i dołącz do naszej społeczności!</p>
        <div class="actions">
          <a class="btn btn-primary" href="https://discord.gg/nvcVE2X98j" target="_blank" rel="noopener noreferrer">DOŁĄCZ NA DISCORDA ↗</a>
          <a class="btn btn-secondary" href="#o-nas">POZNAJ NAS</a>
        </div>
      </div>
    </section>

    <section id="o-nas">
      <div class="wrap">
        <div class="section-head">
          <h2>WIĘCEJ NIŻ SERWER</h2>
          <p>Wskakuj do gry i poznaj ludzi, z którymi dobrze spędzisz czas.</p>
        </div>
        <div class="grid">
          <article class="card"><div class="icon">🎮</div><h3>Wspólne granie</h3><p>Szukaj ekipy do Fortnite i graj razem z innymi członkami społeczności.</p></article>
          <article class="card"><div class="icon">🏆</div><h3>Customy i wydarzenia</h3><p>Bierz udział w społecznościowych customach i specjalnych wydarzeniach.</p></article>
          <article class="card"><div class="icon">📸</div><h3>Twoje klipy</h3><p>Pokazuj swoje najlepsze zagrania i dziel się nimi z innymi graczami.</p></article>
        </div>
      </div>
    </section>

    <section id="spolecznosc">
      <div class="wrap">
        <div class="section-head">
          <h2>NASZA SPOŁECZNOŚĆ</h2>
          <p>Dołącz, poznaj ekipę i rozwijaj się razem z HUBERTFNN.</p>
        </div>
        <div class="grid">
          <article class="card"><div class="icon">💎</div><h3>VIP</h3><p>Specjalna ranga dla wyróżnionych członków serwera.</p></article>
          <article class="card"><div class="icon">🏆</div><h3>PRO PLAYER</h3><p>Ranga dla graczy biorących udział w turniejach Fortnite.</p></article>
          <article class="card"><div class="icon">👑</div><h3>WINNER CUSTOM</h3><p>Wyróżnienie dla zwycięzców naszych customów.</p></article>
        </div>
      </div>
    </section>

    <section id="dolacz">
      <div class="wrap">
        <div class="join-panel">
          <h2>GOTOWY NA GRĘ?</h2>
          <p>Nie czekaj — dołącz do HUBERTFNN na Discordzie i bądź częścią społeczności!</p>
          <a class="btn btn-primary" href="https://discord.gg/nvcVE2X98j" target="_blank" rel="noopener noreferrer">DOŁĄCZ DO SERWERA ↗</a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap">© <span id="year"></span> HUBERTFNN · Społeczność Fortnite</div>
  </footer>
  <script>document.getElementById('year').textContent = new Date().getFullYear();</script>
</body>
</html>
