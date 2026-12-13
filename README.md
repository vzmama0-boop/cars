
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zema's | Automotive Visuals</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Inter:wght@400;700;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Inter',Arial,sans-serif}
html{scroll-behavior:smooth}
body{background:#0A0A0A;color:#fff;padding-top:60px}
a{color:inherit;text-decoration:none}
.chrome-text{
  font-family:'Orbitron',sans-serif;font-weight:700;letter-spacing:1px;text-transform:uppercase;
  background:linear-gradient(180deg,#FFFFFF 0%,#F2F2F2 18%,#C0C0C0 38%,#6E6E6E 50%,#E8E8E8 55%,#FFFFFF 68%,#8A8A8A 85%,#D9D9D9 100%);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
}
h1,h2{font-family:'Orbitron',sans-serif;font-weight:700;letter-spacing:1px;text-transform:uppercase}
nav{position:fixed;top:0;left:0;right:0;z-index:50;display:flex;justify-content:space-between;align-items:center;padding:12px 16px;background:rgba(10,10,10,.9);backdrop-filter:blur(10px);border-bottom:1px solid #222;height:60px}
nav h1{font-size:15px}
.nav-links{display:flex;gap:18px;list-style:none;align-items:center;font-size:12px;font-weight:800;letter-spacing:1px;text-transform:uppercase}
#menuBtn{display:none;background:#fff;border:none;color:#000;font-size:20px;width:38px;height:38px;border-radius:50%;cursor:pointer;font-weight:900}
.drawer-overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:60;display:none}
.drawer-overlay.open{display:block}
.drawer{position:fixed;top:0;right:0;z-index:70;width:280px;max-width:85vw;height:100dvh;background:#111;border-left:1px solid #222;transform:translateX(100%);transition:transform .3s ease;display:flex;flex-direction:column;padding:18px}
.drawer.open{transform:translateX(0)}
.drawer-top{display:flex;justify-content:space-between;align-items:center;padding-bottom:16px;border-bottom:1px solid #222}
.drawer-top b{font-family:'Orbitron',sans-serif;font-size:16px;font-weight:700}
.drawer-close{background:none;border:1px solid #333;color:#fff;width:36px;height:36px;border-radius:50%;font-size:16px;cursor:pointer}
.drawer a{display:block;padding:16px 6px;border-bottom:1px solid #222;font-size:13px;font-weight:800;letter-spacing:1px;text-transform:uppercase;cursor:pointer}
.drawer small{margin-top:auto;color:#888;font-size:12px;padding-top:20px;line-height:1.8}

/* HERO - SAMA TAPI LAGI CLEAN */
.hero{min-height:calc(88vh - 60px);display:flex;flex-direction:column;justify-content:flex-end;padding:0 16px 36px;background:url('one.jpg') center/cover no-repeat;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.15) 0%,rgba(0,0,0,.55) 45%,rgba(0,0,0,.92) 100%)}
.hero>*{position:relative;z-index:2}
.hero small{letter-spacing:2px;color:#fff;font-weight:800;font-size:10px;background:rgba(0,0,0,.6);padding:8px 14px;display:inline-block;width:fit-content;text-transform:uppercase;border-radius:999px;border:1px solid rgba(255,255,255,.25);backdrop-filter:blur(6px)}
.hero h2{font-size:30px;line-height:1.1;margin:14px 0 10px;color:#fff}
.hero p{margin:0 0 16px;color:#E8E8E8;font-size:13px;font-weight:600;background:rgba(0,0,0,.55);padding:10px 14px;width:fit-content;max-width:100%;border-radius:12px}
.hero-btns{display:flex;gap:10px;flex-wrap:wrap}
.btn{padding:14px 26px;font-weight:800;font-size:12px;letter-spacing:1px;text-transform:uppercase;border-radius:999px;transition:.3s}
.btn-light{background:#fff;color:#000}
.btn-light:hover{background:#D9D9D9;transform:translateY(-1px)}
.btn-ghost{background:transparent;color:#fff;border:1px solid rgba(255,255,255,.5)}
.btn-ghost:hover{background:#fff;color:#000}

/* MARQUEE BARU */
.marquee{border-top:1px solid #222;border-bottom:1px solid #222;padding:12px 0;overflow:hidden;white-space:nowrap;font-family:'Orbitron';font-size:11px;letter-spacing:3px;color:#777;text-transform:uppercase}
.marquee b{color:#fff;padding:0 10px}

.preview{max-width:1100px;margin:auto;padding:32px 16px;scroll-margin-top:80px}
.preview p{color:#888;font-size:11px;letter-spacing:3px;font-weight:800}
.preview h2{font-size:20px;margin:6px 0 16px;line-height:1.3}

/* GRID BARU - TAK SAMA RATA */
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;align-items:start}
.grid div{overflow:hidden;background:#111;position:relative}
.grid img{width:100%;height:100%;object-fit:cover;display:block;transition:.6s}
.grid div:hover img{transform:scale(1.05)}
/* 3 JENIS FRAME */
.f-arch{border-radius:90px 90px 18px 18px;aspect-ratio:3/4}
.f-round{border-radius:18px;aspect-ratio:1/1}
.f-tall{border-radius:999px;aspect-ratio:3/5}
.f-wide{grid-column:span 2;border-radius:18px;aspect-ratio:16/9}

.view-full{margin-top:22px;text-align:center}
.view-full a{display:inline-block;background:#fff;color:#000;padding:14px 32px;font-weight:800;font-size:12px;letter-spacing:1px;text-transform:uppercase;border-radius:999px}
footer{text-align:center;padding:24px 16px;color:#888;font-size:12px;border-top:1px solid #222;line-height:1.9}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.92);z-index:100;align-items:center;justify-content:center;padding:16px}
.modal.open{display:flex}
.modal-content{background:#111;border:1px solid #333;max-width:400px;width:100%;padding:25px;position:relative;border-radius:18px}
.modal-content h2{color:#fff;margin-bottom:10px;font-size:20px}
.modal-content p{font-size:14px;line-height:1.6;color:#ccc}
.close{color:#fff;font-size:26px;position:absolute;top:8px;right:14px;cursor:pointer;line-height:1;background:none;border:none}
@media(max-width:640px){.nav-links{display:none}#menuBtn{display:block}.hero-btns .btn{flex:1;text-align:center}.grid{grid-template-columns:1fr 1fr}.hero h2{font-size:26px}.preview h2{font-size:19px}}
</style>
</head>
<body>
<nav>
<h1 class="chrome-text">Zema's</h1>
<ul class="nav-links">
<li><a onclick="openAbout()">About Me</a></li>
</ul>
<button id="menuBtn" onclick="openDrawer()">☰</button>
</nav>

<div class="drawer-overlay" id="drawerOverlay" onclick="closeDrawer()"></div>
<div class="drawer" id="drawer">
  <div class="drawer-top">
    <b class="chrome-text">Zema's</b>
    <button class="drawer-close" onclick="closeDrawer()">✕</button>
  </div>
  <a href="#preview" onclick="closeDrawer()">Preview</a>
  <a onclick="closeDrawer();openAbout()">About Me</a>
  <a href="https://vzmama0-boop.github.io/_/" onclick="closeDrawer()">View Full Gallery →</a>
  <small>Built for the love of cars<br>© 2026 Zema</small>
</div>

<section class="hero">
<small>MEETS • EVENTS • TRACK DAY</small>
<h2 class="chrome-text">Automotive<br>Visuals</h2>
<p>Capturing moments at car events</p>
<div class="hero-btns">
<a class="btn btn-light" href="#preview">Preview ↓</a>
<a class="btn btn-ghost" href="https://instagram.com/torqu3_" target="_blank">Instagram ↗</a>
</div>
</section>

<div class="marquee">MEETS <b>★</b> TRACK DAY <b>★</b> JDM <b>★</b> SHAH ALAM <b>★</b> NIGHT SHOOTS <b>★</b> ZEMA'S <b>★</b></div>

<section class="preview" id="preview">
<p>PREVIEW</p>
<h2 class="chrome-text">A Glimpse of My Gallery</h2>
<div class="grid">
<div class="f-arch"><img src="moto.jpg" alt=""></div>
<div class="f-round"><img src="240z.jpg" alt=""></div>
<div class="f-tall"><img src="letops.jpg" alt=""></div>
<div class="f-round"><img src="hya.jpg" alt=""></div>
</div>
<div class="view-full"><a href="https://vzmama0-boop.github.io/_/">View Full Gallery →</a></div>
</section>

<footer>© 2026 Zema — All shots by me unless stated<br>Built with passion in Malaysia</footer>

<div id="aboutModal" class="modal" onclick="if(event.target===this) closeAbout()">
  <div class="modal-content">
    <button class="close" onclick="closeAbout()">&times;</button>
    <h2>About Me</h2>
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
