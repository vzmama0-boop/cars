<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Zema's | Automotive Visuals</title>
  <style>
    :root {
      --black: #0F0F0F;
      --brown: #6B4F3F;
      --soft-brown: #A0785A;
      --off-white: #EDE6DF;
    }
    * { margin:0; padding:0; box-sizing:border-box; font-family:"Helvetica Neue", Arial, sans-serif; }
    html{ scroll-behavior:smooth; }
    body { background-color: var(--black); color: var(--off-white); line-height:1.6; }

    /* NAVBAR - dulu h1 kosong */
    nav {
      position:sticky; top:0; z-index:50;
      display:flex; justify-content:space-between; align-items:center;
      padding:14px 20px; background:rgba(15,15,15,.9); backdrop-filter:blur(10px);
      border-bottom:1px solid rgba(160,120,90,0.3);
    }
    nav h1 { color:var(--off-white); font-size:20px; letter-spacing:1px; }
    nav h1 span{ color:var(--soft-brown); }
    nav ul { list-style:none; display:flex; gap:28px; align-items:center; }
    nav a { text-decoration:none; color:var(--off-white); font-size:14px; transition:.3s; }
    nav a:hover { color:var(--soft-brown); }
    .btn-nav{ background:var(--off-white); color:#111!important; padding:8px 16px; border-radius:999px; font-weight:700; }

    /* HERO - dulu kosong hitam, sekarang ada gambar */
    .hero {
      min-height:88vh; display:flex; flex-direction:column; justify-content:flex-end; align-items:flex-start;
      text-align:left; padding:0 20px 56px; position:relative; overflow:hidden;
      background:url('one.jpg') center/cover no-repeat;
    }
    .hero::after{ content:""; position:absolute; inset:0; background:linear-gradient(180deg, rgba(0,0,0,.1) 0%, rgba(0,0,0,.35) 45%, #0F0F0F 100%); }
    .hero > *{ position:relative; z-index:2; }
    .hero small{ letter-spacing:4px; color:var(--soft-brown); font-weight:700; font-size:12px; }
    .hero h2 { font-size:clamp(38px,7vw,72px); letter-spacing:6px; color:#fff; line-height:.95; margin:12px 0; }
    .hero p { font-size:16px; opacity:.9; max-width:520px; }
    .hero-btns{ display:flex; gap:12px; margin-top:22px; flex-wrap:wrap; }
    .btn{ padding:13px 24px; border-radius:999px; font-weight:700; font-size:14px; text-decoration:none; display:inline-block; }
    .btn-light{ background:var(--off-white); color:#111; }
    .btn-ghost{ border:1px solid rgba(255,255,255,.6); color:#fff; }

    /* ABOUT - dulu page lain, sekarang dalam 1 page, senang */
    .about{ max-width:1100px; margin:0 auto; padding:60px 20px 10px; }
    .about-card{ display:grid; grid-template-columns:1.1fr .9fr; background:#1a1a1a; border:1px solid rgba(160,120,90,.3); border-radius:24px; overflow:hidden; }
    .about-text{ padding:38px 34px; }
    .about-text small{ letter-spacing:3px; color:var(--soft-brown); font-weight:800; font-size:12px; }
    .about-text h3{ font-size:32px; margin:10px 0; line-height:1.1; }
    .about-text p{ color:#c9c0b8; margin-top:10px; }
    .about-card img{ width:100%; height:100%; object-fit:cover; min-height:280px; }

    /* PREVIEW / GALLERY - dulu caption kosong */
    .preview { padding:56px 20px 30px; max-width:1100px; margin:auto; }
    .preview h3 { color:var(--soft-brown); margin-bottom:6px; letter-spacing:2px; font-size:14px; }
    .preview h2{ font-size:32px; margin-bottom:20px; }
    .filters{ display:flex; gap:8px; flex-wrap:wrap; margin-bottom:18px; }
    .filters button{ background:#1a1a1a; border:1px solid #333; color:#ccc; padding:8px 16px; border-radius:999px; cursor:pointer; }
    .filters button.active{ background:var(--off-white); color:#111; border-color:var(--off-white); }
    .grid { display:grid; grid-template-columns:repeat(2,1fr); gap:18px; }
    .grid div { background-color:#1a1a1a; height:280px; position:relative; overflow:hidden; border-radius:18px; border:1px solid rgba(160,120,90,0.25); cursor:pointer; }
    .grid div:hover{ transform:scale(1.02); }
    .grid img{ width:100%; height:100%; object-fit:cover; display:block; transition:.5s; }
    .grid div:hover img{ transform:scale(1.07); }
    .grid span { position:absolute; bottom:0; left:0; right:0; padding:44px 16px 14px; font-size:13px; color:#fff; letter-spacing:1px; background:linear-gradient(transparent, rgba(0,0,0,.85)); }
    .grid span b{ display:block; font-size:15px; }

    /* FOOTER - dulu dalam grid, sekarang kat luar */
    footer { padding:28px 20px; border-top:1px solid rgba(160,120,90,0.3); text-align:center; font-size:12px; opacity:.7; line-height:1.8; }

    /* LIGHTBOX */
    #lightbox{ position:fixed; inset:0; background:rgba(0,0,0,.92); display:none; align-items:center; justify-content:center; z-index:99; padding:20px; }
    #lightbox.open{ display:flex; }
    #lightbox img{ max-width:90vw; max-height:82vh; border-radius:16px; object-fit:contain; }
    #lightbox span{ position:absolute; top:16px; right:22px; font-size:34px; cursor:pointer; color:#fff; }

    @media (max-width:768px){
      .grid{ grid-template-columns:1fr; }
      .grid div{ height:240px; }
      .about-card{ grid-template-columns:1fr; }
      nav ul{ gap:16px; }
      .hero{ min-height:80vh; }
    }
  </style>
</head>
<body>

  <nav>
    <h1>Zema's <span>•</span></h1>
    <ul>
      <li><a href="#gallery">Gallery</a></li>
      <li><a href="#about">About</a></li>
      <li><a class="btn-nav" href="#gallery">View Work ↓</a></li>
    </ul>
  </nav>

  <section class="hero">
    <small>✦ SEPANG • JDM • TRACK DAY • CAR EVENTS</small>
    <h2>Automotive<br>Visuals</h2>
    <p>Capturing moments at car events — from Sepang to night meets.</p>
    <div class="hero-btns">
      <a class="btn btn-light" href="#gallery">View Gallery ↓</a>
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
      <!-- Gambar About - guna gambar kau yang paling lawa -->
      <img src="event.jpg" alt="Zema at car event">
    </div>
  </section>

  <section class="preview" id="gallery">
    <h3>GALLERY</h3>
    <h2>Zema's Gallery</h2>

    <div class="filters">
      <button class="active" onclick="filterGallery('all',this)">All</button>
      <button onclick="filterGallery('sepang',this)">Sepang</button>
      <button onclick="filterGallery('jdm',this)">JDM</button>
      <button onclick="filterGallery('supercar',this)">Supercar</button>
    </div>

    <div class="grid">
      <div data-cat="sepang">
        <img src="moto.jpg" alt="Car meet">
        <span><b>MotoGP / Sepang</b>Track Day • Sepang Circuit</span>
      </div>
      <div data-cat="supercar">
        <img src="one.jpg" alt="Car meet">
        <span><b>【entity-McLaren¦canonical_name=McLaren】 on Track</b>Supercar • Sepang</span>
      </div>
      <div data-cat="sepang">
        <img src="f1.jpg" alt="Details">
        <span><b>F1 / Open Wheel</b>Race Day • Sepang</span>
      </div>
      <div data-cat="jdm">
        <img src="event.jpg" alt="Event">
        <span><b>Night Meet / JDM</b>Car Event • Malaysia</span>
      </div>
    </div>
  </section>

  <footer>
    © 2026 Zema — All shots by me unless stated<br>
    Built with passion in Malaysia
  </footer>

  <div id="lightbox" onclick="this.classList.remove('open')"><span>×</span><img id="lbImg"></div>

<script>
document.querySelectorAll('.grid div').forEach(item=>{
  item.addEventListener('click',()=>{
    document.getElementById('lbImg').src = item.querySelector('img').src;
    document.getElementById('lightbox').classList.add('open');
  });
});
function filterGallery(cat,btn){
  document.querySelectorAll('.filters button').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.grid div').forEach(item=>{
    item.style.display = (cat==='all' || item.dataset.cat===cat) ? 'block' : 'none';
  });
}
</script>
</body>
</html>
