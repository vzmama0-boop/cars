
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zema's | Automotive Visuals</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Inter:wght@400;700;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Inter',Arial,sans-serif}
html{scroll-behavior:smooth}
body{background:#0A0A0A;color:#fff;padding-top:60px;overflow-x:hidden}
a{color:inherit;text-decoration:none}

/* TULISAN CHROME BERGERAK - LAGI LAJU & LAGI KILAT */
.chrome-text{
  font-family:'Orbitron',sans-serif;font-weight:900;letter-spacing:1px;text-transform:uppercase;
  background:linear-gradient(110deg,
    #8A8A8A 0%, #FFFFFF 15%, #C0C0C0 30%, #6E6E6E 45%,
    #FFFFFF 55%, #D9D9D9 65%, #8A8A8A 80%, #FFFFFF 100%);
  background-size:250% 100%;
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  animation:chromeMove 3s linear infinite;
  filter:drop-shadow(0 0 12px rgba(255,255,255,.25));
}
@keyframes chromeMove{0%{background-position:250% 0}100%{background-position:-250% 0}}

h1,h2{font-family:'Orbitron',sans-serif;font-weight:700;letter-spacing:1px;text-transform:uppercase}
nav{position:fixed;top:0;left:0;right:0;z-index:50;display:flex;justify-content:space-between;align-items:center;padding:12px 16px;background:rgba(10,10,10,.85);backdrop-filter:blur(10px);border-bottom:1px solid #333;height:60px}
nav h1{font-size:15px}
.nav-links{display:flex;gap:18px;list-style:none;font-size:12px;font-weight:800;letter-spacing:1px;text-transform:uppercase}
#menuBtn{display:none;background:#fff;border:none;color:#000;font-size:20px;width:38px;height:38px;border-radius:50%;cursor:pointer;font-weight:900}
.drawer-overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:60;display:none}
.drawer-overlay.open{display:block}
.drawer{position:fixed;top:0;right:0;z-index:70;width:280px;max-width:85vw;height:100dvh;background:#111;border-left:1px solid #222;transform:translateX(100%);transition:transform .3s ease;display:flex;flex-direction:column;padding:18px}
.drawer.open{transform:translateX(0)}
.drawer-top{display:flex;justify-content:space-between;align-items:center;padding-bottom:16px;border-bottom:1px solid #222}
.drawer-top b{font-family:'Orbitron',sans-serif;font-size:16px}
.drawer-close{background:none;border:1px solid #333;color:#fff;width:36px;height:36px;border-radius:50%;font-size:16px;cursor:pointer}
.drawer a{display:block;padding:16px 6px;border-bottom:1px solid #222;font-size:13px;font-weight:800;letter-spacing:1px;text-transform:uppercase}
.drawer small{margin-top:auto;color:#888;font-size:12px;padding-top:20px;line-height:1.8}

/* BACKGROUND CHROME BERGERAK - FULL PAGE */
.chrome-bg{
  position:fixed;inset:0;z-index:-1;overflow:hidden;
  background:#0A0A0A;
}
.chrome-bg::before{
  content:"";position:absolute;inset:-50%;
  background:
    radial-gradient(ellipse 60% 40% at 20% 20%, rgba(255,255,255,.22), transparent 60%),
    radial-gradient(ellipse 50% 40% at 80% 30%, rgba(192,192,192,.20), transparent 60%),
    radial-gradient(ellipse 60% 50% at 50% 80%, rgba(255,255,255,.14), transparent 60%),
    linear-gradient(115deg, #0A0A0A 0%, #1A1A1A 20%, #3A3A3A 35%, #0A0A0A 50%, #2A2A2A 65%, #0A0A0A 80%, #1F1F1F 100%);
  background-size:200% 200%;
  animation:chromeBg 10s ease-in-out infinite alternate;
  filter:blur(1px);
}
@keyframes chromeBg{
  0%{transform:rotate(0deg) scale(1);background-position:0% 0%}
  50%{transform:rotate(2deg) scale(1.05);background-position:100% 50%}
  100%{transform:rotate(-2deg) scale(1.1);background-position:0% 100%}
}

/* CHROME WAVE - GARIS BESI LALU */
.chrome-wave{
  position:absolute;left:-20%;width:140%;height:180px;
  background:linear-gradient(90deg, transparent, rgba(255,255,255,.28), rgba(192,192,192,.45), rgba(255,255,255,.28), transparent);
  transform:rotate(-8deg);filter:blur(8px);
  animation:waveMove 6s ease-in-out infinite alternate;
}
.wave1{top:12%;animation-delay:0s}
.wave2{top:55%;animation-delay:1.5s;opacity:.6}
.wave3{top:82%;animation-delay:3s;opacity:.4}
@keyframes waveMove{0%{transform:translateX(-8%) rotate(-8deg)}100%{transform:translateX(8%) rotate(-8deg)}}

/* HERO */
.hero{min-height:calc(88vh - 60px);display:flex;flex-direction:column;justify-content:flex-end;padding:0 16px 36px;position:relative;overflow:hidden}
.hero-bg-img{position:absolute;inset:-10%;background:url('one.jpg') center/cover no-repeat;animation:slowZoom 16s ease-in-out infinite alternate;z-index:0;opacity:.85}
@keyframes slowZoom{0%{transform:scale(1)}100%{transform:scale(1.12)}}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.1) 0%,rgba(0,0,0,.55) 45%,rgba(10,10,10,.95) 100%);z-index:1}
.hero>*{position:relative;z-index:2}
.hero small{letter-spacing:2px;font-weight:800;font-size:10px;background:rgba(0,0,0,.6);padding:8px 14px;display:inline-block;width:fit-content;text-transform:uppercase;border-radius:999px;border:1px solid rgba(255,255,255,.3);backdrop-filter:blur(6px)}
.hero h2{font-size:32px;line-height:1.05;margin:14px 0 10px}
.hero p{margin:0 0 16px;color:#E8E8E8;font-size:13px;font-weight:600;background:rgba(0,0,0,.55);padding:10px 14px;width:fit-content;max-width:100%;border-radius:12px}
.hero-btns{display:flex;gap:10px;flex-wrap:wrap}
.btn{padding:14px 26px;font-weight:800;font-size:12px;letter-spacing:1px;text-transform:uppercase;border-radius:999px;transition:.3s}
.btn-light{background:#fff;color:#000}
.btn-ghost{background:transparent;color:#fff;border:1px solid rgba(255,255,255,.5)}

/* MARQUEE CHROME BERGERAK */
.marquee{border-top:1px solid #333;border-bottom:1px solid #333;padding:12px 0;overflow:hidden;white-space:nowrap;background:rgba(255,255,255,.03)}
.marquee-track{display:inline-block;animation:scroll 16s linear infinite;font-family:'Orbitron';font-size:11px;letter-spacing:3px;color:#999;text-transform:uppercase}
.marquee-track b{color:#fff;padding:0 10px}
@keyframes scroll{0%{transform:translateX(0)}100%{transform:translateX(-50%)}}

.preview{max-width:1100px;margin:auto;padding:32px 16px;position:relative;z-index:1}
.preview p{color:#AAA;font-size:11px;letter-spacing:3px;font-weight:800}
.preview h2{font-size:20px;margin:6px 0 16px;line-height:1.3}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.grid div{overflow:hidden;background:#111;border-radius:18px;aspect-ratio:1/1;border:1px solid rgba(255,255,255,.12)}
.grid img{width:100%;height:100%;object-fit:cover;display:block;transition:.6s}
.grid div:hover img{transform:scale(1.07)}
.view-full{margin-top:22px;text-align:center}
.view-full a{display:inline-block;background:#fff;color:#000;padding:14px 32px;font-weight:800;font-size:12px;letter-spacing:1px;text-transform:uppercase;border-radius:999px}
footer{text-align:center;padding:24px 16px;color:#888;font-size:12px;border-top:1px solid #222;line-height:1.9;position:relative;z-index:1}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.92);z-index:100;align-items:center;justify-content:center;padding:16px}
.modal.open{display:flex}
.modal-content{background:#111;border:1px solid #333;max-width:400px;width:100%;padding:25px;position:relative;border-radius:18px}
.modal-content h2{margin-bottom:10px;font-size:20px}
.modal-content p{font-size:14px;line-height:1.6;color:#ccc}
.close{color:#fff;font-size:26px;position:absolute;top:8px;right:14px;cursor:pointer;background:none;border:none}
@media(max-width:640px){.nav-links{display:none}#menuBtn{display:block}.hero-btns .btn{flex:1;text-align:center}.hero h2{font-size:28px}}
</style>
</head>
<body>

<!-- BACKGROUND CHROME BERGERAK NI -->
<div class="chrome-bg">
  <div class="chrome-wave wave1"></div>
  <div class="chrome-wave wave2"></div>
  <div class="chrome-wave wave3"></div>
</div>

<nav>
<h1 class="chrome-text">Zema's</h1>
<ul class="nav-links"><li><a onclick="openAbout()">About Me</a></li></ul>
<button id="menuBtn" onclick="openDrawer()">☰</button>
</nav>

<div class="drawer-overlay" id="drawerOverlay" onclick="closeDrawer()"></div>
<div class="drawer" id="drawer">
  <div class="drawer-top"><b class="chrome-text">Zema's</b><button class="drawer-close" onclick="closeDrawer()">✕</button></div>
  <a href="#preview" onclick="closeDrawer()">Preview</a>
  <a onclick="closeDrawer();openAbout()">About Me</a>
  <a href="https://vzmama0-boop.github.io/_/" onclick="closeDrawer()">View Full Gallery →</a>
  <small>Built for the love of cars<br>© 2026 Zema</small>
</div>

<section class="hero">
  <div class="hero-bg-img"></div>
  <small>MEETS • EVENTS • TRACK DAY</small>
  <h2 class="chrome-text">Automotive<br>Visuals</h2>
  <p>Capturing moments at car events</p>
  <div class="hero-btns">
    <a class="btn btn-light" href="#preview">Preview ↓</a>
    <a class="btn btn-ghost" href="https://instagram.com/torqu3_" target="_blank">Instagram ↗</a>
  </div>
</section>

<div class="marquee"><div class="marquee-track">MEETS <b>★</b> TRACK DAY <b>★</b> JDM <b>★</b> SHAH ALAM <b>★</b> NIGHT SHOOTS <b>★</b> ZEMA'S <b>★</b> MEETS <b>★</b> TRACK DAY <b>★</b> JDM <b>★</b> SHAH ALAM <b>★</b> NIGHT SHOOTS <b>★</b> ZEMA'S <b>★</b></div></div>

<section class="preview" id="preview">
<p>PREVIEW</p>
<h2 class="chrome-text">A Glimpse of My Gallery</h2>
<div class="grid">
<div><img src="moto.jpg"></div>
<div><img src="240z.jpg"></div>
<div><img src="letops.jpg"></div>
<div><img src="hya.jpg"></div>
</div>
<div class="view-full"><a href="https://vzmama0-boop.github.io/_/">View Full Gallery →</a></div>
</section>

<footer>© 2026 Zema — All shots by me unless stated<br>Built with passion in Malaysia</footer>

<div id="aboutModal" class="modal" onclick="if(event.target===this) closeAbout()">
  <div class="modal-content">
    <button class="close" onclick="closeAbout()">&times;</button>
    <h2 class="chrome-text">About Me</h2>
    <p>Hi I am Zema. I enjoy car culture and created this platform to share automotive experiences and events with others who appreciate it.</p>
  </div>
</div>

<script>
function openDrawer(){document.getElementById('drawer').classList.add('open');document.getElementById('drawerOverlay').classList.add('open')}
function closeDrawer(){document.getElementById('drawer').classList.remove('open');document.getElementById('drawerOverlay').classList.remove('open')}
function openAbout(){document.getElementById('aboutModal').classList.add('open');document.body.style.overflow='hidden'}
function closeAbout(){document.getElementById('aboutModal').classList.remove('open');document.body.style.overflow=''}
document.addEventListener('keydown',function(e){if(e.key==='Escape'){closeAbout();closeDrawer()}})
</script>
</body>
</html>
