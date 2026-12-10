<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>Zema's | Automotive Visuals</title>
  <style>
    :root{
      --black:#0F0F0F; --brown:#6B4F3F; --soft-brown:#A0785A; --off-white:#EDE6DF;
      --radius:20px;
    }
    *{margin:0;padding:0;box-sizing:border-box;font-family:"Helvetica Neue",Arial,sans-serif}
    html{scroll-behavior:smooth}
    body{background:var(--black);color:var(--off-white);line-height:1.6;overflow-x:hidden}
    img{max-width:100%;display:block}
    a{-webkit-tap-highlight-color:transparent}

    /* ===== NAV - PHONE FRIENDLY ===== */
    nav{
      position:sticky;top:0;z-index:50;display:flex;justify-content:space-between;align-items:center;
      padding:14px 16px;background:rgba(15,15,15,.92);backdrop-filter:blur(12px);
      border-bottom:1px solid rgba(160,120,90,.3);
      /* untuk phone ada notch */
      padding-top:calc(14px + env(safe-area-inset-top));
    }
    nav h1{font-size:19px;letter-spacing:1px;white-space:nowrap}
    nav h1 span{color:var(--soft-brown)}
    /* Desktop link */
    .nav-links{display:flex;gap:22px;align-items:center;list-style:none}
    .nav-links a{text-decoration:none;color:var(--off-white);font-size:14px}
    .btn-nav{background:var(--off-white);color:#111!important;padding:9px 16px;border-radius:999px;font-weight:700;white-space:nowrap}
    /* Hamburger - cuma keluar kat phone */
    #menuBtn{display:none;background:none;border:1px solid #444;color:#fff;font-size:22px;width:42px;height:42px;border-radius:10px;cursor:pointer}
    .mobile-menu{display:none;flex-direction:column;gap:0;background:#161616;border-bottom:1px solid #333}
    .mobile-menu.open{display:flex}
    .mobile-menu a{padding:16px 20px;text-decoration:none;color:#fff;border-bottom:1px solid #222;font-size:15px}

    /* ===== HERO - AUTO IKUT SCREEN ===== */
    .hero{
      min-height:88svh; /* svh = ikut tinggi phone sebenar, tak kena potong address bar */
      display:flex;flex-direction:column;justify-content:flex-end;align-items:flex-start;
      padding:0 20px 40px;position:relative;overflow:hidden;
      background:url('one.jpg') center/cover no-repeat;
    }
    .hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.05) 0%,rgba(0,0,0,.35) 45%,#0F0F0F 100%)}
    .hero>*{position:relative;z-index:2}
    .hero small{letter-spacing:3px;color:var(--soft-brown);font-weight:700;font-size:11px}
    .hero h2{font-size:clamp(38px,10vw,72px);letter-spacing:3px;color:#fff;line-height:.95;margin:12px 0}
    .hero p{font-size:clamp(14px,3.5vw,16px);opacity:.9;max-width:520px}
    .hero-btns{display:flex;gap:10px;margin-top:20px;flex-wrap:wrap;width:100%}
    .btn{padding:14px 22px;border-radius:999px;font-weight:700;font-size:14px;text-decoration:none;display:inline-flex;justify-content:center;align-items:center;min-height:48px} /* 48px = senang tekan kat phone */
    .btn-light{background:var(--off-white);color:#111}
    .btn-ghost{border:1px solid rgba(255,255,255,.6);color:#fff}

    /* ===== ABOUT ===== */
    .about{max-width:1100px;margin:0 auto;padding:44px 16px 8px}
    .about-card{display:grid;grid-template-columns:1.1fr .9fr;background:#1a1a1a;border:1px solid rgba(160,120,90,.3);border-radius:24px;overflow:hidden}
    .about-text{padding:32px 28px}
    .about-text small{letter-spacing:3px;color:var(--soft-brown);font-weight:800;font-size:12px}
    .about-text h3{font-size:clamp(26px,6vw,32px);margin:10px 0;line-height:1.1}
    .about-text p{color:#c9c0b8;margin-top:10px;font-size:15px}
    .about-card img{width:100%;height:100%;object-fit:cover;min-height:260px}

    /* ===== GALLERY ===== */
    .preview{padding:48px 16px 24px;max-width:1100px;margin:auto}
    .preview h3{color:var(--soft-brown);letter-spacing:2px;font-size:13px}
    .preview h2{font-size:clamp(26px,6vw,32px);margin:4px 0 16px}
    .filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
    .filters button{background:#1a1a1a;border:1px solid #333;color:#ccc;padding:10px 16px;border-radius:999px;cursor:pointer;min-height:42px;font-size:14px}
    .filters button.active{background:var(--off-white);color:#111;border-color:var(--off-white)}
    .grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}
    .grid div{background:#1a1a1a;aspect-ratio:4/3;position:relative;overflow:hidden;border-radius:18px;border:1px solid rgba(160,120,90,.25);cursor:pointer}
    .grid img{width:100%;height:100%;object-fit:cover;transition:.5s}
    .grid div:active img{transform:scale(1.05)}
    .grid span{position:absolute;bottom:0;left:0;right:0;padding:44px 14px 12px;font-size:12px;color:#fff;background:linear-gradient(transparent,rgba(0,0,0,.85))}
    .grid span b{display:block;font-size:14px}

    footer{padding:26px 16px calc(26px + env(safe-area-inset-bottom));border-top:1px solid rgba(160,120,90,.3);text-align:center;font-size:12px;opacity:.7;line-height:1.8}

    /* LIGHTBOX - ikut phone */
    #lightbox{position:fixed;inset:0;background:rgba(0,0,0,.94);display:none;align-items:center;justify-content:center;z-index:99;padding:16px}
    #lightbox.open{display:flex}
    #lightbox img{max-width:100%;max-height:85svh;border-radius:14px;object-fit:contain}
    #lightbox span{position:absolute;top:12px;right:18px;font-size:36px;cursor:pointer;color:#fff;width:48px;height:48px;display:flex;align-items:center;justify-content:center}

    /* ===== 📱 PHONE (bawah 640px) ===== */
    @media(max-width:640px){
      #menuBtn{display:block}
      .nav-links{display:none}
      .hero{padding:0 16px 32px;min-height:82svh;background-position:center 30%}
      .hero-btns .btn{flex:1;padding:14px 10px;font-size:13px}
      .about-card{grid-template-columns:1fr}
      .about-card img{min-height:220px;max-height:260px}
      .grid{grid-template-columns:1fr;gap:12px}
      .grid div{aspect-ratio:16/10;border-radius:16px}
      .filters{overflow-x:auto;flex-wrap:nowrap;padding-bottom:4px;-webkit-overflow-scrolling:touch}
      .filters button{flex-shrink:0}
      .preview{padding-top:36px}
    }

    /* ===== 💻 TABLET (641px - 1024px) ===== */
    @media(min-width:641px) and (max-width:1024px){
      .hero{padding:0 32px 48px}
      .about,.preview{padding-left:32px;padding-right:32px}
      .grid{grid-template-columns:repeat(2,1fr)}
    }

    /* ===== 🖥️ LAPTOP / PC (atas 1025px) ===== */
    @media(min-width:1025px){
      .grid div:hover{transform:scale(1.02)}
      .grid div:hover img{transform:scale(1.07)}
      .hero{padding-left:5%;padding-right:5%}
      nav{padding-left:5%;padding-right:5%}
    }
  </style>
</head>
<body>

  <nav>
    <h1>Zema's <span>•</span></h1>
    <ul class="nav-links">
      <li><a href="#gallery">Gallery</a></li>
      <li><a href="#about">About</a></li>
      <li><a class="btn-nav" href="#gallery">View Work ↓</a></li>
    </ul>
    <button id="menuBtn" onclick="toggleMenu()">☰</button>
  </nav>
  <div class="mobile-menu" id="mobileMenu">
    <a href="#gallery" onclick="toggleMenu()">Gallery</a>
    <a href="#about" onclick="toggleMenu()">About</a>
    <a href="#gallery" onclick="toggleMenu()">View Work ↓</a>
  </div>

  <section class="hero">
    <small>✦ SEPANG • JDM • TRACK DAY • CAR EVENTS</small>
    <h2>Automotive<br>Visuals</h2>
    <p>Capturing moments at car events</p>
    
