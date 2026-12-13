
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

/* TULISAN CHROME BERGERAK - UNTUK DRAWER JE */
.chrome-text{
  font-family:'Orbitron',sans-serif;font-weight:700;letter-spacing:1px;text-transform:uppercase;
  background:linear-gradient(110deg,#8A8A8A 0%,#FFFFFF 15%,#C0C0C0 30%,#6E6E6E 45%,#FFFFFF 55%,#D9D9D9 65%,#8A8A8A 80%,#FFFFFF 100%);
  background-size:250% 100%;
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  animation:chromeMove 3.5s linear infinite;
}
@keyframes chromeMove{0%{background-position:250% 0}100%{background-position:-250% 0}}

/* CHROME TAK BERGERAK - UNTUK HEADER */
.chrome-static{
  font-family:'Orbitron',sans-serif;font-weight:700;letter-spacing:1px;text-transform:uppercase;
  background:linear-gradient(180deg,#FFFFFF 0%,#F2F2F2 18%,#C0C0C0 38%,#6E6E6E 50%,#E8E8E8 55%,#FFFFFF 68%,#8A8A8A 85%,#D9D9D9 100%);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
}

h1,h2{font-family:'Orbitron',sans-serif;font-weight:700;letter-spacing:1px;text-transform:uppercase}
nav{position:fixed;top:0;left:0;right:0;z-index:50;display:flex;justify-content:space-between;align-items:center;padding:12px 16px;background:#0A0A0A;border-bottom:1px solid #222;height:60px}
nav h1{font-size:15px}
.nav-links{display:flex;gap:18px;list-style:none;align-items:center;font-size:12px;font-weight:800;letter-spacing:1px;text-transform:uppercase}
#menuBtn{display:none;background:#fff;border:none;color:#000;font-size:20px;width:38px;height:38px;cursor:pointer;font-weight:900}
.drawer-overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:60;display:none}
.drawer-overlay.open{display:block}
.drawer{position:fixed;top:0;right:0;z-index:70;width:280px;max-width:85vw;height:100dvh;background:#111;border-left:1px solid #222;transform:translateX(100%);transition:transform .3s ease;display:flex;flex-direction:column;padding:18px}
.drawer.open{transform:translateX(0)}
.drawer-top{display:flex;justify-content:space-between;align-items:center;padding-bottom:16px;border-bottom:1px solid #222}
.drawer-top b{font-family:'Orbitron',sans-serif;font-size:16px;font-weight:700}
.drawer-close{background:none;border:1px solid #333;color:#fff;width:36px;height:36px;font-size:16px;cursor:pointer}
.drawer a{display:block;padding:16px 6px;border-bottom:1px solid #222;font-size:13px;font-weight:800;letter-spacing:1px;text-transform:uppercase;cursor:pointer}
.drawer small{margin-top:auto;color:#888;font-size:12px;padding-top:20px;line-height:1.8}

/* BACKGROUND CHROME BERGERAK */
.chrome-bg{position:fixed;inset:0;z-index:-1;overflow:hidden;background:#0A0A0A}
.chrome-bg::before{
  content:"";position:absolute;inset:-50%;
  background:
    radial-gradient(ellipse 60% 40% at 20% 20%, rgba(255,255,255,.18), transparent 60%),
    radial-gradient(ellipse 50% 40% at 80% 30%, rgba(192,192,192,.16), transparent 60%),
    linear-gradient(115deg,#0A0A0A 0%,#1A1A1A 20%,#3A3A3A 35%,#0A0A0A 50%,#2A2A2A 65%,#0A0A0A 80%,#1F1F1F 100%);
  background-size:200% 200%;
  animation:chromeBg 10s ease-in-out infinite alternate;
}
@keyframes chromeBg{0%{transform:rotate(0deg) scale(1);background-position:0% 0%}100%{transform:rotate(-2deg) scale(1.1);background-position:0% 100%}}
.chrome-wave{position:absolute;left:-20%;width:140%;height:160px;background:linear-gradient(90deg,transparent,rgba(255,255,255,.22),rgba(192,192,192,.35),rgba(255,255,255,.22),transparent);transform:rotate(-8deg);filter:blur(10px);animation:waveMove 6s ease-in-out infinite alternate}
.wave1{top:15%}
.wave2{top:60%;opacity:.6;animation-delay:1.5s}
@keyframes waveMove{0%{transform:translateX(-8%) rotate(-8deg)}100%{transform:translateX(8%) rotate(-8deg)}}

.hero{min-height:calc(88vh - 60px);display:flex;flex-direction:column;justify-content:flex-end;padding:0 16px 36px;background:url('one.jpg') center/cover no-repeat;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,.15) 0%,rgba(0,0,0,.55) 45%,rgba(0,0,0,.92) 100%)}
.hero>*{position:relative;z-index:2}
.hero small{letter-spacing:2px;color:#fff;font-weight:800;font-size:10px;background:rgba(0,0,0,.6);padding:8px 12px;display:inline-block;width:fit-content;text-transform:uppercase}
.hero h2{font-size:28px;line-height:1.2;margin:14px 0 10px;color:#fff}
.hero p{margin:0 0 16px;color:#fff;font-size:13px;font-weight:600;background:rgba(0,0,0,.55);padding:10px 12px;width:fit-content;max-width:100%}
.hero-btns{display:flex;gap:10px;flex-wrap:wrap}
.btn{padding:13px 22px;font-weight:800;font-size:12px;letter-spacing:1px;text-transform:uppercase;border-radius:0}
.btn-light{background:#fff;color:#000}
.preview{max-width:1100px;margin:auto;padding:32px 16px;scroll-margin-top:80px;position:relative;z-index:1}
.preview p{color:#888;font-size:11px;letter-spacing:3px;font-weight:800}
.preview h2{font-size:20px;margin:6px 0 16px;line-height:1.3}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;align-items:start}
.grid div{display:block;overflow:hidden;background:#111}
.grid img{width:100%;height:auto;display:block}
.view-full{margin-top:20px;text-align:center}
.view-full a{display:inline-block;background:#fff;color:#000;padding:13px 26px;font-weight:800;font-size:12px;letter-spacing:1px;text-transform:uppercase}
footer{text-align:center;padding:24px 16px;color:#888;font-size:12px;border-top:1px solid #222;line-height:1.9;position:relative;z-index:1}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.92);z-index:100;align-items:center;justify-content:center;padding:16px}
.modal.open{display:flex}
.modal-content{background:#111;border:1px solid #333;max-width:400px;width:100%;padding:25px;position:relative;border-radius:0}
.modal-content h2{color:#fff;margin-bottom:10px;font-size:20px}
.modal-content p{font-size:14px;line-height:1.6;color:#ccc}
.close{color:#fff;font-size:26px;position:absolute;top:8px;right:14px;cursor:pointer;line-height:1;background:none;border:none}
@media(max-width:640px){.nav-links{display:none}#menuBtn{display:block}.hero-btns .btn{flex:1}.grid{grid-template-columns:1fr}.hero h2{font-size:26px}.preview h2{font-size:19px}}
</style>
</head>
<body>

<!-- BACKGROUND CHROME BERGERAK -->
<div class="chrome-bg">
  <div class="chrome-wave wave1"></div>
  <div class="chrome-wave wave2"></div>
</div>

<nav>
<h1 class="chrome-static">Zema's</h1>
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
  <a href="https://vzmama0-boop.github.io/_/" onclick="closeDrawer()">Gallery</a>
  <a onclick="closeDrawer();openAbout()">About Me</a>
  <small>Built for the love of cars<br>© 2026 Zema</small>
</div>

<section class="hero">
<small>MEETS • EVENTS • TRACK DAY</small>
<h2 class="chrome-static">Automotive<br>Visuals</h2>
<p>Capturing moments at car events</p>
<div class="hero-btns">
<a class="btn btn-light" href="#preview">Preview ↓</a>
</div>
</section>

<section class="preview" id="preview">
<p>PREVIEW</p>
<h2 class="chrome-static">A Glimpse of My Gallery</h2>
<div class="grid">
<div><img src="moto.jpg" alt=""></div>
<div><img src="240z.jpg" alt=""></div>
<div><img src="letops.jpg" alt=""></div>
<div><img src="hya.jpg" alt=""></div>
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
