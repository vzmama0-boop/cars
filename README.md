<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>Zema's | Automotive Visuals</title>
  <style>
    :root{ --black:#0F0F0F; --brown:#6B4F3F; --soft-brown:#A0785A; --off-white:#EDE6DF; }
    *{margin:0;padding:0;box-sizing:border-box;font-family:"Helvetica Neue",Arial,sans-serif}
    html{scroll-behavior:smooth}
    body{background:var(--black);color:var(--off-white);line-height:1.6;overflow-x:hidden}
    img{max-width:100%;display:block}
    a{-webkit-tap-highlight-color:transparent}

    /* NAV */
    nav{position:sticky;top:0;z-index:50;display:flex;justify-content:space-between;align-items:center;padding:14px 16px;background:rgba(15,15,15,.92);backdrop-filter:blur(12px);border-bottom:1px solid rgba(160,120,90,.3);padding-top:calc(14px + env(safe-area-inset-top))}
    nav h1{font-size:19px;letter-spacing:1px;white-space:nowrap}
    nav h1 span{color:var(--soft-brown)}
    .nav-links{display:flex;gap:22px;align-items:center;list-style:none}
    .nav-links a{text-decoration:none;color:var(--off-white);font-size:14px}
    .btn-nav{background:var(--off-white);color:#111!important;padding:9px 16px;border-radius:999px;font-weight:700;white-space:nowrap}
    #menuBtn{display:none;background:none;border:1px solid #444;color:#fff;font-size:22px;width:42px;height:42px;border-radius:10px;cursor:pointer}
    .mobile-menu{display:none;flex-direction:column;background:#161616;border-bottom:1px solid #333}
    .mobile-menu.open{display:flex}
    .mobile-menu a{padding:16px 20px;text-decoration:none;color:#fff;border-bottom:1px solid #222;font-size:15px}

    /* HERO */
    .hero{min-height:88svh;display:flex;flex-direction:column;justify-content:flex-end;align-items:flex-start;padding:0 20px 40px;position:relative;overflow:hidden;background:url('one.jpg') center/cover no-repeat}
    .hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.05) 0%,rgba(0,0,0,.35) 45%,#0F0F0F 100%)}
    .hero>*{position:relative;z-index:2}
    .hero small{letter-spacing:3px;color:var(--soft-brown);font-weight:700;font-size:11px}
    .hero h2{font-size:clamp(38px,10vw,72px);letter-spacing:3px;color:#fff;line-height:.95;margin:12px 0}
    .hero p{font-size:clamp(14px,3.5vw,16px);opacity:.9;max-width:520px}
    .hero-btns{display:flex;gap:10px;margin-top:20px;flex-wrap:wrap;width:100%}
    .btn{padding:14px 22px;border-radius:999px;font-weight:700;font-size:14px;text-decoration:none;display:inline-flex;justify-content:center;align-items:center;min-height:48px}
    .btn-light{background:var(--off-white);color:#111}
    .btn-ghost{border:1px solid rgba(255,255,255,.6);color:#fff}

    /* ABOUT */
    .about{max-width:1100px;margin:0 auto;padding:44px 16px 8px}
    .about-card{display:grid;grid-template-columns:1.1fr .9fr;background:#1a1a1a;border:1px solid rgba(160,120,90,.3);border-radius:24px;overflow:hidden}
    .about-text{padding:32px 28px}
    .about-text small{letter-spacing:3px;color:var(--soft-brown);font-weight:800;font-size:12px}
    .about-text h3{font-size:clamp(26px,6vw,32px);margin:10px 0;line-height:1.1}
    .about-text p{color:#c9c0b8;margin-top:10px;font-size:15px}
    .about-card img{width:100%;height:100%;object-fit:cover;min-height:260px}

    /* PREVIEW - teaser je, full gallery kat site lain */
    .preview{padding:48px 16px 24px;max-width:1100px;margin:auto}
    .preview h3{color:var(--soft-brown);letter-spacing:2px;font-size:13px}
    .preview h2{font-size:clamp(26px,6vw,32px);margin:4px 0 16px}
    .grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}
    .grid a{background:#1a1a1a;aspect-ratio:4/3;position:relative;overflow:hidden;border-radius:18px;border:1px solid rgba(160,120,90,.25);display:block}
    .grid img{width:100%;height:100%;object-fit:cover;transition:.5s}
    .grid a:active img{transform:scale(1.05)}
    .grid span{position:absolute;bottom:0;left:0;right:0;padding:44px 14px 12px;font-size:12px;color:#fff;background:linear-gradient(transparent,rgba(0,0,0,.85))}
    .grid span b{display:block;font-size:14px}
    .view-full{margin-top:20px;text-align:center}
    .view-full a{display:inline-flex;justify-content:center;align-items:center;min-height:50px;padding:14px 28px;border-radius:999px;background:var(--off-white);color:#111;font-weight:800;font-size:15px;text-decoration:none;width:100%;max-width:420px}

    footer{padding:26px 16px calc(26px + env(safe-area-inset-bottom));border-top:1px solid rgba(160,120,90,.3);text-align:center;font-size:12px;opacity:.7;line-height:1.8}

    @media(max-width:640px){
      #menuBtn{display:block}.nav-links{display:none}
      .hero{padding:0 16px 32px;min-height:82svh;background-position:center 30%}
      .hero-btns .btn{flex:1;padding:14px 10px;font-size:13px}
      .about-card{grid-template-columns:1fr}.about-card img{min-height:220px;max-height:260px}
      .grid{grid-template-columns:1fr;gap:12px}.grid a{aspect-ratio:16/10;border-radius:16px}
      .preview{padding-top:36px}
    }
    @media(min-width:641px) and (max-width:1024px){.hero{padding:0 32px 48px}.about,.preview{padding-left:32px;padding-right:32px}}
    @media(min-width:1025px){.grid a:hover{transform:scale(1.02)}.grid a:hover img{transform:scale(1.07)}.hero{padding-left:5%;padding-right:5%}nav{padding-left:5%;padding-right:5%}}
  </style>
</head>
<body>

  <nav>
    <h1>Zema's <span>•</span></h1>
    <ul class="nav-links">
      <!-- GALLERY -> SITE GALLERY PENUH -->
      <li><a href="https://vzmama0-boop.github.io/_/">Gallery</a></li>
      <li><a href="#about">About</a></li>
      <li><a class="btn-nav" href="https://vzmama0-boop.github.io/_/">View Gallery ↓</a></li>
    </ul>
    <button id="menuBtn" onclick="toggleMenu()">☰</button>
  </nav>
  <div class="mobile-menu" id="mobileMenu">
    <a href="https://vzmama0-boop.github.io/_/">Gallery</a>
    <a href="#about" onclick="toggleMenu()">About</a>
    <a href="https://vzmama0-boop.github.io/_/">View Gallery ↓</a>
  </div>

  <section class="hero">
    <small>✦ SEPANG • JDM • TRACK DAY • CAR EVENTS</small>
    <h2>Automotive<br>Visuals</h2>
    <p>Capturing moments at car events — from Sepang to night meets.</p>
    <div class="hero-btns">
      <!-- HERO BUTTON PUN PERGI KE GALLERY SITE -->
      <a class="btn btn-light" href="https://vzmama0-boop.github.io/_/">View Gallery ↓</a>
      <a class="btn btn-ghost" href="#about">About Me</a>
    </div>
  </section>

  <section class="about" id="about">
    <div class="about-card">
      <div class="about-text">
        <small>ABOUT ME</small>
        <h3>Hi, I am Zema.</h3>
        <p>I enjoy car culture and created this platform to share automotive experiences and events with others who appreciate it.</p>
        <p>All shots by me unless stated.</p>
      </div>
      <img src="event.jpg" alt="Zema at car event">
    </div>
  </section>

  <section class="preview" id="gallery">
    <h3>PREVIEW</h3>
    <h2>A Glimpse of My Gallery</h2>
    <!-- Klik mana-mana gambar pun pergi ke gallery site -->
    <div class="grid">
      <a href="https://vzmama0-boop.github.io/_/"><img src="moto.jpg" alt="Car meet"><span><b> 【entity-MotoGP¦canonical_name=MotoGP】 / Sepang</b>Track Day • Sepang Circuit</span></a>
      <a href="https://vzmama0-boop.github.io/_/"><img src="one.jpg" alt="Car meet"><span><b> 【entity-McLaren¦canonical_name=McLaren】 on Track</b>Supercar • Sepang</span></a>
      <a href="https://vzmama0-boop.github.io/_/"><img src="【entity-f1¦canonical_name=F1】.jpg" alt="Details"><span><b> 【entity-F1¦canonical_name=F1】 / Open Wheel</b>Race Day • Sepang</span></a>
      <a href="https://vzmama0-boop.github.io/_/"><img src="event.jpg" alt="Event"><span><b>Night Meet / JDM</b>Car Event • Malaysia</span></a>
    </div>
    <div class="view-full">
      <a href="https://vzmama0-boop.github.io/_/">View Full Gallery →</a>
    </div>
  </section>

  <footer>© 2026 Zema — All shots by me unless stated<br>Built with passion in Malaysia</footer>

<script>
function toggleMenu(){ document.getElementById('mobileMenu').classList.toggle('open'); }
</script>
</body>
</html>
